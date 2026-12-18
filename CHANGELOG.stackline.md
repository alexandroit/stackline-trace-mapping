# Stackline changelog

## 1.0.3

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198, CVE-2026-137199), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008), `source-map-js` removed from the dependency tree (CVE-2026-93749).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 10).

## 1.0.0

- Adopt maintenance from `@jridgewell/trace-mapping@0.3.31` with preserved source history and license.
- Return null for a negative traceSegment line, matching the existing out-of-range behavior (upstream issue 54).
- Add tested, reproducible artifact publication with npm provenance and immutable release evidence.
