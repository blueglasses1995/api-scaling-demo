# Twitter風システムのアーキテクチャ解説

## システム概要

Twitter風システムは、数億ユーザーがリアルタイムに短文メッセージ（ツイート）を投稿し、フォロワーのタイムラインに即座に配信する必要があります。

## スケール指標

- **アクティブユーザー**: 3億人/月
- **ツイート投稿**: 600万ツイート/日 (70 ツイート/秒平均、ピーク時 1,000 ツイート/秒)
- **タイムライン読み取り**: 6億リクエスト/日 (7,000 リクエスト/秒平均、ピーク時 100,000 リクエスト/秒)
- **フォロー関係**: ユーザーあたり平均 200 フォロー

## アーキテクチャコンポーネント

### 1. API Gateway
```
レプリカ数: 10 - 1,000 (自動スケーリング)
リソース: 500m - 2000m CPU, 512Mi - 2Gi メモリ
```

**役割**:
- リクエストのルーティング
- レート制限 (1,000 req/min/user)
- 認証・認可
- ロードバランシング

**スケーリング戦略**:
- CPU使用率 70%、メモリ使用率 80% でスケールアップ
- 60秒で最大50%増加
- 300秒の安定化期間でスケールダウン

### 2. Tweet Service (ツイート投稿サービス)

```
レプリカ数: 50 - 500
リソース: 1000m - 4000m CPU, 2Gi - 8Gi メモリ
```

**役割**:
- ツイートの作成・検証
- Cassandraへの書き込み (QUORUM整合性)
- Kafkaへのイベント発行

**技術的原理**:

#### 書き込み最適化
```
書き込みフロー:
1. ツイート受信 → バリデーション
2. UUID生成 (Snowflake ID)
3. Cassandra書き込み (非同期)
4. Kafka発行 (fire-and-forget)
5. 即座にレスポンス返却
```

#### Snowflake ID
Twitterが開発した分散ID生成アルゴリズム:
```
64ビット構成:
- 41ビット: タイムスタンプ (ミリ秒)
- 10ビット: マシンID
- 12ビット: シーケンス番号
```

利点:
- 分散環境で衝突なし
- 時系列でソート可能
- 毎秒409.6万IDを生成可能

### 3. Timeline Service (タイムライン配信サービス)

```
レプリカ数: 100 - 1,000
リソース: 500m - 2000m CPU, 1Gi - 4Gi メモリ
```

**役割**:
- ユーザーのタイムライン取得
- Redisキャッシュからの高速読み取り
- ページネーション処理

**キャッシング戦略**:

#### L1キャッシュ (アプリケーションレベル)
```
- 容量: 100MB/Pod
- TTL: 60秒
- LRU eviction
```

#### L2キャッシュ (Redis)
```
- 容量: 合計 480GB (6ノード × 80GB)
- TTL: 300秒
- キー設計: timeline:{user_id}:{page}
```

### 4. Fanout Worker (配信ワーカー)

```
レプリカ数: 200 - 2,000
リソース: 1000m - 4000m CPU, 2Gi - 8Gi メモリ
```

**役割**:
- Kafkaからツイートイベントを消費
- フォロワーのタイムラインに配信
- ハイブリッド配信戦略の実装

**ファンアウト戦略**:

#### Fan-out on Write (書き込み時配信)
```python
# 通常ユーザー (< 100万フォロワー)
def fanout_on_write(tweet, author):
    followers = get_followers(author.id)
    for follower in followers:
        redis.lpush(f"timeline:{follower.id}", tweet.id)
        redis.ltrim(f"timeline:{follower.id}", 0, 999)  # 最新1000件保持
```

利点:
- 読み取りが高速 (O(1))
- タイムライン取得時に計算不要

欠点:
- 書き込みコスト高い
- セレブリティには不向き

