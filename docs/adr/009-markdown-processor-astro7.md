# ADR-009: Astro 7 の Markdown 処理系変更への対応（案 A 採用）

- Status: Accepted
- Date: 2026-07-13

## Context

Astro 7.0.0（2026-06-22 リリース）で Markdown のデフォルト処理系が Rust 製の Sätteri に変更された。
`@astrojs/markdown-remark`（従来の unified/remark/rehype ベースの処理系）は Astro 本体に同梱されなくなり、
利用する場合は明示的に依存追加が必要になった。旧 API（`markdown.remarkPlugins` / `rehypePlugins` /
`remarkRehype`）は非推奨（deprecated）だが、Astro 7 でも動作は継続する（事実、公式アップグレードガイド
https://docs.astro.build/en/guides/upgrade-to/v7/ 記載）。

本プロジェクトの `astro.config.ts` は、`remark-gfm` / `remark-directive` / 自作
`remarkZennQiitaDirectives`（`src/lib/markdown/directives.ts`） / `rehype-slug` /
`rehype-autolink-headings` / Shiki テーマ設定（`github-light-default` / `github-dark-default`）から成る
remark/rehype パイプラインに依存している。特に `remarkZennQiitaDirectives` は Zenn / Qiita 互換の
`:::message` / `:::note` / `:::details` ディレクティブを解釈する自作プラグインであり、ADR-008
（`docs/adr/008-markdown-directive-support.md`）で採用した設計の中核をなす。Astro 7 へのアップグレード
（`docs/notes/astro7-migration-plan.md`）にあたり、このパイプラインを Sätteri 前提の新しい処理系にどう
追従させるかが最大の論点となった。

Sätteri 側にも `@astrojs/markdown-satteri` が提供するプラグイン API（`mdastPlugins` / `hastPlugins`）が
存在し、こちらへ移植する選択肢もあった。

## Decision

**案 A: `@astrojs/markdown-remark` を `dependencies` に明示追加し、既存の remark/rehype パイプラインを
維持する。**

- `@astrojs/markdown-remark`（`7.2.1`）を明示的に依存追加した
- `astro.config.ts` の `markdown` 設定は、既存の `remarkPlugins`（`remark-gfm` → `remark-directive` →
  `remarkZennQiitaDirectives`） / `rehypePlugins`（`rehype-slug` → `rehype-autolink-headings`） /
  `shikiConfig` をそのまま維持する
- `remarkZennQiitaDirectives` を含む自作プラグイン・テスト（T9.1 で追加した unit tests）は無改修で再利用する
- Sätteri プラグイン API（`@astrojs/markdown-satteri` の `mdastPlugins` / `hastPlugins`）への移植は
  行わない（後述「見送った選択肢」）

## Rationale

- **自作ディレクティブプラグインの無改修再利用**: `remarkZennQiitaDirectives` は remark（mdast）
  エコシステムのプラグインとして実装されている。`@astrojs/markdown-remark` を使う限り、この資産を
  一切書き換えずにそのまま動かせる。ADR-008 で選定した「remark-directive + 自作 handler」という設計を
  壊さずに Astro 本体のメジャーアップグレードだけを独立して完了できる
- **回帰リスクの最小化**: パイプライン構成（`remark-gfm` / `remark-directive` / 自作ディレクティブ /
  `rehype-slug` / `rehype-autolink-headings` / Shiki テーマ）が変わらないため、Markdown レンダリング結果の
  回帰リスクが最も小さいと考えられます。Astro 本体アップグレードという主目的と、Markdown 処理系の
  刷新という別問題を同時に扱うと、ビルドエラー発生時の原因切り分けが困難になる
- **旧 API は非推奨だが動作する**: `markdown.remarkPlugins` 等は Astro 7 時点では deprecated 表示のみで
  実際にビルド・レンダリングは通る（事実、公式ガイド記載）。将来廃止されるまでの猶予があるため、
  本アップグレードのタイミングで無理に新 API へ移行する必要はないと判断した

## Alternatives Considered

**案 B: Sätteri プラグイン API（`@astrojs/markdown-satteri` の `mdastPlugins` / `hastPlugins`）へ移植**

- Pros: Rust 製処理系による性能向上が見込める。Astro のデフォルト路線（Sätteri）に追従でき、将来的な
  非推奨 API 廃止に先回りできる
- Cons:
  - `remark-directive` は remark（mdast）エコシステムのプラグインであり、Sätteri の mdast/hast
    プラグイン API との互換性・移植可否を個別に検証する必要がある。自作
    `remarkZennQiitaDirectives` の移植コストが大きい
  - GFM・見出しアンカーを含むパイプライン全体の再構築とテスト再整備を伴う
  - Astro 本体アップグレードと同時に行うと、ビルドエラーが発生した際に「Astro 7 移行起因」か
    「Sätteri 移植起因」かの切り分けが困難になる
- → 本アップグレードでは見送り。別ブランチ・別判断として切り出す（後述「Re-evaluate when」）

## Consequences

- Pros:
  - `remarkZennQiitaDirectives` を含む既存パイプラインが Astro 7 でも無改修で動作する
  - Astro 本体のメジャーアップグレード（6.x → 7.x）を Markdown 処理系刷新と切り離して完了できた
  - ADR-008 で確立した設計・テスト資産をそのまま維持できる
- Cons:
  - `markdown.remarkPlugins` / `rehypePlugins` 等の旧 API 使用に伴う非推奨警告が残存する
  - Rust 製 Sätteri による性能向上の恩恵を受けていない
  - 将来 Astro が旧 API を廃止した場合、その時点で Sätteri 移植（案 B）への対応が必須になる

## Re-evaluate when

- Astro が `markdown.remarkPlugins` / `rehypePlugins` 等の旧 API に廃止予告（deprecation の期限明示）を
  出した場合
- Markdown のビルド時間が問題になり、Sätteri の性能上のメリットを積極的に取りに行く必要が出た場合
- 上記いずれかの条件を満たした時点で、`@astrojs/markdown-satteri` への移植（案 B）を別途 ADR 化して
  再検討する
