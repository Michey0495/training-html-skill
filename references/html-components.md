# HTMLコンポーネントパターン

各コンポーネントのHTML構造。CSS変数とクラス名は css-components.md と対応。

## 目次

1. [全体構造](#全体構造)
2. [ヘッダー](#ヘッダー)
3. [ヒーロー](#ヒーロー)
4. [アジェンダ](#アジェンダ)
5. [セクション](#セクション)
6. [カード](#カード)
7. [ツールアイコン付きカード](#ツールアイコン付きカード)
8. [テーブル](#テーブル)
9. [コードブロック](#コードブロック)
10. [ダイアグラム](#ダイアグラム)
11. [コールアウト](#コールアウト)
12. [トピック](#トピック)
13. [チェックリスト](#チェックリスト)
14. [フロー](#フロー)
15. [ディスカッション](#ディスカッション)
16. [ディスカッション（回答開示式）](#ディスカッション回答開示式)
17. [スタット](#スタット)
18. [クリック開示数値](#クリック開示数値)
19. [ソースバッジ](#ソースバッジ)
20. [ソースブロック](#ソースブロック)
21. [段階開示ボタン](#段階開示ボタン)
22. [自分で試す](#自分で試すデモ用プロンプトダミーデータ)
23. [デモボタン](#デモボタン)
24. [モーダル](#モーダル)
25. [フッター](#フッター)
26. [JavaScript](#javascript)

---

## 全体構造

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{研修タイトル}</title>
<style>
  /* css-components.md の全CSSをここに配置 */
</style>
</head>
<body>
  <!-- HEADER -->
  <!-- HERO -->
  <!-- AGENDA -->
  <!-- SESSION x N -->
  <!-- WRAP UP -->
  <!-- APPENDIX -->
  <!-- FOOTER -->
  <!-- MODALS (デモがある場合) -->
  <!-- SCRIPT (デモがある場合) -->
</body>
</html>
```

単一ファイル完結。外部依存なし。フォントはシステムフォントスタック。

---

## ヘッダー

```html
<header class="site-header">
<div class="header-inner">
  <div class="header-logo">
    <img src="data:image/webp;base64,{BASE64}" alt="{企業名}">
  </div>
  <nav class="header-nav">
    <a href="#session01">Session 01</a>
    <a href="#session02">Session 02</a>
    <!-- セッション数分繰り返し -->
    <button class="toggle-all-btn" id="toggleAllBtn" onclick="toggleAll()">全表示</button>
  </nav>
</div>
</header>
```

ロゴのBase64変換: `base64 -i logo.webp | tr -d '\n'`

---

## ヒーロー

```html
<div class="hero">
  <div class="hero-badge">{バッジテキスト}</div>
  <h1>{タイトル前半}<span>{強調部分}</span>{タイトル後半}<br>{サブタイトル}</h1>
  <div class="hero-meta">
    <div class="hero-meta-item">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/>
        <line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/>
      </svg>
      {日付}
    </div>
    <div class="hero-meta-item">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/>
      </svg>
      {時間}
    </div>
    <div class="hero-meta-item">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/>
        <path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/>
      </svg>
      {人数}名
    </div>
    <div class="hero-meta-item">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/>
      </svg>
      {会場名}
    </div>
  </div>
</div>
```

SVGはインラインで埋め込む。Lucide Icons風のストロークアイコン。

---

## アジェンダ

```html
<div class="agenda">
  <div class="agenda-title">タイムテーブル</div>
  <div class="agenda-grid">
    <a href="#session01" class="agenda-card" style="text-decoration:none;color:inherit">
      <div class="agenda-time">{開始時刻}</div>
      <div class="agenda-body">
        <h3>{セッション名}<span class="agenda-dur">{所要時間}分</span></h3>
        <p>{概要テキスト}</p>
      </div>
    </a>
    <!-- 休憩の場合 -->
    <div class="agenda-card is-break">
      <div class="agenda-time">{時刻}</div>
      <div class="agenda-body"><h3>休憩<span class="agenda-dur">10分</span></h3></div>
    </div>
  </div>
</div>
```

---

## セクション

```html
<div class="section" id="session01">
  <div class="section-num">Session 01</div>
  <div class="section-title">{セクションタイトル}</div>
  <p class="section-lead">{セクション概要文}</p>
  <!-- コンテンツ -->
  <div class="sources">
    <div class="sources-title">{Session名} 参考リンク</div>
    <ul class="sources-list">
      <li><a href="{URL}" target="_blank">{リンク名}</a></li>
    </ul>
  </div>
</div>
```

---

## カード

```html
<div class="card-grid">
  <div class="card">
    <div class="card-label">{ラベル}</div>
    <h4><a href="{URL}" target="_blank">{タイトル}</a></h4>
    <p>{説明文}</p>
  </div>
</div>
```

---

## ツールアイコン付きカード

```html
<div class="card-grid">
  <div class="card">
    <div class="tool-icon" style="background:{ブランドカラー}">{ツール名}</div>
    <div class="card-label">{ラベル}</div>
    <h4><a href="{URL}" target="_blank">{タイトル}</a></h4>
    <p>{説明文}</p>
  </div>
</div>
```

ツール紹介カードでブランドを視覚的に識別させたい場合に使う。
backgroundはインラインstyleでブランドカラーを指定。
テキストは短く（6文字以内）。

---

## テーブル

```html
<div class="tbl-wrap">
<table>
  <tr><th>{見出し1}</th><th>{見出し2}</th><th>{見出し3}</th></tr>
  <tr><td>{データ}</td><td class="highlight">{強調データ}</td><td>{データ}</td></tr>
</table>
</div>
```

---

## コードブロック

```html
<div class="code-block">
<span class="comment">// コメント</span>
{
  <span class="key">"keyName"</span>: <span class="str">"value"</span>,
}
</div>
```

シンタックスハイライトは手動でspanタグ。comment/key/str/kwの4種。

重要: code-blockには必ず `style="white-space:pre;line-height:1.6"` をインラインで指定する。
CSSのデフォルト値だけでは改行が正しく表示されない場合がある。
開始タグ `<div class="code-block" style="white-space:pre;line-height:1.6">` と
最初のコンテンツ文字は同一行に書くこと。間に改行を入れると先頭に空行が表示される。
HTML内の `>` は `&gt;` 、 `<` は `&lt;` にエスケープする。

---

## ダイアグラム

```html
<div class="diagram">
┌─────────────┐
│   Title     │
└──────┬──────┘
       │
  ┌────┴────┐
  v         v
┌─────┐  ┌─────┐
│ A   │  │ B   │
└─────┘  └─────┘</div>
```

ASCIIアートで描画。罫線文字使用、white-space:preで整形維持。

---

## コールアウト

```html
<div class="callout">
  <div class="callout-title">{タイトル}</div>
  <p>{テキスト}</p>
</div>
```

---

## トピック

```html
<div class="topic">
  <div class="topic-title"><span>{番号}</span> {トピック名}</div>
  <!-- 中身: card-grid, tbl-wrap, callout, check-list 等 -->
</div>
```

---

## チェックリスト

```html
<ul class="check-list">
  <li>{項目テキスト}</li>
  <li>{項目テキスト}</li>
</ul>
```

---

## フロー

```html
<div class="flow">
  <div class="flow-step is-active">{ステップ1}</div>
  <div class="flow-arrow">&#8594;</div>
  <div class="flow-step">{ステップ2}</div>
  <div class="flow-arrow">&#8594;</div>
  <div class="flow-step">{ステップ3}</div>
</div>
```

最初のステップに is-active を付与して強調。

---

## ディスカッション

```html
<div class="disc">
  <div class="disc-q">{質問テーマ}</div>
  <div class="disc-point">
    <h5>{ポイント名}</h5>
    <p>{説明文}</p>
  </div>
</div>
```

---

## ディスカッション（回答開示式）

```html
<div class="disc">
  <div class="disc-q">{質問テーマ}</div>
  <p style="font-size:.85rem;color:var(--gray-500);margin-bottom:8px">
    まずは皆さんで考えてみてください。どう思いますか?
  </p>
  <button class="disc-toggle" onclick="toggleDisc(this)">回答</button>
  <div class="disc-answer">
    <div class="disc-point" style="margin-top:14px">
      <h5>{ポイント名}</h5>
      <p>{説明文}</p>
    </div>
    <div class="disc-point">
      <h5>{ポイント名}</h5>
      <p>{説明文}</p>
    </div>
  </div>
</div>
```

disc-toggleの直後にdisc-answerを配置する。
受講者に先入観を与えずに考えさせてから回答を開示する。
全表示トグルにも対応している。

---

## スタット

```html
<div class="stat-grid">
  <div class="stat">
    <div class="stat-num">{数値}</div>
    <div class="stat-label">{ラベル}</div>
  </div>
</div>
```

---

## クリック開示数値

```html
<div class="stat-grid">
  <div class="stat">
    <div class="stat-num">
      <span class="reveal-num" onclick="this.classList.toggle('is-revealed')">{数値}</span>
    </div>
    <div class="stat-label">{ラベル}</div>
  </div>
</div>
```

stat-numの中にreveal-numのspanを入れる。
最初はぼかし表示、クリックで数値が現れる演出。
受講者にまず予想させ、クリックで答え合わせする研修パターン。

---

## ソースバッジ

```html
<p>{本文テキスト}
  <a href="{URL}" target="_blank" class="source-badge">出典: {ソース名}</a>
</p>
```

本文中の数値や事実の直後にインラインで配置する。
エビデンスの信頼性を示す。
aタグなのでクリックでソースに遷移する。

---

## ソースブロック

```html
<div class="sources">
  <div class="sources-title">{Session名} 参考リンク</div>
  <ul class="sources-list">
    <li><a href="{URL}" target="_blank">{リンク名}</a></li>
  </ul>
</div>
```

各セクション末尾に配置。2カラム表示、モバイルで1カラム。

---

## 段階開示ボタン

```html
<button class="reveal-btn" data-label="{ラベル}" onclick="revealSection(this)">{ラベル}</button>
<div class="instructor-reveal">
  <!-- 隠したいコンテンツ: card-grid, tbl-wrap, code-block, diagram 等 -->
</div>
```

reveal-btnの直後にinstructor-revealを配置する。
data-label属性がボタンテキストのカスタマイズに使われる。
ボタン表記は「項目名 + 目アイコン（SVG）」で統一。JS初期化関数がアイコンを付与する。
全表示トグルにも対応。

配置例:
- エビデンスや統計データの詳細
- 比較表
- 設定ファイル例やコード例
- 構成図やアーキテクチャ図
- 研修内容の深掘り部分

---

## 自分で試す（デモ用プロンプト・ダミーデータ）

モーダルの本筋パネル末尾に配置。受講者が自分で試せるようプロンプトとダミーデータを提供する。

```html
<div class="try-section">
  <div class="try-section-title">自分で試す</div>
  <div class="try-prompt">
    <div class="try-prompt-label">{ラベル（例: プロンプト）}</div>
    <div class="try-prompt-code" id="prompt-{demo-id}">{プロンプトテキスト}</div>
    <button class="try-copy-btn" onclick="copyText('prompt-{demo-id}')">コピー</button>
  </div>
  <!-- ダミーデータが必要な場合のみ -->
  <button class="try-download-btn" onclick="downloadFile('{ファイル名}',{JS定数名})">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
      <polyline points="7 10 12 15 17 10"/>
      <line x1="12" y1="15" x2="12" y2="3"/>
    </svg>
    {ボタンラベル}
  </button>
</div>
```

判断基準:
- プロンプトのみで試せるデモ → プロンプトを表示（コピーボタン付き）
- ダミーデータが必要なデモ → プロンプト + ダウンロードボタン
- ダミーデータの中身は、デモの効果が伝わる具体的で実務的な内容にする
- ダミーデータはJS定数として`</body>`前のscript内に定義

必要なJS関数:
- copyText(id): idの要素のtextContentをクリップボードにコピー
- downloadFile(name, content): Blobを生成してダウンロード
- ダミーデータ定数: var DEMO_XXX = '...';

---

## デモボタン

```html
<button class="demo-btn" onclick="openModal('{demo-id}')">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <polygon points="5 3 19 12 5 21 5 3"/>
  </svg>
  デモ : {デモ名}
</button>
```

---

## モーダル

```html
<div class="modal-overlay" id="{demo-id}">
<div class="modal">
  <div class="modal-header">
    <h3>デモ : {デモ名}</h3>
    <button class="modal-close" onclick="closeModal()">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
      </svg>
    </button>
  </div>
  <div class="modal-body">
    <div class="modal-tabs">
      <button class="modal-tab is-active" onclick="switchTab(this,'{group}')">本筋デモ</button>
      <button class="modal-tab" onclick="switchTab(this,'{group}')">発展</button>
    </div>
    <!-- 本筋パネル -->
    <div class="modal-panel is-active" data-group="{group}">
      <h4>{本筋の概要タイトル}</h4>
      <p>{本筋の概要文}</p>
      <div class="demo-step">
        <div class="demo-step-num">1</div>
        <div class="demo-step-body">
          <strong>{ステップタイトル}</strong>
          <p>{ステップ説明}</p>
        </div>
      </div>
      <!-- step 2, 3, 4... -->
    </div>
    <!-- 発展パネル -->
    <div class="modal-panel" data-group="{group}">
      <div class="adv-tag">発展コンテンツ</div>
      <h4>{発展の概要タイトル}</h4>
      <div class="demo-step">
        <div class="demo-step-num">1</div>
        <div class="demo-step-body">
          <strong>{ステップタイトル}</strong>
          <p>{ステップ説明}</p>
        </div>
      </div>
    </div>
  </div>
</div>
</div>
```

{group}は一意の識別子。{demo-id}はモーダルのid属性。
本筋=3-4ステップ、発展=2-3ステップが目安。

---

## フッター

```html
<footer class="site-footer">
  <img class="footer-logo" src="data:image/webp;base64,{BASE64}" alt="{企業名}">
  <p>{研修名} | {日付}</p>
  <p style="margin-top:4px">Powered by {企業名}</p>
</footer>
```

---

## JavaScript

```html
<script>
/* モーダル */
function openModal(id){
  var el=document.getElementById(id);
  if(!el)return;
  el.classList.add('is-open');
  document.body.style.overflow='hidden';
}
function closeModal(){
  var overlays=document.querySelectorAll('.modal-overlay.is-open');
  overlays.forEach(function(o){o.classList.remove('is-open')});
  document.body.style.overflow='';
}
function switchTab(btn,group){
  var tabs=btn.parentElement;
  var body=tabs.parentElement;
  var allTabs=tabs.querySelectorAll('.modal-tab');
  var allPanels=body.querySelectorAll('.modal-panel[data-group="'+group+'"]');
  var idx=Array.prototype.indexOf.call(allTabs,btn);
  allTabs.forEach(function(t){t.classList.remove('is-active')});
  allPanels.forEach(function(p){p.classList.remove('is-active')});
  btn.classList.add('is-active');
  if(allPanels[idx])allPanels[idx].classList.add('is-active');
}
document.addEventListener('keydown',function(e){
  if(e.key==='Escape')closeModal();
});
document.addEventListener('click',function(e){
  if(e.target.classList.contains('modal-overlay'))closeModal();
});

/* 目アイコンSVG定数 */
var EYE='<svg class="eye-ico" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>';
var EYE_OFF='<svg class="eye-ico" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"/><line x1="1" y1="1" x2="23" y2="23"/></svg>';

/* 初期アイコンセット（即時実行） */
(function(){
  document.querySelectorAll('.reveal-btn').forEach(function(el){
    el.innerHTML=(el.getAttribute('data-label')||'詳細')+' '+EYE;
  });
  document.querySelectorAll('.disc-toggle').forEach(function(el){
    el.innerHTML='回答 '+EYE;
  });
  var b=document.getElementById('toggleAllBtn');
  if(b) b.innerHTML='全表示 '+EYE;
})();

/* 全表示トグル */
var allRevealed=false;
function toggleAll(){
  allRevealed=!allRevealed;
  document.querySelectorAll('.reveal-num').forEach(function(el){
    if(allRevealed) el.classList.add('is-revealed');
    else el.classList.remove('is-revealed');
  });
  document.querySelectorAll('.disc-answer').forEach(function(el){
    if(allRevealed) el.classList.add('is-open');
    else el.classList.remove('is-open');
  });
  document.querySelectorAll('.disc-toggle').forEach(function(el){
    if(allRevealed){el.classList.add('is-open');el.innerHTML='回答 '+EYE_OFF;}
    else{el.classList.remove('is-open');el.innerHTML='回答 '+EYE;}
  });
  document.querySelectorAll('.instructor-reveal').forEach(function(el){
    if(allRevealed) el.classList.add('is-open');
    else el.classList.remove('is-open');
  });
  document.querySelectorAll('.reveal-btn').forEach(function(el){
    var label=el.getAttribute('data-label')||'詳細';
    if(allRevealed){el.classList.add('is-open');el.innerHTML=label+' '+EYE_OFF;}
    else{el.classList.remove('is-open');el.innerHTML=label+' '+EYE;}
  });
  var btn=document.getElementById('toggleAllBtn');
  if(btn){
    btn.innerHTML=allRevealed?'全非表示 '+EYE_OFF:'全表示 '+EYE;
    btn.classList.toggle('is-active',allRevealed);
  }
}

/* ディスカッション回答の個別トグル */
function toggleDisc(btn){
  var answer=btn.nextElementSibling;
  if(!answer)return;
  btn.classList.toggle('is-open');
  answer.classList.toggle('is-open');
  btn.innerHTML=answer.classList.contains('is-open')?'回答 '+EYE_OFF:'回答 '+EYE;
}

/* 段階開示の個別トグル */
function revealSection(btn){
  var target=btn.nextElementSibling;
  if(!target)return;
  btn.classList.toggle('is-open');
  target.classList.toggle('is-open');
  var label=btn.getAttribute('data-label')||'詳細';
  btn.innerHTML=target.classList.contains('is-open')?label+' '+EYE_OFF:label+' '+EYE;
}
</script>
```

7つの関数 + 即時実行ブロックで構成:
- openModal / closeModal / switchTab: モーダル操作
- 即時実行: 全ボタンに目アイコン（EYE SVG）をセット
- toggleAll: ヘッダーの一括開閉ボタン
- toggleDisc: ディスカッション回答の個別開閉
- revealSection: 段階開示の個別開閉

ボタン表記ルール:
- テキストは「〜を表示する / 〜を隠す」ではなく「項目名 + 目アイコン」で統一
- 閉じ状態: 項目名 + EYE（開いた目）
- 開き状態: 項目名 + EYE_OFF（斜線の目）
- EYE / EYE_OFF はLucide風ストロークSVGアイコン
- .eye-ico クラスで垂直位置を調整

toggleAllは reveal-num, disc-answer, instructor-reveal の全てを対象にする。
段階開示やディスカッション回答が1つもない場合は、対応するCSS/JS/HTMLを省略可能。

デモ研修で「自分で試す」セクションがある場合、以下の関数もscript内に追加する:

```javascript
/* プロンプトコピー */
function copyText(id){
  var el=document.getElementById(id);
  if(!el)return;
  navigator.clipboard.writeText(el.textContent).then(function(){
    var btn=el.parentElement.querySelector('.try-copy-btn');
    if(btn){btn.textContent='OK';setTimeout(function(){btn.textContent='コピー'},1500)}
  });
}

/* ダミーデータダウンロード */
function downloadFile(name,content){
  var blob=new Blob([content],{type:'text/plain;charset=utf-8'});
  var url=URL.createObjectURL(blob);
  var a=document.createElement('a');
  a.href=url;a.download=name;document.body.appendChild(a);a.click();
  document.body.removeChild(a);URL.revokeObjectURL(url);
}

/* ダミーデータ定数（デモ内容に応じて） */
var DEMO_XXX='ダミーデータの内容...';
```

ダミーデータはデモの効果が伝わる具体的で実務的な内容にする。
JS定数としてscript内に定義し、downloadFile関数から参照する。
