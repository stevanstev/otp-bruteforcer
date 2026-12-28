# otp-bruteforce

A multi-threaded OTP (one-time password) brute-forcing tool for **authorized security testing only**. It submits every numeric code in a range to a target endpoint and detects a successful guess by the absence of a known "wrong code" marker in the response.

> ⚠️ **Use only against systems you own or have explicit written permission to test.** Brute-forcing OTPs against systems you do not control is illegal in most jurisdictions and may violate computer-misuse laws. You are responsible for how you use this tool.

## How it works

The tool POSTs each candidate OTP to the target URL using a `ThreadPoolExecutor`. For each attempt it checks whether a configured `--badresponse` string is present in the response body:

- **Present** → the code is wrong; keep going.
- **Absent** → the code is treated as correct; the run stops via a shared `threading.Event`.

Each worker thread reuses a per-thread `requests.Session` with a connection pool sized to the thread count.

## Requirements

- Python 3.10+ (uses `X | Y` type syntax conventions)
- [`requests`](https://pypi.org/project/requests/)

```bash
pip install requests
```

## Usage

```bash
python otp-bruteforce.py <url> [options]
```

### Arguments

| Argument | Default | Description |
|---|---|---|
| `url` | *(required)* | Target endpoint receiving the OTP POST request. |
| `--badresponse` | `""` | Substring present in the response body when the OTP is **wrong**. A successful guess is detected by its absence. |
| `--otprequestfield` | `otp` | Form field name the OTP is submitted under. |
| `--otplength` | `4` | OTP length; values are zero-padded to this width. |
| `--low` | `0` | Start of the numeric range (inclusive). |
| `--high` | `9999` | End of the numeric range (exclusive). |
| `--threads` | `20` | Number of concurrent worker threads. |
| `--cookie` | `""` | Cookies as `key=value` pairs, `;`-separated. |
| `--header` | `""` | Headers as `key=value` pairs, `;`-separated. |
| `--method` | `GET` | Currently unused; requests are always sent as POST. |

### Example

```bash
python otp-bruteforce.py https://target.example/verify \
  --otprequestfield code \
  --otplength 4 \
  --low 0 --high 9999 \
  --badresponse "Invalid code" \
  --cookie "session=abc123" \
  --header "X-Requested-With=XMLHttpRequest" \
  --threads 30
```

## Notes

- The `--badresponse` marker is the core of detection. If it is empty or wrong, every attempt may be misread as a success. Pick a string that appears **only** on failed attempts.
- `--method` is parsed but not used; all requests are POST.
- Request timeout is fixed at 10 seconds per attempt.

## Author

Made by sevenseek.
