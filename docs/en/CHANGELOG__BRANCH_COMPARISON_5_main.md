# Breaking changes: 5 -> main

Compared: `5` (863c7f4) -> `main` (48db078), generated 2026-12-07.

## Summary

`main` only supports Silverstripe framework 6 and Elemental 6, and it automatically turns off inline editing for block types whose CMS fields are not suitable (for example blocks with a GridField).

## Breaking changes

### PHP

- `ElementalSwitchTabsExtension`: the "Edit All" button label changed from the hidden text "View actions" to the visible text "Edit in Detail". Tests or CSS that rely on the old text may break.
- `ElementalSwitchTabsExtension`: the "Edit on the page" link in full screen now uses `$page->CMSEditLink()` when a page exists, instead of `$owner->CMSEditLink(false)`. The link target may differ.
- `ElementalSwitchTabsExtension::MyCMSEditLink()` now calls `getCMSEditLink(true)` instead of `CMSEditLink(true)`. This follows the Elemental 6 API. The returned URL may differ.
- The page title shown in the full-screen link is now HTML-escaped. Titles with special characters now display differently.
- New behaviour: `ElementalSwitchTabsExtension::applyInlineEditableOverrides()` sets `inline_editable` to `false` on block classes whose CMS fields contain a GridField. It decides this from the newest saved record of each type. Blocks that used to be inline-editable may now open in the full editor.
  - To keep the old behaviour, set `auto_disable_inline_editing: false` on the block class.
  - To also switch off inline editing for any non-React field, set `only_gridfields_disable_inline_editing: false`.
- New public method `ElementalSwitchTabsExtension::canBeEditedInline()` is added to every `BaseElement`. It may clash with a method of the same name on your own block classes (unconfirmed).
- The static `$reactReadyCache` on `ElementalSwitchTabsExtension` was moved within the class. It is still protected, so there is no change in visibility.

### Configuration

- New extension `ApplyInlineEditableOverridesExtension` is applied to `SilverStripe\Admin\LeftAndMain` through `_config/config.yml`. It runs on every CMS request and clears the cache on `?flush`.
- New injector service `Psr\SimpleCache\CacheInterface.ElementalSwitchTabsInline` (namespace `ElementalSwitchTabsInline`) is defined. You may need to flush the cache after deploying.
- New config statics `auto_disable_inline_editing` (default `true`) and `only_gridfields_disable_inline_editing` (default `true`) are added. The `true` defaults change how existing blocks behave.

### Composer

- `silverstripe/framework`: `^4.0 || ^5.0` -> `^6.3.10`. Silverstripe 4 and 5 sites can no longer install this version. Upgrade to Silverstripe 6 first.
- `dnadesign/silverstripe-elemental`: `^4.0 || ^5.0` -> `^6.0`. Upgrade Elemental to 6 first.
- `suggested` in `composer.json` changed from `{}` to `[]`. This has no practical effect.
