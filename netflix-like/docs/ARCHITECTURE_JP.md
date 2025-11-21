# Netflix風システムのアーキテクチャ解説

## システム概要

Netflix風システムは、数億ユーザーに対して高品質なビデオストリーミングサービスを提供し、膨大な帯域幅と低レイテンシを実現する必要があります。

## スケール指標

- **アクティブユーザー**: 2億人以上
- **同時視聴者数**: 1,000万人以上 (ピーク時)
- **コンテンツライブラリ**: 10万本以上
- **総トラフィック**: 100+ Tbps
- **1日あたりの視聴時間**: 10億時間以上

## アーキテクチャコンポーネント

### 1. API Gateway
```
レプリカ数: 20 - 500 (自動スケーリング)
リソース: 1000m - 4000m CPU, 2Gi - 8Gi メモリ
```

**役割**:
- クライアントリクエストのルーティング
- サーキットブレーカー実装
- レート制限 (10,000 req/min/user)
- APIバージョニング

**技術的原理**:

#### サーキットブレーカーパターン
```python
class CircuitBreaker:
    def __init__(self, threshold=50, timeout=60):
        self.failure_count = 0
        self.threshold = threshold  # 失敗率50%
        self.timeout = timeout
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN

    def call(self, func):
        if self.state == "OPEN":
            if time.time() - self.open_time > self.timeout:
                self.state = "HALF_OPEN"
            else:
                return fallback_response()

        try:
            result = func()
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception:
            self.failure_count += 1
            if self.failure_count > self.threshold:
                self.state = "OPEN"
                self.open_time = time.time()
            raise
```

### 2. Video Streaming Service (動画ストリーミングサービス)

```
レプリカ数: 500 - 10,000
リソース: 2000m - 4000m CPU, 4Gi - 8Gi メモリ
```

**役割**:
- アダプティブビットレートストリーミング
- チャンク配信 (10MBずつ)
- CDNとの連携
- DRM (デジタル著作権管理)

**技術的原理**:

#### Adaptive Bitrate Streaming (ABR)
```
品質レベル:
- 240p: 300 kbps
- 360p: 700 kbps
- 480p: 1.5 Mbps
- 720p: 3 Mbps
- 1080p: 5 Mbps
- 4K: 15 Mbps
```

クライアントは帯域幅に応じて自動的に品質を切り替え:

```javascript
// クライアント側のABRロジック
class AdaptiveBitrateController {
    selectQuality(availableBandwidth, bufferLevel) {
        // バッファレベルが低い場合は品質を下げる
        if (bufferLevel < 5) {
            return this.getQualityForBandwidth(availableBandwidth * 0.8);
        }

        // 帯域幅の80%を目安に品質選択
        return this.getQualityForBandwidth(availableBandwidth * 0.8);
    }

    getQualityForBandwidth(bandwidth) {
        const qualities = [
            { name: '4K', bitrate: 15000 },
            { name: '1080p', bitrate: 5000 },
            { name: '720p', bitrate: 3000 },
            { name: '480p', bitrate: 1500 },
            { name: '360p', bitrate: 700 },
            { name: '240p', bitrate: 300 }
        ];

        for (let quality of qualities) {
            if (bandwidth >= quality.bitrate) {
                return quality;
            }
        }
        return qualities[qualities.length - 1];
    }
}
```

#### HTTP Live Streaming (HLS) / DASH
```
マニフェストファイル (.m3u8):
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:BANDWIDTH=300000,RESOLUTION=426x240
240p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=700000,RESOLUTION=640x360
360p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1500000,RESOLUTION=854x480
480p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=3000000,RESOLUTION=1280x720
720p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p/playlist.m3u8

セグメントファイル:
- 各セグメント: 10秒
- ファイル形式: .ts (MPEG-TS) or .m4s (fMP4)
```

### 3. Metadata Service (メタデータサービス)

```
レプリカ数: 50 - 300
リソース: 1000m - 2000m CPU, 4Gi - 12Gi メモリ
```

