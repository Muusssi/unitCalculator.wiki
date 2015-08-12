<h3>Pikaohje ja esimerkkejä</h3>
Tämä ohje käsittelee laskimen uusinta versiota 1.5

UnitCalculator on muuten tavallinen laskin, mutta erityisominaisuutenaan se käsittelee laskutoimituksia yksiköiden kera. Laskin käsittelee yhteen-, vähennys-, jako- ja kertolaskuja sekä kokonaisluku potensseja. Laskutoimituksissa voi siis käyttää erilaisia suureita ja yksiköitä. Tämän lisäksi laskin tuntee useita erilaisia luonnonvakioita. 
<pre>
(4+3-2*(4.5/-1.5))^2
= 169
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

Hydrostaattinen paine 15m syvyydessä:
<pre> 
1000kg|m3 * g * 15m
=147099.75 Pa
</pre> 
<pre> 
1000kg|m3 * g * 15m
=147099.75 Pa
</pre>
Huomaa että yksiköissä eksponentti merkitään perään numerona (pinta-ala <code>m2</code>) ja yksiköissä käytetään yksiselitteisyyden vuoksi <code>|</code>-merkkiä <code>/</code>-merkin sijasta, jottei se sekoittuisi muuten laskutoimituksessa esiintyviin jakomerkkeihin. Esim. kiihtyvyys<code>m|s2</code>
<code>|</code>-merkin saa PC näppäimistöstä Ctr+Alt+[näppäin Shift- ja Z-näppäinten välissä] ja mac Alt+7


Tuloksia voi tallentaa muuttujiin ja edellisen laskun tulos on muuttujassa <code>ans</code>.
<pre>
matka=15nmi
Variable: matka
=27780 m
-----------------------
nopeus=7kn
Variable: nopeus
=3.6008 m|s
-----------------------
matka_aika=matka/nopeus
Variable: matka_aika
= 7714.952232837147300599866696289713 s
-----------------------
matka_aika:h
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
Kuten toisesta esimerkistä voi huomata (tarkka tulos on tasan 1) näiden funktioiden tarkkuus ei nykyisessä versiossa vastaa muiden laskutoimitusten tarkkuutta, sillä niissä käytetään liukulukuja desimaalilukujen sijaan. Tämä tulee muuttumaan myöhemmissä vesioissa.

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

Yksikkö muunnoksia voi tehdä kahden tyyppisiä.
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



<h3>Syntaksi</h3>
Numeroita tulkitaa melko vapaasti. Sekä ',' että '.' tulkitaan desimaalierottimiksi.
<code>2.7 + 2,7 = 5.4</code>
Lukuja voi syöttää myös eksponentti muodossa: <code>c = 2.99792458E8 m|s = 2.99792458e8 m|s</code>
<pre>
Constant: G - gravitational constant
=66.7259E-12 Nm2|kg2
</pre>

Yksiköiden ja muuttujien nimet tulee kirjoittaa yhteen muuten ne tulkitaan eri yksiköiksi.
Koska samat merkinnät voivat tarkoittaa sekä muuttujaa että yksikköä, niin eri tilanteissa sama nimi tulkitaan tilanteen mukaan. Esim <code>g</code> tarkoittaa joko grammaa tai normaalia gravitaatio kiihtyvyyttä.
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






