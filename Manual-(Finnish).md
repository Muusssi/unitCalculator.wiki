## Käyttöohje ja esimerkkejä
Tämä ohje käsittelee laskimen uusinta versiota 1.7

UnitCalculator on muuten tavallinen funktio laskin, mutta erityisominaisuutenaan se käsittelee laskutoimituksia yksiköiden ja mahdollisesti mittavirheen kanssa. Laskin käsittelee yhteen-, vähennys-, jako- ja kertolaskuja sekä kokonaisluku potensseja. Laskutoimituksissa voi siis käyttää erilaisia suureita sekä yksiköitä ja kykenee huomioimaan laskutoimituksissa kertyvän mittavirheen. Tämän lisäksi laskin tuntee useita erilaisia luonnonvakioita ja funktioita. 
<pre>
(4+3-2*(4.5/-1.5))^2
= 169
-----------------------
15m + 8ft - 0.8km
= -782.5616 m
-----------------------
36km/15min
= 40 m|s
-----------------------
sin(0.5*pi)+ln(e)
= 2
-----------------------
10!
= 3628800
</pre> 

Hydrostaattinen paine 15m syvyydessä (veden tiheys * gravitaatio kiihtyvyys * syvyys):
<pre> 
1000kg|m3 * g * 15m
=147099.75 Pa
</pre> 
Huomaa että yksiköissä eksponentti merkitään perään numerona (pinta-ala <code>m2</code>) ja yksiköissä käytetään yksiselitteisyyden vuoksi <code>|</code>-merkkiä <code>/</code>-merkin sijasta, jottei se sekoittuisi muuten laskutoimituksessa esiintyviin jakomerkkeihin. Esim. kiihtyvyys<code>m|s2</code>.
<code>|</code>-merkin saa PC näppäimistöstä Ctr+Alt+[näppäin Shift- ja Z-näppäinten välissä] ja mac Alt+7


Tuloksia voi tallentaa muuttujiin ja edellisen laskun tulos on muuttujassa <code>ans</code>.
<pre>
matka=15nmi
-- Variable: matka
=27780 m
-----------------------
nopeus=7kn
-- Variable: nopeus
=3.6008 m|s
-----------------------
matka_aika=matka/nopeus
-- Variable: matka_aika
= 7714.952232837147300599866696289713 s
-----------------------
ans:h
= 2.143042286899207583499962971192 h
</pre>
Perus operaatioiden tarkkuus on käytännössä rajaton, mutta jakolaskun tulos pyöristetään sadan desimaalin tarkkuuteen jos tulos ei ole rationaalinen. Tulokset kuitenkin esitetään 30 desimaalin tarkkuudella vaikka sisäisessä laskennassa tarkkuus onkin suurempi.

Laskin tarjoaa perus trigonometriset funktiot, e- ja 10-kantaiset logaritmi funktiot sekä neliö- ja kuutiojuuret.
<pre>
ln(123)
= 4.812184355372417
-----------------------
sin(2)^2 + cos(2)^2
= 1.00000000000000001919461627559265
-----------------------
asin(0.5)
= 0.5235987755982989
-----------------------
cbrt(27)
= 3
-----------------------
sqrt(10)
= 3.1622776601683795
</pre>
Kuten toisesta esimerkistä voi huomata (tarkka tulos on tasan 1) näiden funktioiden tarkkuus ei nykyisessä versiossa vastaa muiden laskutoimitusten tarkkuutta, sillä niiden laskemiseen käytetään liukulukuja desimaalilukujen sijaan. Tämä tulee muuttumaan myöhemmissä vesioissa.

Vakioiden, yksiköiden, muuttujien ja funktioiden tietoja voi tarkastella kirjoittamalla niiden nimi tai lyhenne. Luettelot tunnetuista yksiköistä ja suureista löytyvät [täältä](Suureet ja yksiköt)
<pre>
oz
Unit of mass: oz - ounces
1 oz = 0.0283495 kg
-----------------------
g
Constant: g - normal gravitational acceleration
=9.80665 m|s2
Unit of mass: g - gram
1 g = 0.001 kg
-----------------------
lg
Function: logarithm with base 10 - lg(x)
-----------------------
e
Constant: e - Napier's constant
= 2.71828182845904523536028747135266249775724709369995
</pre>
Jos jokin mielestäsi tärkeä yksikkö tai vakio puuttuu se voidaan helposti lisätä.

