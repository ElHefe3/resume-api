# resume-api

A small Go API for serving Markdown-based resume/profile content from a Nextcloud directory.

The API connects to Nextcloud over WebDAV, lists available Markdown files, fetches a selected `.md` file, converts it to HTML, and returns it to the client. It is intended to sit behind a frontend that consumes resume content dynamically.

## Tech stack

* Go 1.23.3
* Gin HTTP framework
* Nextcloud WebDAV
* `gomarkdown/markdown` for Markdown-to-HTML conversion
* `godotenv` for local environment variable loading
* `gin-contrib/cors` for CORS configuration

## Features

* Lists Markdown files from a configured Nextcloud directory
* Serves individual Markdown files as rendered HTML
* Restricts file rendering to `.md` files only
* Uses a simple `Authorization` header token check
* Configures CORS for a specific frontend URL
* Logs incoming request method, path, and origin

## API endpoints

### `GET /directories`

Returns the Markdown files found in the configured Nextcloud directory.

#### Response

```json
{
  "files": [
    "resume.md",
    "about.md"
  ]
}
```

Only files ending in `.md` are included in the response.

---

### `GET /file?path=<filename.md>`

Fetches a Markdown file from Nextcloud, converts it to HTML, and returns the rendered HTML.

#### Example

```http
GET /file?path=resume.md
Authorization: your-auth-token
```

#### Successful response

```http
Content-Type: text/html; charset=utf-8
```

The response body is the rendered HTML.

#### Validation

The `path` query parameter is required.

The API only supports files ending in `.md`.

## Authentication

All routes are protected by a simple token check.

The client must send an `Authorization` header that exactly matches the configured `AUTH_TOKEN`.

```http
Authorization: your-auth-token
```

If the token is missing or incorrect, the API returns:

```json
{
  "error": "Unauthorized"
}
```

## Environment variables

Create a `.env` file in the project root for local development.

```env
NEXTCLOUD_URL=https://your-nextcloud.example.com
NEXTCLOUD_USERNAME=your-username
NEXTCLOUD_PASSWORD=your-password
NEXTCLOUD_FILES_DIRECTORY=path/to/markdown/files
AUTH_TOKEN=your-auth-token
FE_URL=http://localhost:3000
```

### Required variables

| Variable                    | Description                                          |
| --------------------------- | ---------------------------------------------------- |
| `NEXTCLOUD_URL`             | Base URL of the Nextcloud instance                   |
| `NEXTCLOUD_USERNAME`        | Nextcloud username used for WebDAV requests          |
| `NEXTCLOUD_PASSWORD`        | Nextcloud password or app password                   |
| `NEXTCLOUD_FILES_DIRECTORY` | Directory containing the Markdown files              |
| `AUTH_TOKEN`                | Token expected in the `Authorization` request header |
| `FE_URL`                    | Frontend origin allowed by CORS                      |

The API exits during startup if required Nextcloud or auth configuration is missing.

## Running locally

Install dependencies:

```bash
go mod download
```

Run the API:

```bash
go run ./cmd
```

The server starts on:

```text
http://localhost:8900
```

## Example requests

List available Markdown files:

```bash
curl http://localhost:8900/directories \
  -H "Authorization: your-auth-token"
```

Fetch and render a Markdown file:

```bash
curl "http://localhost:8900/file?path=resume.md" \
  -H "Authorization: your-auth-token"
```

## Project structure

```text
.
├── cmd/
│   └── main.go                  # Application entry point, routes, CORS, middleware
├── config/
│   └── config.go                # Environment variable loading
├── handlers/
│   ├── file-directories.go      # Lists available Markdown files
│   └── serve-markdown.go        # Fetches and renders Markdown as HTML
├── middleware/
│   └── auth-middleware.go       # Authorization header token check
├── pkg/
│   └── nextcloud/
│       └── nextcloud.go         # Nextcloud WebDAV integration
├── go.mod
└── README.md
```

## Notes

This API currently expects Markdown files to live in a configured Nextcloud directory. It uses WebDAV `PROPFIND` to list directory contents and `GET` to retrieve individual files.

The `/file` endpoint returns rendered HTML directly, so clients should treat the response as HTML content rather than JSON.
