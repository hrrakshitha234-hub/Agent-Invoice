# Agent-Invoice
automates the extraction and structuring of key financial data from incoming documents and outputs the cleaned, validated information to a CSV file for downstream analysis.
Problem Statement
The core problem is the inefficient, manual extraction of critical data (Invoice Number, Date, Total) from unstructured documents (PDFs and Images).

This process is slow and unscalable, leading to processing bottlenecks, especially in high-volume environments.

It is highly prone to human error, which results in incorrect payments, reconciliation issues, and financial delays.

It wastes highly skilled personnel on repetitive, low-value administrative tasks.

Why Agents?
Agents are the ideal solution because they provide the necessary autonomy and specialized functions for this data conversion task:

Autonomy and Batch Processing: The agent can run unattended, looping through batches of hundreds of files (PDFs, Images), drastically increasing throughput.

Specialized Perception: The agent uses Optical Character Recognition (OCR) and specialized Regular Expressions to digitally "perceive" the required data points, mimicking human data identification.

Robustness: The agent incorporates Structured Logging for professional error tracking and Data Validation to ensure the output is clean and reliable—essential for enterprise systems.

What You Created
You created an Automated Document Processing Agent designed for reliable batch data extraction.

The overall architecture is separated into clear, logical layers:

Input Layer: Handles unstructured documents (PDFs/Images) placed in the invoices/in folder.

Perception Layer (OCR):

Uses pypdfium2 to reliably render PDFs as images, eliminating external path dependency issues (like the one previously encountered with Poppler).

Feeds the image to the Tesseract OCR Engine to convert pixels into raw text.

Extraction Layer (Regex): Custom Regular Expressions are applied to the raw text to locate and capture header fields: Invoice Number, Date, and Total.

Data Quality Layer:

A dedicated cleaning function converts the extracted strings into proper data types (e.g., Total to a float and Date to a datetime object).

This layer flags conversion failures via the logging system.

Output & Logging Layer:

Clean data is saved to a persistent CSV file (invoices/out/invoices.csv).

All operational warnings and errors are recorded in a separate log file (invoice_processor.log).

Demo
The demonstration steps are designed to showcase the agent's full capability:

Start State: Place several sample invoices (PDFs/Images) into the empty invoices/in folder.

Execution: Run the script via python main.py.

Runtime Output: Observe the console feedback confirming successful processing for each file.

Key Behavior: Verify that the input files remain in the invoices/in folder, as configured.

Final Output Check:

Inspect the CSV file to show that all data is correctly structured.

Crucially, show that the Date and Total fields are correctly formatted as programmatically usable types (e.g., 548.99).

Display the invoice_processor.log file to demonstrate professional error tracking.

The Build
The solution relies on modern, open-source Python libraries:

Python 3.x: Used for overall workflow orchestration and file system management.

pypdfium2: Handles robust PDF rendering to images without requiring complex environment setup (Poppler).

pytesseract / Tesseract: The core engine for performing Optical Character Recognition (OCR).

pandas: Used for structuring, cleaning, validating, and writing the final data to the CSV file.

logging module: Provides professional Structured Logging, replacing simple console prints with persistent, trackable error and warning records.

If I Had More Time, This Is What I'd Do
To further enhance this agent into a commercial-grade application, the following features would be implemented:

Template Matching / Vendor Identification: Implement a system to identify the vendor based on the raw text (using libraries like fuzzywuzzy) and then load a specific, custom Regex template for that vendor from an external configuration file (YAML/JSON). This dramatically increases accuracy across varied invoice layouts.

Database Integration: Replace the final CSV output with a function that pushes the validated Pandas DataFrame directly into a PostgreSQL or SQLite database, streamlining the flow into enterprise systems.

Line Item Extraction: Extend the agent's capability to extract individual line items (quantity, description, unit price) from tables within the invoice, moving beyond just header data.