### Yksikkö muunnokset
Vastaus annetaan aina suureen perus yksikössä. Yksikkö muunnoksia voi tehdä kahden tyyppisiä.
Tiettyyn yksikköön muuttaminen tapahtuu kirjoittamalla laskun perään <code>:tulosyksikkö</code>
<pre>
1m|s:km|h
= 3.6 km|h
-----------------------
15mi:km
= 24.14016 km
</pre>
Jos taas halutaan esittää tulos kaikissa suureen yksiköissä jätetään tulosyksikkö määrittelemättä.
<pre>
1cup:
Variable: var
= 0.0002365 m3
= 0.2365 l
= 0.001487540199751804074916675734 bbl
= 0.062476686817709670704272084518 gal
= 0.052022704335943927223646155863 gal_uk
= 0.008351932421742569781896259464 cu_ft
= 14.432119001211931853547860323939 cu_in
= 0.000309330304468652283832070136 cu_yd
= 1 cup
= 0.41622668074621612108412530799 pints
= 0.499894314098499260198689494821 pints_us
</pre>
Ajalla on oma erityinen esitysmuoto, joka muodostuu kokonaisista vuosista, päivistä, tunneista, minuuteista ja sekunneista. Se esitetään ensimmäisenä kun tehdään yleismuunnos aika muuttujalle.
<pre>
123456789s:
= 3 years 333 days 21 hours 33 mins 9 s
= 123456789 s
= 2057613.15 min
= 34293.5525 h
= 1428.898020833333333333333333333333 d
= 204.128288690476190476190476190476 wk
= 47.629934027777777777777777777778 mo
= 3.914789098173515981735159817352 a
</pre>

Käytössäsi on myös käteviä aika funktioita. Jos olet syntynyt huhtikuun kolmantena päivänä 1990 voit selvittää ikäsi seuraavasti (jos siis synnyit tismalleen keskiyöllä):
<pre>
now() - date(1990; 4; 3):
= 25 years 152 days 19 hours 0 mins 1.498 s 
= 801601201.498 s
= 13360020.024966666666666666666666666667 min
= 222667.000416111111111111111111111111 h
= 9277.79168400462962962962962962963 d
= 1325.398812000661375661375661375661 wk
= 309.259722800154320987654320987654 mo
= 25.418607353437341451040081177067 a
</pre>

### Mittavirhe
Mittavirhe (measurement error) ei ole oletuksena käytössä, mutta sen voi asettaa käyttöön tai pois 'options' valikosta. Kun mittavirhe on käytössä kaikki desimaaliluvut tulkitaan epätarkoiksi. Tämä tarkoittaa, että 10.0 saa arvon 10, mutta myös virhe arvon ±0.05. Vastaavasti 3.141 tulkitaan 3.141 ±0.0005. Kokonais luvut tulkitaan tarkoiksi.
<pre>
10
= 10
-----------------------
10.0
= 10
±0.05
-----------------------
3.141
= 3.141
±0.0005
-----------------------
10.0 + 3.141
= 13.141
±0.0505
-----------------------
10.0 + 3.141
= 13.141
±0.0505
</pre>
Mittavirhe voidaan määritellä myös itse. Tähän käytetään kysymysmerkkiä. <code>arvo ? virhe</code>
<pre>
1500?15
= 1500
±15
-----------------------
10.0 ? 1.05
= 10
±1.05
-----------------------
3.141?0
= 3.141
</pre>
Arvosta saadaan 'tarkka' jos mitta virheeksi asetetaan 0. Jos mittavirhe ei ollut käytössä ja kysymysmerkkiä käytetään laskutoimituksessa niin mittavirhe otetaan käyttöön automaattisesti. Myös eri luonnon vakioilla on mittavirhe ja funktiotkin huomioivat mitta virheet.
<pre>
sin(1?0.5)
= 0.8414709848078965
±0.3620454462036935
</pre>

