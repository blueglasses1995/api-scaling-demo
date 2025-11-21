# Uber風システムのアーキテクチャ解説

## システム概要

Uber風システムは、リアルタイムで変動する位置情報を処理し、ドライバーとライダーを効率的にマッチングする必要があります。低レイテンシと高可用性が極めて重要です。

## スケール指標

- **アクティブユーザー**: 1億人以上
- **登録ドライバー**: 500万人以上
- **1日あたりのライド**: 2,000万回以上
- **位置情報更新**: 毎秒100万回以上
- **平均マッチング時間**: 30秒以内

## アーキテクチャコンポーネント

### 1. API Gateway
```
レプリカ数: 50 - 2,000 (自動スケーリング)
リソース: 1000m - 4000m CPU, 2Gi - 8Gi メモリ
```

**役割**:
- HTTPおよびWebSocket接続管理
- リアルタイム通信
- セッション管理
- 認証・認可

**WebSocket処理**:
```python
import asyncio
import websockets

class WebSocketGateway:
    def __init__(self):
        self.connections = {}  # user_id -> websocket
        self.max_connections_per_pod = 10000

    async def handler(self, websocket, path):
        user_id = await self.authenticate(websocket)

        try:
            self.connections[user_id] = websocket

            async for message in websocket:
                await self.handle_message(user_id, message)

        finally:
            del self.connections[user_id]

    async def handle_message(self, user_id, message):
        data = json.loads(message)

        if data['type'] == 'location_update':
            await self.location_service.update(
                user_id,
                data['lat'],
                data['lng']
            )
        elif data['type'] == 'request_ride':
            await self.matching_service.request_ride(
                user_id,
                data['pickup'],
                data['destination']
            )

    async def send_to_user(self, user_id, message):
        if user_id in self.connections:
            await self.connections[user_id].send(json.dumps(message))
```

**スケーリング考慮事項**:
- WebSocket接続はステートフル
- Session Affinityが必要
- 1Podあたり最大10,000接続
- 100万同時接続 = 100 Pods

### 2. Location Service (位置情報サービス)

```
レプリカ数: 200 - 2,000
リソース: 2000m - 4000m CPU, 4Gi - 8Gi メモリ
```

**役割**:
- ドライバー/ライダーの位置情報管理
- 地理空間インデックス
- 近傍検索
- 位置情報履歴

**技術的原理**:

#### Geohash
```python
import geohash2

class GeohashIndex:
    def __init__(self, precision=7):
        """
        Geohash精度:
        1: ±2,500 km
        2: ±630 km
        3: ±78 km
        4: ±20 km
        5: ±2.4 km
        6: ±610 m
        7: ±76 m (推奨)
        8: ±19 m
        """
        self.precision = precision

    def encode(self, lat, lng):
        return geohash2.encode(lat, lng, precision=self.precision)

    def neighbors(self, geohash_code):
        """隣接する8つのgeohashを取得"""
        return geohash2.neighbors(geohash_code)

    def find_nearby_drivers(self, rider_lat, rider_lng, radius_km=5):
        rider_geohash = self.encode(rider_lat, rider_lng)

        # 自分のセルと隣接セルを検索
        search_cells = [rider_geohash] + self.neighbors(rider_geohash)

        nearby_drivers = []
        for cell in search_cells:
            # Redisから該当geohashのドライバーを取得
            drivers = redis.georadius(
                'drivers',
                rider_lng,
                rider_lat,
                radius_km,
                unit='km',
                withdist=True,
                sort='ASC'
            )
            nearby_drivers.extend(drivers)

        return nearby_drivers[:50]  # 最大50人
```

#### Redis Geo
```python
import redis

class RedisGeoIndex:
    def __init__(self):
        self.redis = redis.Redis()
        self.key = 'driver_locations'

    def update_location(self, driver_id, lat, lng):
        """ドライバーの位置を更新"""
        self.redis.geoadd(self.key, lng, lat, driver_id)

        # TTL設定 (10秒で期限切れ)
        self.redis.expire(f'{self.key}:{driver_id}', 10)

    def find_nearby(self, lat, lng, radius_km=5, count=50):
        """近くのドライバーを検索"""
        return self.redis.georadius(
            self.key,
            lng,
            lat,
            radius_km,
            unit='km',
            withdist=True,
            withcoord=True,
            count=count,
            sort='ASC'
        )

    def get_distance(self, driver1_id, driver2_id):
        """2点間の距離を計算"""
        return self.redis.geodist(
            self.key,
            driver1_id,
            driver2_id,
            unit='km'
        )
```

