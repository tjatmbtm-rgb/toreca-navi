# トレカ買取ナビ — ポケカ・ワンピース・ヴァイス統合プロトタイプ

「ポケカ」「ワンピースカード」「ヴァイスシュヴァルツ」の買取・販売価格を、
**大須・沖縄・北海道・ネット**の横断で比較する1ファイル完結のWebアプリ（試作）です。

- 本体：`index.html`（HTML/CSS/JS を1ファイルに内包。外部CDN・外部フォントなし。カード画像のみ `images/` に同梱）
- 想定画面幅：320〜540px（スマホ縦）。PCでは中央に最大540pxで表示
- 開き方：`index.html` をブラウザで開く（JavaScript / localStorage を使用）
- 公開：GitHub Pages のルートに置くだけで動きます（ビルド不要）

## ファイル

| ファイル | 内容 |
| --- | --- |
| `index.html` | 成果物。データ・CSS・JSをすべて内包した単一ファイル |
| `ogp.png` | OGP / Twitter Card 用画像（1200×630） |
| `ogp.html` | `ogp.png` の生成元（Playwrightでスクリーンショット） |
| `x-post-templates.md` | X投稿の下書き3本とリンク配置の指針 |
| `template.html` | `index.html` のテンプレート（`/*__DATA__*/null` を差し込む） |
| `build.py` | `source/*.json` と `template.html` から `index.html` を生成 |
| `tools/snkrdunk.py` | SNKRDUNK の最安販売価格を取得・照合（`--fetch` / `--pick`） |
| `tools/apply_snkrdunk.py` | 照合結果を `source/*.json` の `sells` に反映 |
| `source/onepiece.json` | ワンピースの店舗・カード・BOX・お知らせ |
| `source/pokeca.json` | ポケカの店舗・カード・BOX・お知らせ |
| `images/` | カード画像（240px幅JPEG・全1,464枚） |
| `source/weiss.json` | 既存 `work/weiss-site` から抽出した検証済みデータ |
| `data.json` | ビルド時に出力される統合データ（確認用） |
| `preview-*.png` | 390×844 / 320×700 の確認スクリーンショット |

再ビルド：

```bash
cd work/toreca-navi
python3 build.py      # index.html を再生成
```

## できること

- **トレカ切り替え**：ヘッダー右上の「トレカ切り替え」→「トレカをえらぶ」で
  ポケカ / ワンピース / ヴァイスを切り替え。テーマ色・店舗・カード・最新弾・BOX・
  お知らせが一括で変わります。選択は `localStorage` に保存。
- **URLハッシュ**：`#pokeca` / `#onepiece` / `#weiss`。サブ画面は
  `#pokeca/search`、`#weiss/stores` のようにハッシュだけで遷移（履歴・再読み込み対応）。
- **エリア絞り込み**：すべて / 大須 / 沖縄 / 北海道 / ネット（店舗数バッジ付き）。
  タイトルごとに前回のエリアを記憶。
- **価格帯絞り込み**：すべての価格 / 〜5万円 / 〜10万円 / 〜50万円 / 〜100万円 / 💎100万〜。
  ランキング・検索結果に反映。
- **検索**：カード名・型番・収録弾・レアリティ・タグで検索。新弾 / 高額 / PSA10 /
  マスボ / レトロ（ワンピはSP・パラ、ヴァイスはサイン・AGR）の絞り込み。
- **カード詳細**：店舗別の買取価格（確認日つき）、販売価格、PSA10相場、参考相場、
  出典メモ。エリアで価格がない場合は「—」とし、全エリアの参考値を別表示。
- **お気に入り**：タイトル別に `localStorage` 保存。価格は全エリアの最高買取を表示。
- **見積もり**：売る枚数を増減し、店舗ごとの買取合計と「カードごとに一番高い店で売る」
  合計を比較。1店にまとめる場合との差、カバー枚数も表示。エリア切替可。
- **店舗一覧 / 店舗詳細**：住所・営業時間・電話・タグ・メモ・店舗X/サイト、
  「この店の価格」一覧。
- **BOX買取・相場 / PSA10 / 差がある順 / サヤ取り / 最低保証**：
  クイックメニューから一覧へ。BOXは詳細で店舗別買取を表示。
