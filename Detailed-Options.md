# Detailed Options

This page contains information about those options in the `config.yml` that cannot be described in full in the [`config.yml.example`](https://github.com/Necoro/feed2imap-go/blob/master/config.yml.example)

## `item-filter`

`item-filter` allows to specify a filtering function that returns true when an item of a feed should be included. Use cases might be filtering by category or author.

The function is stated in the **expr** DSL ([Language Definition](https://github.com/expr-lang/expr/blob/master/docs/language-definition.md)) and gets passed an instance of a `gofeed.Item` ([Docs](https://pkg.go.dev/github.com/mmcdole/gofeed?tab=doc#Item)) which provides all the fields necessary.

**NB:** This filter is applied _after_ parsing the feed and after gofeed has translated the myriads of XML tags into its simpler structure. If you really need XML content for filtering, you should write the filter script yourself and use [`exec`](#exec) instead of a URL.

### Examples
* Only get items with a certain category: `"Book" in Categories`
* Only get items within a set of categories `any(Categories, {# in ["Book", "Literature", "Story"]})`
* Do not get items of this weirdo author: `Author.Name != "Weirdo"`
* The feed duplicates all items, do not get those where the GUID ends with "-1": `!(GUID endsWith "-1")` or `!(GUID matches "-1$")`

## `exec`

`exec` allows to specify a script that generates the feed instead of specifying a URL that is fetched. Use cases include advanced feed filtering, obscure firewall setup, or really generating your own feed.

`exec` takes an array of arguments instead of a single string to avoid any parsing. Thus everything is passed exactly like specified, and also you cannot use shell constructs like pipes. If you need something like this, write a script and call that.

The executable must provide the feed content, and only it, on stdout. 

### Examples
* `url` is boring, fetch via wget: `["wget", "https://example.com/rss", "-O", "-"]`
* Some filter script: `["./filter.sh"]`

## `text-template` / `html-template`

Templates are, by default, compiled into the `feed2imap-go` executable ([default HTML](https://github.com/Necoro/feed2imap-go/blob/master/internal/feed/template/html.tpl) / [default text](https://github.com/Necoro/feed2imap-go/blob/master/internal/feed/template/text.tpl)). It is possible however to specify custom template files to use in lieu of the default.

The templates are written using Go's [template language](https://pkg.go.dev/text/template) and get passed an instance of `github.com/Necoro/feed2imap-go/internal/feed.Item` ([Docs](https://pkg.go.dev/github.com/Necoro/feed2imap-go/internal/feed#Item) / [Source](https://github.com/Necoro/feed2imap-go/blob/master/internal/feed/item.go#L23)). Additionally, a [couple of utility functions](https://github.com/Necoro/feed2imap-go/blob/master/internal/feed/template/funcs.go) is provided.

When writing your own template, please take a look at the default templates for general structure and semantics. Using the `--dry-run` switch of `feed2imap-go`, you can validate that there won't be any compilation issues with your templates.