---
name: markitdown
description: Convert files and documents to Markdown with Microsoft's MarkItDown (PDF, Word, PowerPoint, Excel, CSV/JSON/XML, HTML, EPUB, images, audio, ZIP, YouTube URLs). Use this skill whenever the user wants to turn a document into Markdown, extract text or tables from Office files or PDFs for an LLM or RAG pipeline, bulk-convert a folder of documents, preprocess files before chunking or embedding, or asks about the markitdown tool, CLI or Python API, even if they only say "extract the text from this file" or "convert these docs for my pipeline". Also use it when writing code that calls MarkItDown.
---

# MarkItDown

MarkItDown is a Python utility from Microsoft that converts many file types to Markdown. Its output is designed for LLMs and text-analysis pipelines: it keeps headings, lists, tables and links, and Markdown is token-efficient. It is not a high-fidelity converter for human-facing documents. If the user needs a pixel-faithful Word or PDF output, use the docx or pdf skills instead.

## Supported inputs

PDF, Word (.docx), PowerPoint (.pptx), Excel (.xlsx, and .xls with an extra), CSV/JSON/XML and other text formats, HTML, EPUB, images (EXIF metadata, plus captioning with an LLM), audio (metadata, plus speech transcription), ZIP archives (converts each file inside), Outlook messages, and YouTube URLs.

## Setup

Requires Python 3.10 to 3.14. Install only the extras the task needs, because each extra pulls in more dependencies:

```bash
pip install 'markitdown[pdf,docx,pptx,xlsx]' --break-system-packages   # common Office + PDF set
pip install 'markitdown[all]' --break-system-packages                  # everything
```

Extras: `pdf`, `docx`, `pptx`, `xlsx`, `xls`, `outlook`, `audio-transcription`, `youtube-transcription`, `az-doc-intel`, `az-content-understanding`, `all`.

If a conversion fails with a missing-dependency error, the matching extra is not installed. Install that extra and retry.

## Command line

```bash
markitdown report.pdf                    # print Markdown to stdout
markitdown report.pdf -o report.md       # write to a file
cat report.pdf | markitdown -x .pdf      # stdin needs a hint: -x EXT, -m MIME, -c CHARSET
markitdown --list-plugins                # show installed 3rd-party plugins
markitdown -p scan.pdf                   # enable plugins (off by default)
```

Data URIs (embedded base64 images) are truncated by default. Pass `--keep-data-uris` only if the user needs them, because they inflate output size a lot.

## Python API

```python
from markitdown import MarkItDown

md = MarkItDown(enable_plugins=False)
result = md.convert("deck.pptx")
print(result.markdown)
```

Pick the narrowest method that fits. This matters for security (see below):

| Method | Use when |
|---|---|
| `convert_local(path)` | Input is a local file path |
| `convert_stream(fileobj, file_extension=".pdf")` | You already hold a binary stream |
| `convert_response(requests_response)` | You fetched a URL yourself and want control over it |
| `convert(source)` | Trusted input only. It accepts paths, URLs and streams |

### Bulk conversion pattern

```python
from pathlib import Path
from markitdown import MarkItDown

md = MarkItDown()
out = Path("md_out"); out.mkdir(exist_ok=True)
failed = []
for f in Path("docs").rglob("*"):
    if f.suffix.lower() in {".pdf", ".docx", ".pptx", ".xlsx"}:
        try:
            (out / f"{f.stem}.md").write_text(md.convert_local(str(f)).markdown, encoding="utf-8")
        except Exception as e:           # one bad file must not stop the batch
            failed.append((str(f), repr(e)))
print(f"failed: {failed}")
```

Two files with the same stem in different folders overwrite each other in this sketch. Mirror the relative path in the output name if the folder has duplicates.

## Choosing a conversion backend

1. **Built-in converters (default).** Offline, free, fast. Start here.
2. **LLM image descriptions.** Pass `llm_client` and `llm_model` (for example an OpenAI client with `gpt-4o`) to caption images and images inside PPTX. This sends image data to a hosted service.
3. **markitdown-ocr plugin.** Adds OCR for images embedded in PDF, DOCX, PPTX and XLSX, using the same `llm_client` / `llm_model` pattern. Without an `llm_client` it silently skips OCR. Use it when a PDF is a scan or its content is mostly images.
4. **Azure Document Intelligence** (`-d -e <endpoint>`) or **Azure Content Understanding** (`--use-cu --cu-endpoint <endpoint>`). Higher-quality layout, scanned PDFs, structured field extraction as YAML front matter, and (Content Understanding only) video. These are billable cloud calls and need credentials the user must supply.

Read `references/advanced.md` for the exact flags, Python options and cost notes for options 2 to 4. Only open it when the user needs one of them.

## Check the output

Conversion can succeed and still produce poor Markdown. After converting, glance at the result before handing it on:

- **Empty or near-empty output from a PDF** usually means a scanned PDF with no text layer. Offer OCR (option 3 or 4) rather than retrying the same command.
- **Tables flattened into text** can happen with complex PDFs. Document Intelligence handles layout better.
- **Spreadsheets** become one table per sheet. Very wide or very long sheets produce huge output, so consider reading with pandas instead if the user needs analysis rather than text.

## Security

MarkItDown reads files and fetches URLs with the full privileges of the running process. In any context where the input path or URL could come from an untrusted party (a web service, a chat user, a scraped link), do not pass it straight to `convert()`. Validate the path, restrict URL schemes and destinations (block private, loopback, link-local and cloud metadata addresses), and use `convert_local()` or `convert_stream()` instead. Say so when you write code that accepts external input.

Image captioning, speech transcription, Document Intelligence and Content Understanding send content to web-hosted services. Tell the user before using them on sensitive documents, and use only the offline extras if the content must stay local.

## Gotchas

- In this environment pip needs `--break-system-packages`.
- Plugins are disabled by default. Turn them on with `-p` on the CLI or `enable_plugins=True` in Python.
- ZIP files convert every file inside, so a large archive yields a large combined output.
- Nothing here replaces reading the converted text. Never claim a document says something without having looked at the Markdown.
