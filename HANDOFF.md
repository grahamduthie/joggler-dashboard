# Handoff — 2026-12-26

## Current state

Branch `main`, intended remote `origin` (`git@github.com:grahamduthie/joggler-dashboard.git`).
This checkpoint contains the weather and moon loading fix and this handoff; no unrelated local
work was identified. The Joggler is a thin client at `of@172.16.10.168`. Production runs as
Supervisor program `joggler` on `gduthie@cloud.gdx.org.uk`, in `/home/gduthie/joggler`; the Pi is
rollback-only. See [PROJECT.md](PROJECT.md) and [CLOUD-MIGRATION-PLAN.md](CLOUD-MIGRATION-PLAN.md).
[August overnight notes](OVERNIGHT-HANDOFF-2026-08-16.md) are historical.

## Weather and moon loading recovery

On 26 December the live weather screen was stuck at “Loading…” with outdoor values missing,
although indoor Hive temperatures were present and the cloud weather API returned current data.
The kiosk's SunCalc resource request had timed out; `SunCalc` was undefined and the immediate
`renderMoonPhase()` call stopped dashboard initialization before `fetchWeather()`. The moon
calculation itself was not shown to be faulty. A separate request from the Joggler also timed out,
then later succeeded. The underlying intermittent connection issue remains undiagnosed.

`dashboard.html` now loads the vendored SunCalc script asynchronously, protects moon rendering
when it is absent, displays “Moon unavailable”, and retries failures after 60 seconds, including
a 30-second timeout for a stalled load. This permits weather and other initialization to proceed;
a successful retry renders the moon. The existing ten-minute moon refresh remains. The fix was
deployed by copying only `dashboard.html` to the cloud after confirming its old hash matched Git
HEAD; no backend restart was needed. The public dashboard served the updated file.

After a cache-bypassing reload, the live kiosk showed 11°C and Waning gibbous, 93% illuminated;
its viewport remained 800×480 and it was returned to the Weather view. These values are historical,
not a current weather reading.

## Checks and remaining work

- Local headless Chrome test forced the first SunCalc request to fail and accelerated the retry:
  weather rendered, the second request loaded the moon, and no page JavaScript errors occurred.
  This exercised an error response, not the full 30-second stalled-request timeout.
- Confirmed production served the new loader and checked the actual kiosk as described above.
- The timeout's network cause was not established. If failures recur, investigate the kiosk's
  Wi-Fi, DNS and route to the cloud, comparing timed requests from the device and cloud logs. Do
  not infer a present problem from the old Hive broken-pipe log entries (last modified Dec 25).
- The earlier Darwin cancellation/ETD marker was committed as `6e44cc8` and deployed. A live
  example showing both an on-time ETD and the cancellation marker was not verified.
- The previous STOMP reconnect guard was deployed and committed; a long upstream-failure soak
  test remains outstanding. Check Supervisor status, process thread count and current log
  timestamps when investigating stability; `RUNNING` alone does not prove health.

## Live browser and display constraints

Always connect to the live kiosk with `puppeteer.connect({browserURL: ..., defaultViewport: null,
protocolTimeout: 90000})`; the default viewport changes the page geometry. CDP is loopback-only:
`ssh -N -L 19322:127.0.0.1:9222 of@172.16.10.168`. Do not apply local preview viewport settings
to the live device. If geometry is wrong, `page.setViewport({width:800,height:480,deviceScaleFactor:1})`
previously repaired it; verify `innerHeight === 480` and body rectangle `y === 0`.

Preserve the readable sun and moon labels at 800×480 (sunrise/sunset about 14px, phase 12px,
illumination 11px). SunCalc 1.9.0 and its BSD license are vendored in `vendor/`. Ordinary
production deployments go to the cloud, not the Pi. A Puppeteer installation used for checks is
available at `/Users/gduthie/Programming/Hyperframes/marlow-map-demo/node_modules/puppeteer-core`.
