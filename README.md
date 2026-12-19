# Neutrl Redemption Tracker (NUSD / sNUSD) — archived final report

**Status: archived Dec 19, 2026.** The redemption window closed Nov 14, 2026. Automated refreshes are paused:
the hourly GitHub Actions workflow is disabled and its schedule trigger removed, and the daily morning-update and
reserve-watch routines are paused. The site stays online as a permanent reference:
https://theyoungcrews.github.io/neutrl-redemption-tracker/

Static, single-page tracker showing how much NUSD/sNUSD was redeemed through Neutrl's 0.51-USDC redemption
contract, compared with positions held at the freeze snapshot.

## Final numbers (onchain data through block 26,665,244, Dec 19, 2026, 10:15 AM ET)
| Metric | Final |
|---|---|
| sNUSD snapshot holders redeemed | 186 / 483 wallets (38.5%), 33.32% of their snapshot capital |
| All snapshot holders redeemed | 725 / 1,599 wallets (45.3%), 41.98% of snapshot capital |
| USDC paid out | $15,714,907.75 (1,136 redemptions by 1,024 wallets; 30,813,544.62 NUSD burned) |
| USDC deposited to the reserve | $17,569,919.96 (last top-up: $4.56M on Oct 21, 2026) |
| USDC reserve remaining | $1,855,012.21 (no top-up after Oct 21, nothing swept) |
| Redemption rate | 0.51 USDC per NUSD (set once at deployment, never changed) |
| Contract pause state | not paused (paused() = false); last paused/unpaused Sep 17 at reopen |
| Blacklisted wallet 0xb0bf…9a9a | ~$13.21M still held, never moved, never redeemed |
| After the Nov 14 close (Nov 15 – Dec 19) | 105 redemptions by 81 wallets, $113,714.75 USDC |
| Since the Nov 20 refresh (block 26,458,077) | 77 redemptions by 54 wallets, $60,376.50 USDC |
| Last redemption seen | block 26,665,074, Dec 19, 2026, 9:41 AM ET, $127.00 USDC |

Strata Neutrl tranches at the same block: srNUSD supply 4,407.23 (5,463.70 NUSD of assets, rate 1.2397 NUSD);
148 srNUSD withdrawals by 137 owners since the wipe, 1,664,713.35 NUSD. jrNUSD is written down (~0 NUSD per share),
275,451.69 shares outstanding, withdrawals disabled. Strata exits settle in sNUSD/NUSD, not Neutrl portal USDC.

Note: the contract was never paused after the close, so redemptions can still happen after this snapshot.

## Timeline
- Aug 13, 2026: Neutrl froze NUSD and sNUSD after a reserve shortfall.
- Sep 17, 2026: redemptions reopened at 0.51 USDC per NUSD.
- Oct 1, 2026: tracker published on GitHub Pages; hourly Actions refresh started.
- Oct 21, 2026: Neutrl topped the reserve up by $4.56M USDC (total funding $17.57M).
- Nov 5, 2026: daily update routines paused.
- Nov 6–13, 2026: late whale rush, $2.20M USDC paid; five snapshot whales took $1.88M.
- Nov 14, 2026: expected close.
- Dec 14, 2026: last successful hourly Actions refresh (block 26,629,493). Later runs failed because the free
  public RPCs tightened limits (Tenderly caps keyless eth_getLogs at 1,500 blocks; PublicNode requires a token
  for archive requests; drpc free allows 100 blocks).
- Dec 19, 2026: final refresh, site and README turned into the archived final report, Actions workflow disabled.

## Branches and layout
- **main** = what GitHub Pages serves (index.html, og.png, favicon.svg, apple-touch-icon.png, llms.txt, .nojekyll) + the workflow.
- **tracker** = pipeline code + incremental data state. THIS directory is a git checkout of `tracker`
  (`.gitignore` is a whitelist; secrets, .venv, .tools, logs, site/ are never committed).
  Raw logs are stored as append-only 100k-block segments in `data/segments/` (`logstore.py pack|unpack`
  converts to/from the `data/logs_*.json` files pull_logs.py/compute.py use).
- Page design ("Option B", Oct 1, 2026): Instrument Serif / Geist / Geist Mono, palette #0B0A0F / #F2EEE6 /
  green #5BE49B, purple #B69CFF sparingly. Hero ring = one dot per sNUSD snapshot wallet, green = redeemed.
  The archived page shows an "archived" status bar, a Final Report block near the top, and the window marked closed.

## Refreshing again (manual only)
Nothing runs on a schedule. To update by hand:
    .venv/bin/python logstore.py unpack
    .venv/bin/python pull_logs.py && .venv/bin/python compute.py > data/last_compute.log
    .venv/bin/python record_history.py --history data/history_hourly.jsonl
    .venv/bin/python build.py && .venv/bin/python ci_check.py
    .venv/bin/python logstore.py pack && git commit -am "..." && git push origin tracker
    ./publish_pages.sh --force        # publishes site/ to main
