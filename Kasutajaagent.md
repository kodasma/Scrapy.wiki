Kui su internetibrauser suundub veebilehele, siis on **_HTTP_** päises temaga kaasas kasutajaagendi (ingl _User-Agent_) väli. Väljal olev sisu sõltub veebibrauserist. Igal brauseril on oma tunnustega **_User-Agent_**. Põhimõtteliselt on User-Agent brauseri viis öelda veebiserverile näiteks 

"Tere, mina olen **_Mozilla Firefox_**, mis jookseb **_Windows 7_**'l" 

või 

"Tere, ma olen **_Safari iPhone_**'i peal".

Veebiserver saab selle info abil anda erinevatele veebibrauseritele ja operatsioonisüsteemidele erinevaid lehti. Näiteks telefonid suunatakse just telefoni jaoks kujundatud lehtedele. Uuendatud ja kaasaaegsemate võimalustega lehed uuematele veebibrauseritele. Uutematele veebibrauseritele uuendatud ja kaasaegsemate võimalustega lehed. Ja näiteks **_Internet Explorer 6_**'le teade "Palun uuenda oma brauserit". Trükkides **_Google_**'i **_"what is my user agent"_**, leiad enda user-agenti:

![](http://www.tlu.ee/~kodasma/baka/pildid/e3.PNG)

***

Nüüd põhjuseni, miks meie kood ei tööta. Nimelt **_Amazon_** seab tihtipeale piiranguid, kes ja kus kohast saab andmeid koorida. Kõige lihtsam viis sellest mööda pääseda, on meie programmis deklareerida meie **_User-Agent_** ja anda talle väärtuseks **_Google_**'i **_User-Agent_**. Kuna **_Amazon_** soovib, et **_Google_**'i otsingusse ilmuks nende lehel olevad tooted, saab **_Google_** pea igale poole ligi. Selle jaoks võtame lahti meie **_settings.py_** faili ja otsime üles koha, kus kommentaaris on juba **_User-Agent_** mainitud.

![](http://www.tlu.ee/~kodasma/baka/pildid/e4.PNG)

Seejärel kirjutame **_Google_**'i otsingusse **_"googlebot user-agent"_** ja avame lingi, mis viib **_developers.whatismybrowser.com_** lehele.

![](http://www.tlu.ee/~kodasma/baka/pildid/e5_1.PNG)

Ja kopeerime sealt esimese lingi.

![](http://www.tlu.ee/~kodasma/baka/pildid/e6.PNG)

Ja paigutame ta meie **_settings.py_** faili sellisel kujul:

```python
USER_AGENT = 'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)'
```

Paneme oma programmi järgmise käsuga uuesti tööle.

```python
scrapy crawl amazon_spider
```

Ja nüüd näeme, et asi töötab nii nagu peab.

![](http://www.tlu.ee/~kodasma/baka/pildid/e2.PNG)

***
**Tervikliku koodiseisu selle peatüki lõpuks leiad siit:** [Koodiseis](https://github.com/kodasma/Scrapy/tree/master/Scrapy%20-%20User-Agent)

**Järgmiseks:** [Koorimine mitmelt lehelt](https://github.com/kodasma/Scrapy/wiki/Koorimine-mitmelt-lehelt)