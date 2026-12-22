## Basic Usage

If you need only the [built-in tags](tags.md), you can simply use the global default parser:

```python
import bbcode

html = bbcode.render_html(text)
```

Basic formatters can be added using simple string substitution. For instance, adding a [wiki] tag for wikipedia links
may look like:

```python
parser = bbcode.Parser()
parser.add_simple_formatter(
    "wiki", '<a href="http://wikipedia.org/wiki/%(value)s">%(value)s</a>'
)
```


## Custom Parser Objects

The bbcode ``Parser`` class takes several options when creating:

* `newline="<br />"` - What to replace newlines with.
* `install_defaults=True` - Whether to install the default tag formatters. If `False`, you will need to specify add tag
  formatters yourself.
* `escape_html=True` - Whether to escape special HTML characters (<, >, &, ", and '). Replacements are specified as
  tuples in `Parser.REPLACE_ESCAPE`.
* `replace_links=True` - Whether to automatically create HTML links for URLs in the source text.
* `replace_cosmetic=True` - Whether to perform cosmetic replacements for ---, --, ..., (c), (reg), and (tm).
  Replacements are specified as tuples in `Parser.REPLACE_COSMETIC`.
* `tag_opener="["` - The opening tag character(s).
* `tag_closer="]"` - The closing tag character(s).
* `linker=None` - A function that takes a regular expression match object (and optionally the `Parser` context) and
  returns an HTML replacement string.
* `linker_takes_context=False` - Whether the linker function accepts a second `context` parameter. If `True`, the linker
  function will be passed the context sent to `Parser.format`.
* `drop_unrecognized=False` - Whether to drop unrecognized (but valid) tags. The default is to leave the tags
  (unformatted) in the output.
* `default_context={}` - A dictionary to use as the default context when rendering. Keywords arguments passed to
  `format` will supercede these defaults.
* `url_template="<a rel="nofollow" href="{href}">{text}</a>"` - The URL template allows you to customize how urls are
  transformaed into HTML. For instance, to add "target='_blank'", you may use something like:
  `"<a href="{href}" target="_blank">{text}</a>"`
* `strict=False` - Whether tags must be closed to be rendered. If `True`, an opening tag with no matching closing tag
  (and a closing tag with no matching opening tag) is output as plain text. See [Strict Mode](#strict-mode).


## Strict Mode

By default, a tag that is never closed is closed automatically at the end of its parent tag (or the end of the input),
and closing tags with no matching opening tag are dropped. This can cause surprising output when text merely looks like
a tag:

```python
bbcode.render_html('He said "[I]n the matter of X v Y, X wins".')
# He said &quot;<em>n the matter of X v Y, X wins&quot;.</em>
```

With `strict=True`, unmatched tags are left as plain text instead:

```python
parser = bbcode.Parser(strict=True)
parser.format('He said "[I]n the matter of X v Y, X wins".')
# He said &quot;[I]n the matter of X v Y, X wins&quot;.
```

Tags that never need a closing tag (`standalone`, `newline_closes`, and `same_tag_closes` tags, such as `[hr]` and
`[*]`) are not affected. Individual tags can opt in or out of this behavior with the `require_close`
[tag option](formatters.md#custom-tag-options), regardless of the parser's `strict` setting.


## Customizing the Linker

The linker is a function that gets called to replace URLs with markup. It takes one or two arguments (depending on
whether you set ``linker_takes_context``), and might look like this:

```python
def my_linker(url):
    href = url
    if "://" not in href:
        href = "http://" + href
    return '<a href="%s">%s</a>' % (href, url)


parser = bbcode.Parser(linker=my_linker)
parser.format(
    "www.apple.com"
)  # returns <a href="http://www.apple.com">www.apple.com</a>
```

For an example of a linker that may want the render context, imagine a linker that routes all clicks through a local
URL:

```python
def my_linker(url, context):
    href = url
    if "://" not in href:
        href = "http://" + href
    redir_url = (
        context["request"].build_absolute_url("/redirect/")
        + "?to="
        + urllib.quote(href, safe="/")
    )
    return '<a href="%s">%s</a>' % (redir_url, url)


parser = bbcode.Parser(linker=my_linker, linker_takes_context=True)
parser.format("www.apple.com", request=request)
```
