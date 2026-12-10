# blog

A small React single-page blog list — add posts, like them, sort them alphabetically, and view details in a modal.

## Why this idea

A personal practice project built without following any video or book — I wanted to see how far I could get building a working feature set (list, add, delete, like, sort, detail modal) relying only on what I already knew about React state, rather than a tutorial pattern.

## How it works

- **Stack**: React 19, Vite. Everything lives in a single `App.jsx`.
- **State**: parallel arrays in `useState` track post titles (`textTitle`) and their like counts (`thumbsUp`), plus simple state for the input field and which post's modal is open.
- **Features**:
  - Add a new post via the text input, which unshifts it to the top of the list.
  - Delete a post by index.
  - "👍" button increments that post's like count (uses `e.stopPropagation()` so liking doesn't also open the modal).
  - "sort alphabetically" button sorts the post titles in place.
  - Clicking a post title opens a `Modal` component showing its title and placeholder date/description.

## Running it

```bash
npm install
npm run dev
```
