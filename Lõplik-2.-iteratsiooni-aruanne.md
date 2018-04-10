## 1. Idee
Inimesed on alati tahtnud müüa ja osta kasutatud raamatuid. Meie projekti idee põhineb Ameerika ja Saksamaa populaarsetel nähtustel (“garage sale” ja “Bücherflohmarkt” - raamatukirbuturg). Niisugune raamatukirbuturg on tihti üliõpilaste poolt ise korraldatud ülikoolilinnakul.
## 2. Mis tegelikult on BookMarket? Millist toodet teie grupp arendab?
* BookMarket on tark platvorm, mis võimaldab mugavalt korraldada raamatute ostu ja müüki.
* Teenus on mõeldud lokaalseks kasutuseks Eesti raames.
* Tegemist on reaalsete ehk füüsiliste raamatutega.
* Ostja kohtub müüjaga reaalses elus.
* Samuti raamatute üleandmine toimub ka reaalses elus.
## 3. Kuidas töötab BookMarket? 
* Ostja: 
  * Avab veebisaiti
  * Otsib huvitavaid raamatuid
  * Selleks, et näha müüja kontaktandmeid peab ta ennast registreerima
  * Lepib müüjaga kokku (nt telefoni teel)
* Müüja: 
  * Registreerib ennast veebisaidil
  * Paneb oma raamatu müüki
  * Ootab kontakti ostja poolt 
  * Lepib kokku müügi kohta
  * Pärast müüki märgib raamatu nagu müüdud
## 4. Mis me jõudsime teha 2. iteratsioonile? Mida grupp tegi selle iteratsiooni ajal?
* Oleme täiendatud raamatu lisamise protsessi
  * Realiseeritud piltide üleslaadimine kasutades formData ja MultipartFile.
  * Integreeritud WYSIWYG tekstiredaktor nimega CKEditor.
  * Magic Fill - võimaldab automaatselt täitma enamik lünki kasutades raamatu ISBN koodi
* Paindlik raamatute filtreerimine ja sorteerimine.
* MyAccount (Minu konto)
  * My Watchlist (Minu jälgimisnimekiri)
  * Sales Activity (Müügi aktiivsus)
  * Personal informatsioon (Isiklik info)
* Parandatud navigeerimispaneel
* Lisatud modaalsed aknad kasutades plugini Featherlight
* Autentimine (siin ka Googlei kaudu kasutades OAuthProxy)
* Me hoolime turvalisusest - on lisatud HTTPS tugi
* Veel väga palju väikesi optimeeringuid ja detaile
## 5. Kes mida tegi? Millised olid iga tiimiliikme panused?
* Igor
  * Backend (Spring Boot, Gradle)
  * Andmebaas (MariaDB)
  * VPS-i seadistamine (ka tarkvara paigaldamine - CentOS 7, Lighttpd)
  * Testide kirjutamine (kasutades framework'e JUnit 4, Mockito, PowerMock)
* Vjatšeslav
  * Peamiselt Aureliaga töötamine (ECMAScript Next)
  * Lisaks HTML ja disaini UI täiendamine, usability  (Semantic UI, jQuery)
* Nikolai
  * Peamiselt disain, HTML ja CSS (Semantic UI, jQuery)
  * Lisaks Aurelia
## 6. Mis meil on vaja teha 3. iteratsioonis? Mis veel teha on jäänud?
* Baasfunktsionaalsus meil on juba olemas
* Seepärast, me keskendume juba olemasoleva funktsionaalsuse paranemisele ja täiendamisele:
  * Otsing
  * “My Account” täiendamine
  * Pagination
  * Eesti keel
  * Statistika
  * “My Watchlist” parenemine
  * Responsive design
## 7. Meil on palju konkurente:
* Maailmas:
  * Amazon
  * eBay
* Eestis:
  * Okidoki
  * Kuldnebors
  * Osta.ee
## 8. Aga mis on meie projekti eelis?
* BookMarket on spetsialiseerunud platvorm, mis tegeleb ainult raamatutega
* Me ei müüa kodumasinaid nagu Amazon.
* See võimaldab meile teha meie asi parem, kui konkurentides.
* Killer features:
  * Magic Fill - automaatne lünki täitmine kasutades raamatu ISBN koodi
    * Mitte ainult ingliskeelsed raamatud, aga ka eestikeelsed
    * Meie poolt on arendatud “parser”-i kood, mis otsib allikatel nagu Amazon, Google Books, Rahvaraamat ja Ester.
  * Arenenud filtreerimine raamatute valimisele soovitud linnade järgi, kategooria järgi, raamatu olukorra järgi, keele järgi, kuid ka nende sorteerimine
  * “My Watchlist” realisatsioon, et muuta ostmise protsessi veel mugavamaks.
* Me keskendusime mitte ainult saidi funktsionaalsuse, ja ka sellele, et kasutajaliides oleks kerge kasutada ja intuitiivselt lihtsalt aru saada (usability)
## 9. Mis jäi tegemata 2. iteratsioonis? Taskid, mis tegemata jäid
* Ausalt öeldes, me tegime kõike ja isegi rohkem ja põhjalikum kui planeerisime.
* Nii et, kõik oli tehtud.
## 10. Millised probleemid jäid lahendada 3. iteratsiooniks?
Meie <a href="https://www.dropbox.com/s/m0wslq94pkrdkcf/burndown-2-iteration-final.jpg?dl=0">Burn-Down chart-il</a> on näha et esimene nädal või kaks edasiliikumine oli aeglasem kui näiteks kahel viimasel nädalatel. Tahaks seda parandada, et edasiliikumise kiirus oleks pluss miinus konstantne kogu iteratsiooni ajal.
## 11. Lõplik burndown chart
* <a href="https://www.dropbox.com/s/m0wslq94pkrdkcf/burndown-2-iteration-final.jpg?dl=0">**Lõplik burndown chart**</a>


