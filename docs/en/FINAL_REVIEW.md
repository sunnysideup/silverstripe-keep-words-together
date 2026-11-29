# Final review

## Fixed
- src/DBStringExtension.php: `$this->owner` replaced with `$this->getOwner()` (the `owner` property is not available in SS6).
- composer.json: added `silverstripe/admin ^3.0`, since ModelAdmin is used.

## 🚨 Security issues needing a human
- src/DBStringExtension.php: `KeepWordsTogether()` returns the raw string value as DBHTMLText without escaping. If it is called on a plain-text field containing user input, this is an XSS risk.
