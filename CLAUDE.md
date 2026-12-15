# tensyokudodesyo - Claude Code Context

## サイト概要

**転職どうでしょう** (`tensyokudodesyo.com`) - 地域密着型の転職支援サービスサイト

- **運営形態**: 法人運営
- **公開URL**: https://www.tensyokudodesyo.com（canonical URLは `www` 付きに統一）
- **ホスティング**: AWS
- **CMS**: Movable Type 9.0.5（詳細ページ・JSONデータの自動生成に使用）
- **フロントエンド**: バニラHTML/CSS/JS（フレームワーク不使用の静的サイト）
- **展開方針**: 47都道府県すべて公開済（2026-08）。製造業に特化したコピー・写真（2026-09 デザイン v2）

### サイトの特徴
- 写真ヒーロー＋検索パネル（勤務地→都道府県ページ）と都道府県一覧から求人を探す UI（2026-09 v2。旧・日本地図UIは廃止）
- 転職者インタビュー・企業インタビュー・転職ノウハウの3種コンテンツ
- 転職相談フォーム（/contact/）への導線（CTA）がサイト全体に配置
- `prefectures.json` の `active` フラグで都道府県の公開状態を制御

---

## プロジェクト構造

```
tensyokudodesyo/
├── public_html/                    # Webサイト公開ディレクトリ
│   ├── index.html                  # トップページ（日本地図MV）
│   ├── privacy.html                # 個人情報の取り扱いページ
│   ├── assets/                     # 静的アセット
│   │   ├── japan-map.svg           # 日本地図SVG（Geolonia製）
│   │   ├── logo.webp               # サービスロゴ
│   │   ├── LINE_Brand_icon.png     # LINEアイコン
│   │   └── ogp.png                 # OGP画像
│   ├── css/
│   │   ├── style.css               # メインスタイル
│   │   ├── japan-map.css           # 日本地図専用スタイル
│   │   └── article-detail.css      # 記事詳細ページスタイル
│   ├── js/
│   │   ├── main.js                 # メインJS（ページ初期化・フォーム・アニメーション）
│   │   ├── japan-map.js            # 日本地図インタラクション
│   │   ├── prefecture-page.js      # 都道府県ページ制御（検索・フィルタ・ページネーション）
│   │   ├── categories.js           # カテゴリ管理（CategoryManagerシングルトン）
│   │   ├── includes.js             # ヘッダー/フッター動的読込
│   │   ├── article-toc.js          # 記事目次生成（H2/H3階層対応）
│   │   └── related-articles.js     # 関連記事動的表示（コンテンツ横断リンク）
│   ├── data/
│   │   ├── prefectures.json        # 都道府県マスター（47都道府県、active管理）
│   │   ├── jobs.json               # 全求人データ（詳細情報付き・12件）
│   │   ├── interviews.json         # 転職者インタビュー（6件）
│   │   ├── companies.json          # 企業インタビュー（4件）
│   │   ├── knowhow.json            # 転職ノウハウ記事・パイプライン生成分
│   │   ├── knowhow-mt.json         # 転職ノウハウ記事・MT生成分
│   │   ├── categories/             # カテゴリマスター
│   │   │   ├── interview-categories.json  # 職種カテゴリ (oc01-oc11)
│   │   │   ├── company-industries.json    # 業界カテゴリ (in01-in09)
│   │   │   ├── knowhow-categories.json    # ノウハウカテゴリ (kh01-kh05)
│   │   │   └── job-conditions.json        # 勤務条件タグ (pu01-pu11)
│   │   ├── jobs/                   # 都道府県別求人（軽量リスト形式）
│   │   │   ├── shiga.json          # 滋賀県求人（7件）
│   │   │   └── shizuoka.json       # 静岡県求人（13件）
│   │   ├── interviews/             # 都道府県別インタビュー
│   │   └── companies/              # 都道府県別企業
│   ├── includes/
│   │   ├── header.html             # 共通ヘッダー
│   │   └── footer.html             # 共通フッター
│   ├── interviews/                 # 転職者インタビュー
│   │   ├── index.html              # 一覧ページ
│   │   └── detail/{id}.html        # 詳細ページ
│   ├── companies/                  # 企業インタビュー
│   │   ├── index.html
│   │   └── detail/{id}.html
│   ├── knowhow/                    # 転職ノウハウ
│   │   ├── index.html
│   │   └── detail/{id}.html
│   ├── {prefecture}/               # 都道府県ページ（shiga/, shizuoka/）
│   │   ├── index.html              # 求人一覧
│   │   └── jobs/job-{id}.html      # 求人詳細
│   ├── robots.txt
│   ├── sitemap.xml
│   └── serve.json
├── gas/
│   └── csv-transform.gs            # 求人CSV整形GASスクリプト
├── mt-template/                    # Movable Type テンプレート群（約25ファイル）
├── docs/
│   └── detail-page-specification.md # MT詳細ページ仕様書
├── .claude/                        # Claude Code設定
│   ├── agents/                     # 6エージェント定義
│   ├── commands/                   # 13カスタムスラッシュコマンド
│   ├── hooks/                      # フック設定
│   └── mcp-servers/                # 4 MCPサーバー実装
├── .github/
│   └── ISSUE_TEMPLATE/             # Issueテンプレート
├── scripts/
│   └── convert-ogp.mjs             # OGP画像変換（puppeteer使用）
├── CLAUDE.md                       # このファイル
├── SPECIFICATION.md                # サイト仕様書（詳細）
└── package.json                    # devDependencies: puppeteer, sharp, @google/generative-ai
```

---

## URL構造

