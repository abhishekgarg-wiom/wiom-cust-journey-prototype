# Wiom — Customer Journey Prototype (Interactive, Hindi)

An interactive, click-through prototype of the Wiom customer app journeys, rebuilt on the **Customer OS** specs while staying faithful to the existing Kotlin app's UI, content, and tone.

**▶ Live demo:** https://abhishekgarg-wiom.github.io/wiom-cust-journey-prototype/

## What this is
- **Interactive / prototyping mode** — tap a CTA and it navigates to the next screen, just like the real app. Back, restart, and a per-screen **ℹ नोट** (note) explaining what's kept-from-app vs new-from-OS.
- **Hindi** throughout, using the app's real strings where the existing screen is good, and crafted copy in the same tone for the new OS screens.
- **Code-faithful UI** — exact colors, typography (Noto Sans), `RoundedCornerShape(16dp)` buttons, **Material Symbols Rounded** icons, flat fills (no gradients), and the real scaffold (top app bar + scrollable body + **bottom-fixed CTA**).

## Journeys covered (happy paths)
1. **नेट लगवाने का सफ़र (Booking → Install)** — area check · booking & payment · status hub ("कब लगेगा") · technician + security deposit · install & activation. Includes edge branches (unserviceable→waitlist, payment-failed, reschedule, escalation→closure→refund).
2. **रोज़मर्रा — नेट चालू (Home)** — chat home + live status.
3. **रिचार्ज (Recharge)** — plans · bill · payment · success.
4. **मैनेज / अकाउंट (Account)** — connection switcher · change net name / password / phone · payment history.
5. **नेट-बॉक्स वापसी (Net-box return)** — return method · UPI · pickup summary · refund.

## How to read it
- Use the left sidebar to jump between flows.
- Inside a flow, tap the bottom CTA to advance; use **पीछे** / **शुरू से** controls.
- Toggle **नोट** to see the OS rationale for each screen.

---
*Static prototype — illustrative content only. Built from `customer-app-kotlin` + the Wiom Customer OS specs.*
