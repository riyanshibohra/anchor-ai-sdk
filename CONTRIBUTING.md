# Contributing

Three rules, the ones this repo actually enforces.

1. **Write the reason down.** Every API change lands with a numbered entry in
   [`DECISIONS.md`](DECISIONS.md), classified Architectural, Cosmetic or Misc,
   and naming the test that catches a regression. A change whose reason is not
   written is a change the next reader will undo.

2. **Keep the package consumer-neutral.** No `process.env` reads, no product
   infrastructure imports (`apps/`, `pg`, `ioredis`, `bullmq`, `drizzle-orm`),
   third-party SDKs behind their own subpath, and no product nouns in source or
   fixtures. `tests/unit/genericity.test.ts` enforces this, so the fix for a hit
   is generic code, never a whitelisted file.

3. **Prove it before you send it.** Run `npm run typecheck && npm test`, keep CI
   green, and add a case under `tests/unit/` for a bug fix. Prefix the commit
   with the area it touches (`engine:`, `tools:`, `sandbox:`, `docs:`).

Docker conformance (`npm test -- docker-sandbox`) needs a local daemon and live
Heyo tests need `HEYO_TOKEN`, `HEYO_NAMESPACE`, `HEYO_SERVER` and
`RUN_LIVE_HEYO_TESTS=1`; both are CI-gated and skip without their setup.