**役割**:
- コンテンツメタデータ管理
- ユーザー視聴履歴
- レーティング・レビュー
- 検索インデックス

**データモデル**:

```json
{
  "content_id": "tt1234567",
  "title": "Example Movie",
  "description": "A great movie",
  "genres": ["Action", "Thriller"],
  "duration_seconds": 7200,
  "release_year": 2024,
  "rating": "PG-13",
  "cast": ["Actor 1", "Actor 2"],
  "director": "Director Name",
  "thumbnails": {
    "small": "https://cdn.netflix.com/thumbnails/small/tt1234567.jpg",
    "medium": "https://cdn.netflix.com/thumbnails/medium/tt1234567.jpg",
    "large": "https://cdn.netflix.com/thumbnails/large/tt1234567.jpg"
  },
  "video_files": {
    "240p": "https://cdn.netflix.com/videos/tt1234567/240p/manifest.m3u8",
    "360p": "https://cdn.netflix.com/videos/tt1234567/360p/manifest.m3u8",
    "480p": "https://cdn.netflix.com/videos/tt1234567/480p/manifest.m3u8",
    "720p": "https://cdn.netflix.com/videos/tt1234567/720p/manifest.m3u8",
    "1080p": "https://cdn.netflix.com/videos/tt1234567/1080p/manifest.m3u8",
    "4k": "https://cdn.netflix.com/videos/tt1234567/4k/manifest.m3u8"
  }
}
```

**キャッシング戦略**:
```yaml
ホットコンテンツ (人気作品):
  - キャッシュTTL: 1時間
  - キャッシュ階層: L1 + L2 + CDN

コールドコンテンツ (旧作):
  - キャッシュTTL: 24時間
  - キャッシュ階層: CDNのみ
```

### 4. Recommendation Service (レコメンデーションサービス)

```
レプリカ数: 100 - 500
リソース: 4000m - 8000m CPU, 16Gi - 32Gi メモリ
GPU: オプション (機械学習推論高速化)
```

**役割**:
- パーソナライズド推薦
- 協調フィルタリング
- コンテンツベースフィルタリング
- A/Bテスト

**推薦アルゴリズム**:

#### 協調フィルタリング (Collaborative Filtering)
```python
from scipy.sparse import csr_matrix
from sklearn.neighbors import NearestNeighbors

class CollaborativeFiltering:
    def __init__(self, n_neighbors=20):
        self.model = NearestNeighbors(
            n_neighbors=n_neighbors,
            metric='cosine',
            algorithm='brute'
        )

    def train(self, user_item_matrix):
        """
        user_item_matrix: ユーザー × アイテム の評価行列
        行: ユーザー
        列: コンテンツ
        値: 評価 (1-5) または視聴時間
        """
        self.user_item_matrix = csr_matrix(user_item_matrix)
        self.model.fit(self.user_item_matrix)

    def recommend(self, user_id, n_recommendations=10):
        # 類似ユーザーを見つける
        distances, indices = self.model.kneighbors(
            self.user_item_matrix[user_id],
            n_neighbors=20
        )

        # 類似ユーザーが視聴したコンテンツを推薦
        similar_users = indices.flatten()[1:]  # 自分を除く
        recommendations = []

        for similar_user in similar_users:
            user_items = self.user_item_matrix[similar_user].toarray()[0]
            for item_id, rating in enumerate(user_items):
                if rating > 0:  # 視聴済み
                    recommendations.append((item_id, rating))

        # スコアでソートして重複除去
        recommendations = sorted(
            set(recommendations),
            key=lambda x: x[1],
            reverse=True
        )

        return recommendations[:n_recommendations]
```

