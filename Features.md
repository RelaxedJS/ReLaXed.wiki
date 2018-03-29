## Starting ReLaXed

Simply use type in a terminal ``relaxed my_doc.pug`` for a Pug file or ``relaxed my_doc.html`` for an HTML document. The output will then be written to ``my_doc.pdf``. To change the output destination to for instance ``output.pdf``, start ReLaXed with

```
relaxed my_doc.pug output.pdf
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
