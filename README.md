# 🔍 LinkedIn Profile Discovery Engine (n8n Automation)

An automation-first LinkedIn profile discovery and structured data extraction engine built using **n8n**, **Google Search**, and **Google Sheets**.

This project implements a **search-driven lead intelligence pipeline** that programmatically discovers public LinkedIn profiles, extracts structured profile information, applies safe rate-limiting, and stores clean, deduplicated results in Google Sheets — without any manual browsing.

This system is designed as a **scalable automation workflow**, not a one-off scraper.

---

## 🚀 Project Overview

The LinkedIn Profile Discovery Engine automatically:

- Searches Google for relevant LinkedIn profiles using configurable keywords
- Extracts structured metadata from search results
- Applies throttling to prevent request abuse
- Cleans, validates, and deduplicates records
- Stores the final dataset in Google Sheets
- Runs fully unattended using n8n workflows

It behaves like a lightweight **lead research and talent intelligence engine**.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/120b8369-2471-4b25-af8e-98f55138bebd" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ae686729-a11b-4209-a236-41d607b9cfd8" />

## 📽 Demo

Full workflow demonstration video:

https://drive.google.com/file/d/1CpXwc4x5KAg6S4NNe3kV8Vd90-OciMNN/view?usp=sharing

---

## 🎯 Key Features

- Event-driven automation using **n8n**
- Search-based discovery (no browser automation)
- Structured LinkedIn profile metadata extraction
- Built-in rate-limit and wait logic
- JavaScript-based cleanup and validation
- Google Sheets as a lightweight data store
- Modular and reusable workflow design

---

## 🧠 Why This Is Not a Beginner Project

This workflow demonstrates real production-style automation patterns:

- Orchestration of multiple services (Google Search, Google Sheets, n8n)
- Controlled request pacing and throttling
- Data validation and normalization
- Deduplication logic
- End-to-end automation without human intervention

This type of system is commonly built internally by:

- Growth and marketing teams
- Recruiting and talent intelligence teams
- Sales and lead research teams

---

## 🔎 What This Project Actually Does

This is **not a browser scraper**.

It is a **search-driven LinkedIn profile discovery engine**.

The workflow:

- Uses Google Search queries to find public LinkedIn profiles
- Extracts profile URLs and metadata from search results
- Normalizes and validates extracted fields
- Stores clean and usable records in Google Sheets
- Runs automatically from start to finish

---

## ⚙️ High-Level Automation Flow

Trigger
↓
Search Keywords Setup
↓
Google Search Request
↓
LinkedIn Profile URL Extraction
↓
Rate-Limit Control (Wait)
↓
Google Sheets Insert / Update
↓
JavaScript Cleanup & Validation
↓
Loop / Stop


---

## 📄 Extracted Fields

The workflow extracts and stores the following structured fields:

- Profile URL
- Name
- Job title
- Short profile description / snippet

---

## 🛠 Tech Stack

- n8n – workflow automation
- Google Search – profile discovery source
- Google Sheets – structured data storage
- JavaScript – cleanup, validation and control logic

---

## 📌 Use Cases

- Recruiter profile discovery
- Lead generation and prospect research
- Market mapping and talent intelligence
- Sales research automation
- Growth and outreach pipelines

---

## ⚠️ Important Note

This project relies on publicly available search results and must be used responsibly in accordance with:

- Google’s Terms of Service
- LinkedIn’s public content policies
- Applicable data protection and privacy regulations
