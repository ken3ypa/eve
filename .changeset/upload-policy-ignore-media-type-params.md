---
"eve": patch
---

Ignore media-type parameters in `isMediaTypeAllowed` so exact and wildcard allowlists match parameterized `Content-Type` values such as `text/plain; charset=utf-8`.

Thanks @dretanacr for reporting this in #7244.
