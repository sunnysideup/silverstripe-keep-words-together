# Upgrading to Silverstripe CMS 6

## Security

🚨 **CRITICAL REVIEW REQUIRED: `DBStringExtension::KeepWordsTogether()` returns the raw string value as `DBHTMLText` without escaping. If it is called on a plain-text field that contains user input, this is an XSS risk. Escape the value before processing, or restrict use to trusted content. This has not been fixed in the upgrade.**

## Requirements

⚠️ BREAKING CHANGE: Silverstripe 4 and 5 are no longer supported.

| Package | Before | After |
|---|---|---|
| `silverstripe/framework` | `^4.0 \|\| ^5.0` | `^6.0` |
| `silverstripe/admin` | not required | `^3.0` |

- `silverstripe/admin` is now an explicit requirement because the module's `ModelAdmin` depends on it.
- Run `composer update` and confirm no other package in your project blocks `silverstripe/framework ^6.0`.

## API changes

⚠️ BREAKING CHANGE: The `$owner` property on extensions is no longer available in SS6. Use `getOwner()`.

In any custom subclass or copy of `DBStringExtension` (and any other extension you write):

```php
// Before
$text = $this->owner->getValue();

// After
$text = $this->getOwner()->getValue();
```

## Tooling (no action required)

- `.editorconfig`: `yml`, `js`, `json`, `css` and `scss` files now use 2-space indentation.
- `.gitignore`: `.agents/` is now ignored.
