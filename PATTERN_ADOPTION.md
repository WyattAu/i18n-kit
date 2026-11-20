# Pattern adoption

Locale, plural rules, catalogs, and a translator with a fallback chain.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/locale.rs:113 (FromStr for Locale; malformed locale input fails at the boundary as Err instead of traveling as a raw string) |