| パス | ページ | データソース |
|------|--------|------------|
| `/` | トップページ（日本地図MV） | `interviews.json`, `companies.json` |
| `/interviews/` | 転職者インタビュー一覧 | `interviews.json` |
| `/interviews/detail/{id}.html` | インタビュー詳細 | MT生成 |
| `/companies/` | 企業インタビュー一覧（Q&A編集記事） | `companies.json` |
| `/companies/detail/{id}.html` | 企業インタビュー詳細 | MT生成 |
| `/clients/` | 会社紹介一覧（クライアント企業プロファイル） | `clients.json` |
| `/clients/detail/{companyKey}.html` | 会社紹介詳細（その会社の求人一覧連携） | `clients.json` + `jobs.json` |
| `/knowhow/` | 転職ノウハウ一覧 | `knowhow.json` |
| `/knowhow/detail/{id}.html` | ノウハウ詳細 | MT生成 |
| `/contact/` | 転職相談フォーム | 静的（Lambda + Lark Base + SES連携） |
| `/terms.html` | 利用規約 | 静的 |
| `/privacy.html` | 個人情報の取り扱い | 静的 |
| `/{prefecture}/` | 都道府県求人一覧 | `data/jobs/{prefecture}.json` |
| `/{prefecture}/jobs/job-{id}.html` | 求人詳細 | 静的HTML |

ナビゲーション4項目: 転職先を探す(`/`) / 転職インタビュー(`/interviews/`) / 企業インタビュー(`/companies/`) / 転職ノウハウ(`/knowhow/`)

ヘッダーCTA: **「求職者様はこちら」**(→ `/contact/`) と **「企業様はこちら」**(→ Lark Base 公開フォーム) のピル型ボタン2つ。

旧 LINE 相談 (`https://lin.ee/xZ1Tksm`) は2026-05-08 に**全廃**し、`/contact/` フォーム経由に統一。

---

## 現在の公開状態

**47都道府県すべて active**（2026-08 に全国展開済。本番 `prefectures.json` は MT 生成）。求人数は本番 `data/jobs-summary.json` を参照（2026-09-15 時点 約17,000件。大阪1,447件・神奈川1,633件・愛知1,443件・埼玉1,373件）。

新しい都道府県を追加する場合（MT で子ブログ作成後）:
1. 子ブログの「トップページ」index テンプレートに `mt-template/prefecture-page.mtml` を設定（先頭の SetVar 2行をブログに合わせる。`scripts/redesign-v2/mt-apply-v2.sh` が全ブログ一括で行う）
2. 子ブログに `jobs-child-json.mtml`（出力 `../data/jobs/{id}.json`）を設定
3. `scripts/deploy.sh` の `PREFECTURE_DIRS` に id を追加

---

## データ構造

### 求人JSON (`jobs.json` / `data/jobs/{prefecture}.json`)

```json
{
  "id": 1,
  "title": "【営業職】法人営業/未経験歓迎",
  "postDate": "2026-01-10",
  "company": "株式会社テクノソリューション",
  "prefecture": "滋賀県",
  "city": "大津市",
  "salary": "年収350万〜500万円",
  "conditions": "未経験歓迎,土日祝休み,研修充実",
  "category": "sales",
  "keywords": "営業,法人営業,BtoB",
  "detailUrl": "shiga/jobs/job-000001.html",
  "detail": { "description", "requirements", "location", "workHours", "employmentType", "salaryDetail", "bonus", "benefits", "holidays", "companyAddress", "established", "representative", "employees", "businessContent", "selectionProcess", "applicationMethod" }
}
```

**注意（2026-09 schema 2）**: 本番の `data/jobs/{prefecture}.json` は MT 生成の**一覧用軽量版**（`"schema": 2`、上記から `detail` を除き `"tags": "mikeiken,donichi,"`（MT 側で判定したこだわり条件 ID のカンマ区切り）を追加。大阪 1,447 件で gzip 75KB）。キーワード検索用の本文抜粋は `data/jobs/{prefecture}.kw.json`（`{"<id>": "仕事内容300字 求める人材150字"}`）に分離し、`prefecture-page.js` がキーワード入力時にだけ取得する。ローカルの `data/jobs/*.json` は旧 schema 1 のサンプル（`prefecture-page.js` は両方に対応）。`jobs.json`（グローバル）は旧サンプルで未使用。

### カテゴリマスター

| ファイル | プレフィックス | 件数 | 用途 |
|---------|-------------|------|------|
| `interview-categories.json` | `oc01`〜`oc11` | 11 | 職種カテゴリ |
| `company-industries.json` | `in01`〜`in09` | 9 | 業界カテゴリ |
| `knowhow-categories.json` | `kh01`〜`kh05` | 5 | ノウハウカテゴリ |
| `job-conditions.json` | `pu01`〜`pu11` | 11 | 勤務条件タグ |

カテゴリの追加はJSONファイルの編集のみで対応可能（コード変更不要）。

**⚠️ `company-industries.json` は本番MT生成**: MTテンプレート `mt-template/company-industries.mtml`（カテゴリセット「企業業界」）が出力するため、**SCPデプロイ禁止・ローカル編集は本番に反映されない**。本番の実ラベル: in01金融・保険 / in02建設・不動産 / in03コンサルティング / in04メーカー・商社 / in05流通・小売・サービス / in06メディカル / in07マスコミ・エンタメ / in08運輸・物流 / in09その他（「IT・通信」は存在しない）。業界割当時は必ず本番 `https://www.tensyokudodesyo.com/data/categories/company-industries.json` を確認すること。

**マスターに無い業界を表示したい場合**: `clients.json` の `industry` に生ラベル文字列（例: `"IT・通信"`）を直接入れてよい。`CategoryManager.normalizeToName` はID形式（in\d{2}等）以外の値をそのまま返すため、カード・関連表示にそのラベルが表示される。ただし一覧の業界フィルタのプルダウンには出ない（「すべて」でのみ表示）。Sei San Sei がこの方式。

---

## 日本地図（Japan Map）実装詳細

### ファイル構成
| ファイル | 説明 |
|---------|------|
| `public_html/assets/japan-map.svg` | Geolonia製SVG地図。各都道府県は`<g data-prefecture="tokyo">`形式 |
| `public_html/js/japan-map.js` | インタラクションロジック（538行） |
| `public_html/css/japan-map.css` | スタイル定義（640行） |
| `public_html/data/prefectures.json` | 都道府県マスター。`active`フラグで公開状態制御 |

