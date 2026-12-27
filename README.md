<div align="center">

<img alt="" src="docs/images/logo.svg" width="112">

# Kanat

**A web framework for [Kolay](https://github.com/ademcck/kolaylang). One `kolay add`, no build step, no JavaScript tools.**

*Kanat* means "wing" in Turkish.

[Guide](docs/guide.md) · [Examples](examples) · [For AI tools](docs/llm.md)

</div>

```
import kanat

let mut app = kanat.app("Hello", dev: true)
app.get("/", req => kanat.text("Hello {req.query("name", "world")}!"))
app.serve(8080)?
```

## What is in it

| | |
|---|---|
| **Pages** | Templates that are plain HTML with `{values}`, `if`, `for` and components such as `<Card>`. Mistakes are reported with file and line. |
| **Ready to use** | 30 components with light and dark mode, plus pages for documentation, a dashboard, signing in and errors. Every one can be replaced by a file of your own. |
| **Fast** | Pages in well under a millisecond, static files with permanent addresses, gzip, ETags, pages kept in memory, and links that load before they are clicked. |
| **Safe from the start** | Values are escaped for the place they are written in, a strict Content-Security-Policy is worked out for each page, forms from other sites are refused, sessions are encrypted. |
| **For AI models too** | Every page is also there as Markdown, with `llms.txt`, a sitemap and a feed. Functions of the site can be offered as tools (MCP). |
| **The rest** | Form checks, accounts, database steps, languages, rate limits, jobs, documentation from Markdown files, tests without a network. |

## Install

```sh
kolay add ademcck/kanat --allow files,net
```

It needs `files` for templates and static files, and `net` to answer requests.

It works with Kolay 0.8 or newer.

## Learn

- [Guide](docs/guide.md): everything step by step
- [For AI models](docs/llm.md): the whole package on one page, to give to a model
- [Examples](examples): `hello`, `notes` (accounts, database, forms) and `docs` (Markdown). Start one with `cd examples/notes` and `kolay run`

## Speed

Requests per second on one machine with 4 cores, with the load generator (`wrk -t2 -c32`) on the same machine:

| | |
|---|---|
| Kolay's `http.serve` alone, a fixed text | 177,000 |
| `kanat`, a fixed text with all headers | 115,000 |
| `kanat`, a static file | 130,000 |
| `kanat`, a page from a template with a layout and a list | 75,000 |
| `kanat`, the ready documentation page with all its parts | 22,000 |

## What is not there yet

- Brotli is used for static files if you put `app.css.br` next to `app.css`. The package itself makes gzip.
- Answers are sent whole, so there is no streaming and there are no server-sent events. `data-every` fetches a part of a page again and again, and Kolay's `ws` runs beside it on another port.
- The address of a visitor is only known behind a proxy, because Kolay's server does not tell it yet.
- There is no admin panel.

## Tests

```sh
cd tests
kolay test main.kly
```

## License

[MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you like.
