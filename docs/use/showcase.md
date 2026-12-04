# Showcase

This page shows every content element the pyOpenSci theme supports, so you can see how each one looks and copy the syntax into your own docs. Each section notes whether the element has custom pyOpenSci styling yet.

## Headings

Headings use Poppins. Body text uses Nunito Sans. The headings below show the hierarchy from section to sub-section.

### Heading level 3

Body text under a level 3 heading.

#### Heading level 4

Body text under a level 4 heading.

## Text and inline elements

Body text can include **bold**, *italic*, `inline code`, a [link to pyOpenSci](https://www.pyopensci.org), and a cross-reference to the [tables section](#tables). Press {kbd}`Ctrl` + {kbd}`C` to copy.

> This is a blockquote. Use it for quotes from community members or other sources.

```{epigraph}
Good documentation is the front door to your package.

-- pyOpenSci
```

## Lists

A bulleted list:

* Write a README
* Add a license
  * MIT
  * BSD-3
* Add a code of conduct

A numbered list:

1. Create your package
2. Publish it to PyPI
3. Submit it for peer review

## Admonitions

```{note} hi
This is a note.
```

```{warning} hi
This is a warning.
```

```{tip} hi
This is a tip.
```

```{admonition} hi
This is an admonition.
```

```{seealso} hi
This is a seealso.
```

```{important}
This is important.
```

```{hint}
This is a hint.
```

```{attention}
This needs your attention.
```

```{caution}
This is a caution.
```

```{danger}
This is a danger.
```

```{error}
This is an error.
```

```{todo}
This is a todo.
```

## Version notes

```{versionadded} 0.2
This feature was added.
```

```{versionchanged} 0.3
This feature changed.
```

```{deprecated} 0.4
This feature is deprecated.
```

## Code blocks

A basic code block:

```python
def add(a, b):
    """Add two numbers."""
    return a + b
```

A code block with a caption and highlighted lines:

```{code-block} python
:caption: src/mypackage/math.py
:emphasize-lines: 2,3

def add(a, b):
    """Add two numbers."""
    return a + b
```

A code block with line numbers:

```{code-block} bash
:linenos:

python -m pip install hatch
hatch new my-package
hatch build
```

A long line, to check horizontal scrolling:

```python
result = some_function_with_a_long_name(first_argument="value", second_argument="another value", third_argument=[1, 2, 3, 4, 5])
```

## Tables

A `pyos-table` header uses the brand color. The first column below is a stub, so its cells stay a lighter tint.

```{list-table}
:header-rows: 1
:stub-columns: 1
:class: pyos-table
:widths: 28 22 50

* - Package
  - Status
  - What it covers
* - movingpandas
  - Accepted
  - Movement data
* - pyrolite
  - Accepted
  - Geochemistry
* - earthpy
  - Accepted
  - Spatial raster workflows
```

A header-only table, with no stub column:

```{list-table}
:header-rows: 1
:class: pyos-table
:widths: 40 60

* - Role
  - What they do
* - Editor
  - Guides the review
* - Reviewer
  - Tests the package and reads the docs
* - Author
  - Responds to review comments
```

A plain Markdown table still picks up the shared border and padding:

| Font | Used for |
| --- | --- |
| Poppins | Headings |
| Nunito Sans | Body text |

## Images

```{figure} /_static/images/pyopensci-logo-package-guide.png
---
name: pyopensci-logo-package-guide
width: 80%
alt: This is a logo.
---
This is a logo.
```

## Cards

A single card with a header, title and footer:

````{card} Card title
:link: https://www.pyopensci.org/python-package-guide/

```{card-header}
Card header
```

Card body text. The whole card links to the packaging guide.

```{card-footer}
Card footer
```
````

## Card grids

Cards in a grid: one column on mobile, two on tablet, three on desktop.

`````{grid} 1 2 3 3
:gutter: 3

````{grid-item-card} Package guide
:link: https://www.pyopensci.org/python-package-guide/

Learn how to create, document and publish a Python package.
````

````{grid-item-card} Peer review guide
:link: https://www.pyopensci.org/software-peer-review/

Learn how pyOpenSci peer review works.
````

````{grid-item-card} Lessons
:link: https://www.pyopensci.org/lessons/

Step-by-step tutorials for scientific Python.
````
`````

## Tabs

``````{tab-set}

`````{tab-item} pip
Install with pip.
`````

`````{tab-item} conda
Install with conda.
`````

`````{tab-item} hatch
Install with hatch.
`````
``````

## Code tabs

Use `tab-set-code` to show the same step in different tools.

``````{tab-set-code}

```bash
python -m pip install pyos-sphinx-theme
```

```bash
conda install -c conda-forge pyos-sphinx-theme
```
``````

## Dropdowns

````{dropdown} Click to see more
Hidden content goes here. This is useful for optional detail or answers to exercises.
````

````{dropdown} An open dropdown
:open:

This dropdown starts open.
````

## Buttons

```{button-link} https://www.pyopensci.org/python-package-guide/
:color: primary

Primary button
```

```{button-link} https://www.pyopensci.org/software-peer-review/
:color: primary
:outline:

Outlined button
```

## Badges

{bdg-primary}`primary` {bdg-secondary}`secondary` {bdg-success}`accepted` {bdg-info}`info` {bdg-warning}`in review` {bdg-danger}`danger` {bdg-light}`light` {bdg-dark}`dark`

Outlined badges: {bdg-primary-line}`primary` {bdg-success-line}`accepted`

## Icons

Octicons: {octicon}`check-circle` {octicon}`book` {octicon}`mark-github`

Font Awesome: {fas}`circle-check` {fas}`book` {fab}`python`

A `fa-circle-check` checklist, as used in the packaging guide tutorials:

<i class="fa-solid fa-circle-check"></i> Created a basic `README.md` file

<i class="fa-solid fa-circle-check"></i> Added a license

## Lesson blocks

The `lesson-div` class gives each item in a row its own color, in order.

<div>
<div class="lesson-div"><a href="#lesson-blocks">Lesson 1</a></div>
<div class="lesson-div"><a href="#lesson-blocks">Lesson 2</a></div>
<div class="lesson-div"><a href="#lesson-blocks">Lesson 3</a></div>
<div class="lesson-div"><a href="#lesson-blocks">Lesson 4</a></div>
<div class="lesson-div"><a href="#lesson-blocks">Lesson 5</a></div>
<div class="lesson-div"><a href="#lesson-blocks">Lesson 6</a></div>
<div class="lesson-div"><a href="#lesson-blocks">Lesson 7</a></div>
</div>

## Tutorial blocks

<div class="left-div">Left block</div>
<div class="right-div">Right block content sits below the left block.</div>

## Glossary

```{glossary}
PyPI
  The Python Package Index, where most Python packages are published.

Build backend
  The tool that turns your source code into a distribution you can publish.
```

You can link to a glossary term like this: {term}`PyPI`.

## Footnotes

Footnotes appear at the bottom of the page.[^example]

[^example]: This is a footnote.

## Math

```{math}
E = mc^2
```

Inline math: {math}`a^2 + b^2 = c^2`.
