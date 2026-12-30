# ChliseHub emergency distribution

Temporary GitHub distribution for Growblox Premium, Growlock Premium and Growblox Legacy.
The original source backup remains private. This repository contains encoded runtime artifacts.

## Loaders

Premium automatically selects Growblox or Growlock:

```lua
script_key = "YOUR_EMERGENCY_KEY"
loadstring(game:HttpGet("https://raw.githubusercontent.com/Chlise01/chlisehub-distribution/main/premium.lua"))(script_key)
```

For Growblox Legacy use `legacy.lua` instead of `premium.lua`.
The emergency key is supplied separately. Normal paid keys are not accepted by this temporary channel.

## Expiration and limits

- Created: 2026-12-30T07:33:48Z
- Expires: 2026-12-31T07:33:48Z
- One shared key; no user, account or device limit.
- Expiration is fixed, not extended by restarting or rejoining. An active loader rechecks every minute.
- This emergency mode uses the device clock and client-side checks. Obfuscation is not encryption and
  this does not provide the original server-enforced licensing guarantees.
- No customer key database, GitHub token or account configuration is published here.
- Emergency key cache uses a separate filename and does not overwrite saved paid keys.
- Auto Return in these artifacts reloads from GitHub. Normal feature configuration remains compatible.

Versions: Growblox Premium b321, Growlock Premium b255, Legacy 245 punch1/experience1/level1.
Gameplay behavior is inherited from those snapshots. This channel changes distribution and emergency
access only. Use the normal authenticated channel after the original key service recovers.
