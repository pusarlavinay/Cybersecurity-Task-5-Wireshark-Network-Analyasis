# Wireshark Network Analysis

This repository contains my packet capture analysis done using **Wireshark** as part of my cybersecurity internship **Task 5**.

## 📜 Task Overview
- Captured network packets using Wireshark
- Applied protocol filters: DNS, TCP, HTTP, HTTPS, UDP, FTP
- Analyzed traffic patterns and extracted statistics
- Generated a detailed PDF report

## 📂 Repository Structure
- `captures/` → Raw `.pcapng` files
- `screenshots/` → Evidence screenshots of filtered packets
- `report/` → Final PDF analysis report

## 🛠 Tools Used
- **Wireshark** v4.4.7
- **Linux (Ubuntu)**
- Network Interface: `eth0`

## 📊 Key Findings
- DNS queries for `brave.com` detected
- TCP handshake and encrypted TLS traffic observed
- No unencrypted HTTP traffic found in this session
- NTP synchronization packets captured

## 📄 Report
Full PDF report is available in the `report/` folder.

---
*Author: Pusarla Vinay*
