## 1. Millega tegu?
* BookMarket on tark platvorm, mis võimaldab mugavalt korraldada raamatute ostu ja müüki.
* Teenus on mõeldud lokaalseks kasutuseks Eesti raames.
* Tegemist on reaalsete ehk füüsiliste raamatutega.
* Ostja kohtub müüjaga reaalses elus.
* Samuti raamatute üleandmine toimub ka reaalses elus.

## 2. Kust tuli selline idee?
* Inimesed on alati tahtnud müüa ja osta kasutatud raamatuid. 
* Meie projekti idee põhineb Ameerika ja Saksamaa populaarsetel nähtustel (“_garage sale_” ja “_Bücherflohmarkt_” - raamatukirbuturg). 
* Niisugune raamatukirbuturg on tihti üliõpilaste poolt ise korraldatud ülikoolilinnakul.

## 3. Kuidas konkreetselt töötab BookMarket?
**Ostja:**

* Avab veebisaiti
* Otsib huvitavaid raamatuid
* Selleks, et näha müüja kontaktandmeid peab ta ennast registreerima
* Lepib müüjaga kokku (nt telefoni teel)

**Müüja:**

* Registreerib ennast veebisaidil
* Paneb oma raamatu müüki
* Ootab kontakti ostja poolt
* Lepib kokku müügi kohta
* Pärast müüki märgib raamatu nagu müüdud

## 4. Kellele on BookMarket suunatud?
Põhimõtteliselt kõigile inimestele, kellele meeldib raamatuid lugeda ja kasutatud või uued raamatud interneti kaudu odavalt osta või mugavalt müüja. Üks fookusgrupp oleks näiteks tudengid, kellele on tihti vaja mingi raamat lugeda, mis raamatukogus ei ole ja kellel raha ressurss on piiratud.

## 5. Funktionaalsus
* Raamatute lisamine müügiks
* Realiseeritud piltide üleslaadimine kasutades formData ja MultipartFile.
* Integreeritud WYSIWYG tekstiredaktor nimega CKEditor.
* Magic Fill - võimaldab automaatselt täitma enamik lünki kasutades raamatu ISBN koodi
* Paindlik raamatute filtreerimine ja sorteerimine ja otsing.
* Minu konto
* Minu jälgimisnimekiri
* Müügi aktiivsus
* Isiklik info ja võimalus seda muuda
* Lisatud modaalsed aknad kasutades plugini Featherlight
* Autentimine (siin ka Googlei kaudu kasutades OAuthProxy)
* Pagination (lehekülgedeks jagamine)
* Statistika
* Google kaardi integreerimine
ja veel väga palju erinevaid asju

## 6. Meil on palju konkurente:
**Maailmas:**

* Amazon
* eBay

**Eestis:**

* Okidoki
* Kuldnebors
* Osta.ee

## 7. Aga mis on meie projekti eelis?
BookMarket on spetsialiseerunud platvorm, mis tegeleb _ainult _raamatutega
Me ei müüa kodumasinaid nagu Amazon.
See võimaldab meile teha meie asi parem, kui konkurentides.

Meie nö "Killer features":

1. **Magic Fill** - automaatne lünki täitmine kasutades raamatu ISBN koodi
Mitte ainult ingliskeelsed raamatud, aga **ka eestikeelsed**!
Meie poolt on arendatud “parser”-i kood, mis otsib allikatel nagu Amazon, Google Books, Rahvaraamat ja Ester.
2. **Paindlikud sorteerimise, filtreerimise ja otsingu võimalused**
3. **“Minu jälgimisnimekiri”**, et muuta ostmise ja müümise protsessi veel mugavamaks ja kiiremamaks.

Me keskendusime mitte ainult saidi funktsionaalsuse, ja ka sellele, et kasutajaliides oleks kerge kasutada ja intuitiivselt lihtsalt aru saada (usability)