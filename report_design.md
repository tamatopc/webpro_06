# レポート用Webアプリ設計案

## 1. ベイブレードX Tier表システム

### 対象・概要
ベイブレードXの各種ベイの環境における強さ（Tier）やおすすめカスタムを一覧・詳細で確認し、新しいベイの情報も登録できるシステム。

### ページ遷移図
```mermaid
stateDiagram-v2
    [*] --> /beyblade
    /beyblade --> /beyblade/number : 詳細表示
    /beyblade/number --> /beyblade : 一覧へ戻る
    /beyblade --> /public/beyblade_add.html : 追加画面へ
    /public/beyblade_add.html --> /beyblade_add : 登録
    /beyblade_add --> /beyblade : リダイレクト