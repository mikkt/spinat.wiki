# Optimeerimine

## Optimieerimise eelsed näitajad
Pildid käivad kasutaja päeva vaate kohta (kuvatakse pärast kasutaja sisse logimist)
### Tavalise värskenduse (F5) korral - 8.5kB, 918ms
![Ennem f5](https://i.gyazo.com/3fc30122746032f437df68e5bdd13e3a.png)

### Täieliku värskenduse (Ctrl+F5) korral - Kõik failid laetakse uuest - 251kB, 1.20s
![Ennem ctrl-f5](https://i.gyazo.com/49b9f89a2bb80b96ec682a503d1cbd97.png)

### Google PageSpeed
![Ennem Google PageSpeed](https://i.gyazo.com/3821d3960f1eae0bedbb82a6f76957d4.png)

## Optimeerimine
### Kasutusele võetud lahendused
* Minify CSS - [Commit](https://github.com/mikkt/spinat/commit/13440f507c798015963a94abe4c9832a2c231b2e)
* Leverage browser caching - [Commit](https://github.com/mikkt/spinat/commit/c5d1824253d54e7c46d1dec2c4dc0fb46e75d5b6)
* Compression - [Commit 1](https://github.com/mikkt/spinat/commit/0cf577943a85876df28b40687e5ca6fbf898c3b4) ja [2](https://github.com/mikkt/spinat/commit/48eb605eaf234f24f0469cd3ef42e9d2bc761692)
* Leverage browser caching - [Commit](https://github.com/mikkt/spinat/commit/c5d1824253d54e7c46d1dec2c4dc0fb46e75d5b6)
* Minify HTML - Kadus ära!

### Kasutusele mitte võetud lahendused
* CSS in above-the-fold content - Soovime, et CSS failid oleksid laetud ennem lehekülje kuvamist, et vältida lehekülje välimuse muutust lehe laadimise ajal.

## Näitajad peale optimeerimist
Pildid käivad sama lehe kohta mille näitajad olid toodud enne optimeerimsit.
### Tavalise värskenduse (F5) korral - 2.4kB, 800ms
![Pärast f5](https://i.gyazo.com/fe4c9d5a0b18cc4f331a4763ccdb6baa.png)

### Täieliku värskenduse (Ctrl+F5) korral - Kõik failid laetakse uuest - 119kB, 839ms
![Pärast ctrl-f5](https://i.gyazo.com/49c557d28529a14680aaa82fb238b180.png)

### Google PageSpeed
![Pärast Google PageSpeed](https://i.gyazo.com/5c86f7ef2c102205fcb890fefdd2e8ce.png)

### Tulemused paranesid 

**F5 korral**
* 8.5kB -> 2.4kB
* 918ms -> 800ms

**Ctrl-F5 korral**
* 251kB -> 119kB
* 1200ms -> 839ms
