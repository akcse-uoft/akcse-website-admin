# API Specification

Proposed v1 contract for the AKCSE UofT CMS backend. Based on [architecture.md](architecture.md), [project-context.md](project-context.md), [article-data.md](article-data.md), and [deployment.md](deployment.md). Route names, validation rules and HTTP semantics below are proposed for team approval; they are not existing implementations.

## 1. Conventions

- Base URL: `NEXT_PUBLIC_API_BASE_URL`; CMS routes use `/api/v1`.
- JSON requests use `Content-Type: application/json`. GET and DELETE requests have no body.
- All CMS routes require `Authorization: Bearer <Supabase access token>`. Verify the token with Supabase Auth and check the verified email against the allowlist on every request. Missing/invalid/expired token: 401; valid token without permission: 403.
- IDs are UUIDs; timestamps are ISO 8601 UTC strings; database field names remain snake_case.
- Request bodies are endpoint-specific (no artificial request envelope). Validate path, query and body with Zod. Reject unknown write fields except documented legacy block compatibility.
- All JSON responses, including health and errors, use the shared envelope. Direct R2 PUT responses are outside this contract.

### Shared response

```ts
export interface ApiResponse<T = unknown> {
  success: boolean;
  message?: string;
  data?: T;
  error?: string;
  errors?: Record<string, string[]>;
}
```

Success example:

```json
{
  "success": true,
  "message": "Article saved successfully",
  "data": { "id": "550e8400-e29b-41d4-a716-446655440000" }
}
```

On success, omit `error` and `errors`. On failure, omit `data`, include `error` (machine-readable code) and `message` (safe human-readable message). `errors` is optional field-level client-visible detail, not an exception stack. Undefined properties are omitted during JSON serialization. HTTP status codes must agree with `success`.

## 2. Endpoint index

| Method | Path                           | Purpose                                   | Success |
| ------ | ------------------------------ | ----------------------------------------- | ------- |
| GET    | `/health`                      | Render health check (public)              | 200     |
| GET    | `/api/v1/articles`             | List articles, including drafts           | 200     |
| GET    | `/api/v1/articles/:id`         | Retrieve full article for editing/preview | 200     |
| POST   | `/api/v1/articles`             | Create draft                              | 201     |
| PATCH  | `/api/v1/articles/:id`         | Update article content/metadata           | 200     |
| PATCH  | `/api/v1/articles/:id/publish` | Publish or unpublish                      | 200     |
| DELETE | `/api/v1/articles/:id`         | Delete article (proposed)                 | 200     |
| POST   | `/api/v1/images/upload-url`    | Generate R2 presigned PUT URL             | 200     |

Login is handled directly by Supabase Auth. Preview uses the frontend renderer with local editor state or GET article data; no separate preview endpoint is required. Other site content and notifications are out of scope.

## 3. Data models

```ts
type Category = "tech" | "life";

type ArticleBlock =
  | { type: "header"; header: string }
  | { type: "sub-header"; header: string }
  | { type: "text"; text: string }
  | { type: "text-bold"; text: string }
  | { type: "image"; image_src: string; image_description?: string }
  | { type: "video"; video_src: string }
  | { type: "link"; link_title: string; link: string }
  | {
      type: "table";
      table: { headers?: string[]; rows: string[][] };
      table_description?: string;
    }
  | { type: "ordered-list"; items: string[] }
  | { type: "unordered-list"; items: string[] };

interface ArticleSummary {
  id: string;
  title: string;
  subtitle: string | null;
  preview_img_src: string;
  category: Category;
  published: boolean;
  published_date: string;
  last_updated_date: string | null;
}

interface Article extends ArticleSummary {
  article_data: ArticleBlock[];
}

interface CreateArticleRequest {
  title: string;
  subtitle?: string | null;
  preview_img_src: string;
  category: Category;
  article_data: ArticleBlock[];
}

type UpdateArticleRequest = Partial<CreateArticleRequest>;
```

`article_data` is a JSON array, not a JSON-encoded string. Preserve block order. The shared database schema is authoritative; no `view_count`, new columns, migrations or draft tables are introduced. Timestamp nullability/defaults must be verified against the live schema before implementation; the proposed contract assumes `published_date` is non-null.

### Validation

- Title must be nonblank; category must be `tech` or `life`. Subtitle may be null.
- Thumbnail and media/link URLs must be valid HTTP(S) URLs; external URLs are allowed. Drafts may use an empty block array; publication requires at least one block and a valid thumbnail.
- Validate block discriminators and required fields. Sanitize HTML in `text` and `subtitle` before saving; render other strings safely. Do not silently strip supported formatting.
- Tolerate documented legacy video `image_description`, HTML image descriptions, trailing image URL whitespace, and legacy `l` filenames. Preserve legacy video metadata when round-tripping; trim URL whitespace on writes; do not rename existing objects. Treat descriptions as untrusted content.
- IDs, publication state and timestamps are server-managed; publication state is changed only through the publish endpoint.

## 4. Endpoints

### GET `/health`

Public liveness check; no request body. Does not expose configuration or credentials.

**200 OK**

```json
{ "success": true, "data": { "status": "ok" } }
```

