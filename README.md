# ForgeTwin Studio · Interactive 3D WebGL Industrial Simulators & Digital Twin Assets

> **Live Storefront & Interactive Quote Estimator**: https://wznb618-glitch.github.io/forgetwin-3d/  
> **Demo 01 · 30-Chute Automated Sortation Line (3D WebGL)**: https://wznb618-glitch.github.io/forgetwin-3d/demos/sorting-line-3d.html  
> **Demo 02 · AI Vision Sequential Packing & Manual QC Line (3D WebGL)**: https://wznb618-glitch.github.io/forgetwin-3d/demos/ai-vision-packing-3d.html  
> **Demo 03 · Smart Plant WMS / MES / Cloud ERP Sandbox (3D WebGL)**: https://wznb618-glitch.github.io/forgetwin-3d/demos/smart-factory-erp-3d.html  
> **53-Model Industrial Digital Twin Catalog & Live 3D GLB Inspector**: https://wznb618-glitch.github.io/forgetwin-3d/demos/asset-gallery.html  
> **Free 3-Model Industrial GLB Starter Sample (GitHub Release)**: https://github.com/wznb618-glitch/forgetwin-3d/releases/tag/v1.0.0

Turn 2D CAD layouts, packaging machinery specs, and MES/ERP workflows into **single-file, offline-ready Three.js 3D interactive simulators** that run natively in Chrome and Edge—with zero servers, zero installs, and zero trade-show Wi-Fi failures.

---

## 3 Flagship Live Interactive 3D Simulators + Live GLB Inspector

### 1. 30-Chute Automated Sortation Line (`demos/sorting-line-3d.html`)
- **Bilateral Cross-Belt Sorting**: 28 normal chutes + 2 end reject chutes (E1/E2) with synchronized lift actuators, flush end-reject ramps, overhead scan gantry, and automatic tote cycling.
- **Interactive Test Parcel Injection**: Pick any target chute (01–28), weight (3.5–15 kg), and single/dual barcode orientation.
- **4 Fault Interlock Scenarios**: No-Read, Oversize, Conveyor Jam Interlock Stop, and Double-Feed with manual QC audit log + 1-click CSV telemetry export.
- **Visual & Audio Engineering**: Overhead orthographic Picture-in-Picture tracking camera, 8 camera presets, live 3D HMI canvas readout with instant rate/pause sync, and procedural Web Audio plant acoustics (~815 KB single offline HTML).

### 2. AI Vision Sequential Packing & Manual QC Review Line (`demos/ai-vision-packing-3d.html`)
- **Overhead Machine Vision Inspection**: Real-time camera scan portal inspecting 3 multi-slot kit specs (`MECHA-01`, `RACER-02`, `DUAL-03`) with zero-float seating and automated case packing.
- **Anomaly Detection & Reject Routing**: Trigger 4 deterministic visual inspection faults, push flagged cartons flush via twin-stage telescoping diverter into the red reject lane, and resolve them at the interactive `QC-01` Manual Review desk with sealed release.
- **Trade-Show Ready**: Self-contained offline Three.js HTML (~1.01 MB) with clean `?embed=1` iframe preview mode, camera presets, and CSV export.

### 3. Smart Plant WMS / MES / Cloud ERP 3D Sandbox (`demos/smart-factory-erp-3d.html`)
- **ApexFoods Full-Plant Digital Twin**: End-to-end 500-case order lifecycle (`SO-AF-20261230-01`, unified `$84,750` financial telemetry across 3D LED wall, 2D PiP & ERP workbench) bridging 6 physical factory zones with 14 Cloud ERP modules & Business Object Studio SQL schema writebacks.
- **Dual Interactive Modes**: Gamified Onboarding Adventure mode (5 chapters / 12 quests) + Free 8-Act Sandbox mode for executive pre-sales demos and operator training.
- **Interactive Depth**: Collision-free AGV fleet, Fault Lab / Failure Simulator, animated 3D ERP/Data Tower pulses, 11 camera presets, 5 operator workbenches, Web Audio toggle, and built-in 28-question assessment (~1.39 MB single offline HTML).

