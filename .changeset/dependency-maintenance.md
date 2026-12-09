---
'@geonovum/standards-checker': patch
---

Dependency maintenance: refresh the lock file and update the build and test tooling (pnpm 12.28.0, `@testing-library/jest-dom` 8).
The shipped `dist/` (including the pre-built `index.css`) is rebuilt with the updated tooling. The public API and runtime dependency
ranges are unchanged.