### エリア（9地域）とカラーコード
```javascript
regionIdMap = {
    '北海道': 'hokkaido',  // #a8d8ea 水色
    '東北': 'tohoku',      // #d4b8e0 薄紫
    '関東': 'kanto',       // #ffd4a8 薄オレンジ
    '中部': 'chubu',       // #c8e6d0 薄緑（静岡県）
    '近畿': 'kinki',       // #f5c4c4 薄ピンク（滋賀県）
    '中国': 'chugoku',     // #f5f0a8 薄黄
    '四国': 'shikoku',     // #a8f0e8 薄シアン
    '九州': 'kyushu',      // #f5a8d4 薄ピンク
    '沖縄': 'okinawa'      // #a8e8f5 薄水色
}
// 非活性エリア: #d0d0d0（グレー）
```

### 状態管理
- `prefectures.json`の`active: true/false`で都道府県の公開状態を管理
- `activeRegions` (Set) でエリア単位の活性状態を追跡
- **活性エリア**: 1つでも`active: true`の都道府県があるエリア → カラー表示
- **非活性エリア**: 全都道府県が`active: false` → グレー表示（`#d0d0d0`）

### レスポンシブ対応
- **デスクトップ (769px+)**: 地図クリック → ツールチップ表示
- **モバイル (768px以下)**: 地図タップ → ボトムシート表示（スワイプ下で閉じ）

---

## JavaScript モジュール

| ファイル | 主な機能 |
|---------|---------|
| `main.js` | ページ初期化（`initHomePage`, `initInterviewPage`, `initCompanyPage`, `initKnowhowPage`）、モバイルメニュー、スクロールアニメーション、フォームバリデーション、統計カウンター |
| `japan-map.js` | `initJapanMap()` - SVG地図操作、`prefectures.json`＋求人JSONを非同期ロード、エリア別カラー表示 |
| `prefecture-page.js` | `window.PREFECTURE_CONFIG`に基づく都道府県ページ制御、求人フィルタリング（キーワード・職種・人気キーワードタグ、デバウンス300ms）、ページネーション（20件/ページ）。検索対象は `title`+`company`+`keywords`+`conditions` の結合テキスト |
| `categories.js` | `CategoryManager`シングルトン - 4種のカテゴリJSON並行ロード、ID⇔表示名変換、フィルタ用selectの動的生成 |
| `includes.js` | ヘッダー/フッターの動的フェッチ・挿入、ベースパス計算（ページ階層に応じた相対パス）、アクティブナビリンク判定 |
| `article-toc.js` | 記事詳細ページの目次自動生成（H2/H3階層構造対応、スムーススクロール） |
| `related-articles.js` | 詳細ページに関連記事を動的表示。ページ種別を自動判定し、コンテンツ横断リンクを生成。CategoryManagerがない場合はカテゴリJSONを直接読み込む |
| `client-detail.js` | 会社紹介詳細ページで「その会社の求人」(`jobs.json` の `company` 名前一致でフィルタ) と「関連会社紹介」を動的描画。`<meta name="client-*">` を起点に動作 |
| `clients-page.js` | 会社紹介一覧ページのフィルタ（業界・エリア）＋ ページネーション（12件/ページ） |

### 関連記事の表示ロジック（`related-articles.js`）

| ページ種別 | 表示内容 |
|-----------|---------|
| ノウハウ詳細 | インタビュー2件 + 他ノウハウ2件 |
| インタビュー詳細 | ノウハウ2件 + 他インタビュー2件 |
| 企業詳細 | ノウハウ2件 + 他企業2件 |
| 求人詳細 | ノウハウ3件 |

- `.article-back` または `.job-detail-back` の直前に挿入
- CSSスタイルは `style.css`（全ページ共通）と `article-detail.css`（記事ページ用）の両方に定義

### JS読み込み順序（標準パターン）
```html
<script src="js/includes.js"></script>     <!-- ヘッダー/フッター挿入 -->
<script src="js/categories.js"></script>   <!-- カテゴリロード（categoriesLoadedイベント発火） -->
<script src="js/main.js"></script>         <!-- メイン処理（categoriesLoadedを待って実行） -->
<script src="js/japan-map.js"></script>    <!-- トップページのみ -->
<script src="js/prefecture-page.js"></script> <!-- 都道府県ページのみ -->
```

---

## CSSカラーパレット

```css
--color-primary: #5a9e6f;       /* メイングリーン */
--color-secondary: #e8a85a;     /* セカンダリオレンジ */
--color-bg-warm: #faf8f0;       /* 温かみのあるクリーム背景 */
--color-bg-dark: #3d4a3f;       /* ダーク背景（フッター等） */
```

---

## Movable Type テンプレート

`mt-template/` に約25ファイル。MT 9.0.5環境向けテンプレート。

| テンプレート | 出力先 |
|------------|-------|
| `job-detail-child.mtml` | `/jobs/{basename}.html`（例: `/jobs/SJ250065.html`） |
| `jobs-child-json.mtml` | 都道府県別求人JSON出力 |
| `interview-detail.mtml` | `/interviews/detail/{ContentID}.html` |
| `company-detail.mtml` | `/companies/detail/{ContentID}.html` |
| `knowhow-detail.mtml` | `/knowhow/detail/{ContentID}.html` |
| `jobs-json.mtml` | 求人JSON出力 |
| `prefectures-json.mtml` | 都道府県JSON出力 |
| ~~`header-html.mtml` / `footer-html.mtml`~~ | **削除済み** — `includes/header.html` / `footer.html` を直接編集・SCPデプロイに移行 |

### 求人詳細の出力パス

- **出力パス設定**: `jobs/%b.html`（`%b` = エントリーのbasename = CSVの求人票ID）
- 例: 求人票ID `SJ250065` → URL `/oita/jobs/SJ250065.html`
- 同じ求人票IDで再インポートすれば同じURLが維持されるため、削除→再登録でも404が発生しない

