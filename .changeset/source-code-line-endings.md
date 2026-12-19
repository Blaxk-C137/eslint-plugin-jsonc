---
"eslint-plugin-jsonc": patch
---

Fix `JSONCSourceCode` line splitting to match the parser: split on CR, LF, CRLF, U+2028 and U+2029. Previously CR-only files were seen as a single line and raw U+2028/U+2029 in strings made `lines` shorter than the parser's line numbers, crashing rules such as `jsonc/no-irregular-whitespace`.
