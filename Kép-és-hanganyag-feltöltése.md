# FTP szerver elérése
* https://saas.aspnet.hu/
* Ha a fenti nem működik, megpróbálhatjuk a következő linket is: [http://www.txftp.com/](http://www.txftp.com/). Itt viszont napi limit van. FTP server address: `5.189.144.115`
* Felhasználónevet és jelszót Félix és Pisti tudják.

# Fájlok feltöltése

## Kép feltöltése

**Fontos!** A képek jpg kiterjesztésben (kis betűvel írva), sorszámozva kerüljenek a mappába. A borítókép az `1.jpg` lesz. Ha nincs első kép, akkor a `bg-img/galleryDetails.jpg` lesz beállítva borítóképnek.

1. File manager
2. mandak.hu/wwwroot/wwwroot/img/bg-img/events/<esemény azonosítója>
3. Upload (Lehetőségünk van több fájlt egyszerre feltölteni, ha előtte zip-be csomagoljuk. Feltöltés után az Unzip-re kattintva tudjuk kicsomagolni.) Ha van már ilyen nevű fájl, akkor az felülíródik feltöltéskor.
4. Ha a képek száma változik, [állítsuk be a `NumberOfImages` mezőt az adatbázisban](https://github.com/bzfelix/Mandak/wiki/Gal%C3%A9ria-m%C3%B3dos%C3%ADt%C3%A1sa).

## Hangfelvétel feltöltése

**Fontos!** A hanganyagok mp3 kiterjesztésben (kis betűvel írva), sorszámozva kerüljenek a mappába.

1. File manager
2. mandak.hu/wwwroot/wwwroot/audio/<esemény azonosítója>
3. Upload (Lehetőségünk van több fájlt egyszerre feltölteni, ha előtte zip-be csomagoljuk. Feltöltés után az Unzip-re kattintva tudjuk kicsomagolni.) Ha van már ilyen nevű fájl, akkor az felülíródik feltöltéskor.
4. Ha a felvételek száma változik, [állítsuk be a `NumberOfAudios` mezőt az adatbázisban](https://github.com/bzfelix/Mandak/wiki/Gal%C3%A9ria-m%C3%B3dos%C3%ADt%C3%A1sa).

## Videó feltöltése
Lásd [itt](https://github.com/bzfelix/Mandak/wiki/Gal%C3%A9ria-m%C3%B3dos%C3%ADt%C3%A1sa#vide%C3%B3-felt%C3%B6lt%C3%A9se).
