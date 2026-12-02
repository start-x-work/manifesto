# Marketing-OS Manifesto — 広告編 / Ads pillar

## 日本語

### 問題提起

広告運用は、内製化と代理店依存のあいだで常に引き裂かれる。内製は速度と文脈の理解に強いが、プラットフォーム差分と学習コストが重い。代理店は専門性とスケールを提供するが、意思決定のログが外部に偏り、組織の編集権が弱まることがある。ツールは増えたが、「なぜその予算配分か」を組織内で再編集し続ける構造は依然として不足しがちである。

### v0.1 の位置づけ（2026年 — 公開済み）

SEO 編・mos-kit 共通基盤の上に、広告編を **CLI + Web UI** として公開済み。`@start-x-work/mos-ads`（npm 0.3.1）として、診断・評価・ログ構造化に限定する。手元の2つの書き出しの差分は出せる。その差分に良し悪しは付けない。

### v0.1 で提供するもの

1. **キャンペーン構造診断** — 設計上の問題点を診断する（実行・入稿はしない）
2. **配信判断ログ** — 人間の判断を構造化して記録する
3. **クリエイティブの確かめる点** — 観点ごとのメモ。点数は付けない。新しいコピーは生成しない
4. **プラットフォーム読み取り（限定）** — Yahoo! 広告 API（`platform yahoo` CLI + Web BYOK）。読み取り専用。

実装リポジトリ: [marketing-os-ads](https://github.com/start-x-work/marketing-os-ads)  
Web UI: [marketing-os-ads.pages.dev](https://marketing-os-ads.pages.dev)  
**クイックスタート:** [docs/QUICKSTART.md](https://github.com/start-x-work/marketing-os-ads/blob/main/docs/QUICKSTART.md)  
調査・設計: [api-research.md](https://github.com/start-x-work/marketing-os-ads/blob/main/docs/api-research.md) · [architecture.md](https://github.com/start-x-work/marketing-os-ads/blob/main/docs/architecture.md)

### あえて作らないもの（v0.1）

自動入稿、自動予算変更、自動運用ルール、クリエイティブ自動生成。理由は Marketing-OS 思想（意思決定支援まで）と、プラットフォーム規約リスクの両方。

### 戦略的意図

広告編は SEO 編の延長線上にある。共通基盤 `@start-x-work/mos-kit` により、AI 抽象層と読み取り専用プラットフォーム境界を3編で共有する。

---

## English

### The tension

Ad operations oscillate between in-house control and agency dependence. In-house teams move fast and understand context, but face heavy platform deltas and learning costs. Agencies provide expertise and scale, yet decision logs drift outward, weakening the organization’s editorial authority.

### v0.1 status (2026 — published)

With the SEO pillar and `@start-x-work/mos-kit` in place, Ads is **live** as CLI + Web UI. npm `@start-x-work/mos-ads` 0.3.1 — diagnosis, evaluation, and structured decision logs only. Creative review lists points to check and does not assign scores. Two local exports can be compared, and that comparison does not judge the change.

### What v0.1 ships

1. **Campaign structure diagnosis** — surface design issues without executing changes
2. **Delivery decision logs** — structure human judgments for reuse
3. **Creative evaluation** — repeatable evaluation procedures (not generation)
4. **Limited platform read access** — Yahoo! Ads via `platform yahoo` CLI + Web BYOK (read-only)

Repository: [marketing-os-ads](https://github.com/start-x-work/marketing-os-ads)  
Web UI: [marketing-os-ads.pages.dev](https://marketing-os-ads.pages.dev)  
Quickstart: [docs/QUICKSTART.md](https://github.com/start-x-work/marketing-os-ads/blob/main/docs/QUICKSTART.md)

### What v0.1 intentionally skips

Auto submission, auto budget changes, auto optimization rules, and auto creative generation — aligned with Marketing-OS boundaries and platform policy risk.

### Strategic intent

The Ads pillar extends the SEO pillar. Shared kit keeps AI abstraction and read-only platform boundaries consistent across pillars.
