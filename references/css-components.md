# CSSコンポーネントライブラリ

研修HTMLで使用する全CSSコンポーネントの定義。
ユーザー指定のアクセントカラーで `--accent` を置換すること。

## 目次

1. [CSS変数](#css変数)
2. [ヘッダー](#ヘッダー)
3. [ヒーロー](#ヒーロー)
4. [アジェンダ](#アジェンダ)
5. [セクション](#セクション)
6. [カードグリッド](#カードグリッド)
7. [ツールアイコン](#ツールアイコン)
8. [テーブル](#テーブル)
9. [コードブロック](#コードブロック)
10. [ダイアグラム](#ダイアグラム)
11. [コールアウト](#コールアウト)
12. [トピック](#トピック)
13. [チェックリスト](#チェックリスト)
14. [フロー](#フロー)
15. [ディスカッション](#ディスカッション)
16. [ディスカッション回答開示](#ディスカッション回答開示)
17. [スタット](#スタット)
18. [クリック開示数値](#クリック開示数値)
19. [ソースバッジ](#ソースバッジ)
20. [ソースリスト](#ソースリスト)
21. [段階開示](#段階開示)
22. [全表示トグル](#全表示トグル)
23. [自分で試す](#自分で試す)
24. [デモボタン](#デモボタン)
25. [モーダル](#モーダル)
26. [フッター](#フッター)
27. [レスポンシブ](#レスポンシブ)
28. [印刷](#印刷)

---

## CSS変数

```css
:root{
  --accent:#D0021B;       /* ユーザー指定のアクセントカラー */
  --accent-light:#FFF0F0; /* accent の明るいバリエーション */
  --accent-dark:#A00016;  /* accent の暗いバリエーション */
  --dark:#1A1A1A;
  --gray-900:#2D2D2D;
  --gray-700:#555;
  --gray-500:#888;
  --gray-300:#CCC;
  --gray-100:#F5F5F5;
  --white:#FFFFFF;
  --font-sans:'Hiragino Kaku Gothic ProN','Noto Sans JP','Yu Gothic',sans-serif;
  --font-mono:'SF Mono','Fira Code','Source Code Pro',monospace;
  --max-w:960px;
  --shadow:0 2px 12px rgba(0,0,0,.08);
  --radius:8px;
}
```

accent系3色はユーザー指定色から自動で明暗を導出する。
明→白に近づける（背景用）、暗→黒に近づける（hover用）。

---

## ヘッダー

```css
.site-header{
  position:sticky;top:0;z-index:100;
  background:rgba(255,255,255,.95);
  backdrop-filter:blur(8px);
  border-bottom:1px solid var(--gray-100);
  padding:12px 24px;
}
.header-inner{
  max-width:var(--max-w);margin:0 auto;
  display:flex;align-items:center;justify-content:space-between;
}
.header-logo img{height:28px;display:block}
.header-nav{display:flex;gap:20px;font-size:.85rem;color:var(--gray-700)}
.header-nav a{color:var(--gray-700);font-weight:500}
.header-nav a:hover{color:var(--accent)}
```

ロゴはBase64でdata URIとして埋め込む。WebP優先、PNGフォールバック。

---

## ヒーロー

```css
.hero{
  max-width:var(--max-w);margin:0 auto;
  padding:80px 24px 60px;text-align:center;
}
.hero-badge{
  display:inline-block;
  background:var(--accent);color:var(--white);
  font-size:.75rem;font-weight:700;
  padding:4px 14px;border-radius:20px;
  letter-spacing:.05em;margin-bottom:20px;
}
.hero h1{font-size:2.2rem;font-weight:800;line-height:1.3;margin-bottom:16px;letter-spacing:-.02em}
.hero h1 span{color:var(--accent)}
.hero-meta{
  font-size:.9rem;color:var(--gray-700);
  display:flex;flex-wrap:wrap;justify-content:center;gap:24px;margin-top:16px;
}
.hero-meta-item{display:flex;align-items:center;gap:6px}
.hero-meta-item svg{width:16px;height:16px;color:var(--accent)}
```

メタ情報はSVGアイコン+テキスト。日付、時間、人数、会場を並べる。

---

## アジェンダ

```css
.agenda{max-width:var(--max-w);margin:0 auto;padding:0 24px 60px}
.agenda-title{
  font-size:1.1rem;font-weight:700;margin-bottom:20px;
  padding-left:12px;border-left:4px solid var(--accent);
}
.agenda-grid{display:grid;gap:12px}
.agenda-card{
  display:grid;grid-template-columns:80px 1fr;gap:16px;
  padding:16px 20px;background:var(--gray-100);border-radius:var(--radius);
  transition:transform .15s,box-shadow .15s;
}
.agenda-card:hover{transform:translateY(-2px);box-shadow:var(--shadow)}
.agenda-card.is-break{opacity:.6}
.agenda-time{font-size:.85rem;font-weight:700;color:var(--accent);padding-top:2px}
.agenda-body h3{font-size:.95rem;font-weight:700;margin-bottom:4px}
.agenda-body p{font-size:.8rem;color:var(--gray-700);line-height:1.6}
.agenda-dur{
  display:inline-block;font-size:.7rem;font-weight:600;color:var(--gray-500);
  background:var(--white);padding:2px 8px;border-radius:4px;margin-left:8px;
}
```

各アジェンダカードはセクションへのアンカーリンクにする。

---

## セクション

```css
.section{max-width:var(--max-w);margin:0 auto;padding:60px 24px}
.section + .section{border-top:1px solid var(--gray-100)}
.section-num{
  font-size:.75rem;font-weight:700;color:var(--accent);
  letter-spacing:.1em;text-transform:uppercase;margin-bottom:8px;
}
.section-title{font-size:1.6rem;font-weight:800;line-height:1.3;margin-bottom:12px;letter-spacing:-.01em}
.section-lead{font-size:.95rem;color:var(--gray-700);margin-bottom:32px}
```

section-leadにmax-widthは設定しない（改行位置が半端になるため）。

---

## カードグリッド

```css
.card-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:16px;margin-bottom:32px}
.card{
  background:var(--white);border:1px solid var(--gray-100);border-radius:var(--radius);
  padding:24px;transition:box-shadow .2s,transform .15s;
}
.card:hover{box-shadow:var(--shadow);transform:translateY(-2px)}
.card-label{font-size:.7rem;font-weight:700;color:var(--accent);letter-spacing:.05em;margin-bottom:8px}
.card h4{font-size:1rem;font-weight:700;margin-bottom:8px}
.card p{font-size:.85rem;color:var(--gray-700);line-height:1.7}
```

---

## ツールアイコン

```css
.card{position:relative}
.tool-icon{
  position:absolute;top:12px;right:12px;
  min-width:28px;height:22px;
  border-radius:4px;
  display:inline-flex;align-items:center;justify-content:center;
  font-size:.6rem;font-weight:800;
  color:var(--white);
  letter-spacing:.02em;
  padding:0 6px;
  opacity:.85;
}
```

カードの右上にツール名やブランド名をバッジとして表示する。
backgroundはインラインstyleでブランドカラーを指定。

主要ブランドカラー例:
- Cursor: #7C3AED
- Antigravity: #2563EB
- Kiro: #FF9900
- VSCode: #007ACC
- Claude Code: #D97706
- Codex: #10A37F
- Gemini CLI: #4285F4
- Ollama: #1A1A1A
- LM Studio: #6366F1
- Continue: #059669

---

## テーブル

```css
.tbl-wrap{overflow-x:auto;margin:24px 0}
table{width:100%;border-collapse:collapse;font-size:.85rem}
th{
  background:var(--dark);color:var(--white);
  padding:10px 14px;text-align:left;font-weight:600;font-size:.8rem;
}
th:first-child{border-radius:var(--radius) 0 0 0}
th:last-child{border-radius:0 var(--radius) 0 0}
td{padding:10px 14px;border-bottom:1px solid var(--gray-100)}
tr:nth-child(even) td{background:var(--gray-100)}
td.highlight{color:var(--accent);font-weight:600}
```

---

## コードブロック

```css
.code-block{
  background:var(--gray-900);color:#E0E0E0;border-radius:var(--radius);
  padding:20px 24px;font-family:var(--font-mono);font-size:.82rem;
  line-height:1.7;overflow-x:auto;margin:16px 0;
}
.code-block .comment{color:#6A9955}
.code-block .key{color:#9CDCFE}
.code-block .str{color:#CE9178}
.code-block .kw{color:#569CD6}
```

---

## ダイアグラム

```css
.diagram{
  background:var(--gray-100);border-radius:var(--radius);
  padding:32px;text-align:center;margin:24px 0;
  font-family:var(--font-mono);font-size:.82rem;line-height:1.8;
  white-space:pre;overflow-x:auto;
}
```

ASCIIアートで図を描く。罫線文字を使用。

---

## コールアウト

```css
.callout{
  background:var(--accent-light);
  border-left:4px solid var(--accent);
  border-radius:0 var(--radius) var(--radius) 0;
  padding:20px 24px;margin:24px 0;
}
.callout-title{font-size:.85rem;font-weight:700;color:var(--accent);margin-bottom:6px}
.callout p{font-size:.85rem;color:var(--gray-700);line-height:1.7}
```

---

## トピック

```css
.topic{margin-bottom:40px}
.topic-title{
  font-size:1.15rem;font-weight:700;margin-bottom:12px;
  padding-bottom:8px;border-bottom:2px solid var(--gray-100);
}
.topic-title span{color:var(--accent)}
```

---

## チェックリスト

```css
.check-list{list-style:none;padding:0;margin:12px 0}
.check-list li{position:relative;padding:6px 0 6px 28px;font-size:.88rem;color:var(--gray-700)}
.check-list li::before{
  content:'';position:absolute;left:0;top:10px;
  width:16px;height:16px;border:2px solid var(--accent);border-radius:50%;
}
.check-list li::after{
  content:'';position:absolute;left:4px;top:14px;
  width:8px;height:4px;
  border-left:2px solid var(--accent);border-bottom:2px solid var(--accent);
  transform:rotate(-45deg);
}
```

---

## フロー

```css
.flow{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin:20px 0}
.flow-step{
  background:var(--white);border:2px solid var(--gray-100);border-radius:var(--radius);
  padding:12px 18px;font-size:.82rem;font-weight:600;text-align:center;min-width:120px;
}
.flow-step.is-active{border-color:var(--accent);color:var(--accent)}
.flow-arrow{color:var(--gray-300);font-size:1.2rem}
```

矢印は `&#8594;`（→）を使用。

---

## ディスカッション

```css
.disc{background:var(--gray-100);border-radius:var(--radius);padding:28px;margin:20px 0}
.disc-q{font-size:1rem;font-weight:700;margin-bottom:16px;color:var(--dark)}
.disc-point{margin-bottom:16px}
.disc-point h5{font-size:.88rem;font-weight:700;color:var(--accent);margin-bottom:6px}
.disc-point p{font-size:.85rem;color:var(--gray-700);line-height:1.7}
```

---

## ディスカッション回答開示

```css
.disc-answer{
  max-height:0;overflow:hidden;
  transition:max-height .5s ease;
}
.disc-answer.is-open{max-height:2000px}
.disc-toggle{
  display:inline-flex;align-items:center;gap:6px;
  background:none;border:1px solid var(--gray-300);
  color:var(--gray-500);
  font-size:.78rem;font-weight:600;
  padding:6px 14px;border-radius:var(--radius);
  cursor:pointer;transition:color .2s,border-color .2s;
  margin-top:10px;
}
.disc-toggle:hover,.disc-toggle.is-open{color:var(--accent);border-color:var(--accent)}
```

ディスカッションの回答を隠し、講師がクリックで開示する。
受講者のバイアスを防ぐ用途。
disc-toggleボタンの直後にdisc-answerを配置する構造。

---

## スタット

```css
.stat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:16px;margin:24px 0}
.stat{text-align:center;padding:24px 16px;background:var(--gray-100);border-radius:var(--radius)}
.stat-num{font-size:2rem;font-weight:800;color:var(--accent);line-height:1}
.stat-label{font-size:.8rem;color:var(--gray-700);margin-top:8px}
```

---

## クリック開示数値

```css
.reveal-num{
  display:inline-block;
  filter:blur(12px);
  transition:filter .4s ease;
  cursor:pointer;user-select:none;
}
.reveal-num.is-revealed{filter:none}
```

stat-num等の数値にかぶせて使う。クリックでぼかしが解除される。
受講者に数値を予想させてからクリックで回答を見せる演出。

---

## ソースバッジ

```css
.source-badge{
  display:inline-flex;align-items:center;gap:4px;
  font-size:.65rem;font-weight:600;
  color:var(--gray-500);
  background:var(--gray-100);
  padding:2px 8px;border-radius:4px;
  text-decoration:none;
  vertical-align:middle;
  margin-left:4px;
  transition:color .2s,background .2s;
}
.source-badge:hover{color:var(--accent);background:var(--accent-light)}
```

本文中の数値や主張の直後に出典リンクをインライン表示する。
クリックでソースURLに遷移。エビデンスの信頼性を高める。

---

## ソースリスト

```css
.sources{margin-top:40px;padding:20px 24px;background:var(--gray-100);border-radius:var(--radius)}
.sources-title{
  font-size:.8rem;font-weight:700;color:var(--gray-500);
  letter-spacing:.08em;text-transform:uppercase;margin-bottom:10px;
}
.sources-list{list-style:none;padding:0;margin:0;columns:2;column-gap:32px}
.sources-list li{font-size:.8rem;color:var(--gray-700);padding:3px 0;break-inside:avoid}
.sources-list a{font-weight:500}
@media(max-width:640px){.sources-list{columns:1}}
```

各セクション末尾に配置。リンクは target="_blank" で外部遷移。

---

## 段階開示

```css
.instructor-reveal{
  max-height:0;overflow:hidden;
  transition:max-height .5s ease;
}
.instructor-reveal.is-open{max-height:5000px}
.reveal-btn{
  display:inline-flex;align-items:center;gap:6px;
  background:var(--white);border:1px dashed var(--gray-300);
  color:var(--gray-500);
  font-size:.78rem;font-weight:600;
  padding:8px 16px;border-radius:var(--radius);
  cursor:pointer;transition:all .2s;
  margin:12px 0;
}
.reveal-btn:hover{color:var(--accent);border-color:var(--accent)}
.reveal-btn.is-open{border-style:solid;color:var(--accent);border-color:var(--accent)}
.eye-ico{vertical-align:-.125em;margin-left:2px}
```

ボタンテキストは「項目名 + 目アイコン（SVG）」で統一する。
テキストで「〜を表示する / 〜を隠す」とは書かない。
eye-icoクラスのSVGアイコンをinnerHTMLで追加する方式。

講師が段階的にコンテンツを見せるための開閉ボタン。
reveal-btnの直後にinstructor-revealを配置。
data-label属性でボタンテキストをカスタマイズ可能。

配置指針:
- エビデンスや統計データの詳細
- 比較表などの補足情報
- 設定ファイル例やコード例
- 構成図やアーキテクチャ図
- 研修内容の深掘り部分

1セッションあたり2-4箇所が目安。多すぎると煩雑になる。

---

## 全表示トグル

```css
.toggle-all-btn{
  display:inline-flex;align-items:center;gap:6px;
  background:var(--dark);color:var(--white);
  font-size:.72rem;font-weight:600;
  padding:6px 14px;border:none;border-radius:var(--radius);
  cursor:pointer;transition:background .2s;
  letter-spacing:.03em;
  white-space:nowrap;
}
.toggle-all-btn:hover{background:var(--accent-dark)}
.toggle-all-btn.is-active{background:var(--accent)}
```

ヘッダーナビに配置。全ての隠しコンテンツを一括開閉する。
reveal-num, disc-answer, instructor-reveal の全てを対象にする。

---

## 自分で試す

```css
.try-section{margin-top:24px;padding-top:20px;border-top:1px solid var(--border)}
.try-section-title{font-size:.7rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);margin-bottom:12px}
.try-prompt{position:relative;background:var(--light);border-radius:var(--radius);padding:14px 16px;margin-bottom:10px}
.try-prompt-label{font-size:.7rem;font-weight:700;color:var(--accent);margin-bottom:6px}
.try-prompt-code{font-size:.82rem;line-height:1.6;white-space:pre-wrap;color:var(--text)}
.try-copy-btn{position:absolute;top:10px;right:10px;background:var(--white);border:1px solid var(--border);border-radius:4px;padding:3px 10px;font-size:.7rem;cursor:pointer;color:var(--muted);transition:color .2s}
.try-copy-btn:hover{color:var(--accent)}
.try-download-btn{display:inline-flex;align-items:center;gap:6px;background:var(--white);border:1px solid var(--border);border-radius:var(--radius);padding:8px 16px;font-size:.8rem;color:var(--text);cursor:pointer;transition:border-color .2s,color .2s;margin-top:4px}
.try-download-btn:hover{border-color:var(--accent);color:var(--accent)}
.try-download-btn svg{width:16px;height:16px}
```

モーダルの本筋パネル末尾に配置する。受講者がデモの内容を自分で試せるようプロンプトとダミーデータを提供する。
印刷時は非表示にする（@media print で `.try-section{display:none}`）。

---

## デモボタン

```css
.demo-btn{
  display:inline-flex;align-items:center;gap:8px;
  background:var(--accent);color:var(--white);
  font-size:.85rem;font-weight:700;
  padding:10px 22px;border:none;border-radius:var(--radius);
  cursor:pointer;transition:background .2s,transform .15s;
  letter-spacing:.03em;margin:16px 0;
}
.demo-btn:hover{background:var(--accent-dark);transform:translateY(-1px)}
.demo-btn:active{transform:translateY(0)}
.demo-btn svg{width:18px;height:18px;flex-shrink:0}
```

再生アイコン（SVG三角形）を内包。onclick="openModal('demo-id')"

---

## モーダル

```css
.modal-overlay{
  position:fixed;inset:0;z-index:200;
  background:rgba(0,0,0,.55);backdrop-filter:blur(4px);
  display:none;align-items:center;justify-content:center;
  padding:24px;opacity:0;transition:opacity .25s;
}
.modal-overlay.is-open{display:flex;opacity:1}
.modal{
  background:var(--white);border-radius:12px;
  max-width:720px;width:100%;max-height:85vh;overflow-y:auto;
  box-shadow:0 8px 40px rgba(0,0,0,.2);
  animation:modalIn .3s ease;
}
@keyframes modalIn{from{transform:translateY(20px) scale(.97);opacity:0}to{transform:translateY(0) scale(1);opacity:1}}
.modal-header{
  display:flex;align-items:center;justify-content:space-between;
  padding:20px 28px 16px;border-bottom:1px solid var(--gray-100);
}
.modal-header h3{font-size:1.1rem;font-weight:800}
.modal-close{
  width:32px;height:32px;background:var(--gray-100);border:none;border-radius:50%;
  cursor:pointer;display:flex;align-items:center;justify-content:center;transition:background .2s;
}
.modal-close:hover{background:var(--gray-300)}
.modal-close svg{width:16px;height:16px;color:var(--gray-700)}
.modal-body{padding:24px 28px 28px}

/* タブ */
.modal-tabs{display:flex;gap:0;border-bottom:2px solid var(--gray-100);margin-bottom:20px}
.modal-tab{
  padding:10px 20px;font-size:.85rem;font-weight:600;color:var(--gray-500);
  background:none;border:none;cursor:pointer;
  border-bottom:2px solid transparent;margin-bottom:-2px;transition:color .2s,border-color .2s;
}
.modal-tab.is-active{color:var(--accent);border-bottom-color:var(--accent)}
.modal-tab:hover:not(.is-active){color:var(--dark)}
.modal-panel{display:none}
.modal-panel.is-active{display:block}
.modal-panel h4{font-size:.95rem;font-weight:700;margin-bottom:10px;color:var(--dark)}
.modal-panel p{font-size:.88rem;color:var(--gray-700);line-height:1.75;margin-bottom:14px}

/* ステップ */
.demo-step{display:flex;gap:14px;padding:12px 0;border-bottom:1px solid var(--gray-100)}
.demo-step:last-child{border-bottom:none}
.demo-step-num{
  width:28px;height:28px;flex-shrink:0;
  background:var(--accent);color:var(--white);border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:.75rem;font-weight:700;margin-top:2px;
}
.demo-step-body{flex:1}
.demo-step-body strong{font-size:.88rem;color:var(--dark)}
.demo-step-body p{margin-top:4px;margin-bottom:0;font-size:.82rem}

/* 発展タグ */
.adv-tag{
  display:inline-block;background:var(--gray-100);color:var(--accent);
  font-size:.7rem;font-weight:700;padding:3px 10px;border-radius:4px;
  letter-spacing:.05em;margin-bottom:12px;
}
```

---

## フッター

```css
.site-footer{
  max-width:var(--max-w);margin:0 auto;padding:40px 24px;
  border-top:1px solid var(--gray-100);text-align:center;
  font-size:.8rem;color:var(--gray-500);
}
.footer-logo{height:24px;margin-bottom:12px;opacity:.6}
```

---

## レスポンシブ

```css
@media(max-width:640px){
  .hero h1{font-size:1.5rem}
  .section-title{font-size:1.3rem}
  .agenda-card{grid-template-columns:1fr}
  .header-nav{display:none}
  .flow{flex-direction:column}
  .flow-arrow{transform:rotate(90deg)}
}
```

---

## 印刷

```css
@media print{
  .site-header{position:static}
  .card:hover,.agenda-card:hover{transform:none;box-shadow:none}
  .demo-btn,.toggle-all-btn,.disc-toggle,.reveal-btn{display:none}
  .modal-overlay{display:none !important}
  .reveal-num{filter:none !important}
  .disc-answer,.instructor-reveal{max-height:none !important;overflow:visible !important}
}
```
