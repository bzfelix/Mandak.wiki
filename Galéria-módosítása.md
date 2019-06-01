# Belépés az adatbázisba
* Adatbázis kezelő: https://mysql.aspnet.hu/
* Felhasználónév, jelszó: Félixtől lehet elkérni.

# Események
Nyissuk le a `mandak_database` alatt az `events` táblát. Ez a tábla tartalmazza a galériában szereplő események adatait. Beállíthatjuk, hogy egyszerre, egy oldalon hány eseményt szeretnénk látni a szerkesztő felületen.

* `Time`: Az esemény időpontja. A weboldalon csak év-hó-nap jelenik meg, így az óra-perc-... elhanyagolható.
* `Location`: Az esemény helyszíne.
* `Conductor`: A karvezető(k).
* `NumberOfImages`: Képek száma az eseményhez. A program a képek mappájában pontosan ennyi képet fog keresni, így kép hozzáadásakor, illetve törlésekor ezt a számot kell módosítani.
* `PublicId`: Az esemény publikus azonosítója, ezzel lehet rá hivatkozni. Az eseményhez tartozó oldal URL-jének vége. (Pl.  [http://mandak.hu/Gallery/Details/**1992_06_28_Szekszard**](http://mandak.hu/Gallery/Details/1992_06_28_Szekszard).)
* `NumberOfAudios`: Hangfelvételek száma. A program a hangfájlok mappájában pontosan ennyi felvételt fog keresni, így felvétel hozzáadásakor, illetve törlésekor ezt a számot kell módosítani.

## Törlés
Egy eseményt a _Törlés_ gombra kattintva törölhetünk. Ezután már nem fog megjelenni a galériában.

## Új esemény hozzáadása
1. Hozzunk létre egy mappát a fájloknak azz `events` mappában és töltsük fel ide a képeket, hanganyagokat. ([Fájlok feltöltése](https://github.com/bzfelix/Mandak/wiki/K%C3%A9p-%C3%A9s-hanganyag-felt%C3%B6lt%C3%A9se#f%C3%A1jlok-felt%C3%B6lt%C3%A9se))
2. Lépjünk be az adatábis kezelőbe.
3. Válasszuk ki a `mandak_database` adatbázist, majd válasszuk az `SQL` fület.
4. Másoljuk át, és módosítsuk az esemény adataival a [ezt](https://github.com/bzfelix/Mandak/blob/master/DataAccess/SqlScripts/InsertEvents.sql) a szkriptet. **`PublicId`-nak pontosan azt a nevet adjuk, mint a mappának!**
5. Kattintsunk az `Indítás gombra`.

Sikeres esetben három zöld pipa jelenik meg a képenyőn.


# Címek, leírások
Az események címeit, leírásait az `eventtexts` tábla tartalmazza. Ennek szerkezete:
* `Title`: Az esemény címe.
* `Description`: Az esemény leírása. Az esemény oldalán jelenik meg. `NULL` azt jelenit, még nincs megadva.
* `Language`: A leírás nyelve. Magyar: 1, jelenleg csak ezt támogatjuk.
* `EventId`: Az esemény azonosítój az `events` táblában.

## Módosítás
A mezőre duplán kattintva módosíthatjuk annak tartalmát.