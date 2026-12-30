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
- **Bilateral Cross-Belt Sorting**: 28 normal chutes + 2 end reject chutes (E1/E2) with dynamic lift actuators, overhead scan gantry, and automatic tote cycling.
- **Interactive Test Parcel Injection**: Pick any target chute (01–28), weight (3.5–15 kg), and single/dual barcode orientation.
- **4 Fault Interlock Scenarios**: No-Read, Oversize, Conveyor Jam Interlock Stop, and Double-Feed with manual QC audit log + 1-click CSV telemetry export.
- **Visual & Audio Engineering**: Overhead orthographic Picture-in-Picture tracking camera, 8 camera presets, live 3D HMI canvas readout, and procedural Web Audio plant acoustics (~814 KB single offline HTML).

### 2. AI Vision Sequential Packing & Manual QC Review Line (`demos/ai-vision-packing-3d.html`)
- **Overhead Machine Vision Inspection**: Real-time camera scan portal inspecting sequential product induction and automated case packing.
- **Anomaly Detection & Reject Routing**: Trigger inspection faults, route flagged items into exception lanes, and process them at an interactive Manual QC Review desk.
- **Trade-Show Ready**: Self-contained offline Three.js HTML with clean `?embed=1` iframe preview mode, camera presets, and CSV export.

### 3. Smart Plant WMS / MES / Cloud ERP 3D Sandbox (`demos/smart-factory-erp-3d.html`)
- **ApexFoods Full-Plant Digital Twin**: End-to-end 500-case order lifecycle (`SO-AF-20261230-01`) bridging physical factory zones with 14 Cloud ERP modules & Business Object Studio schema writebacks.
- **Dual Interactive Modes**: Gamified Onboarding Adventure mode + Free 8-Act Sandbox mode for executive pre-sales demos and operator training.
- **Interactive Depth**: Fault Lab / Failure Simulator, animated 3D ERP/Data Tower pulses, 11 camera presets, 5 operator workbenches, Web Audio toggle, and built-in 28-question assessment.

### 4. 53-Model Brand-Neutral Industrial 3D Library & Live GLB Inspector (`demos/asset-gallery.html`)
- **In-Browser Three.js GLB Inspector**: Load and orbit real Meshopt + WebP `.glb` sample models right in your browser (`SWT-GEN-AGV-LATENT-v1`, `SWT-TOY-IMM-160T-v1`, `SWT-FOOD-PKG-MULTI-v1`) with a live **OEM Paint Theme Swapper** (`paint_body`, `paint_accent`, `paint_guard`), wireframe toggle, auto-rotate, animation playback, and semantic `ANIM_*` / `BIND_*` / `SOCKET_*` node inspector.
- **Complete 3-Vertical Catalog**:
  - **15 Food Processing & Packaging Machines**: Spiral & tunnel IQF freezers, 14-head weigher, 16-chamber vacuum packer, 3-servo pillow wrapper, metal detector, blancher, washer, and SCADA MCC cabinets.
  - **26 Injection Molding & 3-Axis Robotics Assets**: 90T/160T/250T presses, 3-axis servo robots, turnkey L2 workcells, central feeding, dryers, MTC, overhead crane, VFFS counting bagger, and full L3 plant.
  - **12 Factory Infrastructure L0 Assets**: 48×30×8m steel hall, 7-zone epoxy floor, lifting AGV/AMR, electric forklift, pallet racks, Andon tower, video wall, and modular operators.
- **WebGL-First Spec**: Only 47.9 MB total across all 53 LOD1 GLBs, dual LOD (`.glb` + `.lod2.glb`), Three.js Y-up floor-center origin, and OPC UA / EUROMAP 77 semantic JSON.

---

## All 7 Ready-to-Download Digital Packs (Launch Pricing)

| Pack | Product | Contents | Launch Price (USD) |
| :--- | :--- | :--- | :--- |
| **Pack 01** | Complete 53-Model Industrial 3D Suite | 53 GLB + 53 LOD2 + Previews + OPC UA / EUROMAP 77 JSON | **$49** GLB / **$99** + Blend |
| **Pack 02** | Food Processing & Packaging 3D Kit | 15 Food & Packaging GLB + LOD2 + JSON | **$19** |
| **Pack 03** | Injection Molding & Robotics 3D Kit | 26 Presses, Robots, Cells & L3 Plant GLB + LOD2 + JSON | **$29** |
| **Pack 04** | Three.js 30-Chute Automated Sortation Pro Template | Modular JS source + 1s single-HTML builder + commercial license | **$39** |
| **Pack 05** | Free 3-Model Industrial GLB Starter Sample | AGV + 160T Press + 14-Head Weigher GLB + LOD2 + JSON | **$0** ([Download v1.0.0](https://github.com/wznb618-glitch/forgetwin-3d/releases/tag/v1.0.0)) |
| **Pack 06** | Three.js AI Vision Sequential Packing Pro Template | Full AI Vision Packing & Manual QC source + build helper | **$39** |
| **Pack 07** | 3D Smart Factory WMS/MES/ERP Training Template | Modular `src/` + `assets/` + `build.cjs` + offline HTML | **$59** |

---

## Custom B2B Simulators & Safe Buyer Protection

- **Branded Template Simulator**: **$490 USD** fixed (2–3 business days)
- **Custom Production Line Simulator**: **$1,290 USD** starting (5–7 business days)
- **Full Digital Factory & 3D Training Sandbox**: **$2,990+ USD** (10–14 business days)
- **Safe Buyer Guarantees**: **0% Upfront Risk (Free 48h 1-Station POC First)** · **Escrow Payments Supported via Fiverr / Upwork** · **Direct Commercial Invoices via PayPal / Wise / Wire** · **Royalty-Free Full Ownership**.
- **Interactive Scope & Quote Estimator**: Use the built-in calculator on the [live storefront](https://wznb618-glitch.github.io/forgetwin-3d/#quote-estimator).
- **Direct Contact**: `wzw618618@gmail.com`