### GET `/api/v1/articles`

List all CMS articles, including unpublished ones. No request body.

| Query       | Type          | Default | Description        |
| ----------- | ------------- | ------- | ------------------ |
| `page`      | integer >= 1  | 1       | Page number        |
| `limit`     | integer 1–100 | 20      | Page size          |
| `category`  | tech or life  | omitted | Category filter    |
| `published` | true or false | omitted | Publication filter |

Sort by `published_date DESC, id DESC` for deterministic pagination. An empty result returns 200 with an empty array. Parse boolean query strings explicitly.

**200 OK** — `ApiResponse<{ articles: ArticleSummary[]; pagination: Pagination }>`

```json
{
  "success": true,
  "data": {
    "articles": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "title": "CRISPR",
        "subtitle": null,
        "preview_img_src": "https://example.com/thumbnail.png",
        "category": "tech",
        "published": false,
        "published_date": "2026-12-04T22:00:00Z",
        "last_updated_date": null
      }
    ],
    "pagination": { "page": 1, "limit": 20, "total": 1, "total_pages": 1 }
  }
}
```

All pagination fields are integers; `total` counts matching rows before pagination and `total_pages` is `ceil(total / limit)`.

Errors: 400 invalid query; common errors in section 5.

### GET `/api/v1/articles/:id`

Retrieve the complete article, regardless of publication state. No request body.

**200 OK** — `ApiResponse<Article>`

```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "CRISPR",
    "subtitle": null,
    "preview_img_src": "https://example.com/thumbnail.png",
    "category": "tech",
    "published": false,
    "published_date": "2026-12-04T22:00:00Z",
    "last_updated_date": null,
    "article_data": [{ "type": "header", "header": "Introduction" }]
  }
}
```

Errors: 400 invalid UUID; 404 missing article.

### POST `/api/v1/articles`

Create an unpublished article. Database generates UUID. Proposed timestamp policy: initialize `published_date` to creation time (placeholder until first publication), `last_updated_date` to null. Omitted subtitle becomes null.

**Request** — `CreateArticleRequest`

```json
{
  "title": "CRISPR",
  "subtitle": null,
  "category": "tech",
  "preview_img_src": "https://example.com/thumbnail.png",
  "article_data": [{ "type": "header", "header": "Introduction" }]
}
```

**201 Created** — `ApiResponse<Article>`; full article as in GET, with `message: "Article created successfully"`. Return `Location: /api/v1/articles/<id>`.

Errors: 400 malformed JSON; 422 invalid fields.

### PATCH `/api/v1/articles/:id`

Partial update. Omitted fields remain unchanged; explicit null is allowed only for subtitle. If provided, `article_data` replaces the entire block array. Reject empty patches. Set `last_updated_date` to current server time. Changes to published articles become visible on the main site immediately; there is no separate revision/draft copy in the current schema.

**Request** — `UpdateArticleRequest`

```json
{
  "subtitle": "An introduction to gene editing",
  "article_data": [{ "type": "text", "text": "CRISPR<sup>1</sup> is ..." }]
}
```

**200 OK** — `ApiResponse<Article>`; full updated article as in GET, with `message: "Article updated successfully"`.

Errors: 400 invalid UUID/JSON; 404 missing article; 422 invalid fields.

### PATCH `/api/v1/articles/:id/publish`

Set publication state explicitly (not a toggle). Validate stored content before publishing. Proposed policy: on transition from false to true, set `published_date` to now (including republication); on unpublish retain the date. Update `last_updated_date` on state changes. Repeating the same state is a no-op. Only `published: true` is displayed on the main site.

**Request**

```json
{ "published": true }
```

Use `false` to unpublish.

**200 OK** — `ApiResponse<Article>`; full article as in GET with updated publication fields and `message: "Article published successfully"` or `"Article unpublished successfully"`.

Errors: 400 invalid UUID/JSON; 404 missing article; 422 invalid publication state or incomplete content.

### DELETE `/api/v1/articles/:id`

Proposed endpoint for the requested deletion workflow. No request body. Permanently removes the selected research row; does not delete R2 objects or external images. Require explicit UI confirmation. Prefer unpublishing for reversible removal. Enable hard deletion only after team approval because the shared-database guidelines prohibit destructive SQL; no bulk deletion or schema changes.

**200 OK**

```json
{
  "success": true,
  "message": "Article deleted successfully",
  "data": { "id": "550e8400-e29b-41d4-a716-446655440000" }
}
```

Errors: 400 invalid UUID; 404 missing article; 403 if deletion is disabled/not authorized.

### POST `/api/v1/images/upload-url`

Generate a presigned PUT URL for the `research` bucket. The backend generates the object key using `YYMM` + department code (`t` or `ls`) + `-` + image order + extension. Thumbnails use the same naming convention. No file bytes are sent to Express.

**Request** (proposed fields)

```json
{
  "article_id": "550e8400-e29b-41d4-a716-446655440000",
  "content_type": "image/png",
  "image_order": 3
}
```

