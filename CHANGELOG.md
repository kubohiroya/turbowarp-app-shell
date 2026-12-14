# Changelog

## Unreleased

## 0.6.4

- Node.js 22.18.0 以降で使えるようにした（`engines.node` を `^22.18.0 || >=24` に広げ、CI に Node.js 22.18.0 のジョブを追加）。API と実行時の動作は変わらない。切り戻しは `@kubohiroya/turbowarp-app-shell@0.6.3` に固定。

## 0.6.2

- 実行時メッセージを、見出しで名付け本文で説明する `alertdialog` にする（`aria-modal`・`aria-labelledby`・`aria-describedby`）。操作ボタンに `data-dialog-action="confirm"` を付け、エディターのダイアログと同じ目印にする。見た目はプレイヤーの画面向けの色と大きさのまま保つ。
- Dockの設定の×を丸くし、エディターのダイアログの×と形を揃える。

## 0.5.0

- 現在のmainに統合済みの共通基盤をファミリー全体の依存収束に合わせて公開する。

## 0.4.0

- 共通言語切替リンクを更新したmainの変更を公開する。

## 0.3.1

- Dockの設定ボタンに「設定」ラベルと24pxアイコンを表示し、各操作の余白と大きさを揃える。

## 0.3.0

- 単独HTML用の共通操作Dockを追加。上下左右の配置、自動非表示、設定保存、タッチ・キーボード操作、全画面追随に対応する。
- Document単位の共有とstageControls互換APIで、別々の拡張を同じDockへ登録できる。
- npm trusted publishingを妨げるsetup-nodeのregistry認証設定を除去する。

## 0.2.1

- Keep every application menu action on the stage. The default layout placed actions in two
  columns 30% apart, so a fifth action already ran past the bottom and a ninth was out of reach
  (the root clips its overflow). Up to four actions keep the layout they had; more actions get
  three columns (four beyond twelve) in the band above the status row, with labels and icons
  scaled to the cells. An action's own `position` still overrides its cell.

## 0.2.0

- Add app-neutral title controls, application menu, loading presenter, and source chooser primitives.
- Add DOM fixture coverage for injected labels, icons, actions, lifecycle, state, and test hooks.
- Document migration notes for consuming apps while keeping app-specific policy outside this package.
- Let a consuming app inject its own DOM attributes on every shell part, so existing app-owned
  selectors survive the migration.
- Let an icon carry a CSS `filter`, box `size`, and `fontSize`, so an app keeps its own icon rendering.
- Let an application menu action own an absolute `position`, and let the status row own its colour.
- Let title controls scale the built-in close glyph through `closeIconMetrics`.
- Let a source choice pick `align: 'center'` for a label-only button.
- Treat an undefined `mount.style.position` as unset, so DOM stubs restore the mount correctly.
- Build `dist/` from a `prepare` script, so the package is usable when installed from a git ref.

## 0.1.0

- Initial public package shape for app-neutral TurboWarp DOM shell primitives.
- Add locale resolution and a disposable runtime message indicator.
- Keep application copy, diagnostics, preview behavior, and menu policy outside the package boundary.
