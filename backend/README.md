SPAプロジェクト バックエンド
プロジェクト概要
このリポジトリは、シングルページアプリケーション (SPA) のバックエンド部分を管理します。主にサーバーレスアーキテクチャを採用しており、 AWS Lambda を中心に構築されています。API Gateway を通じてフロントエンドとの通信を担い、データベースとのやり取りを効率的に行うことで、アプリケーションの中核的な機能を提供します。

フォルダ構成
プロジェクトのフォルダは、機能と役割に応じて以下のように整理されています。

.
├── src/                      # ソースコード
│   ├── layers/               # Lambda レイヤー
│   │   ├── common/           # 全ての Lambda 関数で共有される共通コード
│   │   │   ├── nodejs/       # Node.js ランタイム用
│   │   │   │   ├── utils/    # ユーティリティ関数など
│   │   │   └── package.json  # 依存関係
│   ├── functions/            # Lambda 関数ごとのコード
│   │   ├── getProducts/      # 例: 商品一覧取得 API
│   │   │   └── index.js
│   │   ├── createOrder/      # 例: 注文作成 API
│   │   │   └── index.js
│   │   └── ...
│   ├── modules/              # ビジネスロジックをモジュール化
│   │   ├── products/         # 商品関連ロジック
│   │   │   └── productsService.js
│   │   ├── orders/           # 注文関連ロジック
│   │   │   └── ordersService.js
│   │   └── ...
│   └── package.json          # 全体の依存関係

src/layers:
複数のLambda関数で共通して使用するコード（ユーティリティ関数、共通のライブラリなど）を配置します。これにより、コードの重複を防ぎ、管理を容易にします。

src/functions:
API Gatewayのエンドポイントに対応する個々のLambda関数を配置します。一つの関数が一つのエンドポイント（例: GET /products, POST /orders）に対応します。

src/modules:
ビジネスロジックを分離して管理するためのディレクトリです。functions ディレクトリ内の関数から呼び出され、特定の機能（例: 注文処理、商品在庫管理）のロジックをカプセル化します。

開発環境のセットアップについてはプロジェクト直下のREADE.mdを参照

ローカルでの開発:
各Lambda関数は単体でテスト可能です。開発中は  Visual Studio Code の AWS Toolkit などを利用してローカルで実行・デバッグすることをお勧めします。

デプロイメント
本プロジェクトのデプロイメントには、AWS SAM (Serverless Application Model) を使用します。
デプロイ手順については、別途 deploy.md ファイルを参照してください。

# SAMテンプレートのバリデーション
sam validate

# デプロイメント
sam build --use-container
sam deploy --guided

貢献ガイドライン
新しい機能を追加する場合は、まず modules ディレクトリにビジネスロジックを実装し、それに対応するLambda関数を functions ディレクトリに追加してください。

複数の関数で同じコードを使用する場合は、layers/common に配置することを検討してください。
