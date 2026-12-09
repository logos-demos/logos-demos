# Logos Demos

General tools for publishing physical or digital books.

```sh
bin/book-release vectorize manuscript.pdf print.pdf
bin/book-release ebook manuscript.md book.epub --metadata title='My Book'
```

`book-release` runs on Python 3. The print command uses Ghostscript, qpdf,
and Poppler (`pdfinfo` and `pdffonts`). The ebook command uses Pandoc and
EPUBCheck. Extra ebook arguments are passed to Pandoc.

`etc/fonts` contains the font collection from We the Nameless.