### MTカスタムフィールドの注意事項

- `recommendpoint1`〜`3` の種類は **「テキスト（複数行）」** にすること
  - 「テキスト」（単行）だとVARCHAR(255)制限で長文インポート時にDBエラーになる

### 求人リンク生成の仕様

- `main.js`: JSONの `detailUrl` をそのまま使用
- `prefecture-page.js` / `prefecture-pages.js`: `detailUrl` からファイル名を抽出（`detailUrl.split('/').pop()`）

詳細仕様は `docs/detail-page-specification.md` を参照。

---

## GAS CSV整形スクリプト (`gas/csv-transform.gs`)

自社求人管理システムからエクスポートしたデータを、Movable Type インポート用CSV（Shift_JIS）に変換するGoogle Apps Scriptスクリプト。

### 運用フロー

1. 自社求人管理システムから求人データをエクスポート
2. Googleスプレッドシートの「整形前」シートに貼り付け
3. メニュー「CSV整形」→「データを整形する」を実行
4. 「整形後」シートに変換結果が出力 + Shift_JIS CSVがマイドライブに保存
5. ダウンロードしたCSVをMT管理画面から手動インポート

### 主な変換処理

- **カラムマッピング**: 整形前26項目 → 整形後44項目（MT記事フォーマット）
- **都市名自動抽出**: 勤務地詳細から「都道府県+市区町村」を正規表現で抽出（`extractCity`）
- **数値フォーマット**: 年収・給与・従業員数にカンマ付与
- **括弧統一**: 半角括弧→全角括弧（職種大分類）
- **環境依存文字変換**: 丸囲み数字、ローマ数字、㈱、異体字（髙→高等）を安全な文字に置換
- **Shift_JIS安全性チェック**: 変換不能文字は`?`に置換し、ログに記録

### 整形後CSVの固定値カラム

| カラム | 値 |
|-------|-----|
| `class` | `entry` |
| `author` | `admin` |
| `authored_on` / `modified_on` | 実行時刻 |

### MT側で別途入力するカラム

`conditions`, `keywords`, `application_method` 等

### 注意事項

- `recommendpoint1`〜`3` のMTカスタムフィールドは **「テキスト（複数行）」** に設定すること（「テキスト」だとVARCHAR(255)制限でインポートエラーになる）

---

## 重要なルール

### Issueのクローズについて
- **Issueは勝手にクローズしない**
- コミット・プッシュ後、必ずユーザーの動作確認を待つ
- ユーザーから明示的に「クローズして」と指示があった場合のみクローズする

### デプロイ時のルール（MT管理ページの保護）
- **デプロイは必ず `bash scripts/deploy.sh` 経由で実行すること**（直接SCPを叩かない）
- `scripts/deploy.sh` がMT管理ファイルを自動ブロックする
- **MT（Movable Type）が管理・生成するページは SCP デプロイで上書きしないこと**
- MT管理対象:
  - 求人詳細ページ: `{prefecture}/jobs/*.html`
  - インタビュー詳細: `interviews/detail/*.html`
  - 企業詳細: `companies/detail/*.html`
  - ノウハウ詳細（MT生成分）: `knowhow/detail/*.html`（パイプライン生成分を除く）
  - 一覧ページ: `index.html`, `interviews/index.html`, `companies/index.html`, `knowhow/index.html`
  - 都道府県ページ: `{prefecture}/index.html`
  - JSONデータ: `knowhow-mt.json`（MT出力先）
- **デプロイ可能なファイル（パイプライン・手動管理）**:
  - `js/`, `css/`, `assets/` 配下の静的アセット
  - `includes/header.html`, `includes/footer.html`（直接編集・SCPデプロイ）
  - `data/knowhow.json`（パイプライン記事）
  - `data/categories/` 配下のカテゴリJSON（**例外: `company-industries.json` はMT生成のためデプロイ禁止**）
  - `sitemap.xml`, `robots.txt`
  - パイプラインで生成したノウハウ記事HTML
  - `privacy.html`
- MT管理ページの変更は `mt-template/*.mtml` を修正 → MT管理画面にコピー → 再構築で反映

### 動作確認依頼時のルール
- **更新ファイル一覧を必ず提示する**
- テーブル形式で「ファイルパス」と「変更内容」を明記
- 例：
  ```
  | ファイル | 変更内容 |
  |---------|---------|
  | `public_html/js/japan-map.js` | 非活性エリアのグレー表示ロジック追加 |
  ```

### プロジェクト概要・仕様・ルールの管理
- **CLAUDE.mdに追記する** - プロジェクト概要、仕様、ルールの変更は必ずこのファイルに反映する

---

## デザイン v2（2026-09、コーポレートサイトと共通）

コーポレートサイト v2 のデザイン言語（オレンジ `#F5820D`／ネイビー `#1B2430`、角丸0、写真ヒーロー、英字ラベル、ネイビー帯）を全ページに展開。製造業に振り切ったコピーと写真。詳細は `DESIGN.md` と `docs/design-v2-implementation.md`、要件は `docs/design-v2-handoff-from-corporate.md`。

### 仕組み

- CSS は **後勝ち上書き**: 正本 `scripts/redesign-v2/v2-theme.css`（+ v2-contact / v2-client / v2-article）→ `node scripts/redesign-v2/apply-css.mjs` で各 CSS 末尾の `DESIGN V2 START〜END` ブロックに反映。**style.css の v2 ブロックを直接編集しない**
- ヘッダー/フッターは `includes/`、ハンバーガー・透明ヘッダー・`.page-header[data-en]` 付与は `js/includes.js`
- トップページ: 日本地図は廃止（`japan-map.js/.css/.svg` は残置・未使用）。`js/home-v2.js` が検索パネル・都道府県一覧・新着求人・タイルを描画
- 都道府県ページ: `js/prefecture-page.js` + `js/job-taxonomy.js`（職種グループ・こだわり条件・年収パースをクライアント側で判定。MT フィールドは不変）
  - 職種グループ 11 種は **Lark Base「職種（大分類）」の主要ラベル（マイナビ転職系）に合わせた名称**: 製造・生産・品質管理 / 技術職（電気・電子・機械・半導体）/ 技術職（医薬・化学・素材・食品）/ 技術職（建築・土木・プラント・設備）/ 技能工・設備・配送・農林水産 / 営業職 / 事務・管理部門職 / ITエンジニア / 販売・サービス職 / 医療・福祉・介護 / 専門職・その他。Base 側は選択式ではなくテキストのため、正規表現で表記ゆれを吸収（`BUCKETS` の評価順が重要）。UI はプルダウンではなく**チップ（`.cat-chip`、短い名称 `short` + 件数）**で単一選択
