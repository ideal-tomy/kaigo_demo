# ケア記録DX 提案デモ ｜ AXEON

障害福祉・訪問看護・訪問診療向けの業務DX提案ページです。インタラクティブなデモ（現場スタッフ / 内勤管理者 / 医療連携）を含む静的サイトです。

## ローカルプレビュー

```bash
# Python 3
python -m http.server 8080

# または npx
npx serve .
```

ブラウザで http://localhost:8080 を開いてください。

## デプロイ（GitHub Pages）

`main` ブランチへ push すると、GitHub Actions が自動で GitHub Pages にデプロイします。

### 初回のみ（リポジトリ設定）

1. GitHub リポジトリの **Settings** → **Pages**
2. **Build and deployment** → **Source** を **GitHub Actions** に設定
3. `main` へ push 後、Actions タブでワークフローが成功することを確認

公開 URL: `https://ideal-tomy.github.io/kaigo_demo/`

## ファイル構成

| ファイル | 説明 |
|---------|------|
| `index.html` | トップページ（デプロイ用エントリーポイント） |
| `proposal.html` | 提案書原本（`index.html` と同一内容） |

## ライセンス

株式会社アクシオン 提案用サンプル
