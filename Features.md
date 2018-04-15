## Starting ReLaXed

Simply type in a terminal:

```
relaxed my_doc.pug   # to write the document using Pug, or
relaxed my_doc.html  # to write the document using HTML
```
The output will then be written to ``my_doc.pdf``. You can also provide a custom output path:
```
relaxed my_doc.pug path/to/output.pdf
```

## Special renderings

### Markdown

ReLaXed bundles ``markdown-it`` so you can include markdown text in your Pug documents as follows:

```pug
p
  :markdown-it
    This is a markdown paragraph.
    This is a [link](https://en.wikipedia.org)

    - This is a markdown bullet point.
```

You can also write markdown in a separate file and include it in your Pug document as follows:

```pug
include:markdown-it my_source.md
```

### Equations

ReLaXed bundles MathJax, which will automatically convert any LaTeX formula on your page flanked by ``$$``, such as:

```
$$x = {-b \pm \sqrt{b^2-4ac} \over 2a}.$$
```

It is also possible to write inline equations (e.g. inside a title or a paragraph) delimited by ``\\(  \\)``. For instance ``We have \\( a \ne 0 \\)`` translates into a nicely formatted "We have *a = 0*"

### Mermaid flowcharts

### Vegalite plots

## Special page formating

### Page width and Height

### Page Footer and Header

ReLaXed lets you define page headers and footers as follows:

```pug
h1 My document
p some paragraph

template.pageHeader
  p I appear at the top of the page

template.pageFooter
  p I appear at the bottom of the page
```