- **MT 新規テンプレ**: `jobs-latest-json.mtml` → `data/jobs-latest.json`（全県横断の新着24件）、`jobs-summary-json.mtml` → `data/jobs-summary.json`（県別件数）。親サイトの index テンプレで公開設定「定期的に再構築」60分。トップ・一覧ページの新着求人はこれだけを読む（従来は47県JSON 100MB超を取得していた）
- MT 反映: `bash scripts/redesign-v2/mt-apply-v2.sh [--apply]`（mt_template バックアップ → 親トップ・47子ブログトップ・新規JSONテンプレを更新 → index 再構築）
- ローカル確認: `node scripts/redesign-v2/build-static-from-mtml.mjs` で MT テンプレから index.html 等を生成 → `npx http-server public_html -p 8080 -c-1 -P https://www.tensyokudodesyo.com`
- 写真: `scripts/redesign-v2/generate-photos.mjs`（Gemini、AIっぽさゼロが条件、生成後は目視必須）→ `assets/v2/`
- 404: `public_html/404.html`（nginx `error_page 404 /404.html;` が必要）

### CSS/JS を更新したときのキャッシュバスター（必須）

本番 nginx は CSS/JS を 1 時間キャッシュする（2026-09-15〜）。`css/style.css` 等を変更したら参照 URL の `?v=YYYYMMDD` を上げる:
1. `node scripts/redesign-v2/version-assets.mjs --version YYYYMMDD` → 出力されたファイルを deploy.sh
2. `bash scripts/redesign-v2/mt-bump-asset-version.sh --apply YYYYMMDD`（MT テンプレ内）→ `scripts/mt-rebuild-all-force.pl` で再構築（/tmp に scp して `cd /var/www/mt && perl` で実行。MT_HOME とカスタムフィールド登録は修正済み）
3. `includes.js` の `INCLUDE_VERSION` と、`mt-template/index-html.mtml` / `prefecture-page.mtml` 内の `?v=` も合わせる

### deploy.sh の追加ブロック

`data/jobs-latest.json` / `data/jobs-summary.json` / `data/prefectures.json` は MT 生成のためデプロイ禁止。`PREFECTURE_DIRS` は47県すべて。

---

## 会社紹介セクション (/clients/)（Epic #35）

クライアント企業のコーポレートプロファイルを構造化して掲載するセクション。既存 `/companies/`（編集記事スタイルの企業インタビュー）とは URL/データ/性質ともに分離して並走させる。

### URL/ファイル構成

| パス | 役割 | ソース |
|------|-----|-------|
| `/clients/index.html` | 一覧（フィルタ・ページネーション） | `data/clients.json` |
| `/clients/detail/{companyKey}.html` | 詳細 | `data/clients.json` + `jobs.json` 動的連携 |
| `assets/clients/{companyKey}.webp` | サムネイル画像（手動アップ優先、なければ Gemini 生成） | - |

### データスキーマ (`data/clients.json`)

`companyKey` (kebab-case slug) で一意性を担保。`industry` は既存の `company-industries.json` (in01-in09) を流用。

```json
{
  "id": 1,
  "companyKey": "techno-solution",
  "name": "株式会社テクノソリューション",
  "tagline": "...", "industry": "in04",
  "prefecture": "...", "city": "...",
  "image": "/assets/clients/techno-solution.webp",
  "established": "...", "employees": "...", "ceo": "...", "address": "...",
  "businessContent": "...",
  "vision": "...", "culture": "...", "idealPerson": "...", "message": "...",
  "postDate": "YYYY-MM-DD",
  "detailUrl": "/clients/detail/techno-solution.html"
}
```

### 求人連携の仕様

- 詳細ページ HTML に `<meta name="client-name" content="株式会社XXX">` を埋め込む
- `client-detail.js` が `jobs.json` を fetch → `job.company` を会社名で完全一致フィルタ → `#clientJobsGrid` に描画
- 0件時はフォールバック表示（CTAへ誘導）
- 関連会社紹介は `#clientRelatedGrid` に「同業界 > 同エリア > その他」の優先順で最大3件

### CSS / JS

| ファイル | 用途 |
|---------|-----|
| `css/client-detail.css` | 一覧 + 詳細の専用スタイル（既存 `article-detail.css` とは別建て） |
| `js/clients-page.js` | 一覧フィルタ・ページネーション |
| `js/client-detail.js` | 詳細ページの求人連携・関連表示 |

### ヘッダーナビ

5項目（転職先を探す / 会社紹介 / 転職インタビュー / 企業インタビュー / 転職ノウハウ）。1180px 以下でナビフォント/余白を縮小して PC レイアウト崩れを防止。

### `/generate-client` パイプライン

`.claude/commands/generate-client.md` 参照。Word(.docx) → 構造化抽出 → HTML 生成 → サイト統合 → デプロイ。

- **Stage 1** (構造化抽出) と **Stage 7** (デプロイ) のみユーザー承認で停止
- Word 抽出は `mammoth` (devDependencies) + `scripts/extract-client-docx.mjs` を使用
- 抽出規則: 見出し別マッピング (タグライン / 業界 / 所在地 / 設立 / 代表 / 従業員数 / 事業内容 / ビジョン / カルチャー / 求める人物像 / メッセージ)
- 画像は `assets/clients/{key}.webp` が存在すればスキップ、なければ Gemini 生成（文字なし指示）
- 業界IDは `company-industries.json` (in01-in09) からテキスト推測で割当

