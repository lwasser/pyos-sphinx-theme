# Use this theme

To use this theme in a repository, follow these steps:

To install the theme, run:

```bash
pip install pyos-sphinx-theme
```

Then, in your `conf.py`, add:

```python
html_theme = "pyos_sphinx_theme"
```

This will build the theme in directory `docs/_build/html`. You can then
open `docs/_build/html/index.html` to see the theme in action.

## Page layout and toctrees

Every page has a two-part header that stays at the top of the screen
as you scroll on desktop:

- **Purple bar:** the pyOpenSci logo and site menu, the same as on
  [pyopensci.org](https://www.pyopensci.org). The logo links to the main
  pyOpenSci website.
- **White bar:** your guide's name and its main sections. This is how
  readers move around your guide.

On small screens, the white bar is hidden and its sections appear in the
menu drawer instead.

### Name your guide

Set `pyos_docs_label` to show your guide's name at the start of the
white bar. It links to your guide's home page, so readers always have
a way back. Write it in sentence case; the theme shows it in capital
letters.

```python
html_theme_options = {
    "pyos_docs_label": "Packaging guide",
}
```

If you don't set a label, the white bar starts with a "Home" link
instead. You can rename that link with `pyos_docs_home_label`.

### Your toctree sets the sections

A [toctree](https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html#directive-toctree)
is the Sphinx directive that lists the pages in your docs and their
order. The theme builds the white bar from the toctree on your home page
(`index.md`): each page listed there becomes a section link.

````md
```{toctree}
:hidden:

tutorials/index
how-to/index
reference/index
```
````

Use `:hidden:` if you don't want the list to also show up as links in the
body of your home page. Any pages your section pages list in their own
toctrees show up in the left sidebar when a reader is in that section.

### Too many sections? Use the "More" menu

The white bar shows your first four sections. Any others go into a
"More" dropdown at the end of the bar, so the bar stays on one line.
You can change both the number and the menu's text:

```python
html_theme_options = {
    "header_links_before_dropdown": 5,
    "header_dropdown_text": "More",
}
```

Keep the bar to one line: if your section links wrap onto a second line,
the sidebar can slide slightly under the header as you scroll. Short
section titles help.

```{toctree}
:maxdepth: 1
:hidden: true

use/showcase
```
