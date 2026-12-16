# yoko-77です

- COACHTECH でWebアプリ開発を学習。
- このページには、制作物と、教材のハンズオンで作成した成果物をまとめています。

## 🚀 制作物
要件書をもとに作成したリポジトリ。

- [attendance-app](https://github.com/yoko-77/attendance-app) — 勤怠管理（模擬案件）：打刻、勤怠一覧、修正申請と承認、メール認証、CSV出力、勤怠レポート、公開API、自動テスト（Featureテスト）
- [contact-form-app](https://github.com/yoko-77/contact-form-app) — お問い合わせフォーム（確認テスト）：入力・確認・送信、管理画面での一覧・検索・詳細・削除、タグ管理、ログイン認証、自動テスト（Feature・Unitテスト）

## 📂 学習成果物
教材のハンズオンで作成したリポジトリ。

### Laravel の基礎
- [setup-app-practice](https://github.com/yoko-77/setup-app-practice) — Laravel Sail と Docker で開発環境を構築
- [profile-app-practice](https://github.com/yoko-77/profile-app-practice) — プロフィールページの表示（Blade）
- [blade-app-practice](https://github.com/yoko-77/blade-app-practice) — Bladeテンプレートで商品一覧を表示
- [database-app-practice](https://github.com/yoko-77/database-app-practice) — データベースから商品一覧を取得して表示
- [eloquent-app-practice](https://github.com/yoko-77/eloquent-app-practice) — Eloquent ORM でブログの作成・更新・削除
- [relation-app-practice](https://github.com/yoko-77/relation-app-practice) — リレーションでタグ別の記事一覧を表示
- [validation-app-practice](https://github.com/yoko-77/validation-app-practice) — ユーザー登録フォームのバリデーションとエラー表示

### 認証・認可・テスト
- [auth-app-practice](https://github.com/yoko-77/auth-app-practice) — ユーザー登録・ログイン・ログアウトの実装
- [middleware-app-practice](https://github.com/yoko-77/middleware-app-practice) — ミドルウェアで管理者ページへのアクセスを制限
- [authorization-app-practice](https://github.com/yoko-77/authorization-app-practice) — ポリシーで自分の投稿だけ編集・削除を許可
- [debugging-app-practice](https://github.com/yoko-77/debugging-app-practice) — ユーザー登録と一覧表示（デバッグ演習）
- [testing-app-practice](https://github.com/yoko-77/testing-app-practice) — PHPUnit でユーザー登録とメールアドレス重複を検証
- [security-app-practice](https://github.com/yoko-77/security-app-practice) — セキュリティ対策を入れた登録フォーム

### API 開発
- [api-setup-practice](https://github.com/yoko-77/api-setup-practice) — API開発環境の構築と Postman での疎通確認
- [11-2-8-task-crud-practice](https://github.com/yoko-77/11-2-8-task-crud-practice) — タスク管理APIのCRUD実装（GET / POST / PUT / DELETE）

### その他
- [github-collab-practice](https://github.com/yoko-77/github-collab-practice) — Issue作成 → ブランチ → PR → レビュー → マージまで通し対応

## 🛠️ 学習した技術

**言語・フレームワーク**
- PHP 8.x
- Laravel 10.x

**データベース**
- MySQL / phpMyAdmin
- マイグレーション、シーダー
- Eloquent ORM（hasMany / belongsTo / belongsToMany）、Factory

**画面**
- Blade テンプレート

**認証・認可・セキュリティ**
- Laravel Fortify（認証・メール認証）
- Laravel Sanctum（APIのトークン認証）
- Policy / Gate（認可）
- カスタムミドルウェア
- FormRequest / バリデーションルール
- CSRF 保護（`@csrf`）、XSS 対策（Blade の自動エスケープ）

**API**
- REST API（CRUD / JSONレスポンス）
- API Resources
- Postman（動作確認）

**テスト・デバッグ**
- PHPUnit
- `dd()` / `dump()` / `Log` ファサード

**環境・ツール**
- Docker / Laravel Sail
- Git / GitHub
- Mailpit（メールの送信確認）
- Laravel Pint（コード整形）