Kun virheprosentti (error percentage) esitys on käytössä esittää laskin virheen myös suhteessa arvoon.
<pre>
75.0kg*g
= 735.49875 N
±0.49070775 N Error ≈ 0.06672 %
-----------------------
1000000?1
= 1000000
±1 Error &lt; 0.00005 %
</pre>

Jos virhe on pienempi kuin 1e-50 sitä ei esitetä, vaikkei sen arvo olekaan 'tarkka'.
<pre>
10?0.00000000000000000000000000000000000000000000000001
= 10
</pre>

Virheen esittäminen plus-miinus -muodossa saattaa joskus olla harhaanjohtavaa, sillä se on yksinkertaistettu maksimaalisen virheen määrä. Todellisuudessa virhettä käsitellään lukualueena, jolla on ylä- ja alaraja, jotka saadaan näkyviin asettamalla virhealue (error range) näkyviin.
<pre>
sin(1.5?0.2)
= 0.9974949866040544
Error range = [0.963558185417193, 1]
±0.0339368011868614
</pre>
Plus-miinus esityksestä voi saada sellaisen käsityksen, että arvo voisi olla suurempaa kuin yksi.
<pre>
0.9974949866040544 + 0.0339368011868614
= 1.0314317877909158
</pre>

Kun mittavirhe on käytössä laskuttoimitukset/funktiot, joita ei ole määritelty jossain pisteessä, joka on mahdollisen virheen sisällä, aiheuttavat virheen vaikka tulos olisikin määritelty laskun mukaisessa arvossa.
<pre>
1/(2?2)
Error: Zero is in the range of possible measurement error of the divisor.
Possible divivison by zero.
= 2
Error range = [0, 4]
±2
</pre>

Virheen voi asettaa numerolle tai muuttujalle, mutta ei laskutoimitukselle.
<pre>
a=10
-- Variable: a
= 10
-----------------------
a?1
= 10
±1
-----------------------
(3+3)?1
Error: measurement error can only be declared to numbers or variables.
</pre>

Mikäli muuttujalle tai luvulle asetetaan sekä virhe, että muuttuja tulee virhe asettaa ensiksi.
<pre>
10 ? 2 km
= 10000 m
±2000 m
-----------------------
10km ? 2
Error: Unit should be decleared after measurement error.
</pre>

Myös muuttujaa voi käyttää virheenä.
<pre>
virhe = 15m
-- Variable: virhe
= 15 m
-----------------------
matka = 3.4 km
-- Variable: matka
= 3400 m
±50 m
-----------------------
matka ? virhe
= 3400 m
±15 m
</pre>


## Syntaksi seikkoja
Numeroita tulkitaa melko vapaasti. Sekä ',' että '.' tulkitaan desimaalierottimiksi.
<code>2.7 + 2,7 = 5.4</code>
Lukuja voi syöttää myös eksponentti muodossa: <code>c = 2.99792458E8 m|s</code>
<pre>
Constant: G - gravitational constant
=66.7259E-12 Nm2|kg2
</pre>

Yksiköiden ja muuttujien nimet tulee kirjoittaa yhteen muuten ne tulkitaan eri yksiköiksi. Koska samat merkinnät voivat tarkoittaa sekä muuttujaa että yksikköä, niin eri tilanteissa sama nimi tulkitaan tilanteen mukaan. Esim <code>g</code> tarkoittaa joko grammaa tai normaalia gravitaatio kiihtyvyyttä.
<pre>
1g
Variable: var
=0.001 kg
-----------------------
1*g
=9.80665 m|s2
</pre>

Jos muuttuja on yksikötön voidaan sille asettaa yksikkö.
<pre>
3.6
= 3.6
-----------------------
v = ans km|h
Variable: v
=1 m|s
</pre>