- **カード画像**：一覧・ランキング・カード詳細にサムネイルを表示。読み込み失敗時はレアリティの枠に自動で切り替わります。
- **価格差**：同じカードの店舗間最高値−最安値をランキング。
- **サヤ取り**：販売価格で買って買取価格で売る想定の差益（送料・手数料前）。
  日付の古い価格も含むため、詳細画面の確認日を必ず確認。
- **免責表示**：ヒーロー下とフッターに常時表示。

## 収録データ（2026/12/1時点で確認できたもののみ）

| タイトル | 店舗 | カード | BOX | 大須 / 沖縄 / 北海道 / ネット |
| --- | ---: | ---: | ---: | --- |
| ポケカ | 48 | 326 | 43 | 14 / 7 / 6 / 21 |
| ワンピース | 39 | 428 | 15 | 17 / 5 / 3 / 14 |
| ヴァイス | 34 | 723 | 14 | 13 / 6 / 6 / 9 |

合計 **1,477枚**（2026/12/1 確認）。型番・カード名は各ゲームの公式カードリストと
突き合わせ、価格は各店の公開買取表（PRICE BASE・フルコンプONLINE・トレトク・おたちゅう。）の
実額のみを掲載しています。

- **ポケカ**：M7 ハドウシーカー、M6 ストームエメラルダ、M6a 30th CELEBRATION、
  M2 インフェルノX、SV2a 151、S8b VSTARユニバース、S12a・SM12a ほか旧裏・ADV/PCGの高額カードまで
  18弾・326枚。大須はトレカキャンプ・ワンリズ・トレチャン・GIRAFULL・トレプラ・NextPro・
  ホビステ・Bee・トレカリミテッド・カードラボ名古屋・竜星の嵐・買取エキスポ・買取サムライ。
- **ワンピース**：OP-18 神の支配、OP-17 世界最強の戦士、OP-16 決戦の刻ほか
  OP01〜OP18・EB・PRB・STの22弾・428枚。パラレル／コミパラ／SPは公式カードリストの
  別画像（`_p1`）と対応づけて掲載。
- **ヴァイス**：Persona 30th Anniversary、NIKKE Vol.2、フリーレン Vol.2、推しの子 Vol.3、
  Re:ゼロ Vol.4、GBF ほか26タイトル・723枚。チェーン共通価格は各店に反映。
- **BOX買取**：ポケカ43BOX（M7〜旧弾まで）を、買取エキスポ（@kaitoriexpo）・
  買取サムライ（@kaitori_samurai）・アムタフ（@AMTAF_SHOP）の11/30投稿分も含めて比較。
  シュリンク有無・送料条件・サーチ痕跡の扱いを店舗メモに記載。

### SNKRDUNK（スニダン）の販売価格 — 2026/12/1 追加

