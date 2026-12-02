# OSS Service Structure（現行）

Marketing-OS OSS の公開形態を、利用者向けに整理した一覧です。診断・評価・構造化に限定し、自動投稿・自動入稿・自動最適化は含みません。

## 共通基盤

| パッケージ | npm | 役割 |
|---|---|---|
| `@start-x-work/mos-kit` | 0.3.0 | AI 抽象層、errors、ReadOnlyPlatform、判断の照合の型（decision-record/v1）、公開ホスト以外を拒む取得 |
| `@start-x-work/marketing-os` | 0.1.2 | 統合 CLI（`marketing-os seo|ads|social`） |
| `@start-x-work/marketing-os-seo-core` | 1.2.0 | SEO 編の監査ロジック（ライブラリ。GEO／LLMO 監査は `./geo` サブパス） |
| `@start-x-work/mos-creative` | 0.1.0 | ブリーフから下書き。承認は人。投稿の経路は無い |
| mos-video | 1.1.0（pyproject） | 人が渡した素材の組立。npm パッケージではない |
| forecast-manifesto | npm の `@forecast-manifesto/*` | 需要予測の計算方法。式の本体はこの表の版管理の外 |

## 三本柱

| 編 | CLI (npm) | Web UI | 主な機能 |
|---|---|---|---|
| SEO | `@start-x-work/mos-seo` 1.2.0 | [marketing-os-seo.pages.dev](https://marketing-os-seo.pages.dev) | LLMO/サイト診断、ブリーフ、キーワードマップ、`llms.txt` の草案出力 |
| Ads | `@start-x-work/mos-ads` 0.2.0 | [marketing-os-ads.pages.dev](https://marketing-os-ads.pages.dev) | 構造診断、確かめる点、Yahoo 読み取り |
| Social | `@start-x-work/mos-social` 0.2.0 | [marketing-os-social.pages.dev](https://marketing-os-social.pages.dev) | 投稿の確かめる点、カレンダー診断、アカウント診断 |

## Web 運用（BYOK）

各 Web UI は **Bring Your Own Key** を前提とします。

| 設定 | 保存先 | 用途 |
|---|---|---|
| AI API キー | ブラウザ sessionStorage | Gemini / OpenAI / Anthropic |
| GSC OAuth | ブラウザ sessionStorage（SEO のみ） | キーワードマップの GSC クエリ |
| Yahoo トークン | ブラウザ sessionStorage（Ads のみ） | キャンペーン一覧（読み取り専用） |

運営側の Cloudflare AI Secrets は不要です（自己ホスト時の env フォールバックは任意）。

SEO・広告・SNS の Web 版では、AI の鍵と入力は、診断のあいだだけ運営の Cloudflare Pages の関数を通り、選んだ AI の会社へ送られます。運営の側では保存しません。2026-12-02 に、3 つの Web の `functions/` に `console.log` と `console.error` が無いことを確認しました。CLI と mos-creative は、手元から AI の会社へ直接送ります。

## OSS と商用

構成と料金は [marketing-os.jp](https://marketing-os.jp) を参照。

詳細: [README 第3章](../README.md#3-marketing-os-との境界線) · [QUICKSTART](./QUICKSTART.md)