**位置情報更新最適化**:
```python
class LocationUpdateOptimizer:
    def __init__(self):
        self.last_updates = {}  # driver_id -> (lat, lng, timestamp)
        self.min_distance_threshold = 0.01  # 10m
        self.min_time_threshold = 3  # 3秒

    def should_update(self, driver_id, new_lat, new_lng):
        if driver_id not in self.last_updates:
            return True

        old_lat, old_lng, old_time = self.last_updates[driver_id]

        # 距離チェック
        distance = self.calculate_distance(
            old_lat, old_lng,
            new_lat, new_lng
        )
        if distance < self.min_distance_threshold:
            return False

        # 時間チェック
        time_diff = time.time() - old_time
        if time_diff < self.min_time_threshold:
            return False

        return True

    def update(self, driver_id, lat, lng):
        if self.should_update(driver_id, lat, lng):
            self.last_updates[driver_id] = (lat, lng, time.time())
            self.redis_geo.update_location(driver_id, lat, lng)
            return True
        return False
```

### 3. Matching Service (マッチングサービス)

```
レプリカ数: 100 - 1,000
リソース: 4000m - 8000m CPU, 8Gi - 16Gi メモリ
```

**役割**:
- ドライバーとライダーのマッチング
- 最適化アルゴリズム
- マッチングキュー管理
- リアルタイムマッチング

**マッチングアルゴリズム**:

#### Greedy Matching (貪欲法)
```python
class GreedyMatcher:
    def __init__(self, location_service):
        self.location_service = location_service

    def match(self, ride_request):
        rider_id = ride_request['rider_id']
        pickup_lat = ride_request['pickup_lat']
        pickup_lng = ride_request['pickup_lng']

        # 近くの利用可能なドライバーを検索
        nearby_drivers = self.location_service.find_nearby(
            pickup_lat,
            pickup_lng,
            radius_km=5
        )

        # 利用可能なドライバーのみフィルタ
        available_drivers = [
            d for d in nearby_drivers
            if self.is_available(d['driver_id'])
        ]

        if not available_drivers:
            return None  # マッチング失敗

        # 最も近いドライバーを選択
        best_driver = available_drivers[0]

        # マッチング成立
        return {
            'driver_id': best_driver['driver_id'],
            'rider_id': rider_id,
            'eta': self.calculate_eta(
                best_driver['lat'],
                best_driver['lng'],
                pickup_lat,
                pickup_lng
            ),
            'distance': best_driver['distance']
        }
```

#### Batch Matching (バッチマッチング)
```python
from scipy.optimize import linear_sum_assignment

class BatchMatcher:
    def __init__(self, batch_interval=0.5):
        self.batch_interval = batch_interval  # 500ms
        self.pending_requests = []
        self.available_drivers = []

    async def collect_batch(self):
        """一定期間リクエストを収集"""
        await asyncio.sleep(self.batch_interval)

        requests = self.pending_requests.copy()
        drivers = self.get_available_drivers()

        self.pending_requests.clear()

        return requests, drivers

    def optimal_match(self, requests, drivers):
        """最適マッチングを計算 (ハンガリアンアルゴリズム)"""

        # コスト行列を構築
        cost_matrix = []
        for request in requests:
            row = []
            for driver in drivers:
                cost = self.calculate_cost(
                    driver,
                    request['pickup_lat'],
                    request['pickup_lng']
                )
                row.append(cost)
            cost_matrix.append(row)

        # ハンガリアンアルゴリズムで最適割当
        row_ind, col_ind = linear_sum_assignment(cost_matrix)

        # マッチング結果
        matches = []
        for i, j in zip(row_ind, col_ind):
            matches.append({
                'rider_id': requests[i]['rider_id'],
                'driver_id': drivers[j]['driver_id'],
                'cost': cost_matrix[i][j]
            })

        return matches

    def calculate_cost(self, driver, pickup_lat, pickup_lng):
        """コスト計算（距離 + 待ち時間 + その他要因）"""
        distance = self.get_distance(
            driver['lat'],
            driver['lng'],
            pickup_lat,
            pickup_lng
        )

        # 重み付けコスト
        cost = (
            distance * 1.0 +  # 距離
            driver['wait_time'] * 0.1 +  # ドライバー待ち時間
            driver['rating'] * -0.5  # レーティング（高いほど良い）
        )

        return cost
```

