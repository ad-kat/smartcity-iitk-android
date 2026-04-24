# SmartCity IIT Kanpur – Consumer Energy Monitoring Android App

> **Portfolio documentation for a production Android application built as part of the IIT Kanpur National Smart City Pilot Project (SURGE Program, 2024).**
>
> ⚠️ **Source code is not available in this repository.** The application was developed under a proprietary agreement with IIT Kanpur's Centre for Continuing Education. All intellectual property belongs to IIT Kanpur. This repository exists solely to document the project for portfolio purposes.

---

## Overview

The **IIT Kanpur Smart City Pilot Project** is a Government of India initiative (Ministry of Power) to develop a sustainable smart grid infrastructure integrating rural, semi-urban, and urban energy setups across the IIT Kanpur campus and surrounding villages.

As part of the **SURGE 2024 Research Internship**, I was tasked with building a **consumer-facing Android application** to bridge the gap between the smart grid's SCADA backend and end users — enabling residents to monitor their energy consumption, solar PV generation, and electricity billing from their phones.

The app was **deployed to 30+ pilot households** across Lanes 32 and 33 of the IIT Kanpur residential campus.

---

## App Screens

![App Screens](assets/app_screens.jpg)

*Left to right, top to bottom: Login Page · User Dashboard · Settings Page · Recharge Report · Energy Consumption Page · Bill Summary*

---

## App Workflow

![App Workflow](assets/app_workflow.jpg)

---

## Features

- **Secure Login** — Token-based authentication via Django backend; credentials validated server-side, token and customer ID passed across screens
- **User Dashboard** — Central hub showing consumer ID, quick access to Energy Consumption, Recharge, and More Info
- **Energy Consumption Page** — Monthly unit consumption table with interactive bar chart (MPAndroidChart); tap any month to drill into Bill Summary
- **Bill Summary** — Monthly electricity bill breakdown (units, fixed charges, unit rate, total); in-app PDF generation and download via iText7
- **Recharge Report** — Live account balance, recharge flow with payment screenshot upload
- **Settings Page** — Edit personal profile details (name, email, mobile)
- **About Us Page** — Information about the IIT Kanpur Smart City initiative

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Android SDK, XML Layouts |
| Networking | Retrofit, OkHttp |
| Data Visualization | MPAndroidChart |
| PDF Generation | iText7 |
| PDF Viewing | Bartek Android-pdf-viewer |
| Authentication | Token-based (Bearer tokens) |
| Backend | Django REST Framework |
| Data Analysis | Python, Pandas, NumPy, Matplotlib, Seaborn |

---

## Data Pipeline (Supporting Work)

In addition to the app, I built the data cleaning and analysis pipeline for the smart grid's SCADA telemetry:

- Cleaned noisy SCADA data from Lanes 32 & 33 (Jan–May 2024) using **median filters** and **Hampel filters**
- Handled missing values, invalid entries, negative battery readings, and duplicate timestamps
- Generated time-series plots, overlapping bar charts, donut charts, and heatmaps for power consumption vs. generation
- Calculated **islanded values** (time grid power = 0) per month: March (10h 10m), April (6h 5m), May (5h 20m)
- Pipeline throughput improved **~40%** via profiling-guided batching and vectorization

---

## Certificates

<table>
  <tr>
    <td align="center"><img src="assets/mentor_certificate.jpg" width="380"/><br/><em>Mentor Certificate – Dr. Amey Karkare, IIT Kanpur CSE</em></td>
    <td align="center"><img src="assets/participation_certificate.jpg" width="380"/><br/><em>SURGE 2024 Participation Certificate – IIT Kanpur CCE</em></td>
  </tr>
</table>

---

## Context & Scale

- **Smart Grid Coverage:** 11 substations, ~10.5 MW load, rural + semi-urban + urban setups
- **Semi-urban pilot:** 30 of 51 houses in Lanes 32 & 33 with 5 kWp rooftop solar PV per house
- **App users:** Residential households on the IIT Kanpur campus smart grid
- **Internship Program:** SURGE (Students-Undergraduate Research Graduate Excellence), IIT Kanpur — competitive national selection from SAARC applicants

---

## Why No Code?

The application was developed under a proprietary agreement with the **Indian Institute of Technology, Kanpur**. All source code, backend APIs, and data remain the intellectual property of IIT Kanpur's Smart Grid initiative. I am not permitted to share the codebase publicly.

For further questions about this project, feel free to reach out at **adri.katyayan@stonybrook.edu**.
