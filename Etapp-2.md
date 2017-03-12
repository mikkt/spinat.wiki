3.5 Rakenduse ülesseadmine testkeskkonda - [http://spinat.cs.ut.ee/](http://spinat.cs.ut.ee/)  

1.1 Andmete salvestamine andmebaasi - [http://spinat.cs.ut.ee/index.php/Login/registreeru](http://spinat.cs.ut.ee/index.php/Login/registreeru)  
Sisesta formi andmed ja vajuta Registreeru nupule. Kui andmed on õiged, siis redirectitakse kasutaja tagasi avalehele.  

1.8  Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)  
Logi avalehel sisse oma loodud kontoga või kasutades testkontot (usn: test, parool: parool). Õigete andmete korral redirectitakse kasutaja toiduainete lisamise lehele.  

2.9 Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)  
Avalikud lehed on avaleht ja registreerimise leht. Teised lehed on saadaval vaid sisse logitud kasutajale. Testimiseks võib proovida minna nt. [lisa_toiduaine](http://spinat.cs.ut.ee/index.php/pages/lisa_toiduaine) lehele. Enne testimist veendu, et kasutaja on välja logitud logides sisse ja siis vajutades Logi Välja nupule.  

(X)HTML kehtivus - testitud avalikud lehed [http://spinat.cs.ut.ee/](http://spinat.cs.ut.ee/) ja [http://spinat.cs.ut.ee/index.php/Login/registreeru](http://spinat.cs.ut.ee/index.php/Login/registreeru)  
CSS kehtivus - validaator annab erroreid bootstrapi enda faili kohta.