### Automaattestid

### Automaattestidega kaetud funktsionaalsused:
1. Kuulutuste lisamine
2. Lisatud kuulutuste muutmine
3. Kuulutuste sorteerimine
4. Kuulutuse kustutamine
5. Kuulutuse jälgimine (lisamine jälgitavate kuulutuste listi)



Automaattestid on koostatud Firefoxis Selenium IDE pluginaga. Testid asuvad GitHubi kaustas testid -> Ostunurk_Testsuite_Selenium.

Automaattestide käivitamiseks tuleks alla laadida eelnimetatud kaust ning Selenium IDE pluginaga importida selles kaustas olev fail "Test suite.html"

Enne testimist peaks olema avatud Ostunurga esileht ning kasutajaga peab olema välja logitud. Teste sooritatakse ülalnimetatud järjekorras ning eelnevate testide poolt loodud asju võidakse kasutada järgmistes testides. (nt. peale kuulutuse loomist järgmises testis muudetakse seda sama kuulutust jne).

Testide edukaks läbimiseks soovitame kasutada Selenium IDE-s kiirust 1/4.
