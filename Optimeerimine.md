Google pagespeed soovitas järgmiseid lahendusi, et optimeerida veebilehte:
* Eliminate render-blocking JavaScript and CSS in above-the-fold content
* Leverage browser caching
* Enable compression 
* Prioritize visible content
* Minify CSS
* Minify HTML
* Optimize images
* Minify JavaScript

Nendest kasutusele võtsime järgmised:

Eliminate render-blocking JavaScript and CSS in above-the-fold content:
* Home- mobile +16 , desktop +7
* Kategooria- mobile +14 , desktop +4
* Kuulutus- mobile +9, desktop +7
* Kontakt- mobile +19, desktop +6
* Login- mobile +19, desktop +7

Leverage broswer caching:
* Home- mobile +3 , desktop +3
* Kategooria- mobile +3 , desktop +2
* Kuulutus- mobile +12 , desktop +3
* Kontakt- mobile +1 , desktop +1
* Login- mobile +2 , desktop +2

Enable compression:
* Home- mobile +1 , desktop +1
* Kategooria- mobile +2, desktop +2
* Kuulutus- mobile +1 ,desktop +1
* Kontakt- mobile +1 , desktop +1
* Login- mobile +1, desktop +1

Optimize images:
* Kategooria - mobile +2, desktop +3

Minify CSS:
Pagespeedi rating jäi samaks.

Minify JavaScript:
Pagespeedi rating jäi samaks. Selle lahenduse võtsime kasutusele osaliselt, paari javascripti failiga, millega arendus on pooleli jätsime algsele kujule.

Kasutusele ei võtnud:
* Minify html, sest samuti on arendus pooleli paljudel lehtedel ning minifitud versioon ei anna palju juurde.
* Prioritze visible content  error tuli ainult lehtedel, kus ajaxiga laeti kuulutusi. Kuna oleks pidanud struktuuri väga palju muutma siis otsustasime seda mitte teha.
* Optimize images teatud lehtedel - Kuna meie kasutajad saavad lingiga panna pilte siis me ei saa neid optimiseerida.
