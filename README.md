# CyberBully Guard AI — Developed by ANNAPOORNI

A pure frontend **AI-Powered Cyberbullying & Online Harassment Detection and Prevention System** built with **React + Vite + Tailwind CSS + Recharts**.

## Features
- **Live Message Analyzer:** Client-side NLP & weighted scoring engine classifying into `Normal Message`, `Bullying`, `Abusive Language`, `Threatening Message`, `Hate Speech`, and `Harassment`, with batch CSV upload.
- **Explainable AI:** Highlights exact triggering words/phrases and explains why a message was flagged, with severity (`Low`, `Medium`, `High`) and confidence %.
- **Human Review Queue & SHA-256 Evidence Vault:** Stores reports in `localStorage` with Web Crypto API **SHA-256** integrity hashes, audit trails, and `Confirmed` / `Needs Review` / `False Positive` triage.
- **Instant Alert System:** Real-time toast & alert feed for `Threatening Message` and `High` severity detections.
- **Admin Monitoring Dashboard:** KPI cards, Recharts visualizations, pre-loaded demo dataset, and CSV/JSON export.

## Quick Start
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (default `http://localhost:5173`).
