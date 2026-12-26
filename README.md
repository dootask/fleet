# Fleet & Vehicle Management (`fleet`)

Enterprise vehicle dispatch, fleet registry, fuel/EV/maintenance cost ledger, and automated compliance alert plugin for DooTask v2.

## Key Capabilities
- **Visual Dispatch Timeline & Anti-Conflict Lock**: Day and week dispatch views per vehicle. Clicking any open time slot opens a pre-filled trip request form. SQLite `BEGIN IMMEDIATE` transactions guarantee conflict-free scheduling (`HTTP 409 VEHICLE_CONFLICT` with conflicting trip number and requester) and block maintenance/retired vehicles.
- **End-to-End Trip Lifecycle**: Request → Fleet Admin Approval / Reassignment → Key Pickup Checkout (auto-fills current odometer) → Return Registration (validates `endOdometer >= startOdometer`, updates vehicle total mileage, tracks parking/toll/fuel fees, checks vehicle condition, and attaches dashboard/exterior photos via whitelisted 60-second signed links).
- **Vehicle Registry & Cost Analytics**: Manage MPV, EV sedan, SUV, and cargo van profiles; record fuel, EV charging, maintenance, and violation costs; automatically calculate monthly total operating cost and cost per 100 km per vehicle.
- **Automated Expiry & Mileage Alerts**: Periodic background scan flags insurance, annual inspection, and maintenance dates within 30 days or odometer readings nearing maintenance thresholds—syncing app badges, pushing DooTask group digests, and offering one-click DooTask task creation.
- **Dual-Sheet Excel Export**: Generates a true `.xlsx` workbook with Sheet 1 (Trip Dispatch & Mileage Details) and Sheet 2 (Monthly Vehicle Cost & Fuel/Maintenance Summary).

## Architecture
- **Backend**: 100% MoonBit 1.0 Native single binary (`moonbitlang/async` + SQLite WAL + `dootask/plugin_kit`) with precompressed `.br`/`.gz` static SPA serving.
- **Frontend**: React 19 + Vite 7 + TypeScript + Tailwind v4 + Radix UI + Lucide icons.
- **Runtime Image**: Distroless multi-arch (`linux/amd64`, `linux/arm64`), target size ≤ 35 MB.
