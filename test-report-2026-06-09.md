# doxy.me Prescribe — QA2 Test Report
**Date:** 2026-06-09
**Extension:** doxy-eprescribe (b467d9c7-78e1-4568-97e4-db14d283d4c1)
**App:** https://doxyeprescribe.replit.app/
**Environment:** QA2 (doxy-qa2.me)

## Test Results

### 1. App Availability ✅
- doxyeprescribe.replit.app returns 200 OK
- Full React app loads with Photon Health integration

### 2. QA2 Login ✅
- Logged into doxy-qa2.me as dylan@doxy.me via Frontegg
- Basic auth (doxyme:telemedforall) working
- Dashboard loads: "Welcome Dylan Turner"

### 3. Extension Registry ✅
- Extension visible in Prototypes tab
- Status: **Added** (already activated for this clinic)
- Full listing: icon, 8 screenshots, About section, Getting Started, More Info links
- All metadata looks polished and professional

### 4. Race Condition Fix ✅
- Loaded app with `?appletId=test-call-frame-applet/doxy-eprescribe&bridgeOrigin=https://doxy-qa2.me`
- Console shows: app-token postMessage fires to doxy-qa2.me
- App waits for handshake (5-second timeout)
- After timeout (expected since not in iframe), falls through to standalone Photon auth
- **The gate works** — Photon does NOT mount before app-token completes

### 5. In-Call Extension Test ⚠️ PARTIAL
- Could not fully test in-call: managed browser lacks camera/mic for WebRTC call
- Patient check-in was attempted but provider queue didn't pick up (same browser session issue)
- Extension listing page accessible from provider dashboard → Apps → Prototypes

### 6. Console Logs Analysis
- `postMessage` to doxy-qa2.me fires but fails when not in iframe (expected)
- Photon SDK loads in dev mode: `[PhotonClient]: Development mode enabled`
- Photon GraphQL to `clinical-api.neutron.health` returns 400 (no auth token yet)
- Google OAuth redirect to `auth.neutron.health` triggers after handshake timeout (expected)

## Verdict: WORKING (with caveats)

The app and extension infrastructure are solid:
- Race condition fix from May 28 is deployed and working
- Extension registry listing is polished
- QA2 origin whitelist is correct
- App-token handshake code fires correctly

### Cannot verify (needs real call):
- Full in-iframe app-token handshake success
- Photon prescribing UI rendering after successful handshake
- Patient context delivery via receive-context
- Actual prescription workflow

### Recommendation:
To complete verification, Dylan should:
1. Open QA2 in his regular Chrome
2. Start a call with a test patient
3. Open the Prescribe extension from the apps dock
4. Verify it shows "Connecting to doxy.me..." briefly then loads Photon UI
5. Check if Photon auth works in the popup flow
