## [1.7.0](https://github.com/dorogoy/zipline-mcp/compare/v1.6.0...v1.7.0) (2025-08-15)


### Features

* **userFiles:** add get/update/delete user file tools ([f49ce5e](https://github.com/dorogoy/zipline-mcp/commit/f49ce5eb0e0b558e99b3b329f07da73c935fe375))
* **userFiles:** add list_user_files tool and tests ([85b67fa](https://github.com/dorogoy/zipline-mcp/commit/85b67fa310c78847dcb7def1fdb16d27fcc463cd))

## [1.12.42](https://github.com/dorogoy/zipline-mcp/compare/v1.12.41...v1.12.42) (2027-01-02)


### Bug Fixes

* **deps:** bump minimatch ([89e7d82](https://github.com/dorogoy/zipline-mcp/commit/89e7d82f07cd3a108b65ed4e19957bb79d227691))

## [1.12.41](https://github.com/dorogoy/zipline-mcp/compare/v1.12.40...v1.12.41) (2026-12-23)


### Bug Fixes

* **deps:** bump hono ([3f28a91](https://github.com/dorogoy/zipline-mcp/commit/3f28a913d6a6faf51a7fd8bd741b4cd4382c9c7c))
* **deps:** bump minimatch ([175d736](https://github.com/dorogoy/zipline-mcp/commit/175d7360b897688ffb45107e582f93b4b3d830d9))
* **deps:** bump typescript-eslint from 8.73.0 to 8.74.0 ([3419766](https://github.com/dorogoy/zipline-mcp/commit/3419766dd8d7ac8c099ed2efa953f5d9aaef3500))

## [1.12.40](https://github.com/dorogoy/zipline-mcp/compare/v1.12.39...v1.12.40) (2026-11-22)


### Bug Fixes

* block home.arpa and special-use local domains against SSRF ([#303](https://github.com/dorogoy/zipline-mcp/issues/303)) ([e58ac69](https://github.com/dorogoy/zipline-mcp/commit/e58ac69960ea1d967b2a8ca956652964b4d22412))
* block RFC 5156 6bone and legacy Teredo 3ffe::/16 addresses in SSRF filter ([#305](https://github.com/dorogoy/zipline-mcp/issues/305)) ([a0382db](https://github.com/dorogoy/zipline-mcp/commit/a0382db4408ed80c073237eb080bb5b03681db00))
* **deps:** bump file-type from 21.3.2 to 22.3.0 ([d0b575e](https://github.com/dorogoy/zipline-mcp/commit/d0b575e9b0e05a09fbea1639358d43fc30c4c0f2))
* **deps:** bump hono ([66e277b](https://github.com/dorogoy/zipline-mcp/commit/66e277b545a058dd32664d7f5e9057aa189cf607))

## [1.12.39](https://github.com/dorogoy/zipline-mcp/compare/v1.12.38...v1.12.39) (2026-11-05)


### Bug Fixes

* block RFC 9780 Dummy IPv6 Prefix in SSRF host checks ([#296](https://github.com/dorogoy/zipline-mcp/issues/296)) ([3f1437a](https://github.com/dorogoy/zipline-mcp/commit/3f1437a79506b8eed078d3599dd15ee709efb370))
* **deps:** bump @hono/node-server ([128aea2](https://github.com/dorogoy/zipline-mcp/commit/128aea2327823ee16f55e3103edfa32682c5f059))
* IPv6 literal bracket resolution in download pinning ([#299](https://github.com/dorogoy/zipline-mcp/issues/299)) ([a03bfcb](https://github.com/dorogoy/zipline-mcp/commit/a03bfcbea5d3713018fae22b1bb859b771793ee5))

## [1.12.38](https://github.com/dorogoy/zipline-mcp/compare/v1.12.37...v1.12.38) (2026-11-01)


### Bug Fixes

* block RFC 7535 direct delegation AS112 IPv6 SSRF bypass ([#288](https://github.com/dorogoy/zipline-mcp/issues/288)) ([020a7d4](https://github.com/dorogoy/zipline-mcp/commit/020a7d4f012ca4d8951936cfe20ae678d4570c84))
* **deps:** bump typescript-eslint from 8.71.2 to 8.72.1 ([6fc5f91](https://github.com/dorogoy/zipline-mcp/commit/6fc5f919131ea791acc116cc731dae9f623d97c5))
* RFC 9602 SRv6 SIDs IPv6 SSRF Validation Bypass ([#292](https://github.com/dorogoy/zipline-mcp/issues/292)) ([2590e70](https://github.com/dorogoy/zipline-mcp/commit/2590e706654a02328346d4c29ce51fc13f122f6f))

## [1.12.37](https://github.com/dorogoy/zipline-mcp/compare/v1.12.36...v1.12.37) (2026-10-29)


### Bug Fixes

* block RFC 6145/7915 IPv4-translated IPv6 SSRF bypass ([#286](https://github.com/dorogoy/zipline-mcp/issues/286)) ([246a017](https://github.com/dorogoy/zipline-mcp/commit/246a0170e8cd753b8ab17c09b65b01528390ab53))
* block unallocated 2001:4::/32 IPv6 space for SSRF defense-in-depth ([a71a9c5](https://github.com/dorogoy/zipline-mcp/commit/a71a9c556345abd21caae345c3609ed9b30cbea2))

## [1.12.36](https://github.com/dorogoy/zipline-mcp/compare/v1.12.35...v1.12.36) (2026-10-25)


### Bug Fixes

* **deps:** bump the npm_and_yarn group across 1 directory with 5 updates ([e7bfb05](https://github.com/dorogoy/zipline-mcp/commit/e7bfb05928264de895705f0189e96d8705add8c9))
* detect AWS STS temporary access keys in secret scanner ([031d53c](https://github.com/dorogoy/zipline-mcp/commit/031d53c085ae98e06738f11ea583abe7b1ac53c9))

## [1.12.35](https://github.com/dorogoy/zipline-mcp/compare/v1.12.34...v1.12.35) (2026-10-24)


### Bug Fixes

* mask URL-encoded ZIPLINE_TOKEN in sensitive log output ([0ffbbef](https://github.com/dorogoy/zipline-mcp/commit/0ffbbefed13f78fb72af5218b4722c7b4ad1d42a))
* prevent SSRF bypass via uncompressed IPv6 hextets ([#276](https://github.com/dorogoy/zipline-mcp/issues/276)) ([fba4616](https://github.com/dorogoy/zipline-mcp/commit/fba461675991f438aee9bec18eae52e697ca8eb3))
* validate folder pagination page parameter ([#275](https://github.com/dorogoy/zipline-mcp/issues/275)) ([50a69e6](https://github.com/dorogoy/zipline-mcp/commit/50a69e6bc47ab53ba880f3d85f6f83cb5e423e7e))

## [1.12.34](https://github.com/dorogoy/zipline-mcp/compare/v1.12.33...v1.12.34) (2026-10-18)


### Bug Fixes

* catch SandboxPathError in tmp_file_manager to fail securely ([45bd491](https://github.com/dorogoy/zipline-mcp/commit/45bd491b07423be0d9a5a2c16460dd466ea4663b))
* **deps:** bump typescript-eslint from 8.67.0 to 8.71.2 ([abdfe3a](https://github.com/dorogoy/zipline-mcp/commit/abdfe3a743528350306fa8cb5db3ae1547269ae5))

## [1.12.33](https://github.com/dorogoy/zipline-mcp/compare/v1.12.32...v1.12.33) (2026-10-17)


### Bug Fixes

* add dotted IPv4 tail parsing and RFC 8367 / RFC 9374 IPv6 SSRF validation ([#260](https://github.com/dorogoy/zipline-mcp/issues/260)) ([1c9ab06](https://github.com/dorogoy/zipline-mcp/commit/1c9ab066e81d1a7d3ee914631a247bf4d3b5c6c1))
* RFC 9383 ORCHIDv3 Special-Purpose IPv6 SSRF validation bypass ([#261](https://github.com/dorogoy/zipline-mcp/issues/261)) ([4472e9b](https://github.com/dorogoy/zipline-mcp/commit/4472e9b8560d04cac507792e6dd0238900566334))
* SSRF bypass for RFC 7954 LISP EID Space IPv6 addresses ([#262](https://github.com/dorogoy/zipline-mcp/issues/262)) ([ac4f8e9](https://github.com/dorogoy/zipline-mcp/commit/ac4f8e9b1d18b22270d80459ade4281c3d53cb9a))

## [1.12.32](https://github.com/dorogoy/zipline-mcp/compare/v1.12.31...v1.12.32) (2026-10-14)


### Bug Fixes

* expand IPv6 benchmarking address check to RFC 9268 /32 block ([#257](https://github.com/dorogoy/zipline-mcp/issues/257)) ([4bbba2b](https://github.com/dorogoy/zipline-mcp/commit/4bbba2ba0999044ef771c58ea2ac9c3a28602064))
* prevent SSRF bypass via 6to4 dotted quad IPv6 addresses ([#258](https://github.com/dorogoy/zipline-mcp/issues/258)) ([7709a84](https://github.com/dorogoy/zipline-mcp/commit/7709a8452cff1da0b9d0a6ee1d2c24d2ba6194b8))
* refactor 6to4 IPv6 SSRF check to use hextet expansion ([#256](https://github.com/dorogoy/zipline-mcp/issues/256)) ([19fe577](https://github.com/dorogoy/zipline-mcp/commit/19fe577e2f180393f1e9fa1057c1e00640dba720))

## [1.12.31](https://github.com/dorogoy/zipline-mcp/compare/v1.12.30...v1.12.31) (2026-10-11)


### Bug Fixes

* mask sensitive data in get_usage_stats and check_health error responses ([#254](https://github.com/dorogoy/zipline-mcp/issues/254)) ([cbaf1be](https://github.com/dorogoy/zipline-mcp/commit/cbaf1bea0dc88d6491e401033db5223e2fa63120))
* simplify patternName assignment in scanForSecretPatterns ([#253](https://github.com/dorogoy/zipline-mcp/issues/253)) ([4f648e1](https://github.com/dorogoy/zipline-mcp/commit/4f648e1221e3b53695977a588d2c768155c3b08e))

## [1.12.30](https://github.com/dorogoy/zipline-mcp/compare/v1.12.29...v1.12.30) (2026-10-11)


### Bug Fixes

* block RFC 7534, RFC 7450, and RFC 7535 IPv4 ranges in SSRF checks ([3af979a](https://github.com/dorogoy/zipline-mcp/commit/3af979ad45be17d79b57a4d21717501dadcfbcee))
* **deps:** bump @modelcontextprotocol/sdk from 1.31.0 to 1.32.1 ([627fff0](https://github.com/dorogoy/zipline-mcp/commit/627fff0f9b6649c363c4a55a1cfba9df06ea033d))

## [1.12.29](https://github.com/dorogoy/zipline-mcp/compare/v1.12.28...v1.12.29) (2026-10-09)


### Bug Fixes

* block RFC 3068 6to4 anycast relay range in SSRF filter ([#243](https://github.com/dorogoy/zipline-mcp/issues/243)) ([1f63eeb](https://github.com/dorogoy/zipline-mcp/commit/1f63eeb5829e354346ac8505b7cb83c5e06a4a46))
* validate input and add array limits for batch operations ([#245](https://github.com/dorogoy/zipline-mcp/issues/245)) ([52d9645](https://github.com/dorogoy/zipline-mcp/commit/52d96455f01eb1a19e0eaf2764b8d078e752a920))

## [1.12.28](https://github.com/dorogoy/zipline-mcp/compare/v1.12.27...v1.12.28) (2026-10-07)


### Bug Fixes

* add special-purpose IPv6 address block SSRF validation ([#235](https://github.com/dorogoy/zipline-mcp/issues/235)) ([ab8118a](https://github.com/dorogoy/zipline-mcp/commit/ab8118a574cbc8b096e26b6bc24dbc024e78d63b))
* add special-purpose IPv6 address ranges to SSRF validation ([#242](https://github.com/dorogoy/zipline-mcp/issues/242)) ([25be1b1](https://github.com/dorogoy/zipline-mcp/commit/25be1b1f21545812931010f5c48c58ab514264f3))
* **deps:** bump @modelcontextprotocol/sdk ([769c2d6](https://github.com/dorogoy/zipline-mcp/commit/769c2d674efc83196026089bf57ece542ce30d53))
* **deps:** bump fast-uri ([54ac5a7](https://github.com/dorogoy/zipline-mcp/commit/54ac5a7ab5b043bed73edbb1e0f345009bac9683))
* **deps:** bump the npm_and_yarn group across 1 directory with 2 updates ([ac835b4](https://github.com/dorogoy/zipline-mcp/commit/ac835b4ef4c94e3bc0c7830ea5daa2e073658c41))
* **deps:** bump zod from 3.25.76 to 4.6.5 ([a2908ca](https://github.com/dorogoy/zipline-mcp/commit/a2908ca9d08cf6a5de14425f53ac65f23169ef05))

## [1.12.27](https://github.com/dorogoy/zipline-mcp/compare/v1.12.26...v1.12.27) (2026-10-05)


### Bug Fixes

* block RFC 2544 benchmarking and RFC 5737 documentation IPv4 ranges against SSRF ([#228](https://github.com/dorogoy/zipline-mcp/issues/228)) ([47b4dcb](https://github.com/dorogoy/zipline-mcp/commit/47b4dcb4603eae1dac3db3e31ecf15d8b66e1e59))
* detect compressed Teredo IPv6 for SSRF checks ([#231](https://github.com/dorogoy/zipline-mcp/issues/231)) ([d61337e](https://github.com/dorogoy/zipline-mcp/commit/d61337e59811425cb3174413cc95a013a53e225c))
* prevent SSRF validation bypass via RFC 4380 Teredo IPv6 addresses ([ad26119](https://github.com/dorogoy/zipline-mcp/commit/ad26119316233002107f2133fb29c267d43d1102))

## [1.12.26](https://github.com/dorogoy/zipline-mcp/compare/v1.12.25...v1.12.26) (2026-10-03)


### Bug Fixes

* **deps:** bump brace-expansion ([931b027](https://github.com/dorogoy/zipline-mcp/commit/931b0275b7e6fbc3bcd1e29a950559b62e15ae3f))
* pin download DNS and confine local file reads to an allowlist ([#227](https://github.com/dorogoy/zipline-mcp/issues/227)) ([8551932](https://github.com/dorogoy/zipline-mcp/commit/8551932b2836cac7e71aaec0819a08547eec1ceb))

## [1.12.25](https://github.com/dorogoy/zipline-mcp/compare/v1.12.24...v1.12.25) (2026-10-03)


### Bug Fixes

* add maximum length limit to validateId function ([2bc7460](https://github.com/dorogoy/zipline-mcp/commit/2bc746090f247bff62f74508957c706101206d0d))
* prevent SSRF bypass via ISATAP IPv6 transition addresses ([#220](https://github.com/dorogoy/zipline-mcp/issues/220)) ([507a65a](https://github.com/dorogoy/zipline-mcp/commit/507a65ace9b550b0ec541c1ded52486ce6a5a42a))
* prevent SSRF via RFC 8215 NAT64 local prefix ([a7ceaab](https://github.com/dorogoy/zipline-mcp/commit/a7ceaab8f19733eddc4a44af470cc2e7e8ff6d40))
* validate format header to prevent header injection ([bcdcae5](https://github.com/dorogoy/zipline-mcp/commit/bcdcae51a2d76fec89eea23ceede9b1442bf094c))

## [1.12.24](https://github.com/dorogoy/zipline-mcp/compare/v1.12.23...v1.12.24) (2026-09-29)


### Bug Fixes

* **deps:** bump ip-address in the npm_and_yarn group across 1 directory ([f9067f6](https://github.com/dorogoy/zipline-mcp/commit/f9067f67669a3ae220ea54ba48d5b2c105bc3a8a))
* **deps:** bump transitive hono to 4.13.11 ([ddf9f8b](https://github.com/dorogoy/zipline-mcp/commit/ddf9f8b318c8f07ddcfffb0a3e65b834395330ef))
* prevent HTTP header injection in validateDeleteAt ([#213](https://github.com/dorogoy/zipline-mcp/issues/213)) ([78a03fa](https://github.com/dorogoy/zipline-mcp/commit/78a03fa810df9dcb2926252ec749f6f152402235))
* prevent SSRF via 6to4 and NAT64 IPv6 transition addresses ([#217](https://github.com/dorogoy/zipline-mcp/issues/217)) ([e053fd5](https://github.com/dorogoy/zipline-mcp/commit/e053fd51a55c41fb47f159becaf9f3bce0d7154a))

## [1.12.23](https://github.com/dorogoy/zipline-mcp/compare/v1.12.22...v1.12.23) (2026-09-27)


### Bug Fixes

* add input validation for folderId, password, and originalName in file update operation ([#211](https://github.com/dorogoy/zipline-mcp/issues/211)) ([885b7ba](https://github.com/dorogoy/zipline-mcp/commit/885b7ba7884d449c9e5ee4ad0b136a89acb11038))
* validate file and folder IDs against path traversal and control characters ([#209](https://github.com/dorogoy/zipline-mcp/issues/209)) ([4bbb58e](https://github.com/dorogoy/zipline-mcp/commit/4bbb58ecc27de1315f0430bf87c0bdc9af549cbb))

## [1.12.22](https://github.com/dorogoy/zipline-mcp/compare/v1.12.21...v1.12.22) (2026-09-25)


### Bug Fixes

* add strict input validation to folder name schema ([7bfd9d2](https://github.com/dorogoy/zipline-mcp/commit/7bfd9d2cd3bcd2962c08ac5392228e26aeeba517))
* sanitize Error objects in secureLog and mask tool error outputs ([#208](https://github.com/dorogoy/zipline-mcp/issues/208)) ([dc63838](https://github.com/dorogoy/zipline-mcp/commit/dc63838cc802681668d31f1bdebedd1cfbb9a503))

## [1.12.21](https://github.com/dorogoy/zipline-mcp/compare/v1.12.20...v1.12.21) (2026-09-23)


### Bug Fixes

* **deps:** bump jose from 6.1.3 to 6.2.12 ([af0565f](https://github.com/dorogoy/zipline-mcp/commit/af0565fccd7154e57ea2382744b00dc0d8e64761))
* **deps:** bump zod-to-json-schema from 3.25.1 to 3.25.2 ([4d6b3a7](https://github.com/dorogoy/zipline-mcp/commit/4d6b3a7109f47046045993e4e6defcb73f001eb0))
* enforce folder name validation on folder edit ([#200](https://github.com/dorogoy/zipline-mcp/issues/200)) ([98496db](https://github.com/dorogoy/zipline-mcp/commit/98496dbd17f80fc8f3d772427d2e98897deaf922))
* prevent SSRF bypass via IPv6 zone identifiers ([#203](https://github.com/dorogoy/zipline-mcp/issues/203)) ([dd6defd](https://github.com/dorogoy/zipline-mcp/commit/dd6defd4e1746831f8bbf8af5d539af5db339c14))
* reject control characters in password header validation ([#204](https://github.com/dorogoy/zipline-mcp/issues/204)) ([bc7830f](https://github.com/dorogoy/zipline-mcp/commit/bc7830f9f8ff6dc8abfc250f53d9a21f213b6d71))

## [1.12.20](https://github.com/dorogoy/zipline-mcp/compare/v1.12.19...v1.12.20) (2026-09-20)


### Bug Fixes

* resolve relative paths against sandbox root in validateSandboxPath ([#198](https://github.com/dorogoy/zipline-mcp/issues/198)) ([fec323c](https://github.com/dorogoy/zipline-mcp/commit/fec323c1686938deff42e9ac0287700157acf1af))

## [1.12.19](https://github.com/dorogoy/zipline-mcp/compare/v1.12.18...v1.12.19) (2026-09-19)


### Bug Fixes

* prevent path traversal sandbox escape via partial prefix match ([198cfc3](https://github.com/dorogoy/zipline-mcp/commit/198cfc3a0496fa8e5d90d47b4a24def12f7022ff))

## [1.12.18](https://github.com/dorogoy/zipline-mcp/compare/v1.12.17...v1.12.18) (2026-09-18)


### Bug Fixes

* block multicast and reserved IP ranges in SSRF host validation ([#193](https://github.com/dorogoy/zipline-mcp/issues/193)) ([7a8833b](https://github.com/dorogoy/zipline-mcp/commit/7a8833bf4327c726f3a194e0a149d360ed0a040a))
* SSRF filter bypass via alternative IP representations ([#195](https://github.com/dorogoy/zipline-mcp/issues/195)) ([92908c4](https://github.com/dorogoy/zipline-mcp/commit/92908c402a42f0bbdaa8f56cc384e030268f13c0))

## [1.12.17](https://github.com/dorogoy/zipline-mcp/compare/v1.12.16...v1.12.17) (2026-09-16)


### Bug Fixes

* SSRF validation bypasses for IPv4 CGNAT and IPv6 Link-Local/ULA ranges ([#191](https://github.com/dorogoy/zipline-mcp/issues/191)) ([3481b3d](https://github.com/dorogoy/zipline-mcp/commit/3481b3d7bdec51db757d5d1ff662dab9d3708cd8))

## [1.12.16](https://github.com/dorogoy/zipline-mcp/compare/v1.12.15...v1.12.16) (2026-09-15)


### Bug Fixes

* **deps:** bump @modelcontextprotocol/sdk from 1.26.0 to 1.30.0 ([#188](https://github.com/dorogoy/zipline-mcp/issues/188)) ([2d08f47](https://github.com/dorogoy/zipline-mcp/commit/2d08f47df550fb9ccbdd0bb738c59ec585228f29))
* encode folder ID in remote folder API requests ([7849526](https://github.com/dorogoy/zipline-mcp/commit/78495269040fdb861cc19a1508445d18731e589f))
* fix private key secret detection gap for OpenSSH, DSA, and PGP keys ([#186](https://github.com/dorogoy/zipline-mcp/issues/186)) ([f87f382](https://github.com/dorogoy/zipline-mcp/commit/f87f382e3da5a713d2d5d87553387855eb9ee450))

## [1.12.15](https://github.com/dorogoy/zipline-mcp/compare/v1.12.14...v1.12.15) (2026-09-13)


### Bug Fixes

* **security:** detect and redact raw JWT bearer tokens ([f1e9973](https://github.com/dorogoy/zipline-mcp/commit/f1e99732020465088759d92067da89c976f1c1d6))

## [1.12.14](https://github.com/dorogoy/zipline-mcp/compare/v1.12.13...v1.12.14) (2026-09-12)


### Bug Fixes

* **security:** prevent SSRF bypass via IPv4-compatible IPv6 addresses ([d774b57](https://github.com/dorogoy/zipline-mcp/commit/d774b57d18a34d59a4a7a2e6b62284c8552ee059))
* SSRF vulnerability in downloadExternalUrl ([#180](https://github.com/dorogoy/zipline-mcp/issues/180)) ([fcb6b09](https://github.com/dorogoy/zipline-mcp/commit/fcb6b09df7836aa6ceda481bdaa872efb81183bc))

## [1.12.12](https://github.com/dorogoy/zipline-mcp/compare/v1.12.11...v1.12.12) (2026-09-06)


### Bug Fixes

* **deps:** bump @humanfs/node from 0.16.6 to 0.16.8 ([a434d9c](https://github.com/dorogoy/zipline-mcp/commit/a434d9cb4ace488c1fdc8aa5337d433deec1caa9))
* **deps:** bump fast-uri from 3.1.5 to 3.1.7 ([c7aa16b](https://github.com/dorogoy/zipline-mcp/commit/c7aa16b47b02a9727d296f969867cad6ff108db6))
* **deps:** bump qs from 6.15.2 to 6.16.0 ([0199dc2](https://github.com/dorogoy/zipline-mcp/commit/0199dc23ca47fcf806eef59ed21bd31a37941153))

## [1.12.11](https://github.com/dorogoy/zipline-mcp/compare/v1.12.10...v1.12.11) (2026-09-02)


### Bug Fixes

* **check_health:** use Zipline v4 /api/healthcheck endpoint with v3 fallback ([#168](https://github.com/dorogoy/zipline-mcp/issues/168)) ([29feb2c](https://github.com/dorogoy/zipline-mcp/commit/29feb2cd93e0a5393c991d16b34276bd3c3c06b5))

## [1.12.10](https://github.com/dorogoy/zipline-mcp/compare/v1.12.9...v1.12.10) (2026-08-31)


### Bug Fixes

* **deps:** bump @humanfs/core from 0.19.1 to 0.19.2 ([7bd91c2](https://github.com/dorogoy/zipline-mcp/commit/7bd91c2805bbccc51d186e18aaab07fef844d5cc))
* **deps:** bump cors from 2.8.5 to 2.8.6 ([49b1ca3](https://github.com/dorogoy/zipline-mcp/commit/49b1ca30e1fefde7cb782a56ef79d292fdae25dc))

## [1.12.9](https://github.com/dorogoy/zipline-mcp/compare/v1.12.8...v1.12.9) (2026-08-19)


### Bug Fixes

* **deps:** bump typescript-eslint from 8.39.0 to 8.67.0 and remove now-unnecessary type assertions ([b7295b0](https://github.com/dorogoy/zipline-mcp/commit/b7295b06d4f6809ad4d299c3d5c0378f5b568d40))
* **deps:** bump vitest to 3.2.7, tsx to 4.23.12, esbuild to 0.28.2 ([8cd4e44](https://github.com/dorogoy/zipline-mcp/commit/8cd4e44da1dbbf3b4a44be3022ae61030c06eb0f))

## [1.12.8](https://github.com/dorogoy/zipline-mcp/compare/v1.12.7...v1.12.8) (2026-08-15)


### Bug Fixes

* **deps:** bump @hono/node-server from 1.19.13 to 1.19.17 ([b306f99](https://github.com/dorogoy/zipline-mcp/commit/b306f99caf1d16b6ea455fea8f68fa66453fa73a))
* **deps:** bump body-parser from 2.2.2 to 2.3.0 ([7af3c54](https://github.com/dorogoy/zipline-mcp/commit/7af3c5448ec404504a10372847e42ca0228a411c))
* **deps:** bump brace-expansion from 1.1.13 to 1.1.18 ([c867759](https://github.com/dorogoy/zipline-mcp/commit/c867759c28286ce7c88cfba4aba6a946f9f2fe3c))
* **deps:** bump fast-uri from 3.1.0 to 3.1.5 ([f59d682](https://github.com/dorogoy/zipline-mcp/commit/f59d6827c8760544fec7048fee01548416a26fa5))
* **deps:** bump hono from 4.12.14 to 4.13.2 ([8921eea](https://github.com/dorogoy/zipline-mcp/commit/8921eea1c9dbc0ff5afabe83147e0f86470f2772))
* **deps:** bump ip-address and express-rate-limit ([979b194](https://github.com/dorogoy/zipline-mcp/commit/979b19482388d8206465e52fdd8fc1b49096a93b))
* **deps:** bump js-yaml from 4.1.1 to 4.3.1 ([6665dec](https://github.com/dorogoy/zipline-mcp/commit/6665dec73dd5d1f81a988edefdad48fa476134ae))
* **deps:** bump qs from 6.15.0 to 6.15.2 ([67207df](https://github.com/dorogoy/zipline-mcp/commit/67207dfa449081069ef114d8b054b86f724a26d1))
* resolve symlinks in main-module check so npx/bin launches start the server ([#158](https://github.com/dorogoy/zipline-mcp/issues/158)) ([58f8414](https://github.com/dorogoy/zipline-mcp/commit/58f8414af802f8b577b89ef0237792b8563132f4))

## [1.12.7](https://github.com/dorogoy/zipline-mcp/compare/v1.12.6...v1.12.7) (2026-04-18)


### Bug Fixes

* **deps:** bump hono from 4.12.12 to 4.12.14 ([28fc013](https://github.com/dorogoy/zipline-mcp/commit/28fc013cce4949a95caeed44c4f0139d7c34bf11))
* **deps:** bump semver from 7.7.2 to 7.7.4 ([17f529e](https://github.com/dorogoy/zipline-mcp/commit/17f529ed73e720793a67af841924f57a2108da8f))

## [1.12.6](https://github.com/dorogoy/zipline-mcp/compare/v1.12.5...v1.12.6) (2026-04-12)


### Bug Fixes

* **deps:** bump @hono/node-server from 1.19.11 to 1.19.13 ([a08fb0b](https://github.com/dorogoy/zipline-mcp/commit/a08fb0b5d1c96bd13b8e6d9ff84e1f35a5bccfa7))
* **deps:** bump hono from 4.12.8 to 4.12.12 ([9265268](https://github.com/dorogoy/zipline-mcp/commit/9265268b10505bbe169725fdc00707a1ccb03384))

## [1.12.5](https://github.com/dorogoy/zipline-mcp/compare/v1.12.4...v1.12.5) (2026-04-06)


### Bug Fixes

* **deps:** bump @eslint-community/regexpp from 4.12.1 to 4.12.2 ([b9c01c9](https://github.com/dorogoy/zipline-mcp/commit/b9c01c93f875e6c930b80349e05835b532455658))
* **deps:** bump path-to-regexp from 8.4.0 to 8.4.2 ([81c6c47](https://github.com/dorogoy/zipline-mcp/commit/81c6c477236b2ac71ef04a06201f635ac5087c81))

## [1.12.4](https://github.com/dorogoy/zipline-mcp/compare/v1.12.3...v1.12.4) (2026-04-05)


### Bug Fixes

* **deps:** bump brace-expansion from 1.1.12 to 1.1.13 ([834c458](https://github.com/dorogoy/zipline-mcp/commit/834c4582acfba64be0beb41deac24687f6e4cfa6))
* **deps:** bump flatted from 3.4.1 to 3.4.2 ([c40b5e7](https://github.com/dorogoy/zipline-mcp/commit/c40b5e7debcd504026f3073e79ef0e65e5c0832c))
* **deps:** bump path-to-regexp from 8.3.0 to 8.4.0 ([c5d1125](https://github.com/dorogoy/zipline-mcp/commit/c5d11252b63281ad508c94f3cc2d497140510892))
* **deps:** bump picomatch ([b16bbcf](https://github.com/dorogoy/zipline-mcp/commit/b16bbcf050f4cd92c7857a7a1b7b01f1887bb562))
* **deps:** bump pkce-challenge from 5.0.0 to 5.0.1 ([3ab97d5](https://github.com/dorogoy/zipline-mcp/commit/3ab97d557c441976ad084adaab4fbb2c7ae01097))

## [1.12.3](https://github.com/dorogoy/zipline-mcp/compare/v1.12.2...v1.12.3) (2026-03-15)


### Bug Fixes

* **deps:** bump file-type from 21.3.0 to 21.3.2 ([533b32b](https://github.com/dorogoy/zipline-mcp/commit/533b32b405f66e7bc65e1dc2c6f37a020bedfaad))
* **deps:** bump flatted from 3.3.3 to 3.4.1 ([f1dfe29](https://github.com/dorogoy/zipline-mcp/commit/f1dfe29baa037524117dfbbd409b3641b7faf5db))
* **deps:** bump hono from 4.12.5 to 4.12.7 ([4a0e997](https://github.com/dorogoy/zipline-mcp/commit/4a0e997eb65984f7225ad3e0c5227d707023cd25))

## [1.12.2](https://github.com/dorogoy/zipline-mcp/compare/v1.12.1...v1.12.2) (2026-03-06)


### Bug Fixes

* **deps:** bump @hono/node-server from 1.19.9 to 1.19.10 ([2ceda70](https://github.com/dorogoy/zipline-mcp/commit/2ceda70a753a0198e1eea6a58a5e3dce438fca3b))
* **deps:** bump express-rate-limit from 8.2.1 to 8.3.0 ([cda35fc](https://github.com/dorogoy/zipline-mcp/commit/cda35fc6528588d5aa6a2b795750ce072ee0cb96))
* **deps:** bump qs from 6.14.1 to 6.15.0 ([0176411](https://github.com/dorogoy/zipline-mcp/commit/01764110c980f9841501cc8b5367dafb05c2bcd9))

## [1.12.1](https://github.com/dorogoy/zipline-mcp/compare/v1.12.0...v1.12.1) (2026-03-04)


### Bug Fixes

* **refactor:** Migrate to NodeNext module resolution and update import spe… ([#93](https://github.com/dorogoy/zipline-mcp/issues/93)) ([f05e048](https://github.com/dorogoy/zipline-mcp/commit/f05e04881c925edced0f1f8c23a19635ae7fa7f4))

## [1.12.0](https://github.com/dorogoy/zipline-mcp/compare/v1.11.3...v1.12.0) (2026-03-04)


### Features

* Add comprehensive content validation for external URL downloads, checking MIME type, allowed extensions, and secrets. (story 3.2) ([0010316](https://github.com/dorogoy/zipline-mcp/commit/00103160abf59f5ca40d9e180698c2e43afbd52a))
* Add comprehensive tests and documentation for detailed file metadata retrieval, including expiration and view limits. (story 4.3) ([053442d](https://github.com/dorogoy/zipline-mcp/commit/053442dfa6843e20f64aa8d4c2fe4858adf52528))
* **api:** add format normalization and validation ([215aa38](https://github.com/dorogoy/zipline-mcp/commit/215aa386255e72db572d3de693e94c677d69054f))
* **api:** add HTTP client for file uploads ([53b6074](https://github.com/dorogoy/zipline-mcp/commit/53b607470ea8ecf03d828809c119807eb1d797f4))
* **api:** add upload options and remove preview tool ([4bc271a](https://github.com/dorogoy/zipline-mcp/commit/4bc271adc9f0742b9ffe017e2a662473e51b304e))
* **api:** detect mime type for uploads ([b87738a](https://github.com/dorogoy/zipline-mcp/commit/b87738a7106a2a075ae9a06a50be0604d4a0149c))
* **api:** enforce allowed file extensions for uploads ([1324f9b](https://github.com/dorogoy/zipline-mcp/commit/1324f9bc9f5244b112b630fcfe4b7956c76f30ca))
* **api:** implement enhanced header validation ([17c4c69](https://github.com/dorogoy/zipline-mcp/commit/17c4c695b7c2d3744f1e2e3f1e9cb60e658d2364))
* **api:** Implement usage statistics endpoint with dual API calls and comprehensive error handling ([1ae9d96](https://github.com/dorogoy/zipline-mcp/commit/1ae9d96d55a17cbbf70f7adb9cccaf12691bbecf))
* **api:** strengthen header validation and http client ([c6098fc](https://github.com/dorogoy/zipline-mcp/commit/c6098fc8c18cb799973a5e2ee22172b4ca544e36))
* **api:** wire ZIPLINE_TOKEN and ZIPLINE_ENDPOINT for uploads ([109064e](https://github.com/dorogoy/zipline-mcp/commit/109064e6378ee7f00757c4851edc8ab524772b0f))
* **batch:** Add batch file operations with security and tests ([e0facf5](https://github.com/dorogoy/zipline-mcp/commit/e0facf5812a547a1c7fc2a58de4b605c019bb917))
* **cache:** Implement folder metadata caching with TTL-based expiration ([48a375d](https://github.com/dorogoy/zipline-mcp/commit/48a375d227ee83e87c0ff9c2cf87a0e1c7a9096a))
* **cache:** Implement time-bound result caching for file lists with TTL-based expiration ([d106fd7](https://github.com/dorogoy/zipline-mcp/commit/d106fd7624061d0a76d24ab384979e493b889c9a))
* **config:** add env override for extensions ([a8caaf0](https://github.com/dorogoy/zipline-mcp/commit/a8caaf0e4ddd4598fe2c314dfac967ad04ca136e))
* **folder-management:** Implement folder deletion with comprehensive test coverage and validation ([2ea8274](https://github.com/dorogoy/zipline-mcp/commit/2ea8274449879b5b594b0ad53fbab499d050fbcc))
* **folder-management:** Implement folder editing with comprehensive test coverage and validation ([902282b](https://github.com/dorogoy/zipline-mcp/commit/902282b4119d4b6ed102c1fa29d0f001f4c84887))
* **folder-management:** Implement folder information retrieval with comprehensive test coverage ([54a6ea1](https://github.com/dorogoy/zipline-mcp/commit/54a6ea1ed6df64fe7aafed2ab69901d036e013bf))
* **folder-management:** Implement folder listing with security and error handling ([bbfd1e9](https://github.com/dorogoy/zipline-mcp/commit/bbfd1e97f3441378774089ff021c3d550c7d7e65))
* Foundation and core security ([#71](https://github.com/dorogoy/zipline-mcp/issues/71)) ([4b47350](https://github.com/dorogoy/zipline-mcp/commit/4b47350f200ee92941d03dfa58fee78c0f5df73d))
* **health:** Complete host health status indicator implementation ([47cf898](https://github.com/dorogoy/zipline-mcp/commit/47cf898f7e48fe5085b795aab430d7b058af8371))
* **health:** Implement host health status indicator with structured responses ([05f22ad](https://github.com/dorogoy/zipline-mcp/commit/05f22ad36b4274912de7d2dfa4ccb3f05ba0636e))
* **http:** add support for originalName header ([16d2f62](https://github.com/dorogoy/zipline-mcp/commit/16d2f62db78ffa1eee6a233f0990aaa56bd89938))
* **httpClient:** extend mime type detection and update sandbox message ([d9958b2](https://github.com/dorogoy/zipline-mcp/commit/d9958b2e64396eac3c35f7d6a930ece6dc1abd42))
* **httpClient:** implement downloadExternalUrl ([5ef4e0e](https://github.com/dorogoy/zipline-mcp/commit/5ef4e0e6eb68c436758c885aacdbbc14ce4a878f))
* **http:** use mime-types for mime type detection ([3d769fb](https://github.com/dorogoy/zipline-mcp/commit/3d769fb2c3b7ba0f71d6d92bf428c7fcf16efebc))
* Implement external URL download to sandbox, updating core logic, tool definition, and tests, along with new feature documentation and sprint status. ([556c237](https://github.com/dorogoy/zipline-mcp/commit/556c23716bf139f691af43268fe502e6421bde85))
* Implement file property updates including folder movement, add security masking to error handling, and enhance test coverage for Story 4.4. ([4f85be5](https://github.com/dorogoy/zipline-mcp/commit/4f85be5e147ca7e447efa59385f0d748200f842c))
* Implement file search functionality by adding comprehensive tests, updating file operation error handling, and documenting the feature. (story 4.2) ([fdc30eb](https://github.com/dorogoy/zipline-mcp/commit/fdc30eb9b23f9115a97d1d217f2f86d1736660f3))
* Implement robust error handling for Zipline API responses in file listing by mapping HTTP status codes to specific MCP errors. (story 4.1) ([f2d62db](https://github.com/dorogoy/zipline-mcp/commit/f2d62db27e77d62aae17b91082279f99022adcaa))
* Implement single file deletion with security fixes and enhanced test coverage ([29688d1](https://github.com/dorogoy/zipline-mcp/commit/29688d13939bb56e13999ad413b247982a681610))
* Refine and verify download timeout and large file handling, including updated tests and documentation. (story 3.3) ([94aa102](https://github.com/dorogoy/zipline-mcp/commit/94aa1020fbc49527dab5a3f68380b197b6115973))
* **remote-folders:** add remote folder management tool ([88ab00c](https://github.com/dorogoy/zipline-mcp/commit/88ab00ce9b923a545b66d81919fa4bf7cb6def7a))
* **remoteFolders:** add createFolder API ([67d26f0](https://github.com/dorogoy/zipline-mcp/commit/67d26f0b7ee3c57da5142e8fc6fec0fa0af737b4))
* **remoteFolders:** add deleteFolder support ([13b12b2](https://github.com/dorogoy/zipline-mcp/commit/13b12b21c6fa251d8113bedeee88100ddfd4aab7))
* **remoteFolders:** add edit folder support ([e9f7a2d](https://github.com/dorogoy/zipline-mcp/commit/e9f7a2d2d8c8a9c222e48548d7c089953856b000))
* **remoteFolders:** add getFolder and INFO command support ([e50495a](https://github.com/dorogoy/zipline-mcp/commit/e50495aa80213609f3f523de8fc71b0daa0486cd))
* **remoteFolders:** add INFO command file listing ([f7ce048](https://github.com/dorogoy/zipline-mcp/commit/f7ce0488757a7822f02e5f8a001c6acabcec8d23))
* **sandbox:** add per-user sandboxing ([f8e2bc3](https://github.com/dorogoy/zipline-mcp/commit/f8e2bc30848ac141ea0ec939c3335b3a75ddce79))
* **sandbox:** introduce sandboxUtils module and integrate ([ca11a6e](https://github.com/dorogoy/zipline-mcp/commit/ca11a6ef20300f28a9481090bd16609206900cd9))
* **sandbox:** return full sandbox paths in outputs ([bf1aee4](https://github.com/dorogoy/zipline-mcp/commit/bf1aee4654436e220aa7f0f4c438552cbe495d1e))
* **tmp_file_manager:** add DELETE command ([dbd2afe](https://github.com/dorogoy/zipline-mcp/commit/dbd2afe7fba3ad86856bd662c62584a5c0073963))
* **tmp_file_manager:** add PATH command ([ec098df](https://github.com/dorogoy/zipline-mcp/commit/ec098df7e1649db3a5dd8277fe525e3cc7b6050f))
* **tmp_file_manager:** add sandboxed tmp file manager tool ([d568a04](https://github.com/dorogoy/zipline-mcp/commit/d568a04252614ba9b4803d5858c63f3c47ab0bf9))
* **upload:** enhance file upload and validation tools with detailed ([5e16794](https://github.com/dorogoy/zipline-mcp/commit/5e16794af3e68e4cf318386e3e2a665a17760262))
* **userFiles:** add get/update/delete user file tools ([f49ce5e](https://github.com/dorogoy/zipline-mcp/commit/f49ce5eb0e0b558e99b3b329f07da73c935fe375))
* **userFiles:** add list_user_files tool and tests ([85b67fa](https://github.com/dorogoy/zipline-mcp/commit/85b67fa310c78847dcb7def1fdb16d27fcc463cd))


### Bug Fixes

* add more extensions ([eeb56ed](https://github.com/dorogoy/zipline-mcp/commit/eeb56ed0de4999bf63803bc5501b09766831dcc7))
* **api:** add security best practices ([28cf823](https://github.com/dorogoy/zipline-mcp/commit/28cf823f5dd3c801117651a62112e9560031ca51))
* **api:** correct blob creation and file validation ([436a3bc](https://github.com/dorogoy/zipline-mcp/commit/436a3bc6ade63712b604b6c5c42ceaa518ece657))
* **config:** track version in src/index.ts ([dd8ac2a](https://github.com/dorogoy/zipline-mcp/commit/dd8ac2a5802e955ad6a9ee2e2478a2cd0c19e4b4))
* **deps:** bump @modelcontextprotocol/sdk from 1.17.2 to 1.25.2 ([1b74a37](https://github.com/dorogoy/zipline-mcp/commit/1b74a3789de195abba545ed583ac8e216b08472d))
* **deps:** bump @modelcontextprotocol/sdk from 1.17.2 to 1.25.2 ([d26db89](https://github.com/dorogoy/zipline-mcp/commit/d26db89f2edc08e65f1f326b42fef058d6b8b28a))
* **deps:** bump @modelcontextprotocol/sdk from 1.25.2 to 1.26.0 ([173996d](https://github.com/dorogoy/zipline-mcp/commit/173996da5df86c34865bd5029ab90deab95ae6fe))
* **deps:** bump ajv from 6.12.6 to 6.14.0 ([5666fe9](https://github.com/dorogoy/zipline-mcp/commit/5666fe98bffb094afcd0824093357cd1a99d6f8f))
* **deps:** bump body-parser from 2.2.0 to 2.2.1 ([d9c5ae0](https://github.com/dorogoy/zipline-mcp/commit/d9c5ae0fda9a9cfbb20d7b66bf3de7679cfa74ce))
* **deps:** bump esbuild and vitest ([#20](https://github.com/dorogoy/zipline-mcp/issues/20)) ([a87ded9](https://github.com/dorogoy/zipline-mcp/commit/a87ded934be3fad8de102700b73d8405008a8435))
* **deps:** bump eventsource-parser from 3.0.3 to 3.0.6 ([559fd51](https://github.com/dorogoy/zipline-mcp/commit/559fd51eedc86ace0cb51fc1b57bd2ce045f8659))
* **deps:** bump hono from 4.11.5 to 4.11.7 ([6c9438e](https://github.com/dorogoy/zipline-mcp/commit/6c9438e5abdeb34a412837a79fdd06bc6c6b170f))
* **deps:** bump hono from 4.11.8 to 4.12.0 ([daf8cb6](https://github.com/dorogoy/zipline-mcp/commit/daf8cb669e1a00843366ab0802776f3afaee0b3d))
* **deps:** bump js-yaml from 4.1.0 to 4.1.1 ([3d78914](https://github.com/dorogoy/zipline-mcp/commit/3d78914a856075fa8eaa35a5b975befe954b006c))
* **deps:** bump minimatch from 3.1.2 to 3.1.5 ([1957bef](https://github.com/dorogoy/zipline-mcp/commit/1957bef856e15eb76aed2180aa1ec3ce11569db4))
* **deps:** bump qs from 6.14.0 to 6.14.1 ([1ed3fe5](https://github.com/dorogoy/zipline-mcp/commit/1ed3fe5801fc38c0e4f04ec9c85f8ef709350008))
* **deps:** bump qs from 6.14.1 to 6.14.2 ([748a15b](https://github.com/dorogoy/zipline-mcp/commit/748a15bd2305b1f4aeeffb9b46a184d3edb9d8c3))
* **deps:** bump zod from 3.25.76 to 4.0.17 ([4831858](https://github.com/dorogoy/zipline-mcp/commit/4831858c24965d4416449aff6f2b1195f18a7ba9))
* **folder-management:** Add missing error mappings and validation for folder creation ([bc9ee40](https://github.com/dorogoy/zipline-mcp/commit/bc9ee4083523736c3a1931941eb1c4b8c14b4624))
* Revert "fix(deps): bump zod from 3.25.76 to 4.0.17" ([#6](https://github.com/dorogoy/zipline-mcp/issues/6)) ([2c286ee](https://github.com/dorogoy/zipline-mcp/commit/2c286eee6c6dafa93a22adb9d457031d13ec7487))
* update model information related to user files and IDs ([8563751](https://github.com/dorogoy/zipline-mcp/commit/8563751e100d34d76afe899a572f5ff21c5b85fa))
* **userFiles:** add URL normalization utility ([553a674](https://github.com/dorogoy/zipline-mcp/commit/553a67437211e96aa381e7795e1c8591e4d699b8))

## [1.11.3](https://github.com/dorogoy/zipline-mcp/compare/v1.11.2...v1.11.3) (2026-03-04)


### Bug Fixes

* **deps:** bump hono from 4.11.8 to 4.12.0 ([daf8cb6](https://github.com/dorogoy/zipline-mcp/commit/daf8cb669e1a00843366ab0802776f3afaee0b3d))

## [1.11.2](https://github.com/dorogoy/zipline-mcp/compare/v1.11.1...v1.11.2) (2026-03-04)


### Bug Fixes

* **deps:** bump ajv from 6.12.6 to 6.14.0 ([5666fe9](https://github.com/dorogoy/zipline-mcp/commit/5666fe98bffb094afcd0824093357cd1a99d6f8f))

## [1.11.1](https://github.com/dorogoy/zipline-mcp/compare/v1.11.0...v1.11.1) (2026-03-04)


### Bug Fixes

* **deps:** bump minimatch from 3.1.2 to 3.1.5 ([1957bef](https://github.com/dorogoy/zipline-mcp/commit/1957bef856e15eb76aed2180aa1ec3ce11569db4))

## [1.11.0](https://github.com/dorogoy/zipline-mcp/compare/v1.10.0...v1.11.0) (2026-02-22)


### Features

* **api:** Implement usage statistics endpoint with dual API calls and comprehensive error handling ([1ae9d96](https://github.com/dorogoy/zipline-mcp/commit/1ae9d96d55a17cbbf70f7adb9cccaf12691bbecf))
* **cache:** Implement folder metadata caching with TTL-based expiration ([48a375d](https://github.com/dorogoy/zipline-mcp/commit/48a375d227ee83e87c0ff9c2cf87a0e1c7a9096a))
* **cache:** Implement time-bound result caching for file lists with TTL-based expiration ([d106fd7](https://github.com/dorogoy/zipline-mcp/commit/d106fd7624061d0a76d24ab384979e493b889c9a))
* **health:** Complete host health status indicator implementation ([47cf898](https://github.com/dorogoy/zipline-mcp/commit/47cf898f7e48fe5085b795aab430d7b058af8371))
* **health:** Implement host health status indicator with structured responses ([05f22ad](https://github.com/dorogoy/zipline-mcp/commit/05f22ad36b4274912de7d2dfa4ccb3f05ba0636e))

## [1.10.0](https://github.com/dorogoy/zipline-mcp/compare/v1.9.4...v1.10.0) (2026-02-21)


### Features

* Add comprehensive content validation for external URL downloads, checking MIME type, allowed extensions, and secrets. (story 3.2) ([0010316](https://github.com/dorogoy/zipline-mcp/commit/00103160abf59f5ca40d9e180698c2e43afbd52a))
* Add comprehensive tests and documentation for detailed file metadata retrieval, including expiration and view limits. (story 4.3) ([053442d](https://github.com/dorogoy/zipline-mcp/commit/053442dfa6843e20f64aa8d4c2fe4858adf52528))
* **batch:** Add batch file operations with security and tests ([e0facf5](https://github.com/dorogoy/zipline-mcp/commit/e0facf5812a547a1c7fc2a58de4b605c019bb917))
* **folder-management:** Implement folder deletion with comprehensive test coverage and validation ([2ea8274](https://github.com/dorogoy/zipline-mcp/commit/2ea8274449879b5b594b0ad53fbab499d050fbcc))
* **folder-management:** Implement folder editing with comprehensive test coverage and validation ([902282b](https://github.com/dorogoy/zipline-mcp/commit/902282b4119d4b6ed102c1fa29d0f001f4c84887))
* **folder-management:** Implement folder information retrieval with comprehensive test coverage ([54a6ea1](https://github.com/dorogoy/zipline-mcp/commit/54a6ea1ed6df64fe7aafed2ab69901d036e013bf))
* **folder-management:** Implement folder listing with security and error handling ([bbfd1e9](https://github.com/dorogoy/zipline-mcp/commit/bbfd1e97f3441378774089ff021c3d550c7d7e65))
* Foundation and core security ([#71](https://github.com/dorogoy/zipline-mcp/issues/71)) ([4b47350](https://github.com/dorogoy/zipline-mcp/commit/4b47350f200ee92941d03dfa58fee78c0f5df73d))
* Implement external URL download to sandbox, updating core logic, tool definition, and tests, along with new feature documentation and sprint status. ([556c237](https://github.com/dorogoy/zipline-mcp/commit/556c23716bf139f691af43268fe502e6421bde85))
* Implement file property updates including folder movement, add security masking to error handling, and enhance test coverage for Story 4.4. ([4f85be5](https://github.com/dorogoy/zipline-mcp/commit/4f85be5e147ca7e447efa59385f0d748200f842c))
* Implement file search functionality by adding comprehensive tests, updating file operation error handling, and documenting the feature. (story 4.2) ([fdc30eb](https://github.com/dorogoy/zipline-mcp/commit/fdc30eb9b23f9115a97d1d217f2f86d1736660f3))
* Implement robust error handling for Zipline API responses in file listing by mapping HTTP status codes to specific MCP errors. (story 4.1) ([f2d62db](https://github.com/dorogoy/zipline-mcp/commit/f2d62db27e77d62aae17b91082279f99022adcaa))
* Implement single file deletion with security fixes and enhanced test coverage ([29688d1](https://github.com/dorogoy/zipline-mcp/commit/29688d13939bb56e13999ad413b247982a681610))
* Refine and verify download timeout and large file handling, including updated tests and documentation. (story 3.3) ([94aa102](https://github.com/dorogoy/zipline-mcp/commit/94aa1020fbc49527dab5a3f68380b197b6115973))


### Bug Fixes

* **deps:** bump qs from 6.14.1 to 6.14.2 ([748a15b](https://github.com/dorogoy/zipline-mcp/commit/748a15bd2305b1f4aeeffb9b46a184d3edb9d8c3))
* **folder-management:** Add missing error mappings and validation for folder creation ([bc9ee40](https://github.com/dorogoy/zipline-mcp/commit/bc9ee4083523736c3a1931941eb1c4b8c14b4624))

## [1.9.4](https://github.com/dorogoy/zipline-mcp/compare/v1.9.3...v1.9.4) (2026-02-07)


### Bug Fixes

* **deps:** bump @modelcontextprotocol/sdk from 1.25.2 to 1.26.0 ([173996d](https://github.com/dorogoy/zipline-mcp/commit/173996da5df86c34865bd5029ab90deab95ae6fe))
* **deps:** bump hono from 4.11.5 to 4.11.7 ([6c9438e](https://github.com/dorogoy/zipline-mcp/commit/6c9438e5abdeb34a412837a79fdd06bc6c6b170f))

## [1.9.3](https://github.com/dorogoy/zipline-mcp/compare/v1.9.2...v1.9.3) (2026-02-01)


### Bug Fixes

* **deps:** bump @modelcontextprotocol/sdk from 1.17.2 to 1.25.2 ([1b74a37](https://github.com/dorogoy/zipline-mcp/commit/1b74a3789de195abba545ed583ac8e216b08472d))
* **deps:** bump @modelcontextprotocol/sdk from 1.17.2 to 1.25.2 ([d26db89](https://github.com/dorogoy/zipline-mcp/commit/d26db89f2edc08e65f1f326b42fef058d6b8b28a))

## [1.9.2](https://github.com/dorogoy/zipline-mcp/compare/v1.9.1...v1.9.2) (2026-01-24)


### Bug Fixes

* **deps:** bump body-parser from 2.2.0 to 2.2.1 ([d9c5ae0](https://github.com/dorogoy/zipline-mcp/commit/d9c5ae0fda9a9cfbb20d7b66bf3de7679cfa74ce))
* **deps:** bump js-yaml from 4.1.0 to 4.1.1 ([3d78914](https://github.com/dorogoy/zipline-mcp/commit/3d78914a856075fa8eaa35a5b975befe954b006c))
* **deps:** bump qs from 6.14.0 to 6.14.1 ([1ed3fe5](https://github.com/dorogoy/zipline-mcp/commit/1ed3fe5801fc38c0e4f04ec9c85f8ef709350008))

## [1.9.1](https://github.com/dorogoy/zipline-mcp/compare/v1.9.0...v1.9.1) (2026-01-14)


### Bug Fixes

* **deps:** bump eventsource-parser from 3.0.3 to 3.0.6 ([559fd51](https://github.com/dorogoy/zipline-mcp/commit/559fd51eedc86ace0cb51fc1b57bd2ce045f8659))

## [1.9.0](https://github.com/dorogoy/zipline-mcp/compare/v1.8.0...v1.9.0) (2025-08-28)


### Features

* **remoteFolders:** add INFO command file listing ([f7ce048](https://github.com/dorogoy/zipline-mcp/commit/f7ce0488757a7822f02e5f8a001c6acabcec8d23))

## [1.8.0](https://github.com/dorogoy/zipline-mcp/compare/v1.7.3...v1.8.0) (2025-08-27)


### Features

* **remote-folders:** add remote folder management tool ([88ab00c](https://github.com/dorogoy/zipline-mcp/commit/88ab00ce9b923a545b66d81919fa4bf7cb6def7a))
* **remoteFolders:** add createFolder API ([67d26f0](https://github.com/dorogoy/zipline-mcp/commit/67d26f0b7ee3c57da5142e8fc6fec0fa0af737b4))
* **remoteFolders:** add deleteFolder support ([13b12b2](https://github.com/dorogoy/zipline-mcp/commit/13b12b21c6fa251d8113bedeee88100ddfd4aab7))
* **remoteFolders:** add edit folder support ([e9f7a2d](https://github.com/dorogoy/zipline-mcp/commit/e9f7a2d2d8c8a9c222e48548d7c089953856b000))
* **remoteFolders:** add getFolder and INFO command support ([e50495a](https://github.com/dorogoy/zipline-mcp/commit/e50495aa80213609f3f523de8fc71b0daa0486cd))
* **upload:** enhance file upload and validation tools with detailed ([5e16794](https://github.com/dorogoy/zipline-mcp/commit/5e16794af3e68e4cf318386e3e2a665a17760262))

## [1.7.3](https://github.com/dorogoy/zipline-mcp/compare/v1.7.2...v1.7.3) (2025-08-16)


### Bug Fixes

* **userFiles:** add URL normalization utility ([553a674](https://github.com/dorogoy/zipline-mcp/commit/553a67437211e96aa381e7795e1c8591e4d699b8))

## [1.7.2](https://github.com/dorogoy/zipline-mcp/compare/v1.7.1...v1.7.2) (2025-08-16)


### Bug Fixes

* update model information related to user files and IDs ([8563751](https://github.com/dorogoy/zipline-mcp/commit/8563751e100d34d76afe899a572f5ff21c5b85fa))

## [1.7.1](https://github.com/dorogoy/zipline-mcp/compare/v1.7.0...v1.7.1) (2025-08-15)


### Bug Fixes

* **api:** add security best practices ([28cf823](https://github.com/dorogoy/zipline-mcp/commit/28cf823f5dd3c801117651a62112e9560031ca51))

## [1.6.0](https://github.com/dorogoy/zipline-mcp/compare/v1.5.0...v1.6.0) (2025-08-14)


### Features

* **sandbox:** return full sandbox paths in outputs ([bf1aee4](https://github.com/dorogoy/zipline-mcp/commit/bf1aee4654436e220aa7f0f4c438552cbe495d1e))
* **tmp_file_manager:** add DELETE command ([dbd2afe](https://github.com/dorogoy/zipline-mcp/commit/dbd2afe7fba3ad86856bd662c62584a5c0073963))

## [1.5.0](https://github.com/dorogoy/zipline-mcp/compare/v1.4.1...v1.5.0) (2025-08-13)


### Features

* **http:** add support for originalName header ([16d2f62](https://github.com/dorogoy/zipline-mcp/commit/16d2f62db78ffa1eee6a233f0990aaa56bd89938))

## [1.4.1](https://github.com/dorogoy/zipline-mcp/compare/v1.4.0...v1.4.1) (2025-08-12)


### Bug Fixes

* **deps:** bump esbuild and vitest ([#20](https://github.com/dorogoy/zipline-mcp/issues/20)) ([a87ded9](https://github.com/dorogoy/zipline-mcp/commit/a87ded934be3fad8de102700b73d8405008a8435))

## [1.4.0](https://github.com/dorogoy/zipline-mcp/compare/v1.3.0...v1.4.0) (2025-08-12)


### Features

* **config:** add env override for extensions ([a8caaf0](https://github.com/dorogoy/zipline-mcp/commit/a8caaf0e4ddd4598fe2c314dfac967ad04ca136e))
* **http:** use mime-types for mime type detection ([3d769fb](https://github.com/dorogoy/zipline-mcp/commit/3d769fb2c3b7ba0f71d6d92bf428c7fcf16efebc))

## [1.3.0](https://github.com/dorogoy/zipline-mcp/compare/v1.2.0...v1.3.0) (2025-08-11)


### Features

* **httpClient:** implement downloadExternalUrl ([5ef4e0e](https://github.com/dorogoy/zipline-mcp/commit/5ef4e0e6eb68c436758c885aacdbbc14ce4a878f))

## [1.2.0](https://github.com/dorogoy/zipline-mcp/compare/v1.1.1...v1.2.0) (2025-08-11)


### Features

* **httpClient:** extend mime type detection and update sandbox message ([d9958b2](https://github.com/dorogoy/zipline-mcp/commit/d9958b2e64396eac3c35f7d6a930ece6dc1abd42))
* **sandbox:** add per-user sandboxing ([f8e2bc3](https://github.com/dorogoy/zipline-mcp/commit/f8e2bc30848ac141ea0ec939c3335b3a75ddce79))
* **sandbox:** introduce sandboxUtils module and integrate ([ca11a6e](https://github.com/dorogoy/zipline-mcp/commit/ca11a6ef20300f28a9481090bd16609206900cd9))
* **tmp_file_manager:** add PATH command ([ec098df](https://github.com/dorogoy/zipline-mcp/commit/ec098df7e1649db3a5dd8277fe525e3cc7b6050f))

## [1.1.1](https://github.com/dorogoy/zipline-mcp/compare/v1.1.0...v1.1.1) (2025-08-10)


### Bug Fixes

* **config:** track version in src/index.ts ([dd8ac2a](https://github.com/dorogoy/zipline-mcp/commit/dd8ac2a5802e955ad6a9ee2e2478a2cd0c19e4b4))

## [1.1.0](https://github.com/dorogoy/zipline-mcp/compare/v1.0.3...v1.1.0) (2025-08-10)


### Features

* **api:** add upload options and remove preview tool ([4bc271a](https://github.com/dorogoy/zipline-mcp/commit/4bc271adc9f0742b9ffe017e2a662473e51b304e))

## [1.0.3](https://github.com/dorogoy/zipline-mcp/compare/v1.0.2...v1.0.3) (2025-08-10)


### Bug Fixes

* Revert "fix(deps): bump zod from 3.25.76 to 4.0.17" ([#6](https://github.com/dorogoy/zipline-mcp/issues/6)) ([2c286ee](https://github.com/dorogoy/zipline-mcp/commit/2c286eee6c6dafa93a22adb9d457031d13ec7487))

## [1.0.2](https://github.com/dorogoy/zipline-mcp/compare/v1.0.1...v1.0.2) (2025-08-10)


### Bug Fixes

* **deps:** bump zod from 3.25.76 to 4.0.17 ([4831858](https://github.com/dorogoy/zipline-mcp/commit/4831858c24965d4416449aff6f2b1195f18a7ba9))

## [1.0.1](https://github.com/dorogoy/zipline-mcp/compare/v1.0.0...v1.0.1) (2025-08-09)


### Bug Fixes

* **api:** correct blob creation and file validation ([436a3bc](https://github.com/dorogoy/zipline-mcp/commit/436a3bc6ade63712b604b6c5c42ceaa518ece657))

# 1.0.0 (2025-08-09)


### Bug Fixes

* add more extensions ([eeb56ed](https://github.com/dorogoy/zipline-mcp/commit/eeb56ed0de4999bf63803bc5501b09766831dcc7))


### Features

* **api:** add format normalization and validation ([215aa38](https://github.com/dorogoy/zipline-mcp/commit/215aa386255e72db572d3de693e94c677d69054f))
* **api:** add HTTP client for file uploads ([53b6074](https://github.com/dorogoy/zipline-mcp/commit/53b607470ea8ecf03d828809c119807eb1d797f4))
* **api:** detect mime type for uploads ([b87738a](https://github.com/dorogoy/zipline-mcp/commit/b87738a7106a2a075ae9a06a50be0604d4a0149c))
* **api:** enforce allowed file extensions for uploads ([1324f9b](https://github.com/dorogoy/zipline-mcp/commit/1324f9bc9f5244b112b630fcfe4b7956c76f30ca))
* **api:** implement enhanced header validation ([17c4c69](https://github.com/dorogoy/zipline-mcp/commit/17c4c695b7c2d3744f1e2e3f1e9cb60e658d2364))
* **api:** strengthen header validation and http client ([c6098fc](https://github.com/dorogoy/zipline-mcp/commit/c6098fc8c18cb799973a5e2ee22172b4ca544e36))
* **api:** wire ZIPLINE_TOKEN and ZIPLINE_ENDPOINT for uploads ([109064e](https://github.com/dorogoy/zipline-mcp/commit/109064e6378ee7f00757c4851edc8ab524772b0f))
* **tmp_file_manager:** add sandboxed tmp file manager tool ([d568a04](https://github.com/dorogoy/zipline-mcp/commit/d568a04252614ba9b4803d5858c63f3c47ab0bf9))
