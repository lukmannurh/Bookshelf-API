# Contributing

Thanks for taking a look. This is a small learning project, so keep changes focused.

## Setup

```bash
npm install
npm start      # http://localhost:5000
npm run fix    # eslint --fix on src/
```

## Style

The project uses ESLint with `eslint-config-standard`. Run `npm run fix` before you commit.

## Data model

Books live in memory in `src/books.js`. A change to the shape of a book must update:
`POST /books`, `PUT /books/{id}`, and the `finished` derivation (`pageCount === readPage`).

## Pull requests

1. One topic per pull request.
2. State what you changed and why.
3. Say how you tested it. There is no test suite yet, so paste the curl commands you ran.

## Missing pieces

These are open for contribution:

- a test suite (there is none)
- input validation for `year` and `pageCount` types
- a persistent store instead of the in-memory array
