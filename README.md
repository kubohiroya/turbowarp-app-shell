# turbowarp-app-shell

English | [日本語](README.ja.md)

`@kubohiroya/turbowarp-app-shell` provides app-neutral DOM shell primitives for TurboWarp applications.

It owns mechanics such as stage overlays, locale-aware labels, and disposable controls. App packages inject copy, icons, diagnostics, and actions.

## Scope

- Resolve browser locale.
- Mount disposable overlays into a TurboWarp stage container.
- Create app-neutral runtime message indicators.
- Create reusable title controls, application menus, loading presenters, and source choosers.
- Keep app-specific copy and behavior outside the package.

## Primitives

- `createAppShellTitleControls`: stage-bound title actions with injected website/close copy, icons, callbacks, visibility, enabled state, and optional `data-testid` hooks.
- `createAppShellApplicationMenu`: generic menu actions with app-owned IDs, labels, icons, callbacks, enabled/visible state, and status text.
- `createAppShellLoadingPresenter`: startup/runtime loading overlay with optional backdrop, animation frames, label, and determinate or indeterminate progress.
- `createAppShellSourceChooser`: generic source-choice dialog where the consuming app owns choices, validation, and picker policy.
- `createRuntimeMessageIndicator`: app-neutral runtime message overlay.
- `getRuntimeControlsDock` / `createRuntimeControlsDock`: a shared controls Dock for standalone HTML players that have no Editor toolbar. See [Shared controls Dock for standalone HTML](#shared-controls-dock-for-standalone-html).

## Examples

```ts
import {
  createAppShellApplicationMenu,
  createAppShellLoadingPresenter,
  createAppShellSourceChooser,
  createAppShellTitleControls,
  createRuntimeMessageIndicator,
  resolveAppShellLocale
} from '@kubohiroya/turbowarp-app-shell';

const locale = resolveAppShellLocale(navigator);

const titleControls = createAppShellTitleControls({
  document,
  mount: stageContainer,
  initialLocale: locale,
  locales: {
    en: {website: 'Website', close: 'Close'},
    ja: {website: 'Web', close: '閉じる'}
  },
  websiteIcon: {url: '/icons/site.svg'},
  onWebsite: () => window.open('/docs/', '_blank', 'noopener,noreferrer'),
  onClose: dismissTitle
});

const menu = createAppShellApplicationMenu({
  document,
  mount: stageContainer,
  initialLocale: locale,
  actions: [
    {
      id: 'open',
      labels: {en: 'Open', ja: '開く'},
      icon: {url: '/icons/open.svg'},
      onSelect: openSource
    },
    {id: 'reload', labels: {en: 'Reload', ja: 'Reload'}, onSelect: reloadRuntime}
  ]
});

const loading = createAppShellLoadingPresenter({document, mount: stageContainer});
loading.show({label: 'Loading runtime', progress: null});

const chooser = createAppShellSourceChooser({
  document,
  mount: stageContainer,
  initialLocale: locale,
  choices: [
    {id: 'file', labels: {en: 'Open file', ja: 'ファイルを開く'}, primary: true, onSelect: openFile},
    {id: 'project', labels: {en: 'Open project', ja: 'プロジェクトを開く'}, onSelect: openProject}
  ]
});

const indicator = createRuntimeMessageIndicator({
  document,
  mount: stageContainer,
  initialLocale: locale,
  locales: {
    en: {title: 'Runtime error', actionLabel: 'Reload'},
    ja: {title: '実行エラー', actionLabel: '再読み込み'}
  },
  action: {onClick: () => location.reload()}
});
indicator.show({
  message: error.message,
  details: {code: error.code}
});
```

## Migration Notes

- `tm-kamishibai` can replace local title/menu/loading/source chooser DOM mechanics by mapping its existing labels, icons, callbacks, and availability state into these factories. Keep DSL diagnostics, story source validation, source excerpts, and return-to-menu behavior in `tm-kamishibai`.
- Applications using the `turbowarp-3d-scene-dsl` domain library can compose the same primitives with 3D/AR-specific labels and source actions without importing Kamishibai story modules.
- Use the built-in `data-turbowarp-app-shell-*` attributes for broad fixture assertions. Use `rootTestId`, action `testId`, and choice `testId` only when a consuming app needs stable app-owned selectors.
- An app that already ships its own selectors can keep them by passing `attributes` instead of renaming its fixtures. Every factory accepts per-part attribute maps, applied after the built-in attributes, so an app can also override an ARIA attribute it owns.

## App-owned presentation

The package owns layout mechanics, not an app's visual identity. These options let an app keep its
existing rendering while the mechanics move here:

- `AppShellIcon` carries `filter`, `size`, and `fontSize`, so an app can recolour a monochrome source asset or keep a text glyph at its own size.
- An application menu action accepts an absolute `position`, and `setActionState` can move it, so an app owns its menu layout instead of the default two-column flow.
- The default layout is two columns of up to two rows for up to four actions. With more actions it adds columns and rows and shrinks the labels, so every action stays on the stage above the status row.
- `AppShellApplicationMenuStatus.color` overrides the tone palette for an app-owned status row.
- `closeIconMetrics` scales the built-in close glyph with the stage instead of the 20px default.
- A source choice can set `align: 'center'` for a label-only button.

## Player screens and the editor's dialog rules

TurboWarp Plus Editor gives its dialogs one shape: a header bar with a round ×, Esc does what × does, a backdrop click does nothing, and actions sit right-aligned with cancel on the left. These primitives run on the player's stage, so they follow those rules only where they fit:

- The source chooser keeps its stage-scaled look and has no ×: it is the screen the player starts from, so there is nothing behind it to return to. Its backdrop does not close it.
- The runtime message keeps its tone colours, which carry the severity. It has no ×; the app that shows it also clears it. It is an `alertdialog` named by its title and described by its text, and its action carries `data-dialog-action="confirm"`.
- The Dock settings is a popover anchored to the Dock, not a modal. Its × is round and icon-only with a translated name, and Esc closes it.

## Development

```bash
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm run check
```

## Releasing

A release is cut by pushing a tag. `.github/workflows/release.yml` runs on any `v*` tag and:

1. runs `pnpm run check`;
2. stops unless the tag names the `package.json` version (`v0.2.1` for `0.2.1`);
3. creates the GitHub Release;
4. publishes to npm with provenance, through trusted publishing.

So a release is a version bump merged into `main`, then its tag:

```bash
git fetch origin
git tag v0.2.2 origin/main
git push origin v0.2.2
```

The repository holds no npm token. npm accepts the publish because the package's trusted publisher on
npmjs.com names this workflow: GitHub Actions, `kubohiroya` / `turbowarp-app-shell`, workflow
filename `release.yml`, no environment. If that entry is missing or differs, the publish step fails
with `403 … OIDC permission denied`, after the GitHub Release has already been created. Correct the
entry and re-run the failed job; the tag does not need to move:

```bash
gh run rerun <run-id> --failed
```

`prepare` builds `dist/` during publish, so no separate build step is needed.

When the workflow cannot publish, a release can still be published by hand from the tagged commit,
authenticating interactively with a passkey:

```bash
npm login
npm publish --access public
```

`pnpm run release:check` is a dry run. It prints the same `+ <name>@<version>` summary as a real
publish while uploading nothing. The registry can also take a few minutes to list a new version. So
confirm a release against the registry rather than against that summary:

```bash
npm view @kubohiroya/turbowarp-app-shell versions
```

## Shared controls Dock for standalone HTML

`getRuntimeControlsDock({document, locale: 'en', storageKey})` provides a shared Dock to HTML players that have no Editor toolbar. `locale` and `storageKey` are optional. Register a button with `stageControls.addButton({id, label, icon, text, onClick})`, then call `update({visible: true})` on its handle to show its entry. A newly added button is hidden.

The Dock starts at the bottom with auto-hide on. Its settings let the user move it to the top, bottom, left or right and turn auto-hide on or off. The choice is kept in localStorage (under `turbowarp.runtime-controls-dock.v1` unless `storageKey` says otherwise) where it is available, and the Dock still works for the life of the page where it is not. Pointer, touch and keyboard bring a hidden Dock back, and it stays shown while a button's `expanded` is true.

On the handle, `update({label, text, visible, expanded})` changes the button, `focus()` returns focus after an action, and `dispose()` removes the button. The optional `placePanel(element)` gives a settings panel for the standalone HTML the shared look and placement; a panel is built from three parts: header, body and footer. `dock.placePanel(element)`, for the outer host only, places an element without changing its look.

The Dock is shared through a key on the `document`, so extensions that are bundled separately still get one Dock. If one page holds several players, namespace the button ids per user. To show a button next to the Editor's afterStopButton, use the Editor's own API; this Dock is not created there.

This API is available from 0.3.0. Update the dependency version and lockfile on the consuming side.
