# 大規模システムのスケーリング原理

## 目次

1. [はじめに](#はじめに)
2. [スケーリングの基本概念](#スケーリングの基本概念)
3. [システムアーキテクチャパターン](#システムアーキテクチャパターン)
4. [データ管理戦略](#データ管理戦略)
5. [パフォーマンス最適化](#パフォーマンス最適化)
6. [信頼性と可用性](#信頼性と可用性)
7. [コスト最適化](#コスト最適化)

## はじめに

このドキュメントは、Twitter、Netflix、Uberのような大規模システムが数百万〜数億ユーザーにスケールする際の共通原理と技術的戦略を解説します。

### スケールの段階

| ユーザー数 | 段階 | 主な課題 | 月額コスト目安 |
|-----------|------|---------|---------------|
| ~10K | スタートアップ | モノリス最適化 | $1K - $5K |
| ~100K | 成長期 | 水平スケーリング開始 | $5K - $20K |
| ~1M | 拡大期 | マイクロサービス化 | $20K - $100K |
| ~10M | 大規模 | 分散システム | $100K - $500K |
| ~100M | 超大規模 | グローバル分散 | $500K - $5M |
| 100M+ | メガスケール | カスタムインフラ | $5M+ |

## スケーリングの基本概念

### 1. 垂直スケーリング vs 水平スケーリング

#### 垂直スケーリング (Scale Up)
```yaml
定義: サーバーのリソース（CPU、メモリ、ディスク）を増やす

利点:
  - 実装が簡単
  - アプリケーション変更不要
  - データ整合性が保たれる

欠点:
  - 物理的限界がある
  - コストが指数関数的に増加
  - 単一障害点のリスク

適用ケース:
  - データベース（特にRDBMS）
  - レガシーアプリケーション
  - 初期段階のシステム
```

#### 水平スケーリング (Scale Out)
```yaml
定義: サーバーの台数を増やす

利点:
  - ほぼ無限にスケール可能
  - コストが線形
  - 冗長性が高い

欠点:
  - アプリケーション設計が複雑
  - データ整合性の管理が困難
  - ネットワークオーバーヘッド

適用ケース:
  - ステートレスなWebサーバー
  - NoSQLデータベース
  - マイクロサービス
```

### 2. CAP定理

分散システムでは以下の3つの特性すべてを同時に満たすことはできません:

```
C (Consistency - 一貫性):
  すべてのノードが同じタイミングで同じデータを返す

A (Availability - 可用性):
  すべてのリクエストが（成功または失敗の）レスポンスを受け取る

P (Partition Tolerance - 分断耐性):
  ネットワーク分断が発生してもシステムが動作し続ける
```

#### 実際のシステムでの選択

**CP (一貫性 + 分断耐性)**
```
例: HBase, MongoDB (デフォルト), Redis (クラスターモード)

ユースケース:
  - 金融取引
  - 在庫管理
  - 予約システム

トレードオフ:
  ネットワーク分断時に一部のリクエストを拒否
```

**AP (可用性 + 分断耐性)**
```
例: Cassandra, DynamoDB, Riak

ユースケース:
  - ソーシャルメディア
  - ログ収集
  - センサーデータ

トレードオフ:
  一時的にノード間でデータが異なる可能性
```

**実践的アプローチ**
```
多くのシステムは:
  - 通常時: CP (強い整合性)
  - 障害時: AP (結果整合性)
に動的に切り替える
```

### 3. データベース戦略

#### RDBMS (リレーショナルデータベース)
```yaml
適用ケース:
  - 複雑なトランザクション
  - 厳密な整合性が必要
  - JOIN が多い

スケーリング戦略:
  - Primary-Replica構成
  - 読み取りレプリカの追加
  - シャーディング
  - パーティショニング

例:
  - PostgreSQL
  - MySQL
  - Amazon Aurora
```

#### NoSQL
```yaml
Key-Value Store:
  データベース: Redis, Memcached
  用途: キャッシング、セッション管理
  スケール: 水平スケーリング容易

Document Store:
  データベース: MongoDB, Couchbase
  用途: 柔軟なスキーマ、JSON データ
  スケール: シャーディング

Column Store:
  データベース: Cassandra, HBase
  用途: 時系列データ、大量書き込み
  スケール: 線形スケーリング

Graph Database:
  データベース: Neo4j, Amazon Neptune
  用途: ソーシャルグラフ、レコメンデーション
  スケール: シャーディング複雑
```

### 4. キャッシング戦略

#### キャッシング階層

```
L1 - アプリケーションレベル:
  場所: アプリケーションメモリ内
  容量: 100MB - 1GB
  TTL: 秒〜分
  ヒット率: 30-50%

L2 - 分散キャッシュ:
  場所: Redis, Memcached
  容量: 10GB - 1TB
  TTL: 分〜時間
  ヒット率: 60-80%

L3 - CDN:
  場所: エッジサーバー
  容量: TB〜PB
  TTL: 時間〜日
  ヒット率: 80-95%
```

#### キャッシング戦略

**Cache-Aside (Lazy Loading)**
```python
def get_data(key):
    # キャッシュを確認
    data = cache.get(key)

    if data is None:
        # キャッシュミス - データベースから取得
        data = database.get(key)

        # キャッシュに保存
        cache.set(key, data, ttl=300)

    return data
```

**Write-Through**
```python
def save_data(key, value):
    # データベースに書き込み
    database.set(key, value)

    # キャッシュも更新
    cache.set(key, value, ttl=300)
```

**Write-Behind (Write-Back)**
```python
def save_data(key, value):
    # キャッシュに書き込み
    cache.set(key, value)

    # 非同期でデータベースに書き込み
    queue.enqueue('write_to_db', key, value)
```

#### キャッシュ無効化戦略

```yaml
TTL (Time To Live):
  - 固定時間後に自動削除
  - 実装が簡単
  - 古いデータのリスク

イベントベース無効化:
  - データ更新時にキャッシュクリア
  - 常に最新データ
  - 実装が複雑

Version-based:
  - キーにバージョン番号を含む
  - 無効化不要
  - メモリ使用量増加
```

### 5. 負荷分散

#### ロードバランサーアルゴリズム

```yaml
Round Robin (ラウンドロビン):
  説明: 順番にリクエストを振り分け
  用途: サーバーが均質な場合
  実装難易度: 低

Least Connections (最小接続数):
  説明: 接続数が最も少ないサーバーに振り分け
  用途: リクエスト処理時間が不均一
  実装難易度: 中

IP Hash (IPハッシュ):
  説明: クライアントIPでサーバーを決定
  用途: セッションアフィニティが必要
  実装難易度: 低

Weighted Round Robin (重み付きラウンドロビン):
  説明: サーバー性能に応じて重み付け
  用途: サーバー性能が不均一
  実装難易度: 中

Least Response Time (最小応答時間):
  説明: 応答時間が最も短いサーバーに振り分け
  用途: 最適なパフォーマンス
  実装難易度: 高
```

#### ヘルスチェック

```yaml
HTTP ヘルスチェック:
  エンドポイント: GET /health
  レスポンス: 200 OK
  間隔: 5-10秒
  タイムアウト: 2-5秒

TCP ヘルスチェック:
  方法: ポート接続確認
  間隔: 3-5秒
  タイムアウト: 1-3秒

カスタムヘルスチェック:
  確認項目:
    - データベース接続
    - 外部API接続
    - ディスク容量
    - メモリ使用率
```

## システムアーキテクチャパターン

### 1. マイクロサービス vs モノリス

#### モノリス
```yaml
構成: 単一のアプリケーション

利点:
  - 開発が簡単
  - デプロイが簡単
  - トランザクション管理が容易

欠点:
  - スケーリングが非効率
  - 技術スタック固定
  - デプロイリスク高い

適用: ~100万ユーザーまで
```

#### マイクロサービス
```yaml
構成: 独立したサービスの集合

利点:
  - 独立したスケーリング
  - 技術スタックの自由度
  - 障害の局所化

欠点:
  - 運用が複雑
  - 分散トランザクションが困難
  - ネットワークレイテンシ

適用: 100万ユーザー以上
```

### 2. イベント駆動アーキテクチャ

```yaml
コンポーネント:
  Producer: イベント発行
  Message Broker: イベント仲介 (Kafka, RabbitMQ)
  Consumer: イベント処理

パターン:

  Pub/Sub (発行/購読):
    1つのイベントを複数のコンシューマーが受信
    用途: 通知、ログ収集

  Event Sourcing (イベントソーシング):
    状態変更をイベントとして記録
    用途: 監査ログ、履歴管理

  CQRS (コマンドクエリ責任分離):
    書き込みと読み取りでモデル分離
    用途: 高スループットシステム
```

### 3. サービスメッシュ

```yaml
機能:
  - サービス間通信の管理
  - トラフィック制御
  - セキュリティ (mTLS)
  - オブザーバビリティ

実装:
  - Istio
  - Linkerd
  - Consul Connect

ユースケース:
  - マイクロサービスが10+
  - 複雑なルーティング
  - カナリアデプロイメント
```

## データ管理戦略

### 1. シャーディング

#### シャーディング戦略

**Range-based Sharding (範囲ベース)**
```python
def get_shard(user_id, num_shards=10):
    # ユーザーIDの範囲で分割
    # 0-999999: shard 0
    # 1000000-1999999: shard 1
    # ...
    return user_id // 1000000 % num_shards
```

利点: 範囲クエリが効率的
欠点: ホットスポットのリスク

**Hash-based Sharding (ハッシュベース)**
```python
def get_shard(user_id, num_shards=10):
    # ユーザーIDのハッシュ値で分割
    return hash(user_id) % num_shards
```

利点: データが均等に分散
欠点: 範囲クエリが非効率

**Geo-based Sharding (地理ベース)**
```python
def get_shard(user_location):
    # 地理的位置で分割
    if user_location in ['US', 'CA', 'MX']:
        return 'americas-shard'
    elif user_location in ['GB', 'DE', 'FR']:
        return 'europe-shard'
    elif user_location in ['JP', 'CN', 'KR']:
        return 'asia-shard'
```

利点: レイテンシが低い
欠点: データが不均等

**Consistent Hashing (一貫性ハッシュ)**
```python
class ConsistentHashing:
    def __init__(self, nodes, virtual_nodes=150):
        self.virtual_nodes = virtual_nodes
        self.ring = {}

        for node in nodes:
            for i in range(virtual_nodes):
                key = hash(f"{node}:{i}")
                self.ring[key] = node

        self.sorted_keys = sorted(self.ring.keys())

    def get_node(self, key):
        hash_key = hash(key)

        # リング上で次のノードを見つける
        for ring_key in self.sorted_keys:
            if hash_key <= ring_key:
                return self.ring[ring_key]

        # 最初のノードに戻る
        return self.ring[self.sorted_keys[0]]
```

利点: ノード追加/削除時の再配置が最小
欠点: 実装が複雑

### 2. レプリケーション

#### Primary-Replica (Master-Slave)
```yaml
構成:
  - 1つのプライマリ（書き込み）
  - 複数のレプリカ（読み取り）

レプリケーション方式:
  同期レプリケーション:
    - すべてのレプリカに書き込み完了まで待機
    - 強い整合性
    - 書き込み遅延大

  非同期レプリケーション:
    - プライマリ書き込み後すぐ応答
    - 結果整合性
    - 書き込み高速

  半同期レプリケーション:
    - 一部のレプリカに書き込み完了まで待機
    - バランス型
```

#### Multi-Primary (Multi-Master)
```yaml
構成:
  - 複数のプライマリ（すべて書き込み可能）

利点:
  - 書き込みスループット向上
  - 高可用性

欠点:
  - 書き込み競合の解決が必要
  - 実装複雑

競合解決:
  Last Write Wins (LWW): タイムスタンプで決定
  Version Vector: バージョン管理
  CRDT: 数学的に競合を自動解決
```

### 3. パーティショニング

```yaml
水平パーティショニング (Horizontal):
  行単位でデータを分割
  例: ユーザーIDでテーブル分割

垂直パーティショニング (Vertical):
  列単位でデータを分割
  例: プロフィール情報と履歴を別テーブル

時系列パーティショニング (Temporal):
  時間でデータを分割
  例: 月ごとにテーブル作成
```

## パフォーマンス最適化

### 1. データベースインデックス

```sql
-- B-Tree インデックス (デフォルト)
CREATE INDEX idx_user_email ON users(email);

-- ユースケース: 等価検索、範囲検索
SELECT * FROM users WHERE email = 'user@example.com';

-- Hash インデックス
CREATE INDEX idx_user_id ON users USING HASH(user_id);

-- ユースケース: 等価検索のみ（より高速）
SELECT * FROM users WHERE user_id = 12345;

-- 複合インデックス
CREATE INDEX idx_user_location ON users(country, city);

-- ユースケース: 複数カラムでの検索
SELECT * FROM users WHERE country = 'JP' AND city = 'Tokyo';

-- 部分インデックス
CREATE INDEX idx_active_users ON users(email)
WHERE status = 'active';

-- ユースケース: 条件に合うレコードのみインデックス
```

### 2. クエリ最適化

```sql
-- 悪い例: N+1クエリ
SELECT * FROM posts;
for each post:
    SELECT * FROM users WHERE id = post.user_id;

-- 良い例: JOIN
SELECT posts.*, users.*
FROM posts
JOIN users ON posts.user_id = users.id;

-- 悪い例: SELECT *
SELECT * FROM users WHERE id = 123;

-- 良い例: 必要なカラムのみ
SELECT id, name, email FROM users WHERE id = 123;

-- EXPLAIN で実行計画を確認
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'user@example.com';
```

### 3. 接続プーリング

```python
from psycopg2 import pool

# コネクションプール作成
connection_pool = pool.ThreadedConnectionPool(
    minconn=10,  # 最小接続数
    maxconn=100,  # 最大接続数
    host='localhost',
    database='mydb'
)

def execute_query(query):
    # プールから接続取得
    conn = connection_pool.getconn()

    try:
        cursor = conn.cursor()
        cursor.execute(query)
        result = cursor.fetchall()
        return result
    finally:
        # プールに接続を返却
        connection_pool.putconn(conn)
```

### 4. CDN活用

```yaml
静的コンテンツ:
  - 画像、CSS、JavaScript
  - キャッシュTTL: 1年
  - gzip/Brotli圧縮

動的コンテンツ:
  - API レスポンス
  - キャッシュTTL: 短め（分〜時間）
  - エッジコンピューティングで生成

CDN選定:
  Cloudflare:
    - 無料プランあり
    - DDoS保護
    - グローバルネットワーク

  CloudFront (AWS):
    - AWS統合
    - Lambda@Edge
    - 従量課金

  Fastly:
    - リアルタイム分析
    - 即座のキャッシュパージ
    - エッジコンピューティング
```

## 信頼性と可用性

### 1. SLA/SLO/SLI

```yaml
SLA (Service Level Agreement):
  定義: サービスレベル契約
  例: 99.9% アップタイム保証

SLO (Service Level Objective):
  定義: サービスレベル目標
  例:
    - p99 レイテンシ < 100ms
    - エラーレート < 0.1%

SLI (Service Level Indicator):
  定義: サービスレベル指標
  例:
    - 実際のアップタイム: 99.95%
    - 実際のp99レイテンシ: 85ms
```

### 2. 可用性計算

```
可用性 = (総時間 - ダウンタイム) / 総時間 × 100

99% (Two nines):
  - ダウンタイム: 3.65日/年
  - 許容される?  通常は不十分

99.9% (Three nines):
  - ダウンタイム: 8.76時間/年
  - 許容される?  多くのサービスで最低ライン

99.99% (Four nines):
  - ダウンタイム: 52.56分/年
  - 許容される?  重要なサービス

99.999% (Five nines):
  - ダウンタイム: 5.26分/年
  - 許容される?  ミッションクリティカル

複数コンポーネントの可用性:
  直列: Availability = A1 × A2 × A3 × ...
  並列: Availability = 1 - (1-A1) × (1-A2) × (1-A3) × ...

例:
  3つのサービス (それぞれ99.9%):
  直列: 0.999³ = 99.7%
  並列: 1 - (1-0.999)³ = 99.9999%
```

### 3. サーキットブレーカー

```python
from enum import Enum
import time

class CircuitState(Enum):
    CLOSED = 1
    OPEN = 2
    HALF_OPEN = 3

class CircuitBreaker:
    def __init__(
        self,
        failure_threshold=5,
        success_threshold=2,
        timeout=60
    ):
        self.failure_threshold = failure_threshold
        self.success_threshold = success_threshold
        self.timeout = timeout

        self.failure_count = 0
        self.success_count = 0
        self.state = CircuitState.CLOSED
        self.last_failure_time = None

    def call(self, func, *args, **kwargs):
        if self.state == CircuitState.OPEN:
            if time.time() - self.last_failure_time > self.timeout:
                self.state = CircuitState.HALF_OPEN
                self.success_count = 0
            else:
                raise Exception("Circuit breaker is OPEN")

        try:
            result = func(*args, **kwargs)

            if self.state == CircuitState.HALF_OPEN:
                self.success_count += 1
                if self.success_count >= self.success_threshold:
                    self.state = CircuitState.CLOSED
                    self.failure_count = 0

            return result

        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()

            if self.failure_count >= self.failure_threshold:
                self.state = CircuitState.OPEN

            raise e
```

### 4. リトライ戦略

```python
import time
import random

def exponential_backoff_retry(
    func,
    max_retries=5,
    base_delay=1,
    max_delay=60
):
    """指数バックオフでリトライ"""
    for attempt in range(max_retries):
        try:
            return func()
        except Exception as e:
            if attempt == max_retries - 1:
                raise e

            # 指数バックオフ計算
            delay = min(base_delay * (2 ** attempt), max_delay)

            # ジッター追加（サンダリングハード問題回避）
            delay = delay * (0.5 + random.random())

            time.sleep(delay)
```

## コスト最適化

### 1. リソース最適化

```yaml
自動スケーリング:
  HPA (Horizontal Pod Autoscaler):
    - CPU/メモリ使用率ベース
    - カスタムメトリクスベース

  VPA (Vertical Pod Autoscaler):
    - リソースリクエスト/リミット自動調整

  Cluster Autoscaler:
    - ノード数の自動調整

適正サイジング:
  - リソース使用率のモニタリング
  - オーバープロビジョニングの削減
  - 適切なリソースリクエスト設定
```

### 2. ストレージ最適化

```yaml
階層化ストレージ:
  ホットデータ: SSD (高速、高コスト)
  ウォームデータ: HDD (中速、中コスト)
  コールドデータ: オブジェクトストレージ (低速、低コスト)
  アーカイブ: Glacier (超低速、超低コスト)

圧縮:
  - gzip, zstd, lz4
  - ストレージコスト 50-90% 削減
  - CPU コスト増加

重複排除:
  - 同一データの複数保存を防ぐ
  - ストレージ効率化
```

### 3. トラフィックコスト削減

```yaml
CDN活用:
  - オリジンへのトラフィック削減
  - 帯域幅コスト削減

圧縮:
  - gzip/Brotli
  - 転送量 60-80% 削減

キャッシング:
  - リクエスト数削減
  - データベース負荷軽減
```

## まとめ

大規模システムのスケーリングは、以下の原則に従います:

1. **水平スケーリング優先**: 無限にスケール可能
2. **ステートレス設計**: スケーリングが容易
3. **非同期処理**: スループット向上
4. **多層キャッシング**: レイテンシ削減
5. **データ分散**: 負荷分散
6. **監視とオブザーバビリティ**: 問題の早期発見
7. **段階的最適化**: 必要に応じて複雑化

これらの原則を適用することで、数億ユーザー規模のシステムを構築できます。
