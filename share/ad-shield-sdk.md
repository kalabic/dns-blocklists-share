https://linenstitch.online/sdk.js
- Obfuscated JS containing `adblock_circumvent_score`, `cache_adblock_circumvent_score`, `data-sdk`, `X-Length`, `brave`, `workers.dev`, `endpointAvgRTT`, encoded JSON config (with base64 cipher entries).
- Ad-Shield's own SDK (`as_event_sample_ratio`, `_as_res`, `as_<hash>_as_injected_functions`, `adblock_circumvent_score`).

https://cdn.jsdelivr.net/gh/ad-shield/e/index.js
- Obfuscated JS (`javascript-obfuscator` RC4 string-array build with a checksum-rotated lookup table).
- Decoded by running the shuffle loop, resolving concatenated string-decoder calls, and extracting embedded URLs/domains (`.com`, `.io`, `.net`, `.cc`) and `openfp`/`botd` markers to cross-check against `ad-shield.txt`.

https://d37j8pfxu2iogi.cloudfront.net/loader.min.js
- Obfuscated JS (minified `javascript-obfuscator` RC4 string-array build with a checksum-rotated lookup table).
- Decoded the same way, extracting embedded URLs/domains (`.com`, `.io`, `.net`, `.cc`, `.me`, `.info`) and `openfp`/`botd` markers to cross-check against `ad-shield.txt`.
