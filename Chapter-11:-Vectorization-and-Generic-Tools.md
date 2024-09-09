
The following tools are available in the `/tools` directory of the framework. These scripts facilitate various operations such as processing and vectorizing documents, importing data into Azure AI Search, and managing project files.

---

# Vectorization Tools

This section describes the vectorization tools that help process documents and generate embeddings for use with Azure OpenAI and Azure Cognitive Search.

---

## Tool 1: File Embedder Script with Dynamic Chunking

The **File Embedder Script** processes documents (files or directories) and creates embeddings using Azure OpenAI. It can dynamically chunk documents by either a fixed token count or by their structure (e.g., paragraphs or headings). Additionally, the script supports overlapping tokens between chunks to maintain contextual continuity.

### Key Features:
- **Dynamic Chunking**: Splits documents based on a fixed token limit or document structure.
- **Token Overlap**: Allows for overlapping tokens between chunks for better context retention.
- **Multiple Output Formats**: Supports CSV or JSON output.
- **Azure OpenAI Integration**: Generates embeddings using Azure OpenAI API and can index results for search.

### Required Dependencies:
```bash
pip install os re pandas logging openai tiktoken urllib parse json argparse colorama beautifulsoup4
```

### Usage Example:
```bash
python file_embedder.py --input /path/to/project --output /path/to/output --openai_key YOUR_API_KEY --openai_endpoint YOUR_ENDPOINT
```

## Tool 2: Azure AI Search Import Script

The **Azure AI Search Import Script** imports an index definition and vector data into Azure AI Search. It checks whether the specified index exists, creates it if necessary, and uploads documents in batches to ensure reliable and scalable data import.

### Key Features:
- **Index Creation**: Automatically checks if an index exists and creates it if not.
- **Batch Uploads**: Processes and uploads documents in batches for improved efficiency.
- **Field Validation**: Validates that required fields are present and non-null.

### Required Dependencies:
```bash
pip install azure-core azure-search-documents colorama logging
```

### Usage Example:
```bash
python aisearch_import.py --service-endpoint https://your-service.search.windows.net --admin-key your-admin-key --index-definition /path/to/index_definition.json --data /path/to/data.json
```

---

# Generic Tools

This section includes tools for managing and processing project files, such as concatenating files, filtering by file type, and excluding unwanted files or directories.

---

## Tool 1: Project File Concatenator Script

The **Project File Concatenator Script** allows you to concatenate multiple project files into a single output file, while excluding files listed in a `.gitignore` file, empty files, or directories you choose to bypass.

### Key Features:
- **Gitignore Support**: Excludes files listed in the `.gitignore` file.
- **Custom Exclude Patterns**: Supports excluding files based on custom patterns.
- **Empty File Exclusion**: Optionally skips empty files.
- **Directory Bypass**: Allows bypassing specific directories during processing.
- **Metadata Inclusion**: Adds metadata (file paths and names) to the output file.

### Required Dependencies:
```bash
pip install colorama argparse logging
```

### Usage Example:
```bash
python concat_project_files.py --input /path/to/project --output output.txt --exclude_empty --use-gitignore --bypass_dirs ./tests ./docs --include_files .md .py
```

---

All the tools mentioned are located in the `/tools` directory of the framework, ready to be used as part of various operations.
