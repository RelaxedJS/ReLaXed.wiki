**relaxed v0.1.4**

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

To simply build the document once (instead of having ReLaXed react to file changes), use the following command:

```
relaxed mydocument.pug --build-once
```

To have ReLaXed also react to changes in other folders:

``` 
relaxed mydocument.pug --watch path1 path2
```

You can also choose where the temporary HTML file (ending with ``.htm``) will be rendered:

```
relaxed mydocument.pug --temp /tmp/temp.html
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

ReLaXed bundles MathJax. To activate it, place the following line at the top of your master document:

```
// -relaxed-mathjax-everywhere
```

It will automatically convert any LaTeX formula on your page flanked by ``$$``, such as:

```
$$x = {-b \pm \sqrt{b^2-4ac} \over 2a}.$$
```

It is also possible to write inline equations (e.g. inside a title or a paragraph) delimited by ``\\(  \\)``. For instance ``We have \\( a \ne 0 \\)`` translates into a nicely formatted "We have *a ≠ 0*"

Note that MathJax can significantly increase rendering times for large documents.

### CSV Table

Place a CSV file ``mydata.table.csv`` in your project directory, with the extension either ``.table.csv`` (for tables with no header) or ``htable.csv`` (with header). Every time this file will be changed, ReLaXed will translate it into ``mydata.pug``, which contains the Pug code for the inner of a HTML table (i.e. tags ``thead``, ``tbody``, ``tr``, ``th``, but not the encompassing ``table`` tag).

You can then modify ``mydata.pug`` but keep in mind that it will be overwritten every time ``mydata.table.csv`` is modified. To insert the table data in your document, use ``import``:

```pug
table
  import mydata.pug
```

In the code above, you can add some classes to the ``table`` tag to style your table.

### Mermaid flowcharts

[Mermaid](https://mermaidjs.github.io/) allows the generation of flowcharts. In the directory of your project create a file with a ``.mermaid`` extension, e.g. ``my_flowchart.mermaid``, with the following content

```
graph LR
  Anna --> Bob
  Bob --> Camelia
  Anna --> Camelia
  Bob -->|by phone| David 
```

Everytime the file ``my_flowchart.mermaid`` is modified, the file ``my_flowchart.svg`` is re-rendered (which, in turn, triggers the re-rendering of the full PDF document that this chart is part of).


[Example of flowchart definition with ReLaXed and Mermaid](https://github.com/RelaxedJS/ReLaXed-examples/blob/master/examples/report/diagrams/diagram.mermaid)

### Flowchart.js plots

[Flowchart](https://flowchart.js.org/) is another library that generates less generic but more elegantly straight the generation of flowcharts. In the directory of your project create a file with a ``.flowchart`` extension, e.g. ``my_process.flowchart``, with the following extension
```
st=>start: Start:>http://www.google.com[blank]
e=>end: End:>http://www.google.com
op1=>operation: My Operation
op2=>operation: Stuff
sub1=>subroutine: My Subroutine
cond=>condition: Yes or No?:>http://www.google.com
c2=>condition: Good idea
io=>inputoutput: catch something...

st->op1(right)->cond
cond(yes, right)->c2
cond(no)->sub1(left)->op1
c2(yes)->io->e
c2(no)->op2->e
```

Optionally, this file can be accompanied by a configuration file ``my_process.flowchart.json`` containing some rendering parameters (as allowed by the Flowchart.js library):

```javascript
{
  "font-size": 12,
  "line-length": 30,
  "arrow-end": "classic-wide-long",
  "font-family": "Oswald",
  "text-margin": 5,
}
```

If all your flowcharts have the same default configuration, you can also place a default file named ``flowchart.default.json`` in the same folder as your flowchart definitions.

[Example of flowchart definition with ReLaXed and Flowchart.js]().

### Vegalite plots

[Vegalite](https://vega.github.io/vega-lite/) allows the generation of plots. In the directory of your project create a file with a ``.vegalite`` extension, e.g. ``my_plot.vegalite``, with the following content:

```javascript
{
  "$schema": "https://vega.github.io/schema/vega-lite/v2.0.json",
  "data": {
    "values": [
      {"a": "A","b": 28}, {"a": "B","b": 55}, {"a": "C","b": 43},
      {"a": "D","b": 91}, {"a": "E","b": 81}, {"a": "F","b": 53},
      {"a": "G","b": 19}, {"a": "H","b": 87}, {"a": "I","b": 52},
      {"a": "J","b": 19}, {"a": "K","b": 87}, {"a": "L","b": 52},
      {"a": "M","b": 19}, {"a": "N","b": 87}, {"a": "O","b": 52}
    ]
   },
  "mark": "bar",
  "encoding": {
    "x": {"field": "a", "type": "ordinal"},
    "y": {"field": "b", "type": "quantitative"},
    "color": {"value": "#b4588c"}
  }
}
```

Everytime the file ``my_plot.vegalite`` is modified, the file ``my_plot.svg`` is re-rendered (which, in turn, triggers the re-rendering of the full PDF document that this chart is part of).

[Example of plot definition with ReLaXed and Vegalite](https://github.com/RelaxedJS/ReLaXed-examples/blob/master/examples/report/diagrams/plot.vegalite.json)

### Charts.js plots

(coming soon)

## Special page formating

### Page width and Height

In Chromium, which is used by ReLaXed to print the PDF, there is a different between the page size, specified by the CSS ``@page {}`` directive, which defines the size of the printed page, and the "paper size" which is specified during the javascript call to print the page, and refers to the size of the paper on which the page is printed.

The paper size can be indicated to ReLaXed from the (S)CSS code via the ``-relaxed-page-width`` and ``-relaxed-page-height`` parameters. When your paper size and page size are equal (which would normally be the case), your page definition will look like this: 

```scss
$page_width: 4in;
$page_height: 7in;

@page {
  size: $page_width $page_height;
  -relaxed-page-width: $page_width;
  -relaxed-page-height: $page_height;
  margin: 15mm 10mm 15mm 10mm;
}
```

### Page Footer and Header

**Warning:** This gives the syntax for version >0.1.4.

ReLaXed lets you define page headers and footers as follows:

```pug
h1 My document
p some paragraph

template#page-header
  p I appear at the top of the page

template#page-footer
  p I appear at the bottom of the page
```

For faster rendering, keep these templates at the very end of your document.

