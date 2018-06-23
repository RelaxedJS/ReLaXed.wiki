When installing ReLaXed with ``npm install -g relaxed``, a few other commands are provided besides ``relaxed``:

- ``pretty-pdf-tumbnails`` Creates a slick-looking thumbnail of a PDF's front page (with a shadow and all) to showcase the PDF on a web page. Here is an example of thumnail:

<p align='center'>
<img  width='400px' src= "https://raw.githubusercontent.com/Edinburgh-Genome-Foundry/egf-shared-documents/master/slideshows/eastbio_dundee_2018/talk_screenshot.jpeg" /></p>

- ``pdf2gif`` transforms a PDF into a simple GIF (where each page is shown for a few seconds), which is useful to showcase a PDF (in particular a slideshow) online, on slack, per email, etc. For instance [this ReLaXed PDF slideshow](https://github.com/Edinburgh-Genome-Foundry/egf-shared-documents/blob/master/slideshows/bbsrc_skills_school_2018/sample.pdf) gets converted into this GIF:

<p align='center'><kbd><img width='400px' style="border: 2px solid black;" src="https://i.imgur.com/B7Cl2Ll.gif" /></kbd></p>

## Why do these come bundled with ReLaXed ?

These nice little command-line tools are admittedly quite outside of ReLaXed's scope.

The thinking is that, by providing ReLaXed users with tools to make their PDF look good online, other people will ask *"hey, that's neat, what did you do that PDF with"*, to which the user may answer *"with ReLaXed, it's awesome, and it will get even better in the future, you should check it out !"*

And that's how ReLaXed will strive in the crowded, competitive jungle of documents editor.

## Dependencies

These commands require to have ImageMagick and ghostscript installed on your computer. On Ubuntu, for instance, dependencies can be installed with:
```
sudo apt-get install imagemagick ghostscript poppler-utils
```
There is no warranty that they may work on every system, unfortunately, any help with expanding cross-platform compatibility is welcome :)

## Usage

This section is still to be written. In the mean time, you can type ``pretty-pdf-tumbnails -h`` or ``pdf2gif -h`` in a terminal to get help and options.