#### Matrix Factorization (行列分解)
```python
import numpy as np

class MatrixFactorization:
    def __init__(self, n_factors=50, learning_rate=0.01, regularization=0.01):
        self.n_factors = n_factors
        self.lr = learning_rate
        self.reg = regularization

    def train(self, user_item_matrix, epochs=100):
        n_users, n_items = user_item_matrix.shape

        # ユーザー潜在因子とアイテム潜在因子の初期化
        self.user_factors = np.random.normal(0, 0.1, (n_users, self.n_factors))
        self.item_factors = np.random.normal(0, 0.1, (n_items, self.n_factors))

        for epoch in range(epochs):
            for user_id in range(n_users):
                for item_id in range(n_items):
                    if user_item_matrix[user_id, item_id] > 0:
                        # 予測値
                        pred = np.dot(
                            self.user_factors[user_id],
                            self.item_factors[item_id]
                        )

                        # 誤差
                        error = user_item_matrix[user_id, item_id] - pred

                        # 勾配降下法で更新
                        self.user_factors[user_id] += self.lr * (
                            error * self.item_factors[item_id] -
                            self.reg * self.user_factors[user_id]
                        )

                        self.item_factors[item_id] += self.lr * (
                            error * self.user_factors[user_id] -
                            self.reg * self.item_factors[item_id]
                        )

    def predict(self, user_id, item_id):
        return np.dot(self.user_factors[user_id], self.item_factors[item_id])
```

#### ディープラーニングベースの推薦
```python
import tensorflow as tf

class NeuralCollaborativeFiltering:
    def __init__(self, n_users, n_items, embedding_size=64):
        # ユーザーとアイテムの埋め込み
        user_input = tf.keras.Input(shape=(1,))
        item_input = tf.keras.Input(shape=(1,))

        user_embedding = tf.keras.layers.Embedding(
            n_users,
            embedding_size
        )(user_input)
        item_embedding = tf.keras.layers.Embedding(
            n_items,
            embedding_size
        )(item_input)

        user_vec = tf.keras.layers.Flatten()(user_embedding)
        item_vec = tf.keras.layers.Flatten()(item_embedding)

        # 連結
        concat = tf.keras.layers.Concatenate()([user_vec, item_vec])

        # ディープニューラルネットワーク
        dense1 = tf.keras.layers.Dense(128, activation='relu')(concat)
        dropout1 = tf.keras.layers.Dropout(0.2)(dense1)
        dense2 = tf.keras.layers.Dense(64, activation='relu')(dropout1)
        dropout2 = tf.keras.layers.Dropout(0.2)(dense2)
        output = tf.keras.layers.Dense(1, activation='sigmoid')(dropout2)

        self.model = tf.keras.Model(
            inputs=[user_input, item_input],
            outputs=output
        )

        self.model.compile(
            optimizer='adam',
            loss='binary_crossentropy',
            metrics=['accuracy']
        )
```

### 5. Encoding Worker (エンコーディングワーカー)

```
レプリカ数: 50 - 500
リソース: 8000m - 16000m CPU, 32Gi - 64Gi メモリ
```

**役割**:
- ビデオエンコーディング (H.264, H.265, AV1)
- 複数品質への変換
- サムネイル生成
- 字幕処理

**エンコーディングパイプライン**:

```bash
# FFmpegを使用したエンコーディング
ffmpeg -i input.mp4 \
  # 240p
  -vf scale=-2:240 -c:v libx264 -b:v 300k -c:a aac -b:a 64k 240p.mp4 \
  # 360p
  -vf scale=-2:360 -c:v libx264 -b:v 700k -c:a aac -b:a 96k 360p.mp4 \
  # 480p
  -vf scale=-2:480 -c:v libx264 -b:v 1500k -c:a aac -b:a 128k 480p.mp4 \
  # 720p
  -vf scale=-2:720 -c:v libx264 -b:v 3000k -c:a aac -b:a 192k 720p.mp4 \
  # 1080p
  -vf scale=-2:1080 -c:v libx264 -b:v 5000k -c:a aac -b:a 192k 1080p.mp4 \
  # 4K
  -vf scale=-2:2160 -c:v libx265 -b:v 15000k -c:a aac -b:a 256k 4k.mp4
```