`rpc.py` requests eth_getLogs in 1,500-block chunks (the Tenderly keyless cap as of Dec 2026) and falls back to
the Flashbots public RPC (max 2,000 blocks). The Final Report block on the page contains fixed text, so update it
too if the data is refreshed.

## Files
- `rpc.py`              keyless JSON-RPC helper (Tenderly public gateway, 1,500-block chunks; Flashbots fallback)
- `pull_logs.py`        incremental raw log pull -> `data/logs_*.json` (NUSD, sNUSD, NusdRedemption, AssetReserve, AssetLock, USDC flows to/from reserve, Strata srNUSD/jrNUSD Withdraw+Deposit, NeutrlCDO deposit/withdraw flags)
- `label_contracts.py`  one-off: EOA / EIP-7702 / contract detection + Blockscout names for snapshot holders -> `data/address_meta.json`
- `compute.py`          all metrics -> `data/dashboard_data.json`
- `build.py` + `template.html` -> `site/index.html` (data embedded, Chart.js from jsDelivr, pre-rendered with headless Chrome),
  `site/og.png` (1200x630 share card), favicon, `site/llms.txt`.
- `logstore.py`         log state <-> git-friendly segments; `ci_check.py` pre-publish sanity checks
- `record_history.py`   appends headline snapshots to a history file
- `publish_pages.sh`    manual publish of site/ to the `main` branch
- `refresh.sh`          local sync/rebuild wrapper (a plain `./refresh.sh` discards local data changes and syncs from GitHub)

## Key onchain facts (Ethereum mainnet)
- NUSD 0xE556ABa6fe6036275Ec1f87eda296BE72C811BCE; sNUSD 0x08EFCC2F3e61185D0EA7F8830B3FEc9Bfa2EE313 (Silo 0x6cdFC009AB1c5f8114A8aA0117A7E6FCbB35bb9B)
- NusdRedemption 0xB3f07D3392102fC23264a78e2A1A8B6421123828 (rate 0.51e18), USDC AssetReserve 0xfEE69fa9C94B9D967390a4F4144E2746603eC1Ed
- AssetLock 0x99161BA892ECae335616624c84FAA418F64FF9A6 (looked through); Strata sNUSDStrategy 0x3cef2c09c4fad37e9bdd86cd9810c3042fb5de88; srNUSD 0x65a44528e8868166401eA08b549E19552af589dB; jrNUSD 0xFC807058A352b61aEef6A38e2D0fC3990225E772; NeutrlCDO 0x7b6c960cf185fb27ECb91c174FAe065978beDd10
- Freeze: sNUSD Paused() block 25,745,732 (2026-08-13 11:14:59 UTC). Snapshot = end of block 25,745,731.
- Reopen: sNUSD cooldown -> 1s block 25,997,006; NusdRedemption Unpaused block 25,997,438 (2026-09-17 13:14:23 UTC).

## Strata senior / junior (srNUSD / jrNUSD)
Onchain tranche metrics for Strata's Neutrl market, shown alongside the Neutrl portal holder stats.

**Contracts** (from [Strata docs](https://docs.strata.markets/technical-documentation/contracts-details), Ethereum mainnet):
- srNUSD `0x65a44528e8868166401eA08b549E19552af589dB` (senior)
- jrNUSD `0xFC807058A352b61aEef6A38e2D0fC3990225E772` (junior, first-loss)
- NeutrlCDO `0x7b6c960cf185fb27ECb91c174FAe065978beDd10`
- NeutrlStrategy / sNUSDStrategy `0x3CeF2c09c4fAD37E9bdD86CD9810c3042fB5DE88`

**What is measured** (compute.py `strata`):
- Outstanding supply and NUSD-denominated assets / exchange rate via ERC-4626 `totalSupply`, `totalAssets`, `convertToAssets(1e18)` at the freeze snapshot, the wipe block, and head
- Strategy sNUSD `balanceOf` × sNUSD share rate vs srNUSD `totalAssets` (senior coverage)
- Post-wipe `Withdraw` events (wallet/owner counts, shares burned, assets in NUSD accounting units)
- Deposit/withdrawal enable flags from CDO `DepositsStateChanged` / `WithdrawalsStateChanged`

**Wipe block**: `26013480` — first block where jrNUSD `totalAssets` ≤ 1 NUSD and srNUSD/NUSD ≈ `1.239711522681`.

**Limitations**: contract accounting rates are not a guaranteed USDC recovery at 0.51; junior share supply can remain after write-down.
