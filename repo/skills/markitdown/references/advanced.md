# MarkItDown advanced options

Contents: LLM image descriptions, markitdown-ocr, Azure Document Intelligence, Azure Content Understanding, plugins, Docker.

## LLM image descriptions (pptx and images)

```python
from markitdown import MarkItDown
from openai import OpenAI

client = OpenAI(max_retries=5)   # default is 2; 5 allows up to six attempts with backoff
md = MarkItDown(llm_client=client, llm_model="gpt-4o", llm_prompt="optional custom prompt")
print(md.convert("example.jpg").markdown)
```

If the client still fails after its retries, MarkItDown tries other applicable converters and raises `FileConversionException` only if none succeed.

## markitdown-ocr plugin

OCR for images embedded in PDF, DOCX, PPTX and XLSX, done by an LLM with vision. No extra ML or binary dependencies.

```bash
pip install markitdown-ocr openai --break-system-packages
```

```python
md = MarkItDown(enable_plugins=True, llm_client=OpenAI(), llm_model="gpt-4o")
print(md.convert("document_with_images.pdf").markdown)
```

With no `llm_client`, the plugin loads but OCR is silently skipped.

## Azure Document Intelligence

Cloud layout extraction. Billable.

```bash
export AZURE_API_KEY="<key>"                       # if unset, DefaultAzureCredential is used
export MARKITDOWN_DOCINTEL_ENDPOINT="<endpoint>"   # optional, then only -d is needed
markitdown file.pdf -o file.md -d -e "<endpoint>"

markitdown document.pdf --use-docintel --endpoint "<endpoint>" \
  --docintel-model-id prebuilt-layout \
  --docintel-features "ocrHighResolution,styleFont" \
  --docintel-query-fields "Title,Author"
```

- No add-ons are enabled by default. `--docintel-features none` requests none explicitly.
- Feature values: `barcodes`, `formulas`, `keyValuePairs`, `languages`, `ocrHighResolution`, `styleFont`.
- `formulas`, `ocrHighResolution`, `styleFont` and `queryFields` cost extra.
- Add-ons and query fields apply only to OCR-capable inputs (PDFs, images).
- Models that return structured fields prepend them as YAML front matter (`fields:` for one document, a `documents:` list for several).

Python:

```python
from azure.core.credentials import AzureKeyCredential
from markitdown import MarkItDown

md = MarkItDown(docintel_endpoint="<endpoint>",
                docintel_credential=AzureKeyCredential("<key>"),
                docintel_model_id="prebuilt-layout")
```

## Azure Content Understanding

One endpoint for documents, images, audio and video. The only option for video, and the higher-quality cloud option for audio. Billable on every routed `convert()` call.

```bash
export MARKITDOWN_CU_ENDPOINT="<endpoint>"
markitdown file.pdf --use-cu
markitdown file.pdf --use-cu --cu-endpoint "<endpoint>" --cu-analyzer my-invoice-analyzer --cu-file-types pdf,jpeg
```

```python
from markitdown.converters import ContentUnderstandingFileType
md = MarkItDown(cu_endpoint="<endpoint>", cu_analyzer_id="my-invoice-analyzer",
                cu_file_types=[ContentUnderstandingFileType.PDF])  # only PDFs go to the cloud
```

Default analyzers: documents use `prebuilt-documentSearch`, video `prebuilt-videoSearch`, audio `prebuilt-audioSearch`. A custom analyzer applies only to compatible file types, and other types fall back to the prebuilt ones. Use `cu_file_types` to limit what is billed.

| Capability | Built-in | Document Intelligence | Content Understanding |
|---|---|---|---|
| Runs | Offline | Cloud | Cloud |
| Structured fields | No | Yes | Yes |
| Custom models | No | `docintel_model_id` | `cu_analyzer_id` |
| Audio / video | Basic audio, no video | No | Yes |
| Cost | Local compute | Billable | Billable |

## Plugins

Third-party plugins add formats. Search GitHub for the topic `#markitdown-plugin`. List with `markitdown --list-plugins`, enable with `-p` or `enable_plugins=True`.

## Docker

```bash
docker build -t markitdown:latest .
docker run --rm -i markitdown:latest < ~/your-file.pdf > output.md
```
