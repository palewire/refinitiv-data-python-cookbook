# Contributing

Clone the repository and move into the directory on your terminal.

Prepare the checkout and install dependencies.

```sh
make bootstrap
```

Install pre-commit to run quick automatic fixes against your work.

```sh
uv run pre-commit install
```

Run the fast, non-mutating checks.

```sh
make check
```

Run the full local verification before opening a pull request.

```sh
make verify
```

## Previewing the site

The tutorial pages run real code against the LSEG Data Library, so previewing
the site needs LSEG credentials. Set `LSEG_APP_KEY`, `LSEG_USERNAME` and
`LSEG_PASSWORD` in your environment (never commit them), then run:

```sh
make serve
```

`make docs-check` builds the pages without running the code cells. It needs no
credentials.

## Publishing

A push to `main` builds the site and uploads it to Amazon S3. Merging a pull
request is therefore a publish; ask a maintainer first.
