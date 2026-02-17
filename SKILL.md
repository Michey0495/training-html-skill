---
name: training-html
description: >
  研修素材（マスター資料.md、デモ手順書.md、スケジュール画像、ロゴ等）から、
  単一ファイル完結の高品質HTML研修ドキュメントを生成する。
  外部依存なし、Base64埋め込みロゴ、アクセントカラー指定、sticky header、ヒーロー、
  タイムテーブル、セッション別コンテンツ（カード、テーブル、図、コード、コールアウト）、
  インラインハイパーリンク、セクション末参考リンク集、ソースバッジ（エビデンスURL）、
  ツールアイコンバッジ、段階開示（講師ペース制御）、クリック開示数値、
  ディスカッション回答開示、全表示トグル、
  デモボタン+モーダル（本筋/発展タブ）、デモ用「自分で試す」セクション（プロンプトコピー+ダミーデータDL）、
  レスポンシブ、印刷対応。Agent Teamsによる並列リサーチにも対応。
  トリガーとなるフレーズ -
  「研修HTML」「training HTML」「研修ページ作成」「HTMLで研修資料」「/training-html」
---

# Training HTML

研修素材から単一ファイルHTMLドキュメントを生成するスキル。

## ワークフロー

6段階で進める。詳細は [references/workflow.md](references/workflow.md) を参照。

### Phase 1: 素材収集
- ユーザー指定ディレクトリ内の全ファイルを確認
- マスター資料（.md）、デモ手順書、スケジュール画像を読む
- ロゴファイルを探しBase64変換: `base64 -i logo.webp | tr -d '\n'`
- 研修メタ情報を収集（タイトル、日付、時間、人数、会場、対象者、形式）
- アクセントカラーの確認（未指定なら質問）
- 不明点は作業前に質問。既存の中途半端なファイルには引っ張られない

### Phase 2: リサーチ（Agent Teams）
セッション内容に応じてTaskツールで3-5個のリサーチエージェントを並列起動。

```
リサーチエージェント例:
Task(subagent_type="general-purpose", name="{topic}-researcher", prompt="...")
```

各エージェントに公式ドキュメント、統計、事例を調べさせる。
完了後shutdown。結果をセッションごとに整理。

### Phase 3: HTML構築
[references/css-components.md](references/css-components.md) のCSSと [references/html-components.md](references/html-components.md) のHTMLパターンを参照して構築。

構築順序:
1. `<style>` — 全CSSを配置。`--accent` をユーザー指定色に
2. Header — Base64ロゴ + セッションナビ
3. Hero — タイトル、SVGメタアイコン
4. Agenda — タイムテーブル（各カードはセクションへのリンク）
5. Session 1〜N — topic内にcard-grid / tbl-wrap / code-block / diagram / callout / check-list / flow / disc / stat-grid を組み合わせ
6. Wrap Up — まとめカード
7. Appendix — 参考リソース + 用語集
8. Footer — ロゴ + コピーライト

コンテンツ変換ルール:

| 元の情報 | コンポーネント |
|---------|-------------|
| ツール紹介 | card-grid（tool-icon付きも可） |
| 比較 | tbl-wrap + table |
| 数値 | stat-grid（reveal-num付きも可） |
| 手順 | flow |
| 設定例 | code-block |
| 構成図 | diagram (ASCII) |
| 注意事項 | callout |
| 議論テーマ | disc（回答開示式も可） |
| 列挙 | check-list |
| エビデンス付き文 | p + source-badge |
| 深掘り情報 | reveal-btn + instructor-reveal |

### Phase 3.5: 段階開示と講師制御（必要に応じて）
- 統計データの数値にreveal-num（クリック開示）を配置
- ディスカッションの回答にdisc-toggle + disc-answerを配置
- 深掘り情報にreveal-btn + instructor-revealを配置（1セッション2-4箇所目安）
- ツール紹介カードにtool-icon（ブランドカラーバッジ）を配置
- エビデンス付き文にsource-badge（出典リンク）を配置
- ヘッダーナビにtoggle-all-btn（全表示トグル）を配置

### Phase 4: リンク拡充
- 本文中のツール名・サービス名に公式URLをインラインリンクとして付与
- 各セッション末尾に `.sources` ブロックを配置（4-12件/セッション）
- 全リンクは `target="_blank"`

### Phase 5: デモモーダル（デモがある研修のみ）
- デモポイントに `.demo-btn` を配置（onclick="openModal('demo-id')"）
- `</body>` 直前にモーダルHTMLをまとめて配置
- 各モーダル: 本筋タブ（3-4ステップ）+ 発展タブ（2-3ステップ）
- 本筋パネル末尾に `.try-section` でプロンプトコピー・ダミーデータDLを配置
- JavaScriptはモーダル群の後に配置（openModal / closeModal / switchTab / copyText / downloadFile / ESC / overlay click）

### Phase 6: 検証
`open {filepath}` でブラウザ確認。ロゴ表示、ナビ動作、デモモーダル、レスポンシブ、印刷プレビューをチェック。

## デザイン原則

- 白背景ベース。絵文字なし
- アクセントカラーから明暗3色を導出（accent / accent-light / accent-dark）
- システムフォントスタック（日本語対応）
- アニメーションは最小限（hover、モーダル開閉のみ）
- max-width: 960px でコンテンツ幅を制御
- section-lead に max-width を設定しない（改行が半端になるため）

## リファレンス

- [CSS全コンポーネント](references/css-components.md) — 全CSSクラスの定義と使用ルール
- [HTML全コンポーネント](references/html-components.md) — 各コンポーネントのHTML構造テンプレート
- [ワークフロー詳細](references/workflow.md) — 各フェーズの詳細手順とチェックリスト
