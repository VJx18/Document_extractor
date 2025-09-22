# Document Extractor

A Python module for extracting text and tabular data from PDF and Excel files, outputting structured JSON data.

## Features

- **PDF Processing**: Extract text and tables from PDF files
- **Excel Processing**: Extract data from .xlsx and .xls files
- **Password Protection**: Support for encrypted PDF and Excel files
- **Table Detection**: Automatic table extraction and structure preservation
- **JSON Output**: Structured data output in JSON format

## Supported File Types

- PDF (.pdf) - Text and table extraction
- Excel (.xlsx, .xls) - Sheet and cell data extraction

## Quick Start

```python
from document_extractor import DocumentExtractor

# Initialize extractor
extractor = DocumentExtractor()

# Extract from PDF
pdf_result = extractor.extract("document.pdf")

# Extract from password-protected Excel
excel_result = extractor.extract("spreadsheet.xlsx", password="mypassword")

# Get extraction summary
summary = extractor.get_extraction_summary(pdf_result)
print(summary)
```

## Output Format

### PDF Output Structure
```json
{
  "file_type": "pdf",
  "file_path": "/path/to/file.pdf",
  "pages": [
    {
      "page_number": 1,
      "text_content": "Extracted text content",
      "tables": [
        {
          "table_id": 1,
          "rows": 5,
          "columns": 3,
          "data": [...],
          "column_names": [...]
        }
      ]
    }
  ],
  "metadata": {
    "title": "Document Title",
    "author": "Author Name",
    "pages_count": 10
  }
}
```

### Excel Output Structure
```json
{
  "file_type": "excel",
  "file_path": "/path/to/file.xlsx",
  "sheets": [
    {
      "sheet_name": "Sheet1",
      "dimensions": {"rows": 100, "columns": 5},
      "content": [
        {
          "row_index": 0,
          "cells": ["Cell1", "Cell2", "Cell3"],
          "raw_text": "Cell1 | Cell2 | Cell3"
        }
      ],
      "non_empty_rows": 85
    }
  ],
  "metadata": {
    "sheets_count": 3,
    "sheet_names": ["Sheet1", "Sheet2", "Sheet3"]
  }
}
```

## API Reference

### DocumentExtractor Class

#### Methods

- `extract(file_path, password=None)` - Main extraction method
- `extract_pdf_content(file_path, password=None)` - PDF-specific extraction
- `extract_excel_content(file_path, password=None)` - Excel-specific extraction
- `get_file_type(file_path)` - Determine file type from extension
- `get_extraction_summary(results)` - Generate human-readable summary

#### Supported Formats
```python
SUPPORTED_FORMATS = {
    'pdf': ['.pdf'],
    'excel': ['.xlsx', '.xls']
}
```

## Error Handling

The module raises `ExtractionError` for processing failures:

```python
from document_extractor import DocumentExtractor, ExtractionError

try:
    result = extractor.extract("document.pdf")
except ExtractionError as e:
    print(f"Extraction failed: {e}")
```

## Dependencies

See `requirements.txt` for full dependency list. Key libraries:
- PyPDF2 - PDF reading
- pdfplumber - Advanced PDF text extraction
- tabula-py - PDF table extraction
- pandas - Data manipulation
- msoffcrypto-tool - Excel encryption support

## Installation

```bash
pip install -r requirements.txt
```

## Use Cases

- Document digitization and archival
- Data extraction from reports and forms
- Automated content processing pipelines
- Financial document processing
- Research paper data extraction