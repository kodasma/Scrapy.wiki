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

Ja **_parse_** meetodi sees deklareerime **_items_** muutuja, millele anname väärtuseks **_AmazonItem_** klassi instantsi.

```python
items = AmazonItem()
```

![](http://www.tlu.ee/~kodasma/baka/pildid/a3.PNG)

***

Nüüd liigume lõpuks meie andmete koorimise juurde. Selleks peame _**css selektorite**_ abil deklareerima iga soovitud asja kohta muutuja. Esimeseks võtame pealkirja. Meil on vaja kätte saada pealkirja klass **_html_**'s. Selle jaoks tuleb mängu _**SelectorGadget**_. _**SelectorGadget**_ on **_Chrome_**'i laiendus, mille abil saab lihtsalt kätte **_html_**-i atribuudid **_css_** selektorile sobibval kujul. Laienduse lisamiseks ei ole vaja teha muud, kui trükkida **_Google_**'sse **_"selectorgadget"_**, avada esimene link ja vajutada nupul **_"Lisa Chrome'i"_**.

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

Deklareerime muutuja **_product_name_** ja anname talle väärtuseks **_css_** selektori, mille sulgudes on **_Amazon_**'i lehe all ääres olevast lahtrist kopeeritud rida. Kuna soovime kätte saada selles elemendis olevat teksti, on lõppu lisatud **_::text_**.
Järgmiseks tuleb täpselt sama korrata autori ja kaanepildi lingiga. Tuleb tähele panna, et kuna autori **_GadgetSelector_**'ga saadud reas on mitu klassi, siis peab **_::text_** attribuudi eraldama punktiga ning kirjutama ta eelnevale sulule järgi eraldi selektorina:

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

**PS!** Tehes sellist asja esimest korda võib aga juhtuda, et programm ei saa andmeid kätte.

***

**Sellega seoses järgmine teema:** [User-Agent ja Proxy](https://github.com/kodasma/Scrapy/wiki/User-Agent-ja-Proxy).