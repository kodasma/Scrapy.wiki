**_IP_** aadress on põhimõtteliselt sinu arvuti aadress. Iga kord kui mõnele veebilehele suundud, ütled automaatselt neile oma **_IP_** aadressi. Nüüd **_Proxy_** tähendab põhimõtteliselt enda **_IP_** aadressi varjamist ja selle asemel kellegi teise oma kasutamist. Täpsustuseks siiski, kui me hakkame **_Proxy_**'na teisi **_IP_** aadresse kasutama, siis need ei ole reaalselt kellegi teise arvuti aadressid. Tegemist on välja mõeldud aadressidega. Plaan ei ole siin tegeleda identiteedi vargusega.

Nüüd teine variant kuidas oma programm tööle saada ja kooritava veebilehe poolt sätestatud piirangutest mööda pääseda ongi kasutades **_Proxy_**'t. Seda sellepärast, et need piirangud on samuti **_IP_** põhised. Seega vaatame, kuidas lisada enda programmile üht tööriista nimega **_scrapy-proxy-pool_**, mis otsib iga kord meie ämbliku käivitamisel pikast nimekirjast uue **_IP_** aadressi, millega saab antud lehele ligi ja sealt andmeid koorida.

Selle jaoks avame **_PyCharm_**'s:

**_File -> Settings -> Project: Scrapy -> Project Interpreter_**

Ja üleval paremal nurgas vajutame _**+**_ märgile.

![](http://www.tlu.ee/~kodasma/baka/pildid/e8.PNG)

Trükime sisse **_scrapy-proxy-pool_** ja vajutame all ääres olevale **_'Install package'_** nupule.

![](http://www.tlu.ee/~kodasma/baka/pildid/e9.PNG)

Nüüd on meil vaja **_scrapy-proxy-pool_**'i õpetavalt **_Github_**'i lehelt kopeerida kaks asja meie **_settings.py_** faili. Asukoht ei mängi reaalsuses rolli. Viisakusest koodi ülesehituse vastu paigutaksin number ühe **_ROBOTSTXT_OBEY = True_** alla ja number kahe kohta, kus kommentaaris on **_DOWNLOADER MIDDLEWARES_** juba mainitud.

Number 1:

```python
PROXY_POOL_ENABLED = True
```

Number 2:

```python
DOWNLOADER_MIDDLEWARES = {
    # ...
    'scrapy_proxy_pool.middlewares.ProxyPoolMiddleware': 610,
    'scrapy_proxy_pool.middlewares.BanDetectionMiddleware': 620,
    # ...
}
```

Kuna **_User-Agent_**'t me praegu ei kasuta, siis selle rea kommenteerime **_settings.py_** failis välja.

![](http://www.tlu.ee/~kodasma/baka/pildid/r1.PNG)

Nüüd avame terminali ja käivitame meie ämbliku.

![](http://www.tlu.ee/~kodasma/baka/pildid/r2.PNG)

Koorimisprotsess võtab **_Proxy_** kasutamise puhul veidi kauem ja võib juhtuda, et mõnikord ei õnnestu andmeid kätte saada. Selle jaoks ei muud, kui käivitada meie programm uuesti. 

Ma arvan, enamusele tundub, et 