**並列処理**:
```python
import multiprocessing
from concurrent.futures import ProcessPoolExecutor

def encode_quality(input_file, output_file, resolution, bitrate):
    cmd = [
        'ffmpeg', '-i', input_file,
        '-vf', f'scale=-2:{resolution}',
        '-c:v', 'libx264',
        '-b:v', bitrate,
        '-c:a', 'aac',
        '-b:a', '128k',
        output_file
    ]
    subprocess.run(cmd)

def encode_video_parallel(input_file):
    qualities = [
        (240, '300k'),
        (360, '700k'),
        (480, '1500k'),
        (720, '3000k'),
        (1080, '5000k'),
        (2160, '15000k')
    ]

    # 並列エンコーディング
    with ProcessPoolExecutor(max_workers=6) as executor:
        futures = []
        for resolution, bitrate in qualities:
            output = f'output_{resolution}p.mp4'
            future = executor.submit(
                encode_quality,
                input_file,
                output,
                resolution,
                bitrate
            )
            futures.append(future)

        # すべて完了するまで待機
        for future in futures:
            future.result()
```

### 6. CDN Origin (CDNオリジンサーバー)

```
レプリカ数: 100 - 1,000
リソース: 2000m - 4000m CPU, 4Gi - 8Gi メモリ
```

**役割**:
- CDNへのコンテンツ配信
- オリジンキャッシング
- レンジリクエスト対応
- 圧縮

**Nginx設定**:
```nginx
worker_processes auto;

events {
    worker_connections 10000;
    use epoll;
}

http {
    # キャッシュ設定
    proxy_cache_path /var/cache/nginx
        levels=1:2
        keys_zone=video_cache:100m
        max_size=50g
        inactive=30d
        use_temp_path=off;

    upstream video_storage {
        least_conn;
        keepalive 1000;
        server video-streaming-service:8081;
    }

    # 帯域幅制限
    limit_rate 5m;  # 5MB/s per connection

    server {
        listen 80;

        location /video/ {
            proxy_pass http://video_storage;
            proxy_cache video_cache;
            proxy_cache_valid 200 30d;
            proxy_cache_use_stale error timeout http_500 http_502;
            proxy_cache_lock on;

            # レンジリクエスト対応
            proxy_http_version 1.1;
            proxy_set_header Range $http_range;
            proxy_set_header If-Range $http_if_range;

            # 圧縮
            gzip on;
            gzip_types application/vnd.apple.mpegurl video/mp2t;

            # CORS
            add_header Access-Control-Allow-Origin *;
            add_header X-Cache-Status $upstream_cache_status;
        }
    }
}
```

### 7. Redis Cache

```
ノード数: 20
リソース: 4000m - 8000m CPU, 32Gi - 36Gi メモリ
```

**キャッシュされるデータ**:
```
1. メタデータ:
   - TTL: 1時間
   - キー: metadata:{content_id}

2. ユーザープロフィール:
   - TTL: 30分
   - キー: profile:{user_id}

3. 視聴履歴:
   - TTL: 10分
   - キー: watch_history:{user_id}

4. レコメンデーション:
   - TTL: 1時間
   - キー: recommendations:{user_id}
```

**パフォーマンス最適化**:
```
maxmemory-policy: allkeys-lru
save: "" (永続化無効化 - 純粋キャッシュ)
appendonly: no
```

## スケーリング戦略

### 数百万ユーザー (1M - 10M)

**構成**:
- API Gateway: 20 - 50 レプリカ
- Video Streaming: 100 - 200 レプリカ
- Metadata Service: 10 - 30 レプリカ
- Recommendation: 20 - 50 レプリカ
- CDN Origin: 50 - 100 レプリカ
- Redis: 3 - 6 ノード

**帯域幅**: 1 - 10 Tbps

**コスト**: 月額 $50,000 - $200,000

### 数千万ユーザー (10M - 100M)

