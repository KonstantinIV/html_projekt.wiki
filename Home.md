Welcome to the html_projekt wiki!
# [http://kodu.ut.ee/~maier/pealeht.html](http://kodu.ut.ee/~maier/pealeht.html)
## Mida veebileht tutvustab või mis on selle lehe eesmärk?
Lehe eesmärk on tutvustada programmeerimise aines loodud projekti/tööriist, selle tööd ja selle tegijaid.

## Kuidas demo töötab?
Sisestades oma Moodle kasutajanime ja parooli veebilehe form field-i ja vajutades "Login" teeb JavaScript Ajax POST request-i ning edastab väärtused PHP scriptile, mis käivitab serveril Pythonis kirjutatud executable-i. See loob Moodles olevate kasutaja hinnete põhjal graafiku .png formaadis. Kui Ajax-i request sai edukalt täidetud, siis väljastab javascript vastloodud graafiku veebilehel.
Pythonis kirjutatud programm pärineb (siit)[https://github.com/HainLuud/MoodleHinnetePlot].

## Kes on tiimiliikmed?
Konstantin Maier, 
Hain Luud

## Millised raskused esinesid? Mida õppisite?
Konstantin : ![](https://media.giphy.com/media/yYSSBtDgbbRzq/giphy.gif)

Hain: Sama  mis Konstantinil. Lisaks veel:
 
![](https://imgs.xkcd.com/comics/git.png)

lõputu peavalu koduse LAMP serveri koos vajaliku tarjvaraga üles seadmisega, Port-Forwarding paika panemisega, Javascripti värskendamisega, et see viitaks uuele loodud failile. 

## Millised raskused esinesid? Mida õppisite? (esialgse projekti jooksul, kuni 7 detsember 2018) 
🌈 Probleem: 
Integreerida püütoni projekt(Üldine teema: WEBSCRAPING, Põhimõte: Võtab moodle hinnete andmed ja näitab matplotlib graafikuna)

🌈 Lahendus: 
Luua püütoni projektis EXE tüüpi fail, mida oleks võimalik käivitada kooliserveri süsteemis.

🌈 Tõrked, probleemid, raskused:

1 loodud fail .exe lõpuga ei saa käivitada, sest tegu on linux süsteemiga ----lahendus-----> luua bin fail

2 loodud bin fail ei saa käivitada, sest fail oli loodud 64 bit süsteemis aga kooliserver on 32 bit süsteem. Ehk 64 bit faile ei saa käivitada 32 bit süsteemis ----lahendus-----> Luua 32 bit fail

3. loodud 32 bit bin fail ei saa käivitada, kuna kooliserveril on vana GLIBC teek madala versiooniga  
----Lahendus---> Luua 32 bit fail linux süsteemis, kus on GLIBC versioon 2.13

4 Loodud fail on nüüd võimalik käivitada enda kasutjanime all kooliserveris, mis loob siis vastava graafiku png failina. Kuid faili ei saa käivitada PHP skripti kaudu, kuna siis käivitatakse loodud 32 bit bin fail APACHE kasutajana, millel puuduvad õigused seoses failide loomisega kasutaja kaustas. Ehk apache kasutajal on keelatud luua faile näiteks maier kasutaja kaustas.
----Lahendus---> Kahjuks hit rockbottom, tavaline kooliserveri kasutjal ei ole õigusi anda faili õigusi teistele kasutajatele. Apache kasutajal on samuti õigused paika pandud, mis saab siis ainult muuta root/admin. Ühe TÜ sys adminiga rääkimine ei andnud ka soovitud lahendust.

´====*Cries in defeat*====

🌈 Saadud wisdom:

Konstantin:
1. Mida peaks tegema enne exe failide loomist linux masinate jaoks
2. Tuletasin meelde linuxi kasutamist

Hain:
1. Linux OP süsteemidel install
2. Praktika Terminali ja PuTTY kasutuses
3. Pythoni koodi convertimine nii .exe kui ka .bin failiks. 
4. Kogemused HTML-i, CSS-i, PHP-i, JavaScript-i ja Pythoniga
5. Koduse LAMP serveri paigaldamine
6. Port Forwarding
7. Git kasutamine



 