### デプロイ可否

- `data/clients.json` / `js/clients-page.js` / `js/client-detail.js` / `css/client-detail.css` / `clients/index.html` / `clients/detail/*.html` / `assets/clients/*.webp` は **すべて手動/パイプライン管理 → SCP デプロイ可**
- MT は本セクションに関与しない

---

## ノウハウ記事自動生成パイプライン（Epic #18）

### 概要

Blog Generation Pipeline仕様書 v1.0（`seisansei-website/docs/blog-pipeline-spec.md`）に基づき、転職ノウハウ記事の生成から公開までを自動化するパイプライン。

### パイプラインの流れ

```
[Stage 1: テーマ分析・提案] → [Stage 2: 記事HTML生成] → [Stage 3: 画像生成]
  → [Stage 4: サイト統合] → [Stage 5: 品質検証] → [Stage 6: バージョン管理]
  → [Stage 7: デプロイ] → [Stage 8: GSC sitemap送信]
```

### Issue一覧

| Issue | ステージ | 状態 |
|-------|---------|------|
| #18 | Epic（親Issue） | Open |
| #19 | Stage 1: テーマ分析・提案 | Open |
| #20 | Stage 2: 記事HTML生成 | Open |
| #21 | Stage 3: サムネイル画像生成 | Open |
| #22 | Stage 4: サイト統合 | Open |
| #23 | Stage 5: 品質検証 | Open |
| #24 | Stage 6: バージョン管理 | Open |
| #25 | Stage 7: デプロイ | Open |

### MT との2重管理方針

ノウハウ記事はMTテンプレートでも、パイプラインでも生成可能。**分離管理＋表示時マージ方式**を採用：

- **MT生成分**: `knowhow-mt.json`（MT側のJSON出力テンプレートで生成）、HTMLファイル名は `{id}.html`（例: `1.html`）
- **パイプライン生成分**: `knowhow.json` で管理、HTMLファイル名は `knowhow-{NNN}.html`（例: `knowhow-007.html`）
- **ファイル命名規則**: パイプライン生成分は `knowhow-{NNN}.html` / `knowhow-{NNN}.webp`（3桁ゼロ埋め）。MTとのファイル名衝突を防止するため `{id}.html` は使わない
- **表示時**: `main.js` の `loadAllKnowhowArticles()` で両JSONを `Promise.allSettled` でマージし、日付降順で一覧・トップページに表示
- どちらかのJSONが404でもサイトが壊れない設計

### `/generate-knowhow` コマンド

ノウハウ記事の生成〜デプロイを自動化するスラッシュコマンド（`.claude/commands/generate-knowhow.md`）。

```
Stage 1: テーマ分析・提案（カニバリチェック付き） ⏸ ユーザー承認で停止
Stage 2: 記事HTML生成（テンプレート: detail/knowhow-006.html）
Stage 3: 画像生成（Gemini API → sharp WebP変換、画像内テキスト禁止）
Stage 4: サイト統合（knowhow.json + sitemap.xml 更新）
Stage 5: 品質検証（JSON-LD、画像、カテゴリ、文字数、禁止ワード）
Stage 6: バージョン管理（git commit/push）
Stage 7: デプロイ（SCP → AWS EC2）
```

- **Stage 1 のみユーザー承認で停止**、それ以降は全自動
- ID採番: knowhow.json + knowhow-mt.json の最大ID + 1
- 画像命名: `knowhow-{NNN}.webp`（3桁ゼロ埋め）
- 画像生成プロンプトに「テキストを一切含めない」指示をハードコード（Geminiの文字化け対策）

### 毎朝9時の無人定時実行（2026-10-10〜）

seisansei-website と同じ4層方式（手順書: `~/.config/lark-notify/scheduled-pipeline-guide.md`）。

| 層 | 実体 |
|---|---|
| 1. 実行 | launchd `com.tensyokudodesyo.knowhow-cron-run`（9:00）→ `~/Library/Application Support/tensyokudodesyo-knowhow-cron/run.sh` → `claude -p`（ヘッドレス）で `runbook.md` を実行（Stage 1 は最推奨テーマを自動採用）。ログは `~/Library/Logs/tensyokudodesyo-knowhow-cron/headless-YYYY-MM-DD.log`。2026-12-16 にセッション内 cron から移行（セッションが応答しないと発火しないため） |
| 2. 起床 | `pmset repeat wakepoweron 08:54`（設定済み）＋ launchd `com.tensyokudodesyo.knowhow-cron-keepawake`（8:55〜 caffeinate 3h） |
| 3. ローカル監視 | launchd `com.tensyokudodesyo.knowhow-cron-watchdog`（11:00/14:00）。状態は `~/Library/Logs/tensyokudodesyo-knowhow-cron/last-{start,success,failure}` |
| 4. 外部監視 | `.github/workflows/knowhow-daily-check.yml`（11:47 JST、本番 knowhow.json に当日記事が無ければ失敗→GitHub通知、`LARK_WEBHOOK_URL` があれば Lark） |

- 通知は `~/.local/bin/lark-notify -p tensyokudodesyo`（Lark 未設定時は macOS 通知）
- デプロイ（Stage 7）・GSC 送信（Stage 8）は `.github/workflows/deploy-knowhow.yml` が push を契機に実行（Secrets `EC2_SSH_KEY` / `GSC_SA_JSON` 未登録の間はスキップ）
- 停止: `launchctl bootout gui/$(id -u)/com.tensyokudodesyo.knowhow-cron-{run,watchdog,keepawake}`

### 技術スタック

- **画像生成**: Gemini API（Imagen）、`GEMINI_API_KEY` で認証
- **画像変換**: sharp（devDependencies に追加済み）
- **設定ファイル**: `site.config.yaml`（`.gitignore` に追加済み）
- **デプロイ**: SCP（AWS EC2）
- **テンプレート**: 既存記事（例: `detail/6.html`）から構造を踏襲