#### Fan-out on Read (読み取り時配信)
```python
# セレブリティ (> 100万フォロワー)
def fanout_on_read(user_id):
    following = get_following(user_id)
    celebrities = [u for u in following if u.follower_count > 1_000_000]

    # 通常ユーザーのツイートはキャッシュから
    cached_timeline = redis.lrange(f"timeline:{user_id}", 0, 99)

    # セレブリティのツイートはクエリで取得
    celebrity_tweets = query_recent_tweets(celebrities, limit=100)

    # マージしてソート
    return merge_and_sort([cached_timeline, celebrity_tweets])
```

利点:
- セレブリティの書き込みが軽量
- 大量のフォロワーへの配信が不要

欠点:
- 読み取り時に計算が必要
- レイテンシが若干増加

#### ハイブリッド戦略
```yaml
配信戦略の選択:
- フォロワー < 1,000: Fan-out on Write
- フォロワー 1,000 - 100,000: 両方を使用
- フォロワー > 100,000: Fan-out on Read
```

### 5. データストア

#### Cassandra (メインデータストア)
```
ノード数: 12
リソース: 4000m - 8000m CPU, 24Gi - 32Gi メモリ
ストレージ: 2TB/ノード
```

**データモデル**:

```sql
-- ツイートテーブル
CREATE TABLE tweets (
    tweet_id bigint,
    user_id bigint,
    content text,
    created_at timestamp,
    retweet_count counter,
    like_count counter,
    PRIMARY KEY (tweet_id)
);

-- ユーザータイムラインテーブル
CREATE TABLE user_timeline (
    user_id bigint,
    tweet_id bigint,
    created_at timestamp,
    PRIMARY KEY (user_id, created_at, tweet_id)
) WITH CLUSTERING ORDER BY (created_at DESC);

-- フォロー関係テーブル
CREATE TABLE following (
    follower_id bigint,
    followee_id bigint,
    created_at timestamp,
    PRIMARY KEY (follower_id, followee_id)
);

CREATE TABLE followers (
    followee_id bigint,
    follower_id bigint,
    created_at timestamp,
    PRIMARY KEY (followee_id, follower_id)
);
```

**Cassandraの利点**:
1. **線形スケーラビリティ**: ノードを追加するだけで性能向上
2. **高可用性**: レプリケーションファクター3で、2ノード障害に耐える
3. **書き込み最適化**: 追記型ストレージで高速書き込み
4. **データセンター対応**: 地理的分散に最適

**整合性レベル**:
```
書き込み: QUORUM (レプリカの過半数)
読み取り: ONE (最も近いレプリカ1つ)
```

#### Redis Cluster (キャッシュ)
```
ノード数: 6 (3マスター + 3レプリカ)
リソース: 2000m - 4000m CPU, 10Gi - 12Gi メモリ
ストレージ: 100GB/ノード
```

**キャッシュ戦略**:
```
キャッシュするデータ:
- タイムライン (最新1000ツイート)
- ユーザープロフィール
- フォロー関係のカウント
- トレンドトピック

Evictionポリシー: allkeys-lru
```

#### Kafka (イベントストリーミング)
```
ブローカー数: 9
パーティション数: 100
レプリケーション: 3
保持期間: 7日
```

**トピック設計**:
```
tweet-events:
  - パーティション: 100 (user_idでパーティショニング)
  - 用途: ツイート作成イベント

timeline-update-events:
  - パーティション: 100
  - 用途: タイムライン更新通知

user-activity-events:
  - パーティション: 50
  - 用途: いいね、リツイート、フォローイベント
```

## スケーリング戦略

### 数百万ユーザー (1M - 10M)

**構成**:
- API Gateway: 10 - 50 レプリカ
- Tweet Service: 20 - 100 レプリカ
- Timeline Service: 50 - 200 レプリカ
- Cassandra: 3 - 6 ノード
- Redis: 3 ノード
- Kafka: 3 ブローカー

**コスト**: 月額 $10,000 - $30,000 (AWS/GCP)

### 数千万ユーザー (10M - 100M)

**構成**:
- API Gateway: 50 - 200 レプリカ
- Tweet Service: 100 - 300 レプリカ
- Timeline Service: 200 - 500 レプリカ
- Fanout Worker: 100 - 500 レプリカ
- Cassandra: 6 - 9 ノード
- Redis: 6 ノード (クラスターモード)
- Kafka: 6 ブローカー

