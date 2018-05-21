# CSS Recipes

### Page breaks

To break a page anywhere, use a div with ``page-break-before:always``:

```
p Some paragraph

div(style="page-break-before:always")

p Some other paragraph
```