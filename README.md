# Keemei website

Source for <https://keemei.qiime2.org>, which now shows only a notice that Keemei has been retired.

The site is plain HTML served by GitHub Pages from this branch, with no build step (`.nojekyll`).
`index.html` is the notice, styled after the not-found page of the [QIIME 2](https://qiime2.org) documentation, and `404.html` sends any other path to it.
The favicon was created with [Dynamic Drive's FavIcon Generator](http://tools.dynamicdrive.com/favicon/).

Until December 2026 this branch held the Keemei website, built with [Jekyll](https://jekyllrb.com/) and the [SinglePaged](https://github.com/t413/SinglePaged) theme by Tim O'Brien; it is in this branch's history.

Keemei's source code is on the `master` branch of <https://github.com/qiime2/Keemei>.

To view the site locally, run `python -m http.server` in this directory and open <http://localhost:8000>.