**追加最適化**:
- 地理的分散 (複数リージョン)
- CDNの導入 (静的コンテンツ)
- 読み取りレプリカの追加

**コスト**: 月額 $100,000 - $300,000

### 数億ユーザー (100M+)

**構成**:
- API Gateway: 200 - 1,000 レプリカ
- Tweet Service: 300 - 500 レプリカ
- Timeline Service: 500 - 1,000 レプリカ
- Fanout Worker: 500 - 2,000 レプリカ
- Cassandra: 12+ ノード
- Redis: 20+ ノード
- Kafka: 9+ ブローカー

**高度な最適化**:
1. **マルチリージョン展開**
   - 各大陸にクラスター配置
   - クロスリージョンレプリケーション

2. **エッジコンピューティング**
   - Lambda@Edge での認証処理
   - CloudFront でのAPI応答キャッシング

3. **機械学習統合**
   - スパム検出
   - トレンド予測
   - パーソナライズドタイムライン

4. **データベースシャーディング**
   ```
   シャーディング戦略:
   - ユーザーIDの範囲でシャード分割
   - 1シャード = 1000万ユーザー
   - シャード数 = 総ユーザー数 / 1000万
   ```

**コスト**: 月額 $1,000,000+ (実際のTwitterは年間数億ドル規模のインフラコスト)

## パフォーマンスチューニング

### 1. データベース最適化

```yaml
Cassandra最適化:
  - JVM Heap: 16GB
  - Compaction Strategy: LeveledCompactionStrategy (読み取り重視)
  - Bloom Filter: 有効 (read前のディスクアクセス削減)
  - Row Cache: 1GB (ホットデータキャッシング)
```

### 2. ネットワーク最適化

```yaml
HTTP/2の有効化:
  - 多重化によるレイテンシ削減
  - ヘッダー圧縮
  - サーバープッシュ

gRPCの採用:
  - マイクロサービス間通信
  - Protocol Buffers によるシリアライゼーション
  - ストリーミング対応
```

### 3. 監視とオブザーバビリティ

```yaml
メトリクス:
  - リクエストレート (requests/sec)
  - レイテンシ (p50, p95, p99)
  - エラーレート
  - キャッシュヒット率

ログ:
  - 構造化ログ (JSON)
  - 分散トレーシング (Jaeger/Zipkin)
  - ログ集約 (Elasticsearch/Splunk)

アラート:
  - エラーレート > 1%
  - p99レイテンシ > 500ms
  - ディスク使用率 > 80%
```

## トラブルシューティング

### ホットキー問題

**問題**:
セレブリティへのリクエストがシャードに偏り、負荷が集中

**解決策**:
```python
# ホットキーの検出と分散
def handle_hot_key(key):
    # 複数のレプリカにキーを複製
    replicas = 10
    replica_key = f"{key}:replica:{random.randint(0, replicas-1)}"
    return get_from_cache(replica_key)
```

### カスケード障害

**問題**:
一部のサービス障害が全体に波及

**解決策**:
```yaml
Circuit Breaker パターン:
  - 失敗率 > 50%で回路オープン
  - タイムアウト: 30秒
  - フォールバック応答の返却

Bulkhead パターン:
  - サービスごとにコネクションプール分離
  - リソース枯渇の防止
```

### データ整合性

**問題**:
分散システムでのデータ不整合

**解決策**:
```
結果整合性の受容:
- タイムラインに若干の遅延は許容
- カウンター (いいね数) の多少のズレは許容
- 重要な操作 (課金など) は強い整合性を使用
```

## まとめ

Twitter風システムのスケーリングにおける重要なポイント:

1. **書き込みと読み取りの分離**: CQRSパターンで最適化
2. **ハイブリッドファンアウト**: ユーザーの規模に応じた戦略
3. **多層キャッシング**: L1/L2/CDNの効果的な活用
4. **非同期処理**: イベント駆動で疎結合な設計
5. **水平スケーリング**: ステートレスなマイクロサービス設計

これらの原則により、数億ユーザーの規模まで線形的にスケールするシステムを構築できます。
