[JMeter jõudlustest](https://github.com/heiti/Endel/blob/master/J%C3%B5udlus/Endeltest.jmx)  
[Tulemuste puu](https://github.com/heiti/Endel/blob/master/J%C3%B5udlus/Kokkuv%C3%B5te.jpg)  

Pikema mõtlemiseta otsustasime koostada jõudlustestid selliselt, et need käsitleksid ka rohkemat, kui ainult rakenduses ringiliikumist. Meie jõudlustestid käsitlevad ka toote ostmist, ning tuleb märkida, et pärast mõningaid muudatusi ning korrektuure olid tulemused päris positiivsed. 

Testimiseks lisasime ühe näidistoote ning panime piisavalt suure koguse, et saaks teste jooksutada oma paartuhat korda. Kõik toimib nagu õlitatult. Ühtegi probleemi ei tekkinud, kõik kasutajad said oma ostud sooritatud.
* Prioriteediks tõstsime oma CSS ja JavaScript failide optimiseerimise, ehk meil on need hetkel liiga mitmeks jaotatud. Ja samuti praegu mõningatel lehtedel laeb osasi javascript faile, mida seal üldse ei kasutata. Nende ümbertõstmine on üpris suur töö, ning selle teeme järgmiseks etapiks ära, kuna üldiselt käib meie lehel pidev töö ning see tekitaks paraja segaduse.  
* Nähtavasti on kõige aegavõtvamad protsessid meie lehel _/product/pay_ ning _login_validation_. Need on otsesed andmebaasiga suhtlevad funktsioonid ning seetõttu võtavadki kõige rohkem resursse.


Üldiselt jõudsime järeldusele, et JMeteri kasutamine polegi nii raske, kui alguses tundus ning kindlasti kasutame seda ka pärast lehe käima panemist. See toob päris edukalt head ja vead rakenduses välja. 