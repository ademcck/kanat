# Guide

## Contents

[Start](#start) · [Addresses](#addresses) · [Answers](#answers) · [Templates](#templates) · [Components](#components) · [Look](#look) · [Static files](#static-files) · [Forms](#forms) · [Sessions](#sessions) · [Accounts](#accounts) · [Database](#database) · [Markdown](#markdown) · [Machines and AI models](#machines-and-ai-models) · [Languages](#languages) · [Smooth pages](#smooth-pages) · [Safety](#safety) · [Speed](#speed) · [Extending](#extending) · [Tests](#tests) · [Going live](#going-live)

## Start

```sh
kolay new mysite
cd mysite
kolay add ademcck/kanat --allow files,net
```

```
import kanat

let mut app = kanat.app("My site", dev: true)
app.get("/", req => kanat.page("home").with("name", "Ada"))
app.serve(8080)?
```

`templates/home.html`:

```html
<Page title="Home">
  <Hero title="Hello {name}" text="It works."/>
</Page>
```

With `dev: true` templates and static files are read again for every request, the browser loads the page again when one of them changes, and errors are shown in the page. Turn it off when the site goes live. After a change in a `.kly` file, start the program again.

```
mysite/
  main.kly
  templates/   pages and components
  static/      pictures, css, scripts
  texts/       translations, if there are several languages
```

## Addresses

```
app.get("/notes", req => ...)
app.post("/notes", req => ...)            // also put, patch, delete
app.get("/notes/:id", req => ...)         // req.param("id"), or req.id()? as a number
app.get("/files/*path", req => ...)       // everything after /files/
```

Fixed parts win over `:name`, and `*rest` comes last, so the order in which you write them does not matter. `/notes/` is sent on to `/notes`. A known address with the wrong method gives 405.

What `req` knows: `method`, `path`, `param(name)`, `id()`, `query(name, default)`, `header(name)`, `body()`, `form()`, `files()`, `cookie(name)`, `session`, `lang` and `ip`.

Something that should happen before many handlers:

```
app.before(req => if is_closed() { kanat.error(503) } else { none })
app.before(req => users.need(req)?, path: "/admin")     // only for /admin and what is under it
app.after((req, res) => res.with_header("X-Powered-By", "Kolay"))
```

`before` gives an answer, or `none` to go on. With `req.set("name", value)` it can leave something for the handler (`req.get("name")`) and the templates (`{name}`).

An address has one form everywhere: `//admin/` is `/admin` for checks, limits and handlers alike, and `req.path` is that form. `path:` can have `:name` and `*rest`, such as `/shops/:id/orders`. Addresses with `.` or `..` as a part are refused. Files in `static/` are open to everybody, `before` does not run for them.

## Answers

| | |
|---|---|
| `kanat.page("home")` | a template, with `.with(name, value)` for each value |
| `kanat.data(value)` | any value as json |
| `kanat.text("...")`, `kanat.markup("<p>...")` | text, or html that is already safe |
| `kanat.redirect("/notes")`, `kanat.moved("/new")` | another address, for now or for good |
| `kanat.file(bytes, "image/png")` | bytes; with `name:` they are saved as a file |
| `kanat.not_found()`, `kanat.error(403)`, `kanat.nothing()` | an error page, or an answer without content |

All of them have `.with_status(201)`, `.with_header(name, value)`, `.with_cookie(name, value, days: 30)` and `.cached(60)`.

If a handler fails, the visitor sees an error page and the reason is only written in the log. `fail "404: no such note"` chooses the number, and the text after it is shown.

## Templates

A template is HTML. In `{}` stands a value:

```html
<h1>{title}</h1>
<p if="notes.is_empty()">Nothing here yet.</p>
<ul else>
  <li for="note in notes" class="{if note.done { "done" }}">{note.text}</li>
</ul>
```

- `if`, `else-if`, `else` and `for` are attributes. `for="i, note in notes"` also counts, and with a map it gives name and value. For several elements at once put them on a `<template>`, which is not in the page itself.
- In `{}` you can calculate, compare, use `&&`, `||`, `!`, `x or "other"`, `if a { b } else { c }` and texts such as `"/notes/{note.id}"`. Methods have the same names as in Kolay: `to_upper`, `trim`, `slice`, `replace`, `len`, `join`, `first`, `take`, `format`, `group`, `contains`. There is also `date("%d.%m.%Y")` and `shorten(100)`.
- Functions: `raw(html)` for html that you trust, `t("key")` for translations, `asset("/static/a.png")` for the permanent address of a file, `json(x)` and `range(1, 5)`.
- An attribute that is `false` or `none` is left out: `disabled="{!ready}"`.
- A name that does not exist is an error, so a typing mistake does not become an empty place. If it may be missing, write `{name or ""}`.
- A real `{` is written `\{`. In `<script>` and `<style>` and in elements with the attribute `raw`, nothing is replaced.
- Every element has to be closed, also `<p>` and `<li>`.

To give data to a script: `<script id="notes" json="{notes}"></script>`, then `JSON.parse(document.getElementById("notes").textContent)`.

Every template can see `site` (`name`, `about`, `url`), `path`, `lang`, `languages`, `flash` and what you add with `app.global("year", 2026)`.

## Components

A tag that starts with a capital letter is another template: `<BlogPost>` is `templates/blog-post.html`. Folders in `templates` are only for your own order.

```html
<!-- templates/person.html -->
<article class="person" {..rest}>
  <img src="{picture or "/static/nobody.png"}" alt="">
  <h3>{name}</h3>
  <slot>No description.</slot>
  <footer if="slots.links"><slot name="links"/></footer>
</article>
```

```html
<Person name="Ada" id="ada">
  <p>Wrote the first program.</p>
  <a slot="links" href="/ada">More</a>
</Person>
```

- Attributes are the names inside the component. `name="{person}"` passes the value itself, also a list.
- What is between the tags goes to `<slot/>`, and elements with `slot="links"` to `<slot name="links"/>`. What stands inside `<slot>` is shown if nothing was given.
- `{..rest}` writes the attributes that the component does not use, such as `id` or `class`.
- A component sees only what it is given. A layout is a component too.

### The ones that are there

| | |
|---|---|
| `Page` | the whole document. `title`, `about`, `image`, `style`, `script`, `type`, `theme`, `icon`, `hidden` (not for search engines), `plain` (without the package's css), `facts` (JSON-LD). Slots: `head`, `top`, `bottom` |
| `Nav`, `Footer`, `Hero`, `Section` | parts of a page. `Nav` takes `links`, a list with `path` and `title` |
| `Grid`, `Stack`, `Row` | order |
| `Card`, `Badge`, `Alert`, `Stats`, `Table`, `Accordion`, `Avatar`, `Empty`, `Code` | content |
| `Button` | `href` makes it a link. `kind`: `main`, `quiet`, `danger` |
| `Field`, `Check` | form fields with label, old value and error |
| `Dialog` | opened by a button with `data-open="its id"` |
| `Crumbs`, `Pages`, `Toc` | finding the way |
| `Docs`, `Dashboard`, `Auth`, `Login`, `Signup`, `Logout`, `Error` | whole pages and their parts |

To change one, write a file with its name: `templates/card.html` is then `<Card>` everywhere, also inside the other components.

## Look

The colors come from a few variables. Put them into your own css and name it in the page: `<Page title="Home" style="/static/app.css">`.

```css
:root { --hue: 150; --radius: 0; --font: "Inter", sans-serif; }
```

`--hue` turns the main color, `--accent`, `--bg`, `--bg2`, `--fg`, `--fg2`, `--line` set single ones. The package's css is in a layer, so your rules win without `!important`. With `plain` a page does not use it at all. Dark mode follows the system, `theme="dark"` fixes it.

## Static files

What is in `static/` is at `/static/...`, and also directly at `/...`, which is meant for `favicon.ico` and the like. Files that start with a dot are never shown.

Write the plain address in templates and css: `<img src="/static/cat.webp">` becomes `/static/cat.3fa9c1d2ab.webp`. This name changes with the content, so browsers keep the file for good and still get a new one at once.

## Forms

```
app.post("/signup", req => {
    let form = req.check([
        "email": "required email",
        "age": "int min:18",
        "password": "required password min:8",
        "again": "required password same:password"
    ])
    if !form.is_ok() { return kanat.page("signup", 422).with("form", form) }
    let user: NewUser = form.to()?
    ...
    req.session.flash("Welcome!")
    return kanat.redirect("/")
})
```

```html
<form method="post">
  <Field form="{form or none}" name="email" type="email" label="Email" required/>
  <Button>Sign up</Button>
</form>
```

Rules: `required`, `email`, `url`, `int`, `float`, `bool`, `min:`, `max:` (the size of a number or the length of a text), `same:`, `one:red,green`, `pattern:`, `password` (keeps spaces). Your own check: `form.problem("email", "This address is taken")`, with `let mut form`.

`Field` shows the old value and the message. `type` can be `textarea`, and `options` (a map) makes a list to choose from. There is no secret field to add, see [Safety](#safety).

## Sessions

```
req.session.set("cart", [1, 2])
let cart = req.session.get("cart")       // a json.Value
req.session.remove("cart")
req.session.flash("Saved")               // shown once by <Page>
```

A session is an encrypted cookie. Nobody can read or change it, and the server keeps nothing. Store only small things, such as an id. It lasts `app.session_days` after the last visit and needs `app.secret`.

## Accounts

```
import kanat.accounts
import kanat.data

let db = data.open("site.db")?
let users = accounts.open(db, home: "/notes")?
users.add(mut app)                                       // /login, /signup, /logout
app.before(req => users.know(req)?)                      // {user} in all templates
app.before(req => users.need(req)?, path: "/notes")      // only when signed in
app.before(req => users.need(req, role: "admin")?, path: "/admin")
```

In a template write `if="user or none"` when nobody may be signed in. `users.current(req)?` gives the user in a handler. Passwords are stored with Argon2, ten wrong ones close the door for 15 minutes, and `users.sign_out_everywhere(id)` ends all sessions. For a forgotten password send the token from `users.forgotten(email)?` in a mail and give it to `users.recover(token, password)?`. Your own `templates/login.html` and `signup.html` replace the pages.

## Database

```
import kanat.data

let db = data.open("site.db")?
data.migrate(db, [
    "create table notes (id integer primary key, text text not null)",
    "alter table notes add column done int not null default 0"
])?
```

Each step runs once and is remembered in the database. If one fails, nothing of it stays. Never change a step that has run, add a new one at the end. `data.backup(db, "copy.db")?` copies the database while it is used. Queries are Kolay's own `sqlite`.

## Markdown

A folder of files as a part of the site:

```
app.folder("/learn", "docs")?
```

`docs/index.md` is `/learn`, `docs/02-lists.md` is `/learn/lists`. The number only sorts. At the top of a file there may be settings: `title`, `about` and `date`. The page is the template `docs`, or the one you name. It gets `doc` (`title`, `about`, `html`, `toc`), `nav`, `previous` and `next`.

`code: (text, lang) => ...` colors code: give html, or `none` to leave it. `trusted: true` allows html in the files. Single texts are read with `import kanat.markdown` and `markdown.read(text).html`. Without `trusted` this is safe for texts from visitors too.

## Machines and AI models

More and more people read the web through a model. These work without anything to do:

- Every page is also there as Markdown: `/about.md`, or `/about` with the header `Accept: text/markdown`. It is made from what is in `<main>`. `.with_markdown(text)` gives a text of your own.
- `/robots.txt`, `/sitemap.xml`, `/llms.txt`, `/llms-full.txt` and `/feed.xml`.

Set `app.url`, and name the pages that should be found. Pages of `app.folder` are named already.

```
app.url = "https://example.com"
app.list("/about", "About us", "Who we are")
app.list_all(() => {
    let posts: List<Post> = db.query("select * from posts")?
    return posts.map(p => kanat.Entry(path: "/blog/{p.id}", title: p.title, date: p.date))
})
app.signals = "search=yes, ai-input=yes, ai-train=no"     // your wishes, in robots.txt
```

Let models do something on your site, not only read it:

```
app.tool("find_product", "Looks for products", ["word": "What to look for", "most:int?": "How many"], c => {
    let most = c.int("most", 5)
    let word = "%{c.text("word")}%"
    let found: List<Product> = db.query("select * from products where name like {word} limit {most}")?
    return json.stringify(found)
})
```

The tools are at `/mcp` ([Model Context Protocol](https://modelcontextprotocol.io)), together with `read_page` and `find_pages` for the pages you named. Kinds of values are `text`, `int`, `float` and `bool`, and `?` means that it may be missing. Write `changes: true` for a tool that does more than looking. Everybody can call a tool, so check `c.req` if it is not meant for all.

Addresses of your own win: `app.get("/llms.txt", ...)` replaces the ready one.

## Languages

```
app.languages = ["en", "tr"]
```

`texts/tr.json` holds `{"home.title": "Hoş geldiniz", "hello": "Merhaba {name}"}`, and a template writes `{t("home.title")}` or `{t("hello", user)}`. The language is chosen from the cookie `lang` or the browser's settings. The package's own texts are there in English and Turkish, and the same keys in your file replace them.

## Smooth pages

Links load while the mouse is over them, and pages change with a short fade. Both work without JavaScript of your own. `data-no-preload` on a link, or `app.preload = false`, turns the first off.

To exchange only a part of the page, name it:

```html
<form method="post" data-swap="#list">...</form>
<a href="/notes?page=2" data-swap="#list">Next</a>
<ul id="list">...</ul>
<div id="price" data-every="10">...</div>
```

The handler does not change. It answers with the whole page, and the browser takes the part from it. Without JavaScript the same form simply loads the page. `data-ask="Really?"` on a form asks first.

## Safety

| Danger | What happens |
|---|---|
| Text that contains code (XSS) | Values are escaped. Links with `javascript:` become `#`. A value in `onclick` is an error. |
| Code that got in anyway | The Content-Security-Policy allows only your own files and the scripts written in the templates, by their hash. |
| Forms from other sites (CSRF) | Refused with the browser's own `Sec-Fetch-Site` and `Origin` headers. |
| Changed or stolen cookies | Sessions are encrypted, and cookies are `HttpOnly`, `Secure` and `SameSite=Lax`. |
| SQL injection | Kolay sends the values of a query separately. |
| Being shown inside another site | Refused, unless `app.frames = true`. |
| Going around a check with an unusual address | `//admin`, `/%2Fadmin` and `/admin.md` are checked like `/admin`. |
| Too many requests | `app.limit("/login", 10, seconds: 60)`, see [Going live](#going-live). |

If a page needs something from elsewhere, allow it: `app.allow("img-src", "https://pictures.example.com")`. For an API that other sites may call from the browser: `app.share("/api", ["https://other.example"])`.

`kanat.is_local(link)` tells if an address from outside, such as `?next=`, stays on your site.

## Speed

- `.cached(60)` keeps the finished page for a minute and gives it to everybody. Use it only for pages without anything personal. Its gzip form and its ETag are kept too. A page that sets a cookie is never kept. Hooks still run before it.
- Pages get an ETag, so a visitor who has the page already gets an empty answer.
- For the smallest files put `app.css.br` next to `app.css`, for example with `brotli -k static/app.css`.

## Extending

Anything that takes the app can be a plugin, also in a package of its own:

```
pub fn add_shop(mut app: kanat.App) {
    app.get("/shop", req => kanat.page("shop"))
    app.filter("money", (x, args) => json.value("{(x.to_float() or 0.0).format(2)} €"))
}
```

`app.filter` adds a function for templates: `{price.money()}`. `app.every(3600.0, () => clean(db))` does something again and again while the server runs.

## Tests

`app.ready()?` gives the site without a port:

```
test "the start page" {
    let site = make_app().ready()?
    let r = site.ask("GET", "/")
    assert(r.status == 200 && r.body.contains("Hello"))
    assert(site.ask("POST", "/notes", form: ["text": ""]).status == 422)
}
```

## Going live

```
let mut app = kanat.app("My site")                 // without dev
app.url = "https://example.com"
app.secret = env.get("SECRET")?                  // made once with: print(crypto.token())
app.ip_header = "x-forwarded-for"                // only behind a proxy that writes it
app.limit("/login", 20)
app.serve(8080)?
```

`kolay build main.kly` makes a single program. Put it on the server together with `templates`, `static` and `texts`, and start it in that folder. Let a proxy such as Caddy or nginx stand in front of it for https, or give `serve` the text of a certificate with `certificate:` and `host: "0.0.0.0"`. `/_kanat/health` answers `ok` for a monitor.
