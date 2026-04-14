---
name: charles-proxy-extract
description: "Extracts HTTP/HTTPS request and response data from Charles Proxy session files (.chlsj format), including URLs, methods, status codes, headers, request bodies, and response bodies. Use when analyzing captured network traffic from Charles Proxy debug sessions, inspecting API calls, debugging HTTP requests, or examining proxy logs."
allowed-tools: Bash
---

# Charles Proxy Session Extractor

Parses and extracts structured data from Charles Proxy session files (.chlsj format). Requires Python 3.x (standard library only).

## How to Execute

```bash
python3 ./extract_responses.py <file.chlsj> <pattern> [options]
```

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `<file.chlsj>` | Yes | Path to Charles Proxy session file |
| `<pattern>` | Yes | URL path substring to match (`"/"` for all requests) |
| `-m, --method METHOD` | No | Filter by HTTP method (GET, POST, PUT, PATCH, DELETE) |
| `-f, --first-only` | No | Show only first matching request |
| `-s, --summary-only` | No | Show statistics without response bodies |
| `-o, --output FILE` | No | Save responses to JSON file |
| `--no-pretty` | No | Disable JSON pretty-printing |

### Examples

```bash
# Extract all /today responses
python3 ./extract_responses.py session.chlsj "/today"

# Filter POST requests (automatically shows request bodies)
python3 ./extract_responses.py session.chlsj "/logs" --method POST

# Quick peek at first result only
python3 ./extract_responses.py session.chlsj "/users" --first-only

# Traffic overview without response bodies
python3 ./extract_responses.py session.chlsj "/" --summary-only

# Export filtered responses to JSON
python3 ./extract_responses.py session.chlsj "/items" --output items_data.json
```

### User Request Mapping

| User says | Action |
|-----------|--------|
| "Extract [endpoint] from [file]" | Basic extraction with pattern matching |
| "Show POST/PUT/PATCH to [endpoint]" | Add `--method` flag (request bodies auto-shown) |
| "First [endpoint] response" | Add `--first-only` flag |
| "Summarize [file]" / "What's in [file]" | Add `--summary-only` flag |
| "Save [endpoint] to [output]" | Add `--output` flag |
| "Compare [endpoint] with model" | Extract first response, then analyze structure |

## Output Modes

- **Full** (default): Method, path, status, timestamp, and parsed response body (JSON pretty-printed). Request bodies shown for POST/PUT/PATCH when method filter is applied.
- **Summary** (`--summary-only`): Match statistics, grouped paths with counts, method and status code distribution.
- **Export** (`--output`): JSON file containing `pattern`, `total_requests`, `extracted_at`, and `requests` array.

## Notes

- Pattern matching is case-sensitive substring; method filtering is case-insensitive
- POST/PUT/PATCH request bodies display automatically when `--method` filter is applied
- Large response bodies may be truncated in display but are preserved in full in exports
- See [README.md](README.md) for detailed troubleshooting, integration use cases, and output examples
