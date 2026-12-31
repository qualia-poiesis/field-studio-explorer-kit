<!-- Copyright (c) 2026 Timothy Charles Holborn. Licensed under CC BY-NC-ND 4.0 -->
# Model Completion Claims — `field-studio-explorer-kit`

- **Timestamp (UTC):** `2026-12-29T00:53:51.539474+00:00`
- **Maturity Tier:** `M1` (Track B `SOTA-11` verified binary upgrade; human art review pending)
- **Art Approval:** `"PENDING_HUMAN_REVIEW"` (never self-awarded)
- **License / Policy:** `CC-BY-NC-ND-4.0` / `PC-PAYDOWN-1.0`

## Artifact SHA-256 & Metrics
- **Primary Runtime `.10d`:** `dist/field-studio-explorer-kit-pbr.10d` (`a2f328dfb884861d823aebb98a3dfc89a796231f44c428acf7fb03de24ad0bc8`, `46272` B, `non_render_ratio=0.0`)
- **Sealed `.hmc` (`QBDL` v1):** `dist/field-studio-explorer-kit.hmc` (`3831f67c3ae7a1c7ab83dbfd9a23428a0aa68002c9ee4b98b4eac9dfeed91eac`, `138301440` B, `ktx2_count=6`, `res=2048x2048`)
- **Geometry:** `604` verts, `1180` tris, `dims=[1.4357, 1.81, 0.9723]`, `min_y=0.0`
- **UV Coverage:** `u=[0.051, 0.98]`, `v=[0.02, 0.98]` (`96.0%` V)
- **Materials:** `2` (`MAT5` unit factor lock `base_color=[1,1,1,1]`, `roughness=1.0`, `TXVR 0x0412`)
- **Skeletal Rig:** `has_skl2=True`

## Delivery Targets (`REQ-ASSET-01`)
| Target | Path | Status | Evidence |
|---|---|---|---|
| **Open Master (Editable)** | `dist/open-master/field-studio-explorer-kit-open-master.json` | Sealed | `master_10d` + source `.vibe` + `.qar` backup |
| **Film (`H5`)** | `dist/derivatives/field-studio-explorer-kit-film-h5.10d` | Generated | `sha256=140ca3b6b5065f31...` |
| **Open-World Game (`H4` slim)** | `dist/derivatives/field-studio-explorer-kit-game-h4-slim.10d` | Generated | `sha256=a2f328dfb884861d...` |
| **Cartoon (Stylized)** | `dist/derivatives/field-studio-explorer-kit-cartoon.10d` | Generated | `sha256=c0e7852fdaf6be1f...` |

## Honest Open IDs
- `HG-4`: Human visual art acceptance (`art_approval: "PENDING_HUMAN_REVIEW"`).
- Note: Procedural PBR texture synthesis / neural-v2 promotion completed; hero photogrammetry/sculpting polish remains open for human art-director sign-off.
