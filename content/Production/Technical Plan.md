---
unlisted: true
---

# Technical Plan

| Topic | Decision |
|---|---|
| Engine | Unity 6.7 LTS |
| Networking | Photon, with dedicated servers from the start. Which Photon product: open |
| Platforms | Quest 3, Quest 3S, Steam Frame, PC VR |
| Performance | 120 fps on Quest, about 8.3 ms per frame. Steam Frame and PC VR targets: open |
| Test headsets | Quest 3, Quest 3S, Steam Frame, Vive, Index and other PC VR headsets |
| Render pipeline | Open |
| Source control for the game | Open |

# First tests

1. Photon works in Unity 6.7 LTS with a dedicated server.
2. 12 placeholder avatars hold 120 fps on a Quest 3S and a Quest 3.
