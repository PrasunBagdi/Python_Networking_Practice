# Python Networking Practice

Hands-on practice for HTTP and networking in Python.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

Python 3.11+ is recommended (`asyncio.TaskGroup` needs 3.11).

## Practice groups

| # | Group | Problems | Status | Post |
| --- | --- | --- | --- | --- |
| 01 | [HTTP rules as code](01_http_rules_as_code/) | 22 |
| 02 | [Requests core](02_requests_core/) | 24 |
| 03 | [Sessions, timeouts, cookies](03_sessions_timeouts_cookies/) | 22 |
| 04 | [SSL, uploads, streaming](04_ssl_uploads_streaming/) | 14 |
| 05 | [Error handling core](05_error_handling_core/) | 22 |
| 06 | [Retry logic (manual)](06_retry_logic_manual/) | 26 |
| 07 | [Tenacity and HTTPAdapter](07_tenacity_and_adapter/) | 22 |
| 08 | [Auth, credentials, pagination](08_auth_credentials_pagination/) | 22 |
| 09 | [Rate limits and client class](09_rate_limits_client_class/) | 22 |
| 10 | [Async and httpx core](10_async_httpx_core/) | 24 |
| 11 | [Async concurrency and retries](11_async_concurrency_retries/) | 18 |

## Capstone projects

*They will get added as they will get done.*

## Conventions

- One problem per file, named `qNN_short_description.py`.
- One commit per problem.