- **SNKRDUNK**（`https://snkrdunk.com/`・公式X [@snkrdunk_jp](https://x.com/snkrdunk_jp)）を
  ネット店舗として追加しました。カード詳細の「販売価格」表と BOX詳細の「販売価格」表に、
  **その商品のいちばん安い出品（最安販売価格）** を確認日つき・商品名つき・商品ページへのリンクつきで表示します。
- 取得は `tools/snkrdunk.py`（検索 → 型番・カード名・収録弾・レアリティが一致する商品だけ採用 →
  商品ページの `lowPrice` と一致したものだけ採用）。型番の後ろの仕様（`SEC` / `SP` / `EX` など）や
  収録弾が食い違う商品は採用しません。**買取価格の1/10未満しかない出品は別仕様とみなして載せません。**
- 買取価格（offers）とは別枠です。**SNKRDUNKは買取を行っていない**ため、買取比較・見積もりの計算には入れていません
  （サヤ取りの「販売側」には入ります）。
- 件数（2026/12/1 取得）：カード **127枚**（ポケカ81・ヴァイス41・ワンピース5）、BOX **62種**（ポケカ42・ワンピース12・ヴァイス8）。
- 再取得：`python3 tools/snkrdunk.py --fetch`（検索結果を `.xverify/snkd-cache.json` に保存）→
  `python3 tools/snkrdunk.py --pick`（照合）→ `python3 tools/apply_snkrdunk.py 12/01`（`source/*.json` に反映）→ `python3 build.py`。

### 主な出典

- カード名・型番・レアリティ・画像：ポケモンカード公式カード検索（pokemon-card.com）、
  ONE PIECEカードゲーム公式カードリスト（onepiece-cardgame.com）、
  ヴァイスシュヴァルツ公式カードリスト（ws-tcg.com）、PRICE BASE 買取目安表（11/30）。

- 価格（1次情報）：PRICE BASE情報局の当たりカード買取表（11/30取得）、
  フルコンプONLINE SHOP 買取リスト（11/30更新）、トレトク 買取価格表（11/30確認）、
  おたちゅう。秋葉原5号店 買取表（GBF・10/20更新）。
- ポケカ：カード価格ナビ（card-value.jp）、トレカの地図、pokeso、買取北斎、
  トレカ買取レーダー、各店公式X（@Torecacamp_buy、@wonderliz_2nd / @wonderliz_tcg、
  @champion_nagoya、@GIRAFULL_nagoya、@torecalimited、@kaitoriexpo、@kaitori_samurai、
  @AMTAF_SHOP）、全国トレカマップ（BOOKOFF 那覇与儀店・カードラボ札幌店）。
- ワンピース：カード価格ナビ、altema、トレトク、各店公式X など
  `work/onepiece-site/README.md` 記載の出典。
- ヴァイス：ヴァイス相場ナビ、PRICE BASE、トレトク、おたちゅう。、
  各店公式X など `work/weiss-site/README.md` 記載の出典。
- SNKRDUNK：`https://snkrdunk.com/` の商品検索（12/01取得）。価格は各商品の最安販売価格（`AggregateOffer.lowPrice`）。
- OGP画像：本リポジトリの `ogp.html` を Playwright で 1200×630 に描画。

## データの扱い（重要）

- 価格は「確認できたものだけ」を掲載。未確認の店舗×カードは表示せず、
  カード詳細では「価格を確認できていません（—）」と件数を表示します。
- 各価格に確認日（例：11/30）を付けています。9月・10月時点の価格も含まれます。
- カード名・型番・収録弾・レアリティは、各ゲームの公式カードリスト／PRICE BASE 買取目安表（11/30）と突き合わせて総点検済み（2026/11/30）。
- カード画像は公式カードリストの画像を240px幅JPEG（品質75）にして同梱。全1,464枚を取得し、
  公式画像がないカード（RGBミュウ、旧裏・ADVの一部など13枚）だけレアリティの枠で表示します。
- 一覧・ランキング・検索の `<img>` はすべて `loading="lazy"` で、初期表示では画面内の十数枚しか読み込みません。
- チェーン共通の買取表は、同じチェーンの各店に同じ価格を反映しています
  （カード詳細では「チェーン共通」と表示）。
- PSA10は鑑定品の取引相場・参考価格で、店頭買取価格ではありません。
- BOXは未開封・シュリンク付き前提。ヴァイスのBOXは販売相場です。
- サヤ取りは「販売価格で買う→買取価格で売る」の単純差（送料・手数料前）。
  在庫・状態・買取上限で成立しない場合があります。SNKRDUNKの販売価格は1点ものの出品も含むため、
  大きい差が出たときは売り先の買取表の更新日と在庫を必ず確認してください。
- SNKRDUNKの価格は「その商品の最安出品」で、買取価格ではありません。
- 価格は日々変動します。売買前に各店の最新表・店頭査定を確認してください。

## 検証

Playwright（Chromium）で以下を確認済みです。

- **390×844 / 320×700**：ポケカ / ワンピース / ヴァイス（326・428・723枚）のホーム。
  初期表示のDOMは約660ノード、`load` 0.12秒、検索（146件ヒット）0.8秒。
- 320pxでも横スクロール（意図しないoverflow）なし。
- **全サブ画面**（search / stores / favs / estimate / box / psa / gap / saya / guarantee）を
  390px・320pxで巡回し、`documentElement.scrollWidth` がビューポートを超えないこと。
- 320pxでカード詳細・店舗詳細・切り替えモーダルの横スクロールがないこと。
- **JS/コンソールエラー 0件**（`pageerror` / `console.error`）。
- 切り替え：`#pokeca` → `#onepiece` → `#weiss`、テーマ色・店舗数・タイトルが変わること。
  直接 `#onepiece` / `#weiss` を開いても復元。
- エリア：大須 / 沖縄 / 北海道 / ネットの店舗数・価格件数が変わること。
- 価格帯：〜5万円 / 100万〜 で結果の価格が条件内であること。
- 検索：型番・カード名、最新弾チップ、絞り込み解除。
- カード詳細：店舗別価格・確認日・販売価格・PSA10、エリアで未確認時の表示。
- お気に入り：追加→リロード後も保持、バッジ表示。
- 見積もり：3枚追加、店舗別合計、1店まとめとの差、エリア切替、クリア。
- 店舗詳細：住所・電話・店舗リンク・「この店の価格」。
- OGP画像 `./ogp.png` が 200 で取得できること。
- **カード画像**：1,477枚のうち1,464枚がファイルとして存在し `naturalWidth > 0` で表示されること（13枚は画像なし＝レアリティ枠のフォールバック）。
- 画像の読み込みに失敗した場合は `onerror` で枠表示に切り替わり、壊れた画像アイコンは出ないこと。
- 内部リンクはハッシュのみ。外部リンクは店舗詳細内の `http(s)` のみ（`rel="noopener"`）。

## GitHub Pages 公開

`index.html` は静的ファイルなので、そのまま配信できます。

```bash
cd work/toreca-navi
git init
git add .
git commit -m "Add 3-title trading card price nav prototype"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/toreca-navi.git
git push -u origin main
```

GitHub のリポジトリ → Settings → Pages →
**Deploy from a branch** → Branch: `main` / Folder: `/ (root)` → Save。

公開URL：`https://<ユーザー名>.github.io/toreca-navi/`

`gh` を使う場合：

```bash
gh repo create toreca-navi --public --source=. --remote=origin --push
gh api -X POST repos/<ユーザー名>/toreca-navi/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

### OGP画像の注意

`index.html` の `og:image` / `twitter:image` は指示どおり `./ogp.png` を指しています。
Xのカード表示を確実にしたい場合は、公開後に絶対URLへ差し替えてください。

```
https://<ユーザー名>.github.io/toreca-navi/ogp.png
```

## プレビュー

※ `preview-*.png` はカード画像を追加する前のビルドのものです（レイアウト確認用）。

| 画像 | 内容 |
| --- | --- |
| `preview-pokeca.png` | ポケカ ホーム（すべて） |
| `preview-switcher.png` | 「トレカをえらぶ」モーダル |
| `preview-onepiece.png` | ワンピース ホーム（切り替え後） |
| `preview-weiss.png` | ヴァイス ホーム（切り替え後） |
| `preview-pokeca-osu.png` | ポケカ 大須エリア |
| `preview-onepiece-okinawa.png` | 価格未確認エリアの表示（ワンピース沖縄） |
| `preview-detail.png` | カード詳細（リザードンex SAR 201/165） |
| `preview-detail-osu-empty.png` | 大須で未確認時のカード詳細 |
| `preview-store.png` | 店舗詳細（Wonder Liz 大須2号店） |
| `preview-estimate.png` | 見積もり（3枚・全エリア） |
| `preview-estimate-osu.png` | 見積もり（大須）と全エリア切替 |
| `preview-favs.png` | お気に入り |
| `preview-box.png` | BOX詳細 |
| `preview-saya-onepiece.png` | サヤ取り候補（ワンピース） |
| `preview-home-full.png` | ポケカ ホーム全体 |
| `preview-320-pokeca.png` | 320px 表示 |
| `preview-switcher-320.png` | 320px 切り替えモーダル |
| `preview-detail-320.png` | 320px カード詳細 |
| `preview-store-320.png` | 320px 店舗詳細 |
| `ogp.png` | OGP / Twitter Card 1200×630 |

## 既知の制限（試作）

- 沖縄・北海道は店舗情報と、チェーン共通価格・一部店舗の参考買取表のみ。
  地元店のカード単価は未確認のものが多く、`—` になります。
- 大須の店舗Xが画像のみの買取表の場合、数値は未取得です
  （トレカキャンプ・ワンリズ・トレチャンのテキスト表は反映済み）。
- PSA10の店舗別買取価格は未収録（相場のみ）。
- カード画像は公式カードリストのプレビュー画像のため、一部に「SAMPLE」の表記が入ります。
- 画像を用意できていないカードが13枚（30thのRGBミュウ3色、S4 114/100、S6a 095/069・089/069、S8a 001/025、SV2a 025/165、旧裏・ADVの5枚）。
- 自動更新・店舗Xの日次取得は未実装。次段階で定期取得を想定。
- サヤ取りは日付の古い販売価格を含みます。詳細画面の確認日を確認してください。
