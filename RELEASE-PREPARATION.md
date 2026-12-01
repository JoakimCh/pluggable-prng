# Preservation and release preparation

Preserve reproducibility; review modulo bias, 53-bit integer range and async readiness. Version any algorithm-output changes.

This branch is a preparation checkpoint, not a release. The existing default branch is unchanged. Dropbox remains the original source archive; full local parity and runtime validation are not yet established. Preserve existing licensing and avoid private data, credentials and third-party assets.

## Workshop validation

`npm test` passed on Node.js 24, including the algorithm suite, PCG32 implementation comparison and state-change checks. The algorithm sources inspected match byte for byte except for the WebCrypto adapter. The archive also differs in changelog and package metadata. Package contents and Deno/browser compatibility remain to be checked before tagging.
