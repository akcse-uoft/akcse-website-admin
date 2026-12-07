# Frontend

Next.js App Router in `src/frontend`. Article data goes through the backend API ([api.md](api.md)).
The frontend talks to Supabase only to log in ([auth.md](auth.md)) and to R2 only to upload
images ([architecture.md](architecture.md)).

## Auth

- Email + password login with Supabase Auth. No sign-up page, since accounts are invited from the
  Supabase dashboard.
- Routes other than `/login` need a Supabase session. Without one, redirect to `/login?next=<path>`.
- Every API request sends `Authorization: Bearer <access token>`.
- The backend checks the allowlist. On `401`, sign out and go to `/login`. On `403`, show
  "Not authorized" with a sign-out button.

## Routes

| Route | Page | API | Notes |
|---|---|---|---|
| `/login` | Login | | Redirects to `/research` if already signed in |
| `/` | | | Redirects to `/research` |
| `/research` | Article list | list | Drafts included. Search and filters run client-side |
| `/research/new` | Create | create, image upload URL | Article form + block editor |
| `/research/[id]/edit` | Edit | get, update, publish, image upload URL | Same page as create, loaded with the saved article |
| `/research/[id]/preview` | Preview | get | Rendered like the main site, drafts included |

Routes live under `/research` so other content (`/members`, `/events`) can be added later.

Create and edit also have an Edit / Preview toggle that renders the unsaved editor state, so
saving isn't needed to check how an article looks.

```mermaid
flowchart LR
  login["/login"] --> list["/research"]
  list -- New --> new["/research/new"]
  list -- Edit --> edit["/research/[id]/edit"]
  list -- Preview --> preview["/research/[id]/preview"]
  new -- Save --> edit
  edit -- Preview --> preview
  preview -- Edit --> edit
```

## Wireframes

Login:

```
+----------------------------------+
|          AKCSE Research CMS      |
|  [ Email                      ]  |
|  [ Password                   ]  |
|  ! Invalid login / Not authorized|
|  [          Sign in           ]  |
+----------------------------------+
```

Article list:

```
+--------------------------------------------------------------+
| AKCSE CMS                                    user@  [Logout] |
+--------------------------------------------------------------+
| [ Search title...      ] [Category v] [Status v]   [+ New]   |
|                                                              |
| [thumb] Title                         tech   Published  ...  |
|         Subtitle                      2026-11-02             |
| [thumb] Title                         life   Draft      ...  |
|         Subtitle                      2026-10-15             |
+--------------------------------------------------------------+
  ... = Edit / Preview
```

Create / edit:

```
+--------------------------------------------------------------+
| < Back   Unsaved changes   [Edit|Preview]   [Save] [Publish] |
+--------------------------------------------------------------+
| Title       [                                            ]   |
| Subtitle    [                                            ]   |
| Category    (o) tech  ( ) life                               |
| Thumbnail   [ URL or upload ]  [preview]                     |
|--------------------------------------------------------------|
| ::  header        [ Introduction                ] [^][v][x]  |
| ::  text          [ CRISPR<sup>1</sup> is ...   ] [^][v][x]  |
| ::  image         [ upload | URL ] [ description] [^][v][x]  |
| ::  table         [ rows / columns grid         ] [^][v][x]  |
|                                                              |
|                   [ + Add block v ]                          |
+--------------------------------------------------------------+
  :: = drag handle
```

`Save` calls create or update. `Publish` calls publish.

Preview: the article as the main site shows it, with `[Edit]` at the top.

## Block editor

Built in-house, without an editor library.

`article_data` is a flat list of 10 block types with fixed fields ([format](article-data.md)).
Each block is a small form component, so the editor state is `ArticleData` itself, with no
conversion step.

Editor libraries (BlockNote, Editor.js, Tiptap, Lexical) use their own document model. Using one
would mean converting both ways and risking data the main site can't render. Custom fields like
`image_description` and `table` would also need custom plugins anyway.

| Block | Input |
|---|---|
| `header`, `sub-header` | Single-line input |
| `text`, `text-bold` | Textarea, inline HTML allowed (`<sup>`, `<a>`, `<b>`, `<i>`). The backend sanitizes it |
| `image` | Upload or URL, optional description |
| `video` | URL |
| `link` | Title + URL |
| `table` | Editable grid, optional header row and description |
| `ordered-list`, `unordered-list` | One input per item |

Features: add, edit, delete, reorder (buttons, then drag and drop with `@dnd-kit/sortable`).
A small toolbar for inline HTML can be added later.

Image upload (body images and thumbnail): get an upload URL from the backend, `PUT` the file to
R2, then put the returned public URL in the block.

Preview uses copies of the main site's block components
(`akcse-website/app/research/[id]/ArticleBlocks/`) so it matches the main site.

## Components

```
src/app/
  login/page.tsx
  research/page.tsx
  research/new/page.tsx
  research/[id]/edit/page.tsx
  research/[id]/preview/page.tsx
src/components/
  article-form/      title, subtitle, category, thumbnail
  block-editor/      BlockEditor, BlockList, one input per block type
  article-renderer/  copied from the main site, used by preview
src/lib/
  api.ts             fetch wrapper that adds the token and handles 401/403
```
