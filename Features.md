# ReLaXed features

ReLaXed implements a few additional features to make documents editing easier.

## Starting ReLaXed
Simply use
```
relaxed my_document.pug
```
There is no additional option at the moment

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

## Special renderings
