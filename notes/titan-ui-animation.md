# Titan と『学園アイドルマスター』のUI演出 — 調査メモ

調査日: 2026-12-01
※ この環境からは gamemakers.jp / gamebiz.jp 等の本文を直接開けないため、
  Web検索結果の抜粋と講演資料の要約をもとにまとめている。未確認の点は明記した。

## 1. 『学マス』UI演出の講演（CEDEC+KYUSHU 2026）

- 日時・場所: 2026-11-14 / 九州産業大学（福岡）
- 登壇: QualiArts 筒井豊（UI/UXデザイナー）、横田直輝（クライアントエンジニア）
- 講演名: 「"学マスらしさ"を動きでつくる！『学園アイドルマスター』UI演出の設計思想とH.I.F制作事例」
- アーカイブ配信: 2026-11-18 〜 12-02 23:59（予定）

### UIの考え方（デザインコンセプトは3つ。確認できたのは2つ）
1. **アイドルを近くに感じさせる**
   - アイドルの手前に重なるUIの面をできるだけ減らす
   - 例: 背景色を拾う、すりガラスのような半透明の「グラス表現」
2. **テンポ重視**
   - 何度も繰り返し遊ぶ前提なので、各所でタップスキップできる
   - 例: プロデュース最後のメモリー生成は、通しで約30秒 → スキップで5〜6秒

### 制作の流れ
1. 仕様書とデザイン画面を確認し、実装項目をスプレッドシートに一覧化
2. 必要に応じて「Vコン」（動画の完成イメージ）で方向性をすり合わせ
3. 実機で動かしながら調整
4. バージョンごとの「おさわり会」で、全部署のメンバーが実際に触って確認

- 体制: エンジニアが Prefab と Timeline を先に用意し、デザイナーがすぐ制作に入れるようにしている
- H.I.F（プロデュースシナリオ）: 開幕演出と「スター性」獲得演出の事例が紹介された（詳細は未確認）

## 2. Titan（QualiArts 内製のUIアニメーションツール）

### 概要
- Unity の Timeline を拡張し、UIのTweenアニメーションを作るツール
- 名前の由来: **Ti**meline **T**ween **An**imation
- QualiArts の社内向けUnityパッケージ。社外には非公開。複数タイトルで利用中

### 作った理由
- 以前は「デザイナーが動きを考え、エンジニアがコードで組み込む」形で、伝言ゲームとやり取りの手間が大きかった
- 目標: デザイナー自身がUnity上で動きを作れるワークフロー
- 狙い: After Effects / ProtoPie のような使い心地 ＋ コード実装並みの自由度・拡張性
- Timeline を土台にした理由: ドラッグ&ドロップ編集やショートカット複製などが標準であり、要件の多くを最初から満たしていた

### 特徴（IDOLY PRIDE 講演資料より）
- その場ですぐプレビューできる
- 実行中にアニメーションを動的に変えられる
- 作った動きを再利用できる

### その後の改良（技術ブログ・Qiitaより）
- Hierarchy ウィンドウを拡張し、Timeline が操作しているオブジェクトを見やすく表示
- 独自 Marker が増えて見分けにくい問題を表示改善
- Clip 単位のミュート（Unity標準は Track 単位のみ）を独自実装
- 演出用プレハブを一覧表示・生成できる専用ウィンドウ
- 基盤開発者・各プロジェクト・デザイナーで定例を行い、利用者の要望を反映

### 歴史
- 2023: 『IDOLY PRIDE』で利用（「もし恋」の演出は事情によりエンジニアが実装）。ベクターUI（uGUIでベクター図形を描く社内基盤）と併用
- 2023-08: CEDEC 2023 で発表（田村和範・礒見信司・横田直輝）
- 2026-11: 『学園アイドルマスター』のUI演出も主に Titan で実装と紹介

### 未確認
- CEDEC 2023 記事見出しの「内製ツールに求められた5つの要件」の具体的な中身

## 出典
- ゲームメーカーズ: 学マスUI演出【CEDEC+KYUSHU 2026】 https://gamemakers.jp/article/2026_11_20_151270/
- gamebiz: 「学マスらしさ」を動きでつくる https://gamebiz.jp/news/435698
- 電ファミニコゲーマー: 学マス開発陣が明かすUIやガシャ演出のこだわり https://news.denfaminicogamer.jp/kikakuthetower/261124c
- CEDEC+KYUSHU 2026 セッション https://cedec-kyushu.jp/2026/session.html
- ゲームメーカーズ: AEの操作感でUIアニメーションが作れるUnity用ツール【CEDEC2023】 https://gamemakers.jp/article/2023_09_06_48727/
- CEDEC 2023 セッションページ https://cedec.cesa.or.jp/2023/session/detail/s64143446cca98.html
- Speaker Deck: 理想的なUIアニメーション開発フロー https://speakerdeck.com/qualiarts/enziniatokurieitadezuo-ru-mobairugemukai-fa-niokeruli-xiang-de-nauianimesiyonkai-fa-huro
- QualiArts技術ブログ: CEDEC 2023に登壇しました https://technote.qualiarts.jp/article/59/
- QualiArts技術ブログ: ツール改修事例 https://technote.qualiarts.jp/article/90/
- Qiita: ツール改修事例 その２ https://qiita.com/albatrus/items/94a4f3c7a2739902273b
- Qiita: UnityでUIアニメーションを作成する(Titan) https://qiita.com/SDDev0228/items/20213d736eecd3407080
- Speaker Deck: TitanとベクターUIを使ったIDOLY PRIDEのUIアニメーション https://speakerdeck.com/qualiarts/zi-zuo-turutitanto-bekutauiwoshi-tuta-idoly-prideno-uianimesiyonnoshi-zhuang