- `article_id`: existing article UUID; derive category and naming month from stored article metadata, not client-supplied paths.
- `content_type`: proposed allowlist `image/png`, `image/jpeg`, `image/webp`, `image/gif`; map to `.png`, `.jpg`, `.webp`, `.gif`.
- `image_order`: positive integer; thumbnail and body images must have distinct positions.
- To support uploads before the first save (including thumbnails), alternatively omit `article_id` and supply `category` (`tech` or `life`) and `article_month` (`YYYY-MM`). This is a proposed pre-create flow; never accept arbitrary bucket/key input.
- Proposed expiry: 300 seconds. Sign the required content type and conditional create-only header (`If-None-Match: *`), subject to R2 compatibility verification. Check existing keys and return 409 on collision; never overwrite existing images. The naming scheme can collide across articles in the same department/month; the team must approve a collision strategy before implementation. A pre-check alone is not race-safe.

**200 OK**

```json
{
  "success": true,
  "data": {
    "upload_url": "https://example.r2.cloudflarestorage.com/research/2612t-3.png?signature=example",
    "public_url": "https://pub-a9bab015c66840998c4582a543c15b88.r2.dev/2612t-3.png",
    "object_key": "2612t-3.png",
    "expires_in": 300,
    "headers": { "Content-Type": "image/png", "If-None-Match": "*" }
  }
}
```

URLs/signature above are illustrative. Frontend PUTs raw file bytes to `upload_url` with returned headers, without Supabase bearer token. After successful R2 response, insert `public_url` into `image_src` or `preview_img_src` and save the article. URL issuance does not confirm upload. R2 CORS must allow PUT and signed headers. Do not log signed URLs. MIME declarations do not verify actual file contents; file size/content enforcement and orphan cleanup remain open implementation decisions.

Errors: 400 malformed JSON/UUID; 404 missing article; 422 invalid fields or unsupported MIME; 409 key collision; 503 storage unavailable. Direct PUT failures use R2's own response format; request a new URL on expiry.

## 5. Error responses

All Express routes use centralized error middleware and the same response envelope, including unmatched routes and malformed JSON. Map Zod issues to field paths (e.g. `article_data.0.text`); use `_root` for non-field issues. Do not expose stack traces, SQL, secrets, internal provider responses or raw exceptions.

| HTTP | `error`                  | Meaning                                           |
| ---- | ------------------------ | ------------------------------------------------- |
| 400  | `BAD_REQUEST`            | Malformed JSON, UUID or query                     |
| 401  | `UNAUTHORIZED`           | Missing, invalid or expired token                 |
| 403  | `FORBIDDEN`              | Valid identity not permitted                      |
| 404  | `NOT_FOUND`              | Article or route not found                        |
| 409  | `CONFLICT`               | Image key collision or conflicting state          |
| 413  | `PAYLOAD_TOO_LARGE`      | JSON body exceeds configured limit                |
| 415  | `UNSUPPORTED_MEDIA_TYPE` | Non-JSON CMS write request                        |
| 422  | `VALIDATION_ERROR`       | Well-formed JSON fails schema/business validation |
| 500  | `INTERNAL_SERVER_ERROR`  | Unexpected server error                           |
| 503  | `SERVICE_UNAVAILABLE`    | Required dependency temporarily unavailable       |

Common authentication, infrastructure and request-format errors apply to all relevant CMS endpoints, even when not repeated in endpoint descriptions.

**422 Unprocessable Content**

```json
{
  "success": false,
  "message": "Request validation failed",
  "error": "VALIDATION_ERROR",
  "errors": {
    "title": ["Title is required"],
    "category": ["Category must be tech or life"],
    "article_data.0.text": ["Text is required"]
  }
}
```

**404 Not Found**

```json
{ "success": false, "message": "Article not found", "error": "NOT_FOUND" }
```

**401 Unauthorized**

```json
{
  "success": false,
  "message": "Authentication required",
  "error": "UNAUTHORIZED"
}
```

**403 Forbidden**

```json
{ "success": false, "message": "Access denied", "error": "FORBIDDEN" }
```

**500 Internal Server Error**

```json
{
  "success": false,
  "message": "An unexpected error occurred",
  "error": "INTERNAL_SERVER_ERROR"
}
```

Use `createSuccessResponse<T>(message, data)` and `createErrorResponse(error, message, errors)` consistently. Services throw typed `ServiceError` instances with status code and error code; middleware maps only explicitly safe details to `errors`. Log internal diagnostics separately on the backend. Never serialize `ServiceError` directly.

## 6. Decisions to confirm before implementation

- Verify live database constraints/defaults and agree on timestamp semantics, particularly draft creation and republication. No DDL or migrations.
- Approve single-row hard deletion or omit DELETE and use unpublish only.
- Confirm R2 collision policy, conditional PUT support, naming month/order, MIME/size limits and pre-create uploads. Draft upload month may differ from eventual publication month; existing URLs must not be renamed automatically.
- Confirm allowlist ownership with auth owner. CMS authorization does not make unpublished rows private at the database level: project-context.md states the anon key can read the tables. Review existing RLS with the team before treating drafts as confidential.
- Confirm API version prefix, pagination defaults, JSON body limit and validation status conventions with frontend owner.
