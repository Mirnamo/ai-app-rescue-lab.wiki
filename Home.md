# AI App Rescue Lab

AI App Rescue Lab reviews source-code ZIP archives for common security, reliability, and maintainability signals. It reports where each signal appeared and suggests what to check or change. Use it for an initial review of an unfamiliar or AI-generated application, then verify findings against the code and its runtime behavior.

[Source repository](https://github.com/Mirnamo/ai-app-rescue-lab) · [Open the app](https://enchanting-babka-ebc245.netlify.app/)

## Contents

- [Scan a project](#scan-a-project)
- [Check dependency advisories](#check-dependency-advisories)
- [Read the report](#read-the-report)
- [Rules and archive limits](#rules-and-archive-limits)
- [Architecture](#architecture)
- [Run locally](#run-locally)
- [API reference](#api-reference)
- [Deploy](#deploy)
- [Test and maintain](#test-and-maintain)
- [Troubleshooting](#troubleshooting)

## Scan a project

1. Create a ZIP containing the source files you want to review. Exclude dependency folders, generated output, and unrelated files to keep the archive within the limits.
2. Pick a mode under **Analysis mode**, optionally enable **Check dependencies for known vulnerabilities**, then choose the archive with **Analyze your ZIP**.
3. Check **Reviewed files** to confirm that the files you expected were scanned. Review findings in severity order and open the source context where available.
4. If **Review allowed websites** appears, check each origin against the intended clients of that API. The answers are included when you download the report and have no effect on the uploaded project's configuration.
5. Select **Download JSON report** to save the findings and file inventory. After making a fix in your project, scan a fresh ZIP to review the result.

| Mode | Where the scan runs | What happens to the archive |
| --- | --- | --- |
| Browser analysis | In a Web Worker on your device | The ZIP stays in the browser. |
| Python API | On the configured FastAPI host | The browser repacks the ZIP and strips files named `.env`, `.env.*`, or `*.env` in any folder, regardless of case. The remaining files are sent to the API. |

Choose browser analysis when the source must remain on your device. The Python API also rejects incoming archives containing those environment filenames, including direct API uploads. Other source and configuration files can still contain sensitive data. The API is the default when configured, and `?analysis=browser` opens the app in browser mode.

## Check dependency advisories

Enable **Check dependencies for known vulnerabilities** before selecting the ZIP. The option is off by default. It reads installed versions from modern npm `package-lock.json` files with a `packages` section and exact `==` pins from `requirements.txt` for PyPI. It does not resolve dependency ranges or discover versions missing from those files.

Browser analysis sends the lookup from the browser. Python API mode sends it from the backend. OSV.dev receives package names, versions, and ecosystems. The ZIP, source contents, and manifest paths are excluded from the OSV request.

The report records the scan status and the number of package versions checked. Matching advisories appear as medium-priority findings under the manifest path and include links to OSV. Use the linked advisory to review its severity, affected versions, and available fixes.

| Status in JSON | Meaning |
| --- | --- |
| `complete` | OSV returned results for the package versions submitted. |
| `partial` | The 500-version cap was reached with packages left over, or OSV indicated that more results were available. |
| `no-packages` | The scanner found no supported package versions. |
| `unavailable` | The lookup failed. The source findings are still available. |

## Read the report

- **Summary** counts files and lines reviewed, findings, and high-priority findings.
- **Reviewed files** lists scanned paths and line counts. Use it to verify scan coverage before interpreting the results.
- **Findings** include severity, title, path, line or line range where available, and suggested remediation. Each signal starts as **Needs review**. Compare the highlighted location with the surrounding logic before making changes.
- **Allowed websites** lists literal HTTP or HTTPS origins found in recognized CORS settings. Review each origin in the context of the scanned app and the routes it exposes.
- **JSON export** includes the inventory, findings, CORS review entries, summary, scope of the scan, and dependency status and advisory IDs when applicable. File paths and discovered origins can reveal project details when shared.

The scanners use text patterns and generally report the first match per rule in each file. Findings can have false positives, and a clean report only means the configured checks found no matching signals. Review authentication, authorization, business logic, dependencies outside the optional OSV check, and runtime behavior separately. Uploaded code stays unexecuted and all repairs are made in the source project.

## Rules and archive limits

| Severity | Examples |
| --- | --- |
| High | Possible hardcoded credentials, dynamic execution, shell execution, caller-supplied authorization signals, potentially unsafe SQL construction, disabled TLS certificate verification, possible secrets in logs, unsafe deserialization, and request data used directly as an outbound URL |
| Medium | Unsafe HTML rendering, debug mode, wildcard or reflected CORS, silent error handling, missing test or spec filenames, recognizable webhook routes with no recognizable signature check, and known dependency advisories |
| Low | Source files longer than 500 lines |

For webhook findings, check middleware and shared helpers for signature verification. The scanner detects common Python and JavaScript patterns and can miss protections elsewhere in the application.

The archive limits are **15 MiB compressed**, **40 MiB expanded**, **2 MiB per entry**, and **2,000 entries**. The expanded limits can be triggered by entries that would otherwise be skipped. Supported text includes common source and configuration extensions such as JS, TS, Python, Java, PHP, Ruby, Go, JSON, YAML, TOML, SQL, HTML, CSS, Markdown, and plain text, plus Dockerfiles. Both scans skip folders such as `node_modules`, `.git`, `dist`, `build`, `vendor`, and `.venv`, and skip entries with binary null bytes. Both check for unsafe archive paths. The Python analyzer also rejects symbolic links.

## Architecture


| Component | Role |
| --- | --- |
| [React entry point](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/frontend/src/main.jsx) | Mode selection, upload, results, CORS review, and JSON export |
| [Browser worker](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/frontend/src/scan-worker.js) and [scanner](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/frontend/src/scanner.js) | Read the ZIP with fflate and generate the report inside the browser |
| [Upload preparation](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/frontend/src/prepare-upload.js) | Rebuild the ZIP without environment files before transmitting it |
| [FastAPI entry point](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/backend/app/main.py) | HTTP routes, multipart upload, CORS, request IDs, and error responses |
| [Python ZIP analyzer](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/backend/app/zip_analyzer.py) | Validate archive metadata and paths, read supported entries, and build the scan report |

The [browser dependency scanner](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/frontend/src/dependency-scan.js) and [Python dependency scanner](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/backend/app/dependency_scan.py) collect manifest versions and query OSV when requested. Both scanners produce the same top-level report shape. In API mode, the browser uses its local copy of the scanned files to show source context for reported locations. The app has no database component. For the case-study design decision about separating API, policy, service, persistence, and audit responsibilities, see [ADR-001](https://github.com/Mirnamo/ai-app-rescue-lab/blob/main/docs/ADR-001-boundaries.md).

## Run locally

### Docker Compose

From the repository root, with Docker and Compose installed, run:

```sh
docker compose up --build
```

Open [the frontend](http://localhost:5173) and check [API health](http://localhost:8000/health). Compose points the browser at `http://localhost:8000`.

### Run the services directly

Use Node.js 22 and Python 3.12 to match the Dockerfiles. From the repository root, run the API in one terminal:

```sh
cd backend
python -m venv .venv
# POSIX shells
source .venv/bin/activate
# PowerShell equivalent: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m uvicorn app.main:app --port 8000
```

In another terminal, from the repository root:

```sh
cd frontend
npm ci
npm run dev
```

This starts the UI in browser-only mode by default. To connect the local API, set `VITE_API_URL=http://localhost:8000` in the frontend environment or in `frontend/.env.local`, then restart Vite. Use `http://localhost:5173` to match the backend's default allowed origin.

## API reference

| Method and path | Purpose |
| --- | --- |
| `GET /` | API name and links to key endpoints |
| `GET /health` | Returns `{"status":"ok"}` |
| `GET /docs` | FastAPI interactive documentation |
| `POST /api/analyze` | Accepts a ZIP in the multipart field `file` and an optional boolean `check_dependencies` field, which defaults to `false` |

```sh
curl -F "file=@project.zip" http://localhost:8000/api/analyze

# Include known dependency advisories
curl -F "file=@project.zip" -F "check_dependencies=true" http://localhost:8000/api/analyze
```

Use `curl.exe` in PowerShell if `curl` resolves to a PowerShell alias. Remove environment files before uploading directly with curl.

The response includes `project`, `files` with paths and line counts, `findings`, `corsOrigins`, `summary` with file, line, and high-priority counts, and `limitations`. An enabled dependency check adds `dependencyScan` with `status` and `checked`. Dependency findings include `advisories` with OSV IDs. Other findings include an ID, severity, path, optional line range, remediation, and review status. Expect HTTP **400** for an invalid or rejected ZIP, **413** when the upload exceeds the compressed limit, **415** for a filename without a ZIP extension, or **422** when the required multipart file field is missing or the optional boolean is invalid. Use the request ID returned in the response header or internal error body when investigating failures.

## Deploy

1. Import the repository into Netlify and deploy `main`. The root `netlify.toml` builds from `frontend` with `npm ci && npm run build` and publishes `dist`.
2. Deploy the Python service separately using `backend/Dockerfile` with `backend` as the build context. The container listens on port `8000` and exposes `/health`.
3. On the API host, set `ALLOWED_ORIGINS` to the exact frontend origin, including the scheme and without a trailing slash. Supply multiple origins as a comma-separated list if needed.
4. Set `VITE_API_URL` in Netlify to the API's HTTPS origin and trigger a new frontend build. Vite reads this setting at build time.
5. Verify `/health` and upload a small ZIP in each analysis mode. If you only need browser analysis, deploy the frontend without `VITE_API_URL`.

## Test and maintain

Run the frontend tests and production build from `frontend`:

```sh
npm ci
npm test
npm run build
```

From `backend`, using the environment created above, run:

```sh
python -m pytest
```

The frontend suite covers scanning, dependency lookups, and upload preparation. The backend suite covers analyzer behavior, dependency lookups, and HTTP handling. When changing a shared rule or the report shape, review both scanner implementations and check the UI and JSON export with the same sample archive in both modes.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Python API option is disabled | Set `VITE_API_URL` and restart the dev server or rebuild the deployed frontend. |
| Python API works in curl but fails in the browser | Check the frontend origin against `ALLOWED_ORIGINS`, including the scheme and port. For an HTTPS frontend, use an HTTPS API URL. |
| ZIP rejected for an environment file | For direct API uploads, remove matching files from every folder, then rebuild the archive. |
| ZIP rejected for size, path, or symlink | Package a smaller source-only ZIP with ordinary relative paths and regular files. |
| No supported text source files found | Confirm the archive contains recognized text files outside excluded directories. |
| Scan times out | Retry with a smaller archive. In Python API mode, check backend health and verify the configured URL. |
| Dependency advisories unavailable | Check access to `https://api.osv.dev` from the browser or API host, depending on the selected mode. |
| No supported dependency versions found | Include an npm lockfile with a `packages` section or an exact-pinned `requirements.txt` in the ZIP. |
| Expected issue is missing | Check **Reviewed files** and review the relevant code manually. Rule matching covers specific text patterns and may stop after the first match in a file. |
