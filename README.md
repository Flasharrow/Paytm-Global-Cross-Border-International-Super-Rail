# Paytm-Global-Cross-Border-International-Super-Rail
Turning Paytm from an India-only UPI leader into a bidirectional cross-border payments network—connecting India's 35M+ diaspora, 28M+ annual outbound travellers, 1.3M+ students abroad, and emerging QR-first economies.
Paytm Global — Cross-Border & International Super-Rail

Product Requirements & Hackathon Architecture Document (Problem Statement #6)

1. Executive Summary

Paytm Global transforms Paytm from an India-only UPI super-app into a bidirectional cross-border payments network. Inspired by Moreta Pay's local-QR wallet UX and powered by NPCI International (NIPL) bilateral switches, Paytm Global unifies three massive underserved flows into one seamless wallet:

Inbound Remittances & NRIs: Instant (<10s), zero-spread remittances from USD/AED/GBP/EUR directly into Indian UPI IDs, Bharat BillPay, and Paytm Money SIPs.
Outbound India (Travellers, Students & SMBs): Zero-markup Scan & Pay on local merchant QR networks abroad (VietQR, PayNow, PromptPay, Aani, DuitNow, QR Ph), automated RBI LRS tuition/living passes, and 72-hour FX rate-lock for SMB exporters.
Taking the Paytm Playbook Beyond India: Using Indian travellers and diaspora as a zero-CAC entry wedge to partner with national QR switches in Southeast Asia, Latin America, and Africa—before expanding into local merchant Soundboxes and working capital credit.
2. Problem Statement Breakdown & User Pain Points
Segment	Target User	What Is Broken Today?	Paytm Global Solution
Inbound & NRIs	35M+ NRIs in UAE, US, UK, Singapore sending money home & managing Indian obligations	3%–6% hidden SWIFT FX spreads, $15–$35 wire fees, T+2 settlement delays, and NRI friction using Indian UPI without an active Indian SIM	Paytm NRI Home-Link: Fund via Faster Payments, ACH, or UAE Aani → instant INR payout to any Indian UPI ID + direct BillPay/SIP access
Outbound Travellers	28M+ annual Indian outbound travellers	3.5%–5% forex card markups, airport cash exchange losses, and inability to pay street/transit QRs in SE Asia	Scan & Pay Abroad: Scan VietQR, PayNow, PromptPay, or Aani QR directly inside Paytm with mid-market FX & 0% markup
Students Abroad	1.3M+ Indian students overseas	Manual Form A2 bank visits, confusing RBI LRS ($250K/yr) & TCS tracking, and high tuition wire fees	Paytm Scholar Pass: Digital LRS tracker, zero-markup tuition wires, and instant local living wallet on arrival
Indian SMBs	Cross-border D2C brands, SaaS exporters, and MSME importers	High correspondent fees on sub-$2K invoices, FX volatility, and slow manual e-BRC / FEMA paperwork	Paytm Trade FX: 72-hour FX rate-lock, multi-currency collection links, and automated digital e-BRC generation
3. Moreta Pay Reference → Paytm Global UX Mapping

Every screen in the interactive prototype (index.html) maps directly from the Moreta Pay reference screens into Paytm's design language (#002970 Navy, #00BAF2 Cyan, #F5F7FA canvas):

Screen 1 — Country & Corridor Selector (Moreta PDF p.1)
Searchable grid across Asia, Latin America, and Africa displaying active local QR rails (VietQR, PayNow, Aani QR, DuitNow QR, ZeroPay, QR Ph, JPQR, PromptPay, LankaQR) and upcoming corridors (Cambodia KHQR, Indonesia QRIS, Laos LAOQR, Brazil Pix, Kenya M-Pesa).
Screen 2 — Paytm Global Wallet Home (Moreta PDF p.2)
Active corridor pill, FX alert bell, and persona switcher (Traveller Mode, NRI Mode, Student Abroad).
Dual INR + USD balance with hide/show toggle, live Local Conversion card (0% Forex Markup), 4 quick-action tiles (Scan QR, Send, Deposit, Request), dismissible 3-card feature carousel (Split Bill, NRI Home-Link, Zero Forex QR), and Recent Activity ledger.
Screen 3 — Add Money / Deposit (Moreta PDF p.3)
Editable deposit amount, currency-aware quick-add chips, RBI LRS ($250K/FY) & UPI International (₹1,00,000/day) limit info, live deposit fee preview, and local spend power calculation.
Screen 4 — Payment Methods & Funding Currency (Moreta PDF p.4)
Multi-currency funding pills (INR, USD, EUR, GBP, AED, CAD) with localized rails: Paytm UPI (Free), Paytm Payments / Linked Bank, NRE/NRO Account, Google Pay / Apple Pay, UK Faster Payments / SEPA / ACH, and USDC / Stablecoin.
Screens 5 & 6 — End-to-End Flows
Scan & Pay Abroad: Live merchant QR simulation showing exact INR deduction and savings vs. a 3.5% credit card markup.
Global Send & Remit: Bidirectional tabs for NRI → India (Inbound) and India → Abroad (Outbound LRS).
4. Taking the Paytm Playbook Beyond India
Market Selection Criteria: High cash-to-digital leapfrog potential, >70% smartphone penetration, interoperable national QR standard, and strong Indian diaspora/tourist overlap.
Priority Markets: Vietnam (NAPAS / VietQR), Philippines (BancNet / QR Ph), Indonesia (QRIS), Brazil (Pix), and Kenya (M-Pesa).
3-Step Playbook:
Zero-CAC Wedge: Launch inbound tourist/diaspora QR payments via NPCI International (NIPL) bilateral links.
Merchant Acquiring: Deploy localized Paytm Soundbox Lite & QR kits in high-footfall retail/tourist zones.
Financial Services Layer: Monetize via merchant working capital loans and consumer BNPL underwritten by real-time QR cashflows.
5. GTM Roadmap & North Star Metrics
Phase 1 (0–6 Months): Singapore (PayNow), UAE (Aani), Vietnam (VietQR) — North Star: Monthly Active Cross-Border Transactors (MACBT).
Phase 2 (6–12 Months): UK, US, Thailand (PromptPay), Malaysia (DuitNow) — North Star: Cross-Border GMV & Blended FX Take-Rate (0.4%–0.6%).
Phase 3 (12–24 Months): Philippines (QR Ph), Brazil (Pix), Kenya (M-Pesa) — North Star: Local Domestic Merchant TPV Outside India.
