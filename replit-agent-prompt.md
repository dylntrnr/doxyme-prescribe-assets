# Replit Agent Prompt: Fix Prescribe Auth for Embedded Mode

## Problem
When the Prescribe app loads inside a doxy.me call (iframe), Photon Health's Auth0/Google OAuth fails with a 403 because Google blocks OAuth inside cross-origin iframes. The app needs to skip Photon's browser-based auth when embedded and use the doxy.me app-token identity instead.

## Current Flow (Broken)
1. App loads in doxy.me iframe with `?appletId=...&bridgeOrigin=...`
2. App-token handshake fires → receives JWT with provider identity
3. App-token resolves → Photon `<photon-client>` mounts
4. Photon triggers Auth0 → Google OAuth redirect → **403 in iframe**

## Desired Flow
1. App loads in doxy.me iframe with `?appletId=...&bridgeOrigin=...`
2. App-token handshake fires → receives JWT with `identity.legacyUserId`
3. **If app-token succeeds:** Skip Photon browser auth entirely. Use the provider identity from the app-token to authenticate with Photon's API server-side. The `<photon-client>` should mount in an already-authenticated state.
4. **If app-token fails (standalone mode):** Fall back to current Photon Auth0 flow (popup or redirect)

## Implementation

### Option A: Server-side Token Exchange (Recommended)
Add a backend endpoint `/auth/app-token` that:
1. Receives the doxy.me app-token JWT
2. Validates it (check signature, expiry)
3. Extracts `identity.legacyUserId` to identify the provider
4. Uses Photon's server-side API (with the app's `CLIENT_ID` and `CLIENT_SECRET`) to create a session for that provider
5. Returns an access token that `<photon-client>` can use directly

This is how the Async VDOT app handles it — see the pattern at `doxy-record.replit.app`:
```javascript
// After receiving app-token:
const response = await fetch("/auth/app-token", {
  method: "POST",
  body: JSON.stringify({ token: appTokenJwt })
});
if (response.provider) {
  // Auto-signed in, skip browser auth
  setProvider(response.provider);
}
```

### Option B: Popup-Only Auth (Simpler but requires user action)
When embedded (appletId is present), force Photon auth to use a popup window instead of iframe redirect:
1. Detect embedded mode from appletId
2. When Photon needs auth, open `doxyeprescribe.replit.app/?photon-auth-popup=1` in a new window
3. User completes Google OAuth in the popup
4. Popup sends tokens back to the parent via postMessage
5. Parent receives tokens, stores in localStorage, remounts `<photon-client>`

Note: The popup auth component (`Ep()`) already exists in the code but isn't triggering correctly in embedded mode. The `<photon-auth-button>` click interception code runs but Photon redirects the iframe before the popup opens.

### Key Files to Modify
- `src/App.tsx` (or equivalent) — where `<photon-client>` is mounted
- `src/hooks/useDoxyBridge.ts` (or equivalent) — where app-token is processed  
- Server: add `/auth/app-token` endpoint
- Environment: ensure `PHOTON_CLIENT_SECRET` is set for server-side API calls

### Photon Health API References
- Client ID: `a5QS0MdwImJ7YNfNKzebPijOOCvDeWhu`
- Org ID: `org_jCW2gaoqXU9opESg`
- API: `clinical-api.neutron.health/graphql`
- Auth domain: `auth.neutron.health`

### Testing
After implementing, test by loading:
`https://doxyeprescribe.replit.app/?appletId=test-call-frame-applet/doxy-eprescribe&bridgeOrigin=https://doxy-qa2.me`

When loaded inside doxy-qa2.me in a call, the app should:
1. Show "Connecting to doxy.me..." briefly
2. Auto-authenticate using the app-token
3. Show the Photon prescribing UI — no Google OAuth popup or redirect
