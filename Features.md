## Starting ReLaXed

Simply type in a terminal:

```
relaxed my_doc.pug # to write the document using Pug, or
relaxed my_doc.html # to write the document using HTML
```
The output will then be written to ``my_doc.pdf``. You can also provide a custom output path:
```
relaxed my_doc.pug path/to/output.pdf
```

## Special renderings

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