### 4. 53-Model Brand-Neutral Industrial 3D Library & Live GLB Inspector (`demos/asset-gallery.html`)
- **In-Browser Three.js GLB Inspector**: Load and orbit real Meshopt + WebP `.glb` sample models right in your browser (`SWT-GEN-AGV-LATENT-v1`, `SWT-TOY-IMM-160T-v1`, `SWT-FOOD-PKG-MULTI-v1`) with a live **OEM Paint Theme Swapper** (`paint_body`, `paint_accent`, `paint_guard`), wireframe toggle, auto-rotate, animation playback, and semantic `ANIM_*` / `BIND_*` / `SOCKET_*` node inspector.
- **Complete 3-Vertical Catalog**:
  - **15 Food Processing & Packaging Machines**: Including **4 newly rebuilt studio-grade CAD machines** (Twin-Drum Spiral IQF Freezer, 6-Bay Tunnel Freezer, Rotary Drum Powder Screener, Horizontal Tubular Cooling Cylinder), plus 14-head weigher, 16-chamber vacuum packer, 3-servo pillow wrapper, metal detector, blancher, washer, and SCADA MCC cabinets.
  - **26 Injection Molding & 3-Axis Robotics Assets**: 90T/160T/250T presses, 3-axis servo robots, turnkey L2 workcells (zero mold over-travel), central feeding, dryers, MTC, overhead crane, VFFS counting bagger, carton sealer, and deduplicated L3 smart plant.
  - **12 Factory Infrastructure L0 Assets**: 48×30×8m steel hall, 7-zone epoxy floor, lifting AGV/AMR, electric forklift, pallet racks, Andon tower, video wall, and modular operators.
- **WebGL-First Quality Spec**: Only **43.32 MB** total across all 53 LOD1 GLBs (**31.10 MB** across all 53 LOD2 GLBs), **100% English embedded WebP decals** (zero tofu or non-English glyphs), **zero-clipping kinematics**, Three.js Y-up floor-center origin, and OPC UA / EUROMAP 77 semantic JSON.

---

## All 8 Ready-to-Download Digital Packs (Launch Pricing)

| Pack | Product | Contents | Archive Size | Launch Price (USD) |
| :--- | :--- | :--- | :---: | :---: |
| **Pack 08** | **Complete Studio Bundle (Best Value · Save $87)** | **All 53 Remastered Models + Offline 53-Model 3D Inspector + All 3 Interactive Three.js Templates (Packs 01, 04, 06 & 07) + Studio Multi-Seat License** ($186 value) | **58.82 MB** | **$99** |
| **Pack 01** | Complete 53-Model Industrial 3D Suite | 53 GLB (43.32 MB) + 53 LOD2 (31.10 MB) + 53 Sunlit Previews + OPC UA / EUROMAP 77 JSON | 56.57 MB | **$49** |
| **Pack 02** | Food Processing & Packaging 3D Kit | 15 Food & Packaging GLB + LOD2 + JSON (incl. 4 upgraded machines) | 11.74 MB | **$19** |
| **Pack 03** | Injection Molding & Robotics 3D Kit | 26 Presses, Robots, Cells & L3 Plant GLB + LOD2 + JSON | 37.45 MB | **$29** |
| **Pack 04** | Three.js 30-Chute Automated Sortation Pro Template | Modular JS source + 1s single-HTML builder + offline HTML (~815 KB) | 0.51 MB | **$39** |
| **Pack 05** | Free 3-Model Industrial GLB Starter Sample | AGV + 160T Press + 14-Head Weigher GLB + LOD2 + JSON | 3.76 MB | **$0** ([Download v1.0.0](https://github.com/wznb618-glitch/forgetwin-3d/releases/tag/v1.0.0)) |
| **Pack 06** | Three.js AI Vision Sequential Packing Pro Template | Full AI Vision Packing & Manual QC source + build helper + offline HTML | 0.71 MB | **$39** |
| **Pack 07** | 3D Smart Factory WMS/MES/ERP Training Template | Modular `src/` + `assets/` + `build.cjs` + offline HTML (~1.39 MB) | 0.80 MB | **$59** |

---

## Custom B2B Simulators & Safe Buyer Protection

- **Branded Template Simulator**: **$490 USD** fixed (2–3 business days)
- **Custom Production Line Simulator**: **$1,290 USD** starting (5–7 business days)
- **Full Digital Factory & 3D Training Sandbox**: **$2,990+ USD** (10–14 business days)
- **Safe Buyer Guarantees**: **0% Upfront Risk (Free 48h 1-Station POC First)** · **Escrow Payments Supported via Fiverr / Upwork** · **Direct Commercial Invoices via PayPal / Wise / Wire** · **Royalty-Free Full Ownership**.
- **Interactive Scope & Quote Estimator**: Use the built-in calculator on the [live storefront](https://wznb618-glitch.github.io/forgetwin-3d/#quote-estimator).
- **Direct Contact**: `wzw618618@gmail.com`
