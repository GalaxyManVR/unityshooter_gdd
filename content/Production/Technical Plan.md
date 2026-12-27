---
unlisted: true
---

# Technical Plan

| Topic | Decision |
|---|---|
| Engine | Unity 6.7 LTS |
| Networking | Photon Fusion 2 on dedicated servers. Epic Online Services only later, if needed |
| Platforms | Quest 3, Quest 3S, Steam Frame, PC VR, with cross-play |
| Players per match | 18 first, then 60, maybe more |
| Performance | 120 fps on Quest, about 8.3 ms per frame. Steam Frame and PC VR targets: open |
| Test headsets | Quest 3, Quest 3S, Steam Frame, Vive, Index and other PC VR headsets |
| Server host | Open |
| Render pipeline | Open |
| Source control for the game | Open |

# First tests

1. Photon Fusion 2 works in Unity 6.7 LTS with a dedicated server.
2. 18 placeholder avatars hold 120 fps on a Quest 3S and a Quest 3.
3. The same test with 60 avatars, to learn early what has to be simplified.

# Reference

Photon has a battle royale sample for up to 200 players, called BR200. Study how it handles many players before building our own.
