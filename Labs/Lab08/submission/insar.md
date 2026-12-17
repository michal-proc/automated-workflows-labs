# Katowice InSAR

![Wrapped phase and transect](insar.png)

Median coherence near the fringe at 18.532 E, 50.032 N was 0.64. No transect point shared the reference component, so the LOS profile was empty.

### SQLite Query 1

| Coherence threshold | Usable pixels | QC |
|---|---:|---|
| 0.35 | 199058 | Rejected |
| 0.55 | 130711 | Rejected |

Raising the threshold reduced coverage from 4.48% to 2.94%, both below 15%. Both checks used the same attempt (`attempt-a16b9e425c394cf3b4d79428478238d1`).

The scenes first meet at Back-Geocoding. Changing `snap.coh_range` would require a new interferogram. Query 2 confirmed that the January pair reused the 20 December `split_orbit` result.
