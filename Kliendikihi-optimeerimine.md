* Optimeerimise vajaduse määramiseks kasutasime [Google PageSpeed](http://developers.google.com/speed/pagespeed/insights/?url=http%3A%2F%2Fendel.mt.ut.ee%2F&tab=desktop).  

## Enne optimeerimist
PageSpeed-i tulemus oli 69 punkti 100-st.

![Avaleht alguses](https://raw.githubusercontent.com/heiti/Endel/master/Optimeerimine_alguses.png)

* Enable compression - seadistasime [.htaccess](https://raw.githubusercontent.com/heiti/Endel/master/Endelviljad/.htaccess) failis andmete tihendamise(DEFLATE).  
* Minify JavaScript and CSS - Kasutasime skriptidele ja CSS failidele viidates minimalistlikke versioone.  
* Optimize images - Eemaldasime GIMP programmiga üleliigsed andmed piltidelt.  
* Eliminate render-blocking JavaScript and CSS in above-the-fold content - Liigutasime javascriptide laadimise lehe lõppu. Vastavalt disainireeglitele on stiilid eraldi failides ja seega ei saa kasutada PageSpeede poolt soovitatud meetodit kirjutada osa CSS koodi HTML dokumenti.  
* Leverage browser caching - Kirjeldasime [cache.appcache](https://raw.githubusercontent.com/heiti/Endel/master/Endelviljad/cache.appcache) failis salvestatavad failid ja määrasime .htaccess failis aegumistähtajad. JS, CSS failidele aegumistähtajaks 1 nädala ja piltidele 1 kuu.  
* Minify HTML - eemaldasime HTML dokumentidest üleliigsed read.  

##Pärast optimeerimist
* PageSpeed-i tulemus oli 97 punkti 100-st.  
![Avaleht lõpus](https://raw.githubusercontent.com/heiti/Endel/master/Optimeerimine_lopp.png)