#### Fairness-aware Matching (公平性考慮マッチング)
```python
class FairnessMatcher:
    def __init__(self):
        self.driver_stats = {}  # driver_id -> stats

    def match_with_fairness(self, requests, drivers):
        """公平性を考慮したマッチング"""

        matches = []

        for request in requests:
            # ドライバーをスコアリング
            scored_drivers = []
            for driver in drivers:
                if not self.is_available(driver['driver_id']):
                    continue

                # 距離スコア
                distance_score = 1.0 / (1.0 + driver['distance'])

                # 公平性スコア（最近のライド回数が少ないほど高い）
                stats = self.driver_stats.get(driver['driver_id'], {})
                recent_rides = stats.get('recent_rides', 0)
                fairness_score = 1.0 / (1.0 + recent_rides)

                # レーティングスコア
                rating_score = driver.get('rating', 4.5) / 5.0

                # 総合スコア
                total_score = (
                    distance_score * 0.5 +
                    fairness_score * 0.3 +
                    rating_score * 0.2
                )

                scored_drivers.append({
                    'driver_id': driver['driver_id'],
                    'score': total_score,
                    'distance': driver['distance']
                })

            if scored_drivers:
                # スコアが最も高いドライバーを選択
                best_driver = max(scored_drivers, key=lambda x: x['score'])

                matches.append({
                    'rider_id': request['rider_id'],
                    'driver_id': best_driver['driver_id']
                })

                # 統計を更新
                driver_id = best_driver['driver_id']
                if driver_id not in self.driver_stats:
                    self.driver_stats[driver_id] = {'recent_rides': 0}
                self.driver_stats[driver_id]['recent_rides'] += 1

        return matches
```

### 4. Pricing Service (価格設定サービス)

```
レプリカ数: 50 - 500
リソース: 2000m - 4000m CPU, 4Gi - 8Gi メモリ
```

**役割**:
- 動的価格設定 (Surge Pricing)
- 距離・時間ベースの料金計算
- プロモーション適用
- 需給バランス調整

**Surge Pricingアルゴリズム**:

```python
class SurgePricingCalculator:
    def __init__(self):
        self.base_rate = 1.0
        self.max_surge = 3.0
        self.min_surge = 1.0

    def calculate_surge(self, area_geohash):
        """需給バランスから急騰率を計算"""

        # エリア内の需要と供給を取得
        demand = self.get_pending_requests(area_geohash)
        supply = self.get_available_drivers(area_geohash)

        if supply == 0:
            return self.max_surge

        # 需給比率
        demand_supply_ratio = demand / supply

        # ロジスティック関数で急騰率を計算
        surge_multiplier = self.logistic_surge(demand_supply_ratio)

        return min(max(surge_multiplier, self.min_surge), self.max_surge)

    def logistic_surge(self, ratio):
        """ロジスティック関数による滑らかな急騰"""
        import math

        # ratio = 1.0 (需給バランス) でsurge = 1.2
        # ratio = 2.0 で surge = 1.8
        # ratio = 5.0 で surge = 2.5

        k = 2.0  # 曲線の傾き
        x0 = 2.0  # 中心点

        surge = 1.0 + 2.0 / (1.0 + math.exp(-k * (ratio - x0)))

        return surge

    def calculate_price(self, distance_km, duration_min, area_geohash):
        """最終価格を計算"""

        # 基本料金
        base_fare = 2.00

        # 距離料金
        distance_fare = distance_km * 1.50

        # 時間料金
        time_fare = duration_min * 0.30

        # 通常料金
        normal_price = base_fare + distance_fare + time_fare

        # 急騰率を適用
        surge_multiplier = self.calculate_surge(area_geohash)

        # 最終価格
        final_price = normal_price * surge_multiplier

        return {
            'base_fare': base_fare,
            'distance_fare': distance_fare,
            'time_fare': time_fare,
            'surge_multiplier': surge_multiplier,
            'final_price': round(final_price, 2)
        }
```

**機械学習ベースの価格予測**:
```python
import numpy as np
from sklearn.ensemble import GradientBoostingRegressor

class MLPricingModel:
    def __init__(self):
        self.model = GradientBoostingRegressor(n_estimators=100)

    def train(self, historical_data):
        """過去データで学習"""
        features = []
        targets = []

        for data in historical_data:
            feature = self.extract_features(data)
            features.append(feature)
            targets.append(data['optimal_surge'])

        self.model.fit(np.array(features), np.array(targets))

    def extract_features(self, data):
        return [
            data['demand'],
            data['supply'],
            data['hour_of_day'],
            data['day_of_week'],
            data['weather_condition'],
            data['event_nearby'],
            data['historical_avg_demand']
        ]

    def predict_surge(self, current_conditions):
        feature = self.extract_features(current_conditions)
        return self.model.predict([feature])[0]
```

### 5. PostgreSQL Cluster

```
Primary: 1ノード
Replicas: 10ノード
リソース: 8000m - 16000m CPU, 64Gi - 128Gi メモリ
```

**データモデル**:

```sql
-- ユーザーテーブル
CREATE TABLE users (
    user_id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(100),
    user_type VARCHAR(20), -- 'rider' or 'driver'
    rating DECIMAL(3,2),
    created_at TIMESTAMP DEFAULT NOW()
);

-- ライドテーブル
CREATE TABLE rides (
    ride_id BIGSERIAL PRIMARY KEY,
    rider_id BIGINT REFERENCES users(user_id),
    driver_id BIGINT REFERENCES users(user_id),
    pickup_lat DECIMAL(10,8),
    pickup_lng DECIMAL(11,8),
    dropoff_lat DECIMAL(10,8),
    dropoff_lng DECIMAL(11,8),
    status VARCHAR(20), -- 'requested', 'matched', 'in_progress', 'completed', 'cancelled'
    requested_at TIMESTAMP,
    matched_at TIMESTAMP,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    distance_km DECIMAL(10,2),
    duration_min INT,
    price DECIMAL(10,2),
    surge_multiplier DECIMAL(3,2),
    created_at TIMESTAMP DEFAULT NOW()
);

-- インデックス
CREATE INDEX idx_rides_rider ON rides(rider_id, created_at);
CREATE INDEX idx_rides_driver ON rides(driver_id, created_at);
CREATE INDEX idx_rides_status ON rides(status);

-- パーティショニング（月別）
CREATE TABLE rides_2024_01 PARTITION OF rides
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE rides_2024_02 PARTITION OF rides
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
```

**読み取り/書き込み分離**:
```python
class DatabaseRouter:
    def __init__(self):
        self.primary = connect_to_db('postgres-primary')
        self.replicas = [
            connect_to_db(f'postgres-replica-{i}')
            for i in range(10)
        ]
        self.replica_index = 0

    def get_write_connection(self):
        """書き込みは常にプライマリ"""
        return self.primary

    def get_read_connection(self):
        """読み取りはレプリカをラウンドロビン"""
        replica = self.replicas[self.replica_index]
        self.replica_index = (self.replica_index + 1) % len(self.replicas)
        return replica

    def execute_query(self, query, is_write=False):
        if is_write:
            conn = self.get_write_connection()
        else:
            conn = self.get_read_connection()

        return conn.execute(query)
```

### 6. Redis Geo (地理空間データベース)

```
ノード数: 30
リソース: 4000m - 8000m CPU, 16Gi - 18Gi メモリ
```

**シャーディング戦略**:
```python
class GeoSharding:
    def __init__(self, n_shards=30):
        self.n_shards = n_shards
        self.redis_clients = [
            redis.Redis(host=f'redis-geo-{i}')
            for i in range(n_shards)
        ]

    def get_shard(self, geohash):
        """geohashからシャードを決定"""
        hash_value = int(geohash[:6], 36)
        shard_index = hash_value % self.n_shards
        return self.redis_clients[shard_index]

    def update_location(self, driver_id, lat, lng):
        geohash = geohash2.encode(lat, lng, precision=6)
        shard = self.get_shard(geohash)
        shard.geoadd(f'drivers:{geohash}', lng, lat, driver_id)
```

## スケーリング戦略

### 数百万ユーザー (1M - 10M)

**構成**:
- API Gateway: 50 - 100 レプリカ
- Location Service: 50 - 100 レプリカ
- Matching Service: 20 - 50 レプリカ
- PostgreSQL: 1プライマリ + 3レプリカ
- Redis Geo: 6ノード

**同時ライド**: 10,000 - 50,000

**コスト**: 月額 $30,000 - $100,000

### 数千万ユーザー (10M - 100M)

**構成**:
- API Gateway: 100 - 500 レプリカ
- Location Service: 200 - 500 レプリカ
- Matching Service: 100 - 300 レプリカ
- Pricing Service: 50 - 100 レプリカ
- PostgreSQL: 1プライマリ + 5レプリカ
- Redis Geo: 15ノード

**最適化**:
1. 地理的シャーディング
2. マルチリージョン展開
3. エッジコンピューティング

**同時ライド**: 100,000 - 500,000

**コスト**: 月額 $300,000 - $1,000,000

### 数億ユーザー (100M+)

**構成**:
- API Gateway: 500 - 2,000 レプリカ
- Location Service: 500 - 2,000 レプリカ
- Matching Service: 300 - 1,000 レプリカ
- Pricing Service: 100 - 500 レプリカ
- PostgreSQL: 1プライマリ + 10レプリカ (シャーディング)
- Redis Geo: 30+ノード

**高度な最適化**:
1. **マルチリージョンアクティブ-アクティブ**
2. **予測的ドライバー配置**
3. **リアルタイム需要予測**

**同時ライド**: 1,000,000+

**コスト**: 月額 $2,000,000 - $10,000,000+

## まとめ

Uber風システムのスケーリングにおける重要なポイント:

1. **地理空間インデックス**: GeohashとRedis Geoによる高速近傍検索
2. **リアルタイム通信**: WebSocketによる低レイテンシ通信
3. **効率的マッチング**: バッチ処理と最適化アルゴリズム
4. **動的価格設定**: 需給バランスに基づくSurge Pricing
5. **データベースシャーディング**: 地理的分散とパーティショニング

これらにより、数億ユーザー規模でも低レイテンシなサービスを提供できます。