### 試行結果

記事6「転職活動の始め方ガイド」を手動で生成済み（commit 17526af）。このフローを自動化するのがパイプラインの目的。

---

## 転職相談フォーム (`/contact/`)

求職者からの相談受付フォーム。送信後、Lark Base に格納＋AWS SES から確認メール。詳細は `docs/lark-base-setup.md` 等。

### 構成

```
[ブラウザ /contact/] → API Gateway HTTP API → Lambda submit-form
  ├─ Cloudflare Turnstile siteverify
  ├─ Lark Bitable API (write record)
  └─ AWS SES v2 (confirmation email)
```

### 主要 URL

| 用途 | URL |
|------|-----|
| 公開フォーム | https://www.tensyokudodesyo.com/contact/ |
| 利用規約 | https://www.tensyokudodesyo.com/terms.html |
| 面談予約 (Lark Scheduler) | https://sjpfkixxkhe8.jp.larksuite.com/scheduler/f87a0259f5d1099f |
| API endpoint | https://2kyofn1cn7.execute-api.ap-northeast-1.amazonaws.com/api/contact |

### AWS リソース (region: ap-northeast-1, account: 677450897992)

| 種類 | 名前 |
|------|------|
| CFN Stack | `tensyokudodesyo-contact-prod` |
| Lambda | `tensyokudodesyo-contact-submit-prod` (Node 20.x / arm64 / 256MB / Reserved Concurrency 10) |
| HTTP API | `tensyokudodesyo-contact-api-prod` (id: 2kyofn1cn7) |
| Secrets Manager | `tensyokudodesyo/contact-form` |
| SNS Topic | `tensyokudodesyo-contact-alerts-prod` |
| SES Identity | `tensyokudodesyo.com` (DKIM SUCCESS, MAIL FROM `mail.tensyokudodesyo.com`) |
| AWS Budget | `tensyokudodesyo-contact-monthly-prod` ($10/月で 80%・100% 通知) |

### 連携サービス

- **Cloudflare Turnstile** Site Key: `0x4AAAAAADLIU8gtfWDd-ZjJ` (公開可)
- **Lark Base**: 19フィールド構成、主フィールド = AutoNumber ID

### ローカル開発

```powershell
# 依存
cd backend/lambda/submit-form && npm install
cd ../../local-dev && npm install

# 起動 (PORT 3001)
$env:MOCK_MODE='true'   # Lark/SES/Turnstile を全部モック
node backend/local-dev/server.mjs

# 部分モック (Lark+SES実、Turnstile スキップ)
$env:MOCK_MODE='false'; $env:SKIP_TURNSTILE='true'; $env:SKIP_SES='true'; node backend/local-dev/server.mjs

# 静的サイト (http-server推奨, serveだとディレクトリリストになる)
npx http-server public_html -p 8080 -c-1
```

### 重要な仕様

- **Cloudflare Turnstile**: 本番sitekey は HTML 直書き、ローカル時のみ JS で `data-dev-sitekey` (テストキー) に差替
- 求人詳細→フォーム遷移時、**referrer ベース**で「気になった求人」自動入力 (MT再構築不要)
- 送信完了後はフォーム周辺を全部 hidden、完了パネルだけ表示
- 同意バージョンは**サーバー側で固定値記録** (`SERVER_PRIVACY_POLICY_VERSION` / `SERVER_TERMS_VERSION` in handler.mjs)
- ハニーポット2つ: `website` + `fax_number`
- ペイロード上限: 16KB (JSON.parse 前にチェック)
- CloudWatch Logs 保持: 14日 (PII 滞留期間抑制)
- **本番起動時アサーション**: `NODE_ENV=production` で `MOCK_MODE_ACTIVE` / `SKIP_TURNSTILE` / `SKIP_SES` / `USE_LOCAL_SECRETS` のいずれかが `true` ならコールド起動時に即 throw（誤デプロイ防止）

### セキュリティ強化 (Epic #27 / 2026-05-08 完了)