**構成**:
- API Gateway: 50 - 200 レプリカ
- Video Streaming: 500 - 2,000 レプリカ
- Metadata Service: 50 - 100 レプリカ
- Recommendation: 100 - 200 レプリカ
- Encoding Worker: 100 - 300 レプリカ
- CDN Origin: 200 - 500 レプリカ
- Redis: 10 - 15 ノード

**最適化**:
1. **CDN階層化**
   - エッジPoPを世界中に配置
   - 地理的に近いサーバーから配信

2. **オープンコネクト**
   - ISP内にキャッシュサーバー設置
   - ラストマイルの最適化

3. **P2P配信** (オプション)
   - WebRTCによるピアツーピア配信
   - 帯域幅コスト削減

**帯域幅**: 10 - 50 Tbps

**コスト**: 月額 $500,000 - $2,000,000

### 数億ユーザー (100M+)

**構成**:
- API Gateway: 200 - 500 レプリカ
- Video Streaming: 2,000 - 10,000 レプリカ
- Metadata Service: 100 - 300 レプリカ
- Recommendation: 200 - 500 レプリカ
- Encoding Worker: 300 - 500 レプリカ
- CDN Origin: 500 - 1,000 レプリカ
- Redis: 20+ ノード

**高度な最適化**:

1. **グローバルCDN戦略**
   ```
   CDN構成:
   - Primary CDN: CloudFront, Akamai
   - Secondary CDN: Fastly, Cloudflare
   - Open Connect: ISP内アプライアンス 15,000+台
   ```

2. **予測的キャッシング**
   ```python
   # 新作リリース前に人気地域にプリフェッチ
   def predictive_cache(content_id, release_time):
       # 過去データから人気予測
       predicted_regions = ml_model.predict_popularity(content_id)

       # リリース24時間前にエッジにプリロード
       for region in predicted_regions:
           cdn.prefetch(
               content_id,
               region,
               scheduled_time=release_time - timedelta(hours=24)
           )
   ```

3. **AV1エンコーディング**
   - H.264比で30%帯域幅削減
   - 4K/8Kコンテンツで有効

4. **機械学習最適化**
   - ビットレート最適化
   - ユーザーごとのバッファリング予測
   - エンコーディングパラメータ自動調整

**帯域幅**: 50 - 200+ Tbps

**コスト**: 月額 $5,000,000 - $20,000,000+

実際のNetflixの推定年間インフラコスト: $10億以上

## パフォーマンス最適化

### 1. ビデオ配信最適化

```yaml
セグメント長の最適化:
  - 短いセグメント (2-4秒): 高速品質切替、高レイテンシ
  - 長いセグメント (10秒): 低レイテンシ、品質切替遅延

推奨: 6秒セグメント (バランス)

プリフェッチ戦略:
  - バッファ閾値: 30秒
  - 次エピソード: バッファ > 60秒で開始
```

### 2. ネットワーク最適化

```yaml
QUIC/HTTP3:
  - UDP上の多重化プロトコル
  - パケットロスに強い
  - 0-RTT接続再開

BBR輻輳制御:
  - Googleが開発
  - 帯域幅とRTTを最適化
  - 従来TCPより30%高速
```

### 3. ストレージ最適化

```yaml
コンテンツストレージ階層:
  Tier 1 (ホット): SSD
    - 最新作、人気作品
    - 直近30日の視聴履歴

  Tier 2 (ウォーム): HDD
    - 旧作
    - 視聴頻度: 月1回以上

  Tier 3 (コールド): オブジェクトストレージ (S3 Glacier)
    - アーカイブコンテンツ
    - 視聴頻度: 月1回未満
```

## まとめ

Netflix風システムのスケーリングにおける重要なポイント:

1. **CDN活用**: グローバル配信とエッジキャッシング
2. **アダプティブストリーミング**: 帯域幅に応じた品質調整
3. **予測的最適化**: 機械学習による需要予測とプリフェッチ
4. **エンコーディング効率**: 最新コーデック (AV1) の活用
5. **キャッシング階層**: L1/L2/CDN/ISPの多層キャッシング

これらにより、数億ユーザーに高品質なストリーミングを提供できます。
