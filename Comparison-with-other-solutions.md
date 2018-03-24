# How ReLaXed compares with other solutions

## Why yet another PDF document editor ?

Many of us prefer markup languages (Markdown, LaTeX, etc.) to interfaced document editors like Ms Office or Google Docs. This is because markup languages make it easier to quickly write nice-enough documents with consistent style.

However, Markdown is limited to the title/sections/paragraphs structure, and LaTeX has obscure syntax and errors that also make it difficult to go off the beaten tracks.

On the other hand, web technologies have never looked so good.

- Plenty of CSS frameworks will make sure your documents will look clean and modern.
- Javascript frameworks can plot schemas, highlight code, or render math equations the same way LaTeX does.
- Millions of people are now fluent in these technologies, and growing.
- Shorthand languages like Pug and SCSS are finally making it fun to write HTML and CSS.

ReLaXed is an attempt at finding the most confortable way to leverage this for desktop PDF creation.

Below are some more thorough reviews of what you may win, or lose, using ReLaXed instead of another solution. This section is open to contributions.

## Markdown

What is better in Markdown frameworks:

- Widely used and supported (Github, NPM, etc.)
- Very simple and friendly, almost plain text
- Has cool editors and extensions ([example](https://atom.io/packages/markdown-preview-enhanced))

What is better in ReLaXed (which uses the Pug markup language with plugins:

- You can write any kind of layout with boxes, sidebars, etc.
- HTML elements are more fun to write with Pug
- Makes it easier to use (S)CSS and Javascript (some Markdown editors allow that too)
- You can define macros, use conditionals and loops, use computed expressions using Javascript 
- You can write parts in markdown if you want to :)


## LaTeX

What is better in LaTeX:

- Wide-spread in academic and publishing communities
- Optimized typography and layout:
  - Optimized space between letters (makes narrow text look better)
  - Optimized position of floating figures (less good in Chrome)
- Bibliography and citations management

What is better in ReLaXed:

- Much friendlier markup language (Pug) and errors.
- It is much easier to define new layouts Pug and SCSS
- Get styles and assets directly from the web
- Possibly faster (needs data)
