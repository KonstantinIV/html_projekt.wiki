Welcome to the html_projekt wiki!
# [http://kodu.ut.ee/~maier/pealeht.html](http://kodu.ut.ee/~maier/pealeht.html)
## Mida veebileht tutvustab või mis on selle lehe eesmärk?
Lehe eesmärk on tutvustada programmeerimise aines loodud projekti/tööriist, selle tööd ja selle tegijaid.



## Kes on tiimiliikmed?
Konstantin Maier, 
Hain Luud



## Milline on tiimisisene tööjaotus?
Töö jagada osadeks vastavalt tavalise veebilehe osade järgi:
1. Heading(navigatsiooni riba jne.)
2. Content ehk sisu
3. Footer(Lehe alumine osa, tavaliselt tutvustab korduvat või lisa infot)

Kogunisti koosneb kolmest lehest:
1. Vaheleht1
     Tutvustab inimesi, kes töötasid projekti kallal.
2. Pealeht
     Näitab, mis on projekti põhimõte. Kuidas see tööriist aitab teistel oma tööd paremini teha.
3. Vaheleth2
     Näitab projekti tööd.


## Millised raskused esinesid? Mida õppisite?
Konstantin : ![](https://media.giphy.com/media/yYSSBtDgbbRzq/giphy.gif)

Hain: Sama mis temal. Lisaks on olnud probleeme ja palju segadust Git-iga 
![](https://imgs.xkcd.com/comics/git.png)

## Millised raskused esinesid? Mida õppisite? VOL2 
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
2. Tuletasin meelde veits linuxi kasutamist

Hain:
1. Linux OP süsteemide install
2. Linuxitele Pythoni kõrgema versiooni paigaldamine, kui see OP süsteem algupärast toetab.
3. Praktika Terminali ja PuTTY kasutuses
3. Pythoni koodi convertimine nii .exe kui ka .bin failiks. 
4. Algupärane HTML ja CSS



 