| Phase | 内容 | 状態 |
|-------|------|------|
| 1 (#28) | Lambda concurrency 10 + IAM `ses:SendEmail` 絞込み | ✅ |
| 2 (#29) | Origin必須化 / Referer URL.origin比較 / CORS厳密化 / Turnstile本番sitekey直書き | ✅ |
| 3 (#30) | SNS+CloudWatch Alarms 5件+Budget | ✅ |
| 4 (#31) | redactPII強化, メアドフルマスク, CRLF除去, 起動時アサーション | ✅ |
| 5 (#32) | 同意バージョンサーバー固定, Formula Injection対策, parseInt厳密化, ペイロード事前チェック, ハニーポット2つ | ✅ |
| 6 (#33) | nginx CSP/HSTS/X-Frame等 + Lambda X-Frame: DENY | ✅ |
| 7 (#34) | 個情法対応 (保管期間ポリシー、退会フォーム等) | 🟡 **Defer** (件数増 or 退職者発生で再開) |

### 残課題

- **WAF 未適用**: HTTP API v2 が WAF に直接紐付け不可。CloudFront 移行が必要。月¥1,000-2,000 + 設定 2-3h で対応可能。**現状**は API Gateway 全体スロットル (5 req/s) + Lambda concurrency 10 で「攻撃が来ても致命的にはならない」状態 (最悪月¥30,000程度)
- **AWS Budget Action (自動停止) 未設定**: Budget は通知のみ
- **Phase 7 個情法対応は defer**: 提出件数が少ないうちは問題なし

### MT 連携の特殊運用

MT管理ページ (header.html / footer.html / index.html / 求人詳細等) も**ローカル mt-template の SQL UPDATE + Python regex 変換 + 全blog 強制再構築 (Force=1)** で更新する仕組みを採用済。スクリプトは `scripts/mt-bulk-*.sh` / `scripts/mt-rebuild-*.pl` / `scripts/fix-output-files.py`。

詳細: `docs/mt-template-deploy-guide.md`

---

## Miyabi Framework

識学理論(Shikigaku Theory)とAI Agentsを組み合わせた自律型開発環境。

### 6つの自律エージェント（`.claude/agents/`に定義）

| Agent | 役割 |
|-------|------|
| **CoordinatorAgent** | タスク統括・DAGベースの並列実行制御（最大5並行） |
| **CodeGenAgent** | Claude Sonnet 4によるコード自動生成 |
| **ReviewAgent** | 品質スコアリング（100点満点、80点以上で合格） |
| **IssueAgent** | 65ラベル体系によるIssue自動分類 |
| **PRAgent** | Conventional Commits準拠Draft PR自動生成 |
| **DeploymentAgent** | デプロイ・ヘルスチェック・自動Rollback |

### ラベル体系（識学理論準拠・10カテゴリー）

- **type:** bug, feature, refactor, docs, test, chore, security
- **priority:** P0-Critical, P1-High, P2-Medium, P3-Low
- **state:** pending, analyzing, implementing, reviewing, testing, deploying, done
- **agent:** codegen, review, deployment, test, coordinator, issue, pr
- **complexity:** small, medium, large, xlarge
- **phase:** planning, design, implementation, testing, deployment
- **impact:** breaking, major, minor, patch
- **category:** frontend, backend, infra, dx, security
- **effort:** 1h, 4h, 1d, 3d, 1w, 2w
- **blocked:** waiting-review, waiting-deployment, waiting-feedback

### カスタムスラッシュコマンド

- `/test` - テスト実行
- `/generate-docs` - ドキュメント自動生成
- `/create-issue` - Issue対話作成
- `/deploy` - デプロイ実行
- `/verify` - 環境・コンパイル・テスト全チェック
- `/security-scan` - セキュリティスキャン
- `/agent-run` - Issue自動処理パイプライン
- `/generate-knowhow` - ノウハウ記事自動生成パイプライン（Stage 1-7）

---

## SEO対応状況（2026-03-19時点）

### 全ページ対応済み
- **favicon**: 全ページに apple-touch-icon, favicon-32x32, favicon-16x16, site.webmanifest
- **GA4**: 全ページに `G-GJSD6BRJ0T`（MT側は `ga-tag.mtml` で一括管理）
- **canonical URL**: `https://www.tensyokudodesyo.com` に統一（www付き）
- **OGP / Twitter Card**: 全ページ対応
- **JSON-LD 構造化データ**:
  - トップページ: WebSite + Organization
  - 一覧ページ: BreadcrumbList
  - ノウハウ詳細: BlogPosting + BreadcrumbList
  - インタビュー/企業詳細: Article + BreadcrumbList
  - 求人詳細: JobPosting + BreadcrumbList
- **sitemap.xml**: 全24ページ網羅（削除済みページ除去済み）
- **内部リンク**: `related-articles.js` による関連記事の動的表示（全詳細ページ）

### ノウハウカテゴリマスター（MT側と統一済み）

| ID | ラベル |
|----|-------|
| kh01 | 面接対策 |
| kh02 | 履歴書の書き方 |
| kh03 | 自己分析 |
| kh04 | 業界研究 |
| kh05 | 転職準備 |

---

## セキュリティ

- **機密情報は環境変数で管理**: `GITHUB_TOKEN`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`
- **.env を .gitignore に含める**
- **APIキー・シークレットをコード・設定ファイル・コマンド許可リストに絶対にハードコードしない**
  - `settings.local.json` の permissions にAPIキーを含むコマンドを追加しない
  - curl等のコマンドにAPIキーを直接埋め込まない（必ず `$GEMINI_API_KEY` 等の環境変数参照を使う）
  - `.claude/settings.local.json` は `.gitignore` に含め、gitで追跡しない
- `robots.txt`で `/includes/` と `/data/` はクローラーをブロック

## 環境変数

```bash
GITHUB_TOKEN=ghp_xxxxx           # GitHub Personal Access Token（必須）
ANTHROPIC_API_KEY=sk-ant-xxxxx   # Anthropic API Key（Agent実行時必須）
GEMINI_API_KEY=xxxxx             # Gemini API Key（画像生成時必須）
```

### .env の読み込み

環境変数は `.env` ファイルで管理している。`npx miyabi status` や `gh` コマンドなど、`GITHUB_TOKEN` 等を必要とするコマンドを実行する前に、必ず `.env` を読み込むこと：

```bash
export $(grep -v '^#' .env | grep -v '^$' | xargs)
```

この読み込みはシェル起動時に自動実行されないため、コマンド実行前に毎回行う必要がある。

---

## 関連ドキュメント

| ドキュメント | 内容 |
|------------|------|
| `SPECIFICATION.md` | サイト仕様書（ページ別仕様・JSONスキーマ・JSモジュール詳細） |
| `docs/detail-page-specification.md` | MT詳細ページ仕様（コンテンツタイプ・ブロックエディタ・テンプレート） |
| `docs/lark-base-setup.md` | Lark Open Platform アプリ作成 + Base フィールド設計手順 |
| `docs/lark-base-automation-notify.md` | フォーム送信時の Lark UI 通知ワークフロー設定手順 |
| `docs/security-measures.md` | フォームのセキュリティ対策一覧（脅威 → 対策の対応表） |
| `docs/ses-setup-guide.md` | AWS SES ドメイン認証 + DKIM + Sandbox 解除手順 |
| `docs/mt-template-deploy-guide.md` | MT テンプレ更新時の管理画面反映手順 |
| `docs/nginx-security-headers.md` | EC2 nginx の CSP/HSTS 等セキュリティヘッダ設定とロールバック |
| `docs/terms-draft.txt` | 利用規約テキスト版（FBレビュー用 + 観点付き） |
| `PRODUCT.md` / `DESIGN.md` | Impeccable スキル用 ブランド・デザイン定義 |
| `backend/README.md` | Lambda submit-form バックエンドの構成・デプロイ手順 |

---

*このファイルは Claude Code が自動的に参照します。プロジェクトの変更に応じて更新してください。*
