---
title: OWASP Top 10 Security Scan with Arachni on a MERN Application
slug: owasp-top10-arachni-mern
authors: [venkatesh]
tags: [owasp, arachni, mern, security-scan, docker]
date: 2025-07-20
---

In this blog, we’ll walk through performing an **OWASP Top 10 vulnerability scan** on a **MERN stack application** using **Arachni**, a powerful open-source web application security scanner.

---

## 🔐 Why Arachni?

Arachni is a modular, high-performance Ruby-based scanner designed to identify security issues in modern web applications. It supports all major OWASP Top 10 categories and provides rich reports.

---

## 📦 Prerequisites

- Docker installed and running
- A MERN app running locally (in Docker)
- Target app URL (e.g., `http://172.17.0.1:3000`)
- Internet access to pull the Arachni Docker image

---

## 🚀 Step-by-Step Guide

### 1️⃣ Start Your MERN App

Ensure your app is running inside Docker and exposed to the host:

```bash
docker compose up -d
````

Confirm your app is accessible at:

```
http://172.17.0.1:3000
```

---

### 2️⃣ Pull Arachni Docker Image

```bash
docker pull arachni/arachni
```

---

### 3️⃣ Create Output Folder

This folder will store the report files:

```bash
mkdir -p arachni-reports
```

---

### 4️⃣ Run Arachni Scan

```bash
docker run --rm -v "$(pwd)/arachni-reports:/reports" -it arachni/arachni \
  /usr/local/arachni/bin/arachni http://172.17.0.1:3000 \
  --report-save-path=/reports/mern.afr
```

---

### 5️⃣ Generate HTML Report

```bash
docker run --rm -v "$(pwd)/arachni-reports:/reports" -it arachni/arachni \
  /usr/local/arachni/bin/arachni_reporter /reports/mern.afr \
  --reporter=html:outfile=/reports/mern.html
```

✅ This generates a full HTML report at:

```
arachni-reports/mern.html
```

---

## 📊 Summary of Findings

Below are some key issues detected during the scan:

| #   | Issue                          | OWASP Category                       | Severity  | Description                                                 |
| --- | ------------------------------ | ------------------------------------ | --------- | ----------------------------------------------------------- |
| 1️⃣ | HTTP TRACE Enabled             | A05:2021 – Security Misconfiguration | 🟠 Medium | TRACE method can be exploited for XST (Cross-Site Tracing). |
| 2️⃣ | `robots.txt` Discloses Paths   | A01:2021 – Broken Access Control     | 🟢 Low    | Reveals sensitive paths like `/admin`, `/api/private`.      |
| 3️⃣ | Missing X-Frame-Options Header | A06:2021 – Vulnerable Components     | 🟢 Low    | Could allow clickjacking via iframe embedding.              |

---

## 🛑 We're Not Fixing in This Demo

In this walkthrough, we’re only **performing and documenting** the scan, not fixing the issues. This is common during early testing, POCs, or red-team evaluations.

---

## 📁 Project Structure (Relevant Parts)

```
/mern-app
├── docker-compose.yml
├── backend/
│   └── server.js
├── frontend/
│   └── App.js
├── arachni-reports/
│   └── mern.html
```

---

## 📎 Notes

* Ensure `EXPOSE` and `ports:` in Docker make the app reachable from Arachni.
* Arachni uses **active scanning**; don’t run it on production systems.

---

## ✅ Conclusion

You’ve now performed a full OWASP Top 10 vulnerability scan using **Arachni** on your MERN app and exported a report. This setup can be added to a CI/CD pipeline for recurring scans or used in manual security reviews.

> 📁 **Report Path:** `arachni-reports/mern.html`

---

Got questions or want to automate the fixes in CI? Stay tuned for the next blog: **“Hardening MERN Apps Against OWASP Top 10”**

```

---

