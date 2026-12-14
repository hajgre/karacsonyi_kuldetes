# Tesztjegyzőkönyv – 1.0.0

Chromium, Playwright, 1200×900 és 390×844 nézet (utóbbi érintéses eszközként konfigurálva). A környezet a fájl- és HTTP-navigációt adminisztrátori szabállyal blokkolta, így a HTML-t a böngészőbe közvetlenül töltöttük be, a helyi tárhely API-t pedig szimuláltuk. A két teljes végigjátszási teszt sikeres állításokkal ért véget, a tesztfolyamat lezárása viszont túllépte az időkeretet.

- Mindkét karakterválasztás és a hat szint sorrendje: sikeres.
- Mind az 51 feladategység helyes megoldása: sikeres.
- Egy szándékosan hibás válasz, majd javítás: sikeres; 50/51 pont, 98%.
- Egérrel húzás a Listaszobában: kezdeti hiba javítva, újrateszt sikeres.
- Zeneterem és recept kattintásos megoldása: sikeres.
- Recept utáni háromlépéses sütés, jutalom, finálé, oklevél: sikeres.
- Mentés visszatöltése szimulált helyi tárhellyel: sikeres.
- Újrajátszás nem írja felül az eredeti pontszámot; újrakezdés megerősítése és megszakítása: sikeres.
- Mobilnézetben nincs vízszintes oldal-túlcsordulás a vizsgált térképen.
- A két végigjátszásban nem jelentkezett JavaScript-futási hiba.

Nem ellenőrzött: éles GitHub Pages-közzététel, valódi böngészőtárhely, fizikai mobilon végzett húzás, Safari/Firefox, hang tényleges lejátszása, nyomtató. A teljes végigjátszások csökkentett mozgás beállítással futottak.
