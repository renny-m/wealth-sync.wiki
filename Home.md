# WealthSync

## やりたいこと

- スプレッドシートで作成した資産管理ツール*[note執筆中](https://note.com/preview/nb9d43d0707bb?prev_access_key=ca7e69c6604831fe8e86af3a4d1719f2)をWEBアプリ化する
- アプリ化を行う上で、RubyやTypeScript等の言語を習得する（生成AIを活用して効率的に学習する）
- アプリが完成したら公開したい（教育資金で困っているママさんパパさんは多い。自分で簡単に管理できるツールの需要はあるはず）
- スマホアプリ化してより簡単に管理できるようにしたい

## 成果物イメージ（下記スプレッドシートの内容をWEBアプリ化する）

- [Googleスプレッドシート成果物イメージ](https://docs.google.com/spreadsheets/d/1MywoibQM-GH_Es_HPonUZxxgWtsrvKlYBXWhHHwS1k0/edit?usp=sharing)

# 使用言語・サービス

### フロントエンド
- TypeScript
- React
- Next.js

### バックエンド
- Ruby
- Ruby on Rails
- GraphQL

### データベース・認証
- Firebase

### タスク管理
- GitHub
- Jira（余裕があれば。優先度は低）

---

# ロードマップ（Chat GPTによる叩き台のため、必要に応じて修正予定）
## 1. 環境構築
- [ ] **VS Codeの設定**（2時間）
  - 必要な拡張機能のインストール（ESLint, Prettier, GitHub Copilotなど）
  - Linterやフォーマッターの設定確認
  - プロジェクトの初期セットアップ

- [ ] **Firebaseの設定**（3時間）
  - Firebaseプロジェクトの作成
  - Firebase AuthenticationとFirestoreの設定

- [ ] **GitHubリポジトリの作成**（1時間）
  - フロントエンドとバックエンドのリポジトリを分離するか一つにまとめるか検討
  - リポジトリ初期設定（README, .gitignoreなど）

## 2. フロントエンドの実装（TypeScript, React, Next.js）
- [ ] **Next.jsプロジェクトのセットアップ**（2~3時間）
  - 必要なライブラリのインストール（Next.js, React, TypeScript）
  - プロジェクト構造の設計

- [ ] **メイン画面の実装**（4~6時間）
  - UIデザイン：当月の資産総額の目標と実績、リバランス要否の表示
  - 状態管理（Context APIやReact Hooksの利用）
  - フロントエンドとバックエンド（GraphQL API）の通信実装

- [ ] **目標管理画面の実装**（5~7時間）
  - 入力フォームの作成（運用期間、支出金額、資産配分目標、積立目標）
  - 入力データをFirestoreに保存する処理の実装
  - バリデーションロジックの追加

- [ ] **資産実績管理画面の実装**（5~7時間）
  - 月毎の目標金額と実績入力フォームの作成
  - 実績データをFirestoreに保存する処理の実装
  - フロントエンドのテスト実装

## 3. バックエンドの実装（Ruby, Ruby on Rails, GraphQL）
- [ ] **Railsプロジェクトのセットアップ**（3~4時間）
  - Railsのインストールと初期設定
  - GraphQL Gemの導入
  - Firebaseとの連携のための認証処理の実装

- [ ] **GraphQL APIの設計と実装**（6~8時間）
  - 資産目標と実績の取得・保存用エンドポイントを実装
  - フロントエンドとの通信テスト

## 4. テストとデプロイ
- [ ] **ユニットテスト・統合テストの作成**（6~8時間）
  - フロントエンドとバックエンドのテスト環境構築
  - FirebaseやGraphQLとの通信テスト

- [ ] **デプロイ環境の構築**（3~4時間）
  - Vercelを使用したNext.jsアプリのデプロイ
  - HerokuやRenderを使用したRailsアプリのデプロイ
  - 環境変数の設定とデプロイ動作確認