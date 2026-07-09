# 🧭 キャリア羅針盤

Accenture アナリスト向けキャリア分析・自己管理ツール。  
AIコーチ機能付き。Netlify + GitHub でホストします。

---

## 📁 ファイル構成

```
career-compass-netlify/
├── index.html                  # フロントエンド（サイト本体）
├── netlify/
│   └── functions/
│       └── chat.js             # Netlify Functions（APIプロキシ）
├── netlify.toml                # Netlify設定
├── .env.example                # 環境変数サンプル
├── .gitignore
└── README.md
```

---

## 🚀 デプロイ手順

### Step 1 — GitHubにプッシュ

```bash
cd career-compass-netlify

git init
git add .
git commit -m "first commit"

# GitHubで新リポジトリ作成後：
git remote add origin https://github.com/あなたのユーザー名/career-compass-netlify.git
git branch -M main
git push -u origin main
```

### Step 2 — Netlifyに登録してデプロイ

1. https://netlify.com にアクセスしてGitHubアカウントでログイン
2. 「Add new site」→「Import an existing project」
3. 「GitHub」を選択 → `career-compass-netlify` リポジトリを選択
4. Build settingsはそのままで「Deploy site」をクリック

### Step 3 — APIキーを環境変数に設定

1. Netlifyダッシュボードで対象サイトを開く
2. **Site configuration** → **Environment variables** を開く
3. 「Add a variable」をクリックして以下を追加：

| Key | Value |
|---|---|
| `ANTHROPIC_API_KEY` | `sk-ant-xxxxxxxx` |

4. **Save** → サイトを **Redeploy**（Deploys → Trigger deploy）

### Step 4 — 完成！

Netlifyが発行するURL（例：`https://career-compass-xxx.netlify.app`）でアクセスできます。

---

## 🔑 APIキーの取得方法

1. https://console.anthropic.com にアクセス
2. 「API Keys」→「Create Key」
3. 発行されたキー（`sk-ant-...`）をコピーしてNetlifyの環境変数に貼り付け

---

## 🔒 セキュリティについて

APIキーはNetlifyのサーバー環境変数に保存され、フロントエンドには公開されません。
