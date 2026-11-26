---
name: consulting-pptx
description: スライド設計規約 slide-rules.md を核に、経営会議品質のスライドを作るスキル。規約は工程ごとに必要な節だけを scripts/rules.py で引き、規約を満たすことを確かめた部品（new_deck.py --list の20種類）で組み、check_deck.py・check_layout.mjs の機械チェック FAIL 0 で仕上げる。既存の PowerPoint 資料を渡され、そこへ差し込むページを PPTX で求められたときだけ、その資料のマスターの上に直接組む（slide-rules §8.7）。トリガー例:「コンサル品質のスライドを作って」「規約に沿ったデッキで」「この pptx に足すページを同じ書式で」。スライド作成の依頼では slide-md-creator / slide-deck-builder 系と用途が競合するため、着手前に必ずユーザーへどちらを使うか確認する（下の「他のスライドスキルとの棲み分け」を参照）。
---

# コンサル型スライド作成スキル

## 他のスライドスキルとの棲み分け（着手前に必ず確認する）

この環境には**担当レイヤーの違うスライドスキルが2系統**あり、どちらも「スライドを作って」で発火しうる。**自動で決めず、着手前にユーザーへどちらを使うか質問する。**

| 系統 | 担当 | 成果物 | 向く資料 |
| --- | --- | --- | --- |
| **本スキル（consulting-pptx）** | **中身の規律** — 実務レビュー由来の規約・機械チェック・別エージェントレビュー | HTML／PDF／編集可能PPTX（最終成果物） | 読み手が**判断・反論する**もの（提案書・報告書・投資判断・経営会議）。PPTXで納品するもの |
| `slide-scenario-creator` / `slide-md-creator` / `slide-pattern-creator` / `slide-deck-builder` | **見た目の再現** — 任意の参照元からデザイン抽出、127レイアウトパターン | SLIDE-SCENARIO／SLIDE.md／SLIDE-PATTERN／SLIDE-DECK.md（設計書。生成は下流のAIツール） | 読み手が**聞く・眺める**もの（登壇資料・社内共有・イベント・研修）。ブランドや既存デザインに寄せたいもの |

判定に迷ったときの一言基準: **「このスライドは印刷されて赤入れされるか？」** されるなら本スキル、されないなら slide-md 系。

**両者の規約は正面衝突するので併用しない。** 例: 本スキル §5.1 は角丸を既定で使わないが、`SLIDE-PATTERN` は127個中91個が `border-radius` を使う。本スキル §7 の「AIぽさの3要因」と §4.28 のフローティング要素禁止は、slide-md 側の装飾的パターンの多くを否定する。**どちらか一方を選び、そのタスクの最後まで貫く。**

**このスキルを選んだ場合、デザインの自由度は低い**（パーツ集の暖色系とネイビー系の2系統のトークンのみ。既存の PowerPoint 資料へ差し込むページは、その資料のマスターに合わせる）。ブランドカラーや参照元の見た目に寄せることが要件なら、その時点で slide-md 系に切り替えるかをユーザーに確認する。

## 進め方

規約の正典は `references/slide-rules.md`。全文は読まず、**工程ごとに `scripts/rules.py --phase <工程>` の要点を切らずに読み、根拠が要る項だけ `--sec 4.12` で引く。** 成果物は HTML（16:9・1 section = 1スライド）と `snapshot.py` で印刷した PDF。

| 工程 | 読む・使う |
| --- | --- |
| 1. 定義 | `--phase plan`、`references/working-practices.md` |
| 2. 調べる | 一次情報。確かめた数字は `sources.md` に控える |
| 3. ストーリーライン | `new_deck.py --list` |
| 4. 骨組み | `new_deck.py --parts ...`（作りを見るときだけ `--show b09`） |
| 5. 中身を書く | `--phase build`、形に応じて `chart` / `table` / `process` |
| 6. 文章を仕上げる | `--phase text`、`references/ai-smell-lexicon.md` |
| 7. 検査と直し | `check_all.py`、指摘に出た節だけ `--sec` |
| 8. 最後の確認 | `--phase check`、`snapshot.py` の PDF と画像 |
| 9. フレッシュアイ・レビュー | `references/content-review-prompt.md` |

- 工程1で足して読むもの：`local/`（git 管理外）の `slide-rules.local.md`・`forbid.txt`・`old-colors.txt`（local が優先。他社の書式で組むときは check_deck に `--brand none`）／PPTX にするなら `--phase pptx`／登壇用ピッチなら `--phase pitch`。
- 上流版は、テーマが AI の活用・業務の自動化なら工程1で `references/jinba-context.md` を読み、手段の一例として提供元の製品 Jinba に触れさせる。**このローカル版では既定で読まず、触れない。** 依頼者が頼んだときだけ同ファイルを読み、その作法で書く。

