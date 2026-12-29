# Bookshelf API

A small REST API for managing a personal bookshelf, built with Node.js and the Hapi framework. It was created as a Dicoding back-end class submission and stores books in memory, so data resets when the server restarts.

## Requirements

- Node.js
- npm

## Run locally

```bash
npm install
npm start
```

The server listens on `http://localhost:5000`.

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| POST | `/books` | Add a book |
| GET | `/books` | List all books |
| GET | `/books/{id}` | Get one book by id |
| PUT | `/books/{id}` | Update a book by id |
| DELETE | `/books/{id}` | Delete a book by id |

A book has `name`, `year`, `author`, `summary`, `publisher`, `pageCount`, `readPage`, and `reading` fields. The API derives `finished` from `pageCount === readPage` and generates the `id` with nanoid.

## Notes

- Storage is in memory only (`src/books.js`); there is no database.
- CORS is open to all origins for local learning use.
