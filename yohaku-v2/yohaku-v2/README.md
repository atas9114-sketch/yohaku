# YOHAKU（余白）🌊

> 心にあるものを、そっと置いてください。

**YOHAKU** は、ToDo アプリではなく **「余白をつくるためのアプリ」** です。
タスクを完了すると真珠玉から光の粒がふわりと舞い、心に"余白"が生まれる感覚を大切にしています。

## ✨ 特徴

- **完了の儀式** — 真珠玉をタップすると光の粒が舞い、項目が静かに畳まれる
- **PSW視点の共感メッセージ** — 完了時に「一歩進みましたね」等のやさしい声が浮かぶ
- **4つのカテゴリ** — 🌿からだ / 🫧こころ / ☁️くらし / 🌸たのしみ
- **クライシス検知** — 深刻なキーワードを検出したとき、相談窓口を自動で案内
- **localStorage 永続化** — ブラウザに自動保存
- **AI 心の状態分析（🌊）** — Claude がメモから今の気持ちをやさしく読み解く ※別途APIサーバーが必要

## 🚀 使い方

`index.html` をブラウザで開くだけ。それだけです。

### GitHub Pagesで公開する場合

1. このリポジトリをあなたのアカウントに Fork（またはClone）
2. リポジトリの Settings → Pages を開く
3. Source で `main` ブランチ `/ (root)` を選択して Save
4. 数分後、`https://YOUR_USERNAME.github.io/yohaku/` で公開されます

### ローカルで開発する場合

```bash
# そのままブラウザで開くか、簡易サーバーで:
python3 -m http.server 8000
# または
npx serve
```

## 🌿 安全性について

このアプリは **治療・診断の代わりにはなりません**。

### クライシス検知

メモの中に「死にたい」「消えたい」等の深刻なキーワードが含まれていた場合、
AI分析を呼ばずに **日本の相談窓口を即座に案内** します:

- よりそいホットライン 0120-279-338
- いのちの電話 0570-783-556
- こころの健康相談統一ダイヤル 0570-064-556
- あなたのいばしょ（チャット）https://talkme.jp/
- 緊急時 110

### プライバシー

- メモは **localStorage のみ** に保存され、どこにも送信されません
- AI分析機能を使う場合のみ、メモが一時的にAPIサーバーを経由します

## 🤖 AI分析機能を有効にする（任意）

🌊ボタンのAI分析を動かすには、**自分専用のAPIプロキシ**を立ち上げる必要があります。
これは、APIキーをブラウザに埋め込むと悪用される恐れがあるためです。

### 手順

1. [Cloudflare アカウント](https://dash.cloudflare.com/sign-up)を作成（無料）
2. [Anthropic API キー](https://console.anthropic.com/)を取得
3. このリポジトリの [`worker/`](./worker/) フォルダをデプロイ:

```bash
cd worker
npm install
npx wrangler login
npx wrangler secret put ANTHROPIC_API_KEY
# → プロンプトが出たらAPIキーを貼り付け
npx wrangler deploy
# → https://yohaku-api.YOUR_SUBDOMAIN.workers.dev が発行されます
```

4. `index.html` の `API_ENDPOINT` を発行されたURLに書き換え:

```javascript
const API_ENDPOINT = "https://yohaku-api.YOUR_SUBDOMAIN.workers.dev/api/analyze";
```

5. 再度 GitHub に push すれば、🌊ボタンが動くようになります

## 📄 ライセンス

MIT License — 詳しくは [LICENSE](./LICENSE) をご覧ください。

**重要**: このソフトウェアは医療機器ではなく、いかなる疾患や精神状態の診断・治療・予防を目的としたものではありません。

## 🙏 謝辞

- Claude (Anthropic) — AI分析とコード設計
- M PLUS Rounded 1c — やさしい角丸フォント
- 日本の相談窓口のみなさま

---

このアプリが、誰かの余白をそっと守れるものでありますように。🌊✦