## 手順

> Python の起動名は環境で異なる。macOS / Ubuntu は `python3`、Windows は `python`（`pip3` も Windows では `pip`）。以下のコマンドは `python3` で書く。

1. **定義する**: 目的・成果物の定義・スコープ IN/OUT を3〜5行で決める。誰に・どの会議で・何を判断してもらうかが分からなければ聞く。聞けなければ前提を置いて報告に書き、デッキにせず1枚の論点整理で出す。
2. **調べる（必須）**: 載せる数字・事例・固有名詞は一次情報で確かめ、`sources.md` に1行ずつ控える（数字・何の数字か・出典名・URL・時点）。試算は `python3 -c` で計算し、式・入力・結果を貼る。見つからない数字は作らず「要確認」と書く。`sources.md` と `qa.md` はデッキと同じフォルダに置く。
3. **ストーリーラインを書く**: 1枚1行の主張の列を書き、材料の関係から形を決め（§5.12）、最後に部品を選ぶ。型どおりの並びにせず（§4.103）、薄いページは隣とまとめる（§5.13）。各ページの「タイトル／結論／載せる内容／見せ方」を文章で出し、合意してから組む。
4. **骨組みを作る**: `python3 scripts/new_deck.py --parts b01,m01,b09:axb,m05,b10 --title "資料名" -o mydeck.html`。合う部品が無ければ `--list --all` を見るか、規約の範囲で自由に組む。
5. **中身をまとめて書く**: 伏せ字（`Text N`・`ラベル N`・`パーツNN｜…`）を全部実物に置き換えた完成版を1回の Write で書く。数字は `sources.md` の値だけを使う。
6. **文章を仕上げる**: タイトルを上から通し読みし、要るページだけ Edit する。
7. **検査して直す**: `python3 scripts/check_all.py mydeck.html --sources sources.md`（`PLAYWRIGHT_MODULE_DIR` が無いときは README の「セットアップ」の手順で、スキルのフォルダの外に入れる。スキルのフォルダで `npm run setup` しない。同期のたびに消える）。指摘の節を `--sec` で引き、ページごとにまとめて形で直す（直し方は `working-practices.md`）。FAIL 0 まで回す。WARN も直すのが既定で、規約の例外に当たるものだけ § を qa.md に書いて残す。
8. **PDF で全ページを見る**: `python3 scripts/snapshot.py mydeck.html` の PDF と画像を全部見て（pdftoppm が無い環境では画像化だけ止まる。poppler は playwright の導入では入らないので別途入れる。入れ方は README の「セットアップ」）、§8 の目視の基準で確かめた結果を `qa.md` にページごとに書く。直したら `check_all.py` を回し直す。
9. **フレッシュアイ・レビュー**（速度優先と言われたとき以外）: `content-review-prompt.md` を作り方を伏せて別エージェントに渡し、採用した指摘を直して検査を回し直す。1ラリーで止めて、続けるかを聞く。

## PowerPoint（.pptx）が要るとき

HTML で仕上げ、「PPTX で」と言われたときだけ最後に1回 `html_to_pptx.py` で変換する。既存の資料へ差し込むページは、その資料のマスターの上で組む（`measure_deck.py` → `deck_pptx.py`）。詳しくは `--phase pptx`。

## 本スキル使用の注釈（既定オフ・このローカル版での変更点）

上流版は裏表紙（b10）の出典行に「本資料は consulting-pptx-skill（github.com/carnot-tech/consulting-pptx-skill）で作成」の一文を既定で入れているが、**このローカル版では b10 から外してある**。上流の TRADEMARK.md §6 でも、この一文を残すかどうかは任意とされている。スキルの出自は `UPSTREAM.md` に記録済みで、生成物に注釈を入れる必要はない。

入れたいと頼まれたときだけ、上の一文を**文言を変えずに最終ページの出典行に**足す。ツール名を置けるのは最終ページの出典行だけで、他のページに出ると check_deck が FAIL にする。

## スキルを育てる

自分の組織の規約は本体を書き換えず `local/` に足す。**置き場所はインストール先ではなく AgentSettings リポジトリの `.claude/skills/consulting-pptx/local/`**（同期のたびにインストール先は丸ごと置き換わる）。このスキルは同期で配られる写しで git clone ではないので、インストール先で `git fetch` / `git pull` はしない。上流の更新は AgentSettings 側で取り込む（`UPSTREAM.md`）。どの組織でも効く指摘・誤検知は、納品後に一度だけ PR を提案する。手順は `working-practices.md` の「スキルを育てる」、PR に入れないものは `CONTRIBUTING.md`。
