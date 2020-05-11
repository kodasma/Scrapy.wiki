Soovime kokku saada kolme asja - pealkirja, autorit ja kaanepildi linki. Enne, kui hakkame andmeid veebist koorima, loome kooritavate andmete jaoks ajutised konteinerid. Seda teeme me selle jaoks mõeldud _**items.py**_ failis.

![](http://www.tlu.ee/~kodasma/baka/pildid/a1.PNG)

Nüüd lisame _**AmazonItem**_ klassi kõigi kolme asja jaoks rea koodi kommentaaris oleva näite järgi ning eemaldame käsu **_pass_**.

```python
    product_name = scrapy.Field()
    product_author = scrapy.Field()
    product_imagelink = scrapy.Field()
```

Tulemus on selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/w4.PNG)

Liigume meie _**amazon_spider.py**_ faili ja importime _**items.py**_ failist _**AmazonItem**_ klassi.

```python
from ..items import AmazonItem
```

Ja **_parse()_** meetodi sees deklareerime **_items_** objekti, mis on klassi **_AmazonItem_** isend (ingl. k. _instance_).

```python
items = AmazonItem()
```

![](http://www.tlu.ee/~kodasma/baka/pildid/a3.PNG)

***

Nüüd liigume lõpuks meie andmete koorimise juurde. Selleks peame _**CSS**_ selektorite abil deklareerima iga soovitud asja kohta muutuja. Esimeseks võtame pealkirja. Meil on vaja kätte saada pealkirja klass **_HTML_**'s. Kuna _**Amazon**_'s võib ühel _**HTML**_ elemendil olla kasvõi 5 erinevat klassi ja sa ei tea kus neid veel kasutatud on. Käsitsi läbi otsides võtaks see ilmselgelt liiga kaua ja ei saa kindel olla, et midagi kahe silma vahele ei jäänud.

Selle jaoks tuleb mängu _**SelectorGadget**_. _**SelectorGadget**_ on **_Chrome_**'i laiendus, mille abil saab lihtsalt kätte **_HTML_**-i atribuudid **_CSS_** selektorile sobival kujul. Laienduse lisamiseks ei ole vaja teha muud, kui trükkida **_Google_**'sse **_"selectorgadget"_**, avada esimene link ja vajutada nupul **_"Lisa Chrome'i"_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/q8.PNG)

Ning avanenud kinnitusaknal vajutada **_"Add extension"_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/w1.PNG)

Olles meie amazoni [lehel](https://www.amazon.com/b/ref=audible_BHP?ie=UTF8&node=18145289011&pf_rd_m=ATVPDKIKX0DER&pf_rd_s=merchandised-search-leftnav&pf_rd_r=TC0BEZEKWSVNYEFBSX2J&pf_rd_r=TC0BEZEKWSVNYEFBSX2J&pf_rd_t=101&pf_rd_p=d7492e89-3625-45d0-83d7-ecb412133ef1&pf_rd_p=d7492e89-3625-45d0-83d7-ecb412133ef1&pf_rd_i=283155) saame ülevalt paremalt selle aktiveerida.

![](http://www.tlu.ee/~kodasma/baka/pildid/q1.jpg)

Selle **_Chrome_**'i laiendusega saame lehelt valida endale sobiva elemendi ja selle aktiveerida.

![](http://www.tlu.ee/~kodasma/baka/pildid/w5.PNG)

**PANE TÄHELE**, et tihti ühe elemendi peale vajutades aktiveerub ka mõni teine, mida meil vaja ei ole. Sellisel juhul tuleb nende peale uuesti vajutada, et need deaktiveerida, mille tagajärjel, muutub taust punaseks.

![](http://www.tlu.ee/~kodasma/baka/pildid/w6.PNG)

Eesmärgiks on, et lõpuks oleks aktiveeritud (rohelise või kollase taustaga) ainult pealkirjad. Järgmiseks kopeerid all ääres olevast lahtrist saadud rea.

![](http://www.tlu.ee/~kodasma/baka/pildid/w7.PNG)

Meie **_amazon_spider.py_** faili **_parse_** funktsiooni kirjutatav kood peaks välja nägema selline:

```python
 product_name = response.css('.s-access-title::text').extract()
```

Deklareerime muutuja **_product_name_** ja anname talle väärtuseks _**response**_ objekti **_CSS_** selektoriga, mille sulgudes on **_Amazon_**'i lehe all ääres olevast lahtrist kopeeritud rida. Kuna soovime kätte saada selles elemendis olevat teksti, on lõppu lisatud **_::text_**. Viimaks tuleb lõppu andmete eraldamiseks _**extract()**_. Siinkohal ei ole vahet, kas kasutada _**extract()**_ või _**.getall()**_, sest mõlemad teevad täpselt sama asja. Sama lugu _**.extract_first()**_ ja _**.get()**_ puhul - tulemus on täpselt sama, olenemata kumba kasutad. Antud _**.get()**_ variandid on lihtsalt uuemad ja loodetavasti paremini mõistetavad variandid _**.extract()**_'st.

Järgmiseks tuleb täpselt sama korrata autori ja kaanepildi lingiga. Tuleb tähele panna, et kuna autori **_GadgetSelector_**'ga saadud reas on mitu klassi, siis peab **_::text_** pseudo-elemendi eraldama punktiga ning kirjutama ta eelnevale sulule järgi eraldi selektorina:

```python
product_author = response.css('.a-color-secondary .a-text-normal').css('::text').extract()
```

Peale kõigi kohta vastava rea kirjutamist peaks tulemus peaks olema selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/w8.PNG)

Võid näha, et kaanepildi lingi puhul me ei soovi saada mitte teksti **_(::text)_** vaid **_source_** attribuuti **_(::attr(src))_**.

Edasi peame saadava info meie ajutistesse konteineritesse paigutama. Pealkirja paigutamiseks on järgmine koodirida:

```python
items['product_name'] = product_name
```

Korrata sama ka ülejäänutega. Lõpus oleva **_pass_** käskluse võib nüüd ära kustutada, kuna me enam ei soovi, et meie funktsioonist üle astutakse. Selle asemel peame **_yield_** käsklusega tagastama **_items_**'i.

```python
yield items
```

Tulemus on selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/w9.PNG)

***

Et oma progammi käima panna on vaja avada **_terminal_** ja veenduda, et asud **_amazon_**'i kaustas. Järgnevalt vaja anda käsk:
```python
scrapy crawl amazon_spider
```

![](http://www.tlu.ee/~kodasma/baka/pildid/e1_1.PNG)

Kerides terminalis veidi ülespoole peaks pilt olema umbes selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/e2.PNG)

PS! Juhul, kui su programm ei tööta, ära karda. Sellest lähemalt kohe järgnevas peatükis.

***
**Tervikliku koodiseisu selle peatüki lõpuks leiad siit:** [Koodiseis](https://github.com/kodasma/Scrapy/tree/master/Scrapy%20-%20Andmete%20hankimine)

**Järgmiseks:** [Kasutajaagent](https://github.com/kodasma/Scrapy/wiki/Kasutajaagent).