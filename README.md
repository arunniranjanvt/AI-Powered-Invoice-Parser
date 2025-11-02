
Project Overview

The primary goal of this project is to create an AI agent that can "read" an invoice and understand its contents. It solves a common business problem: manually transcribing data from invoices is slow, expensive, and prone to errors.

This application uses a multimodal large language model (LLM) to perform **Optical Character Recognition (OCR)** and **Named Entity Recognition (NER)** simultaneously. Instead of just reading the text, it understands the *context* (e.g., that "150.00" is the "Total Amount" because of its location and label on the page).

Key Features

* **Multimodal Input:** Accepts common invoice formats, including `.png`, `.jpg`, and `.pdf`.
* **Intelligent Data Extraction:** Uses the `gemini-1.5-flash` model to identify and extract key-value pairs (e.g., Vendor, Date, Total).
* **Structured JSON Output:** Forces the AI's response into a reliable, machine-readable `application/json` format, making it perfect for API integration.
* **PDF Handling:** Automatically processes PDF files by converting their first page into an image for the AI to analyze.
* **Secure API Access:** Uses Google Colab's `Secrets` manager to securely handle the Google AI API key, preventing it from being exposed in the notebook.

💻 Technology Stack

* **Core Language:** Python 3
* **AI Model:** Google Gemini 1.5 Flash
* **AI Library:** `google-generativeai` (Google's official Python client)
* **Image Processing:** `Pillow (PIL)` (For opening and handling image data)
* **PDF Processing:** `PyMuPDF (fitz)` (For converting PDF pages to images)
* **Environment:** Google Colab (Includes `files.upload` for the UI)


🚀 Project Workflow

The application operates in a simple, four-step process:

1.  **Upload:** The user provides an invoice file (image or PDF) using Google Colab's file uploader.
2.  **Pre-process:**
    * If the file is a PDF, `PyMuPDF` opens the file, rasterizes the first page into a pixel map, and saves it as PNG bytes.
    * If the file is an image, it is loaded directly.
    * The image bytes are loaded into a `PIL.Image` object.
3.  **Parse (AI Magic):**
    * The `PIL.Image` object and a carefully crafted "system prompt" are sent to the Gemini API.
    * The prompt instructs the AI to act as a data entry expert and to *only* respond in JSON format.
    * The `generation_config` is set to `response_mime_type="application/json"` to enforce this structured output.
4.  **Output:** The model's response is received as a clean JSON string, which is then printed to the console.

This project is designed for Google Colab.

1.  **Get Google AI API Key:**
    * Go to the [Google AI Studio](httpsS://aistudio.google.com/app/apikey).
    * Create a new API key.
2.  **Configure Colab Secrets:**
    * In your Colab notebook, click the **Key icon (🔑)** on the left sidebar.
    * Add a new secret:
        * **Name:** `GOOGLE_API_KEY`
        * **Value:** `AIza...` (Paste your key here)
    * Enable the **"Notebook access"** toggle.
3.  **Install Dependencies:**
    * In the first cell, run the pip install command to get all required libraries.

Usage

1.  **Run Cell 1:** Installs all libraries (`google-generativeai`, `pillow`, `PyMuPDF`).
2.  **Run Cell 2:** Imports libraries and securely configures the API key from Secrets.
3.  **Run Cell 3:** Defines the main `parse_invoice_with_gemini` function in the notebook's memory.
4.  **Run Cell 4:**
    * A file upload button will appear.
    * Click "Choose Files" and select your invoice (`.png`, `.jpg`, or `.pdf`).
    * The script will automatically detect the file type, process it, and print the final JSON output from the AI.

Troubleshooting

* **`404 POST ... models/gemini-1.5-flash is not found`**
    * **Problem:** Your API key does not have access to the `gemini-1.5-flash` model.
    * **Solution:** Run the "List Models" debug cell (provided in the project notebook) to see a list of all models your key has access to (e.g., `gemini-1.5-pro`). Copy that model name and update the `model_name="..."` variable in the `parse_invoice_with_gemini` function.

* **`TypeError: Document.__init__() got an unexpected...`**
    * **Problem:** The `PyMuPDF` (fitz) library API has changed.
    * **Solution:** Ensure the `fitz.open()` command is called as `fitz.open(stream=file_bytes)` when loading from memory, without the `file_type="pdf"` argument.
