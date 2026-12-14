# Karácsonyi küldetés – A Mikulás kis segédje

Verzió: **1.0.0**. Önálló, magyar nyelvű HTML/CSS/JavaScript játék. Nem kell telepítés, adatbázis, API-kulcs vagy előfizetés.

## Indítás

A letöltött ZIP-et bontsd ki, majd nyisd meg az `index.html` fájlt. Internet nélkül is működik, ha a fájl helyben van. A böngésző helyi tárhelyének engedélyezése szükséges a haladás mentéséhez.

## GitHub Pages

1. Hozz létre egy új, nyilvános repositoryt, például `karacsonyi-kuldetes` néven.
2. Add file → Upload files. A kibontott csomagból töltsd fel az `index.html`-t a repository gyökérkönyvtárába. A README és a tesztjegyzőkönyv opcionális.
3. Commit changes (javasolt üzenet: `Release v1.0.0 – karácsonyi küldetés`).
4. Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save.
5. A Pages felületén megjelenő címen indítható a játék. Példa: `https://FELHASZNALONEV.github.io/karacsonyi-kuldetes/`.

## Küldetések

1. Listaszoba: 12 szó, helyes/helytelen válogatás.
2. Postahivatal: 10 mondat, mondatvégi írásjelek.
3. Ajándékraktár: 10 g–kg feladat, fokozatos nehezítéssel.
4. Zeneterem: 4 karácsonyi dal kezdősorainak párosítása.
5. Rénszarvasistálló: 9 névtábla, ékezetek pótlása.
6. Mézeskalácsműhely: 6 hozzávaló, 6 téves lehetőség, háromlépéses sütési jelenet.

A játék sorrendben nyitja meg a helyszíneket. A kész küldetések újrajátszhatók gyakorlásként, az eredeti eredmény nem változik. Hibás válasz után korlátlan javítás lehetséges. A pontszám az elsőre helyesen megoldott 51 feladategység alapján számolódik; a receptnél minden következő hozzávalóhely első próbálkozása számít. Az oklevél nyomtatható.

A karakter, a hangbeállítás, a teljesített feladatok és az első próbálkozások eredménye helyi böngészőtárhelyen marad. A játék semmilyen személyes adatot nem kér és nem küld szerverre. Másik készülékre nem szinkronizál. A sütés közbeni részlépés, a még nem ellenőrzött névtábla és a pillanatnyi animáció nem mentődik; a már megoldott feladatok igen.

A hang alapértelmezésben kikapcsolt. A játék rövid szintetizált visszajelző hangokat használ; nincs háttérzene. Az illusztrációk saját, beágyazott SVG-rajzok és néhány feladatikon. A térképen a manó automatikusan a következő helyszínre sétál, majd a Belépés gombbal indul a feladat.

## Frissítés / visszaállítás

Frissítés előtt töltsd le a jelenlegi `index.html`-t biztonsági másolatként. A GitHubon ugyanazon fájl felülírásával frissíthető a játék. Szükség esetén a korábbi fájl visszatölthető, illetve a repository commitelőzményeiből visszaállítható. A v1 mentési kulcs: `karacsonyi-kuldetes-v1`. A játék Újrakezdés gombja megerősítés után törli az eddigi eredményt (az új, üres állapot mentésével).
