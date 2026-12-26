# The package Kanat (`kanat`) for language models

A web framework for the language Kolay. Read [Kolay for language models](https://github.com/ademcck/kolaylang/blob/main/docs/llm.md) first. If something is not in this file, look into `docs/guide.md`, do not guess from Flask, Django or Express.

```
import kanat
import kanat.accounts        // only if you need them
import kanat.data
import kanat.markdown

struct Note { id: int, text: str }

let db = data.open("site.db")?
data.migrate(db, ["create table notes (id integer primary key, text text not null)"])?

let mut app = kanat.app("Notes", dev: true)          // dev: false when live
app.url = "https://example.com"
app.secret = env.get("SECRET") or ""               // at least 32 characters

app.get("/", req => {
    let notes: List<Note> = db.query("select * from notes order by id desc")?
    return kanat.page("home").with("notes", notes)   // templates/home.html
})
app.post("/notes", req => {
    let form = req.check(["text": "required max:500"])
    if !form.is_ok() { return kanat.page("home", 422).with("form", form).with("notes", [""]) }
    db.run("insert into notes (text) values ({form.get("text")})")?
    req.session.flash("Saved")
    return kanat.redirect("/")
})
app.get("/notes/:id", req => {
    let id = req.id()?
    let note: Note? = db.one("select * from notes where id = {id}")?
    let found = note or return kanat.not_found()
    return kanat.data(found)
})
app.serve(8080)?
```

```html
<Page title="Notes">
  <Nav slot="top"/>
  <Section title="Notes">
    <form method="post" action="/notes" class="stack">
      <Field form="{form or none}" name="text" label="Text" required/>
      <Button>Save</Button>
    </form>
    <Card for="n in notes" title="{n.text}"/>
    <Empty if="notes.is_empty()" title="Nothing yet"/>
  </Section>
</Page>
```

Rules:

- A handler takes `req` and returns a `kanat.Res`. It can use `?` and `fail`. `fail "404: text"` chooses the status.
- `kanat.page(name, status)`, `kanat.data(value)`, `kanat.text`, `kanat.markup`, `kanat.redirect`, `kanat.moved`, `kanat.file(bytes, kind, name:)`, `kanat.error(status, message)`, `kanat.not_found()`, `kanat.nothing()`. Then `.with(name, value)`, `.with_status`, `.with_header(name, value)`, `.with_cookie(name, value, days:)`, `.with_markdown(text)`, `.cached(seconds)`. There is no `kanat.json` and no `kanat.html`.
- `req`: `method`, `path`, `lang`, `ip`, `param(name)`, `id()?`, `query(name, default)`, `header(name)`, `body()`, `form()`, `files()`, `cookie(name)`, `check(rules)`, `set(name, value)`, `get(name)`, `session`, `wants_json()`.
- `req.session`: `set`, `get` (a `json.Value`), `text`, `remove`, `clear`, `flash(message, kind)`.
- `form`: `is_ok()`, `get(name)`, `errors`, `problem(name, message)` (needs `let mut form`), `to()?` into a struct. Rules: `required email url int float bool min: max: same: one: pattern: password`.
- App fields: `name about url dev secret templates static texts languages session_days ip_header signals log preload frames`.
- App methods: `get post put patch delete`, `route(method, path, run)` (`"ANY"` for all methods), `before(run, path:)` (gives a `Res` or `none`), `after(run)`, `limit(path, count, seconds)`, `every(seconds, run)`, `filter(name, run)`, `global(name, value)`, `list(path, title, about, section:, date:)`, `list_all(run)`, `allow(policy, source)`, `share(path, sites)`, `tool(name, about, values, run, changes:)`, `folder(path, dir, template, code:, trusted:)?`, `serve(port, host:, certificate:)?`, `ready()?` for tests with `site.ask(method, address, form:, body:, headers:)`.

Templates:

- `{value}` is escaped. `{raw(html)}` is not. `{x or ""}` if `x` may be missing, otherwise a missing name is an error.
- `if="..."`, `else-if="..."`, `else`, `for="x in list"`, `for="i, x in list"` are attributes, without braces in their value. Use `<template if="...">` for several elements. There is no `{% %}` and no `{{ }}`.
- `<Name>` with a capital letter is `templates/name.html`, or a component of the package: Page Nav Footer Hero Section Grid Stack Row Card Badge Alert Stats Table Accordion Avatar Empty Code Button Field Check Dialog Crumbs Pages Toc Docs Dashboard Auth Login Signup Logout Error.
- Inside a component: its attributes are names, `<slot/>`, `<slot name="x"/>` (filled by `slot="x"`), `{..rest}`, `slots.x` tells if it was given.
- All elements have to be closed. A literal `{` is `\{`. Scripts and styles are not touched. `<script json="{value}">` holds data.
- Static files are written with their plain address, `/static/app.css`. The hash is added on its own.
- No CSRF field is needed. Do not write `onclick`, put scripts into files or `<script>`.
