# droidpod-slim

A tailnet-only slim build of [HyunSeob/droidpod](https://github.com/HyunSeob/droidpod) (MIT),
with gated ports and scoped-lease hardening.

Status: prepared for publication as `drqebas-crypto/droidpod-slim`. Not pushed.

Suggested repository description: `Tailnet-only slim build of DroidPod with scoped-lease hardening`
Suggested topics: `android`, `droidpod`, `tailscale`, `accessibility`, `mcp`

## What this is

A fork of DroidPod (`me.hyunseob.droidpod`) built and installed as a second package,
`me.hyunseob.droidpod.slim`, so it can run side by side with the original on the same phone.
The work covers four things:

1. A slim package that coexists with the original app.
2. A tailnet-only network posture: the MCP listener is served on the phone's own tailnet
   interface with TLS, Funnel disabled, no public ingress.
3. A gated port change so the slim build does not collide with the original's listeners.
4. Scoped-lease hardening: a scope model for paired clients, plus the fixes found while
   exercising it on a real device.

## Contents, in the order it was built

| Stage | Artefact | sha256 |
| --- | --- | --- |
| PR1: scope model | `droidpod-pr1.patch` | (patch hash on the build host) |
| PR1 ports, release | `droidpod-slim-pr1-ports-release.apk`, 22,305,649 B | `b36ded23d2bcaf52fdb626e9cda91c50270520fbd86d0bf0dfa985ae3bba8344` |
| PR2: notification and foreground hardening | `droidpod-pr1-pr2.patch`; slim package `droidpod-slim-pr2-hold.apk`, 22,125,434 B | `b093fa919d7a582dd9b605a18f28d232003ba7b93af826fe97cc2840bb21d051` |
| Foreground-binding fix and owner allowlist picker | `allowlist-ui.patch`; `droidpod-slim-allowlist.apk`, 22,133,626 B | `1683523c185d8904626a30324875e74a7a923ee42964497c8749a25737646b18` |
| Tailnet HTTPS listener restored | `https-restore.patch`; `droidpod-slim-https.apk`, 22,141,818 B | `fab38ab1a680d4ad0e870185687ee5bd5c6f8ce90b0fe8ba2a26c451b36f0956` |

All builds share the same slim signer certificate
(`75:89:F7:95:8F:7D:5F:6E:32:8B:29:07:73:B0:F2:EA:C5:F9:6E:2A:4B:2F:6B:1F:45:6B:2B:83:72:9F:8E:3E`),
package `me.hyunseob.droidpod.slim`, versionCode 38, minSdk 28, targetSdk 36, arm64.

## What the hardening does

- **Scope bits per action.** Every phone RPC maps to a required bit (`screen:read`,
  `screen:capture`, `act:tap`, `act:type`, `act:swipe`, `act:key`, `notify:read`,
  `notify:reply`). `read_list` needs swipe and read together, because it returns list text.
- **Sub-action gating.** `global_action` is limited to `back`, `wake`, `lock` and
  `dismiss_notifications`. Launcher, recents, shade and quick settings are refused as
  ungrantable to a scoped token, and `back` is bound to the foreground app.
- **Foreground binding.** Read, capture and input actions are checked against the live
  application windows, not against a package the caller declares: every live app window must
  be in both the lease allowlist and the owner allowlist, and an empty or unreadable window set
  denies. The check runs at dispatch and again at execution.
- **Package allowlists.** Lease allowlist intersect owner allowlist, re-read per RPC.
  Notification actions bind to the notification's own package and are one-per-notification per
  lease. `open_url` binds to the resolved handler package and denies when no handler can be
  resolved (a chooser has no bindable destination). `open_app` binds to the resolved package,
  not the query string.
- **No content piggyback.** `return_tree` is stripped from input results and the failure path
  cannot attach a screen when the lease lacks `screen:read`; screenshots require
  `screen:capture`.
- **Owner allowlist with a picker.** The only write path to the allowlist is an in-app picker;
  nothing seeds it programmatically, own packages are dropped from it, and a fresh install
  denies everything until the owner picks a package.
- **Protected own UI.** Both flavours' own screens are protected from remote operation and
  capture, and the check matches the package actually installed.
- **Tailnet-only transport.** HTTPS on the tsnet interface with a certificate provisioned
  through the local client, Funnel explicitly refused, no public listener.

## What was verified on the device

- Installed build hashes verified on the phone, not just on the build host, at each stage.
- Original package untouched throughout (`4bdb4aeb…425e`), data and pairing preserved across
  updates.
- Options validation rejects unknown arguments, missing actions and out-of-range values before
  dispatch.
- Token-scope denials on a scoped seat: `screen:read`, `notify:read`, `screen:read`+`act:swipe`
  and `act:tap` each refuse the action that needs them.
- `global_action` home refused as ungrantable to a scoped token.
- Owner allowlist empty on a fresh install: the preference key was absent until the picker was
  used, and the picker round trip (set one package, later clear it) left it empty again.
- Bridge audit records carry tool, caller, phone, outcome, latency and an arguments hash only,
  never parameters or content.

## What is not proven

- Toggle persistence beyond a single set-and-clear round trip, and reboot persistence.
- Soak duration and token refresh.
- A positive scoped path end to end (a lease doing real work on an allowlisted app) beyond the
  single Settings round trip.
- The one-per `notification_action` claim on a real notification; the binding was exercised
  only against a stale key, which denied as `notification_gone`.
- Typing and click-by-selector paths.

## Attribution and licence

Forked from [HyunSeob/droidpod](https://github.com/HyunSeob/droidpod), MIT License.
The upstream licence text and copyright notice are carried verbatim in `LICENSE`, and the
upstream project is credited in the README. This fork adds no upstream changes of its own
beyond the patches listed above, and none of them have been offered upstream.
