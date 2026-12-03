# Study App

資格試験の学習時間と模試結果を、試験ごとにまとめて振り返れる Web アプリです。直近の学習ペース、科目ごとの学習配分、模試の得点推移を確認し、次に何を学ぶか決めるために作りました。

学習記録の入力、模試管理、分析画面、デモの公開環境まで、個人開発で実装しました。

## Webデモ

- [デモのログイン画面](https://study-app-df4s.onrender.com/login)
- メールアドレス `test@example.com`
- パスワード `password`

ログイン後、「試験一覧」→「詳細」→「分析」を開くと、サンプルデータで学習時間と模試結果を確認できます。デモアカウントは共有です。個人情報の入力やログイン情報の変更はお控えください。しばらくアクセスがない場合は、起動に時間がかかることがあります。

## 主な画面と機能

```mermaid
flowchart LR
    Home["ログイン後のホーム"] --> List["試験一覧"]
    List --> Exam["試験詳細"]
    List --> Mock["模試結果の登録・確認"]
    Exam --> Study["学習記録の登録・確認"]
    Exam --> Analysis["分析ダッシュボード"]
```

- **試験一覧・詳細** — 試験日、合格基準、目標得点を管理し、試験ごとの学習状況や模試を開けます。
- **学習記録** — 学習日、科目、時間、メモを記録します。試験一覧では全試験の学習時間も確認できます。
- **模試結果** — 受験日、科目別得点、任意の偏差値を登録し、結果を見返せます。
- **分析ダッシュボード** — 直近7日・月別の学習時間、週間目標への進捗、科目ごとの学習配分、模試の得点推移を確認できます。
- **プロフィール設定** — 学習目標、アカウント情報やパスワードを変更できます。

## 工夫した点

- **試験ごとに記録と分析をつなぐ。** 学習記録と模試結果を試験にひも付け、同じ試験の学習ペースと得点推移をまとめて確認できるようにしました。
- **分析部分にVueを導入。** 通常画面はBladeで描画し、分析ではLaravelのServiceが集計したデータをBlade経由でVueに渡し、Chart.jsで表示します。[集計処理](app/Services/ExamAnalysisService.php) · [分析画面](resources/views/analysis/index.blade.php)
- **公開デモの記録を再起動後も保持。** RenderではWebアプリを動かし、データはNeonのPostgreSQLへ保存します。起動時は未適用のマイグレーションを実行し、サンプルデータはデモアカウントの初回作成時だけ投入します。[起動処理](Dockerfile) · [初期データ](database/seeders/DemoDataSeeder.php)

## 技術構成

- Webアプリ — PHP 8.4（デモ環境）、Laravel 12、Laravel Breeze
- 画面 — Blade、Vue、Chart.js、Tailwind CSS、Vite
- 公開デモ — Render（Docker）、Neon（PostgreSQL）
- ローカル — SQLite（既定）またはMySQL

## ドキュメント

- [要件定義書](docs/01_requirements.md) · [機能一覧](docs/basic_design/01_function_list.md) · [画面設計](docs/basic_design/02_screen_design.md)
- [システム構成と分析処理](docs/basic_design/04_system_architecture.md)
- [DB設計](docs/basic_design/03_database_design.md)
- [DB詳細設計](docs/basic_design/06_database_design.md)
- [詳細設計](docs/detailed_design/08_internal_design.md)

## ローカルで起動する

初回セットアップには PHP 8.4、Composer、Node.js 22 が必要です。新規クローンではSQLiteで起動できます。

```bash
cp .env.example .env
touch database/database.sqlite
composer setup
php artisan db:seed
php artisan serve
```

`http://127.0.0.1:8000` を開き、上記のデモアカウントでログインします。フロントエンドの編集時は別ターミナルで `npm run dev` を実行します。

## Render での注意点

- Web デモは Render の free プランで公開している
- 15 分程度アクセスがないとサービスがスリープし、次回アクセス時は起動まで約 1 分かかることがある
- Web デモのデータは Neon の PostgreSQL に保存する。Render 無料 Web サービスのローカルファイルはスリープ・再起動・再デプロイで失われる
- Render の環境変数に `DB_CONNECTION=pgsql`、`DB_SSLMODE=require`、永続 PostgreSQL の接続 URL を `DB_URL` として設定する。接続 URL はリポジトリに保存しない
- 起動時は未適用のマイグレーションのみを実行し、デモアカウントを初めて作成するときにサンプルデータを投入する
- 既存の SQLite データは PostgreSQL への切り替えで自動移行されない。保存したいデータが残っている場合は、切り替え前にバックアップと移行が必要

## 今後の方針

- 試験一覧・学習記録・分析ダッシュボードの実画面キャプチャを追加する
- iOS / Android 版を別リポジトリで開発中。ストア公開に向けて準備を進める

## ライセンス

本リポジトリはポートフォリオ用途で公開しています。
