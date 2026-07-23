# 📄 Real-Time Vision & Invoice Data Extractor

> An AI-powered multimodal web application that processes invoice and receipt images in real time, extracts key structured financial details using Vision LLMs, and outputs validated JSON with an editable UI.

---

## 📌 Project Overview

Processing physical invoices, receipts, and billing documents manually is time-consuming and prone to human error. Standard Optical Character Recognition (OCR) tools often struggle with varying visual layouts, skewed images, or non-standard tables.

**Real-Time Vision & Invoice Data Extractor** solves this by leveraging Multimodal Large Language Models (Vision LLMs) paired with strict schema validation. Users simply drag and drop an image of an invoice, and the system extracts structured data (Vendor Name, Invoice Date, Line Items, Subtotal, Tax, and Grand Total) in seconds with interactive field editing and export options.

### Key Features
- 📤 **Drag-and-Drop Image Upload:** Supports JPEG, PNG, and WebP invoice images.
- 👁️ **Multimodal Extraction:** Uses GPT-4o / Claude 3.5 Sonnet vision capabilities to parse unstructured text and spatial layouts without traditional OCR pipelines.
- 🛡️ **Guaranteed Schema (Pydantic):** Enforces strict data types for financial attributes (floats, dates, item arrays).
- ✏️ **Interactive Data Grid:** Render and edit extracted invoice values directly in the UI before exporting.
- 💾 **Export Options:** Download structured outputs in **JSON** or **CSV** formats for accounting integration.

---

## 🛠️ Tech Stack & Architecture

### Stack
- **Frontend / UI Framework:** Python + [Streamlit](https://streamlit.io/)
- **Vision Model API:** OpenAI API (`gpt-4o`) or Anthropic API (`claude-3-5-sonnet`)
- **Data Validation:** [Pydantic v2](https://docs.pydantic.dev/)
- **Data Handling:** Pandas, Pillow (PIL)
- **Environment Management:** Python 3.10+ & `python-dotenv`

### System Architecture Flow
