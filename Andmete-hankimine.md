Soovime kokku saada nelja asja - pealkirja, autorit, hinda ja kaanepildi linki. Enne, kui hakkame andmeid veebist koorima, loome kooritavate andmete jaoks ajutised konteinerid. Seda teeme me selle jaoks mõeldud _**items.py**_ failis.

![](http://www.tlu.ee/~kodasma/baka/pildid/a1.PNG)

Nüüd lisame _**AmazonItem**_ klassi kõigi nelja asja jaoks rea koodi kommentaaris oleva näite järgi ning eemaldame käsu **_pass_**.

```python
    product_name = scrapy.Field()
    product_author = scrapy.Field()
    product_price = scrapy.Field()
    product_imagelink = scrapy.Field()
```

Tulemus on selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/w2.PNG)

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

Olles meie amazoni [lehel](https://www.amazon.com/s?bbn=283155&rh=n%3A283155%2Cp_n_publication_date%3A1250226011&dc&fst=as%3Aoff&qid=1586179883&rnid=1250225011&ref=lp_283155_nr_p_n_publication_date_0) saame ülevalt paremalt selle aktiveerida.

![](http://www.tlu.ee/~kodasma/baka/pildid/q1.jpg)

Selle **_Chrome_**'i laiendusega saame lehelt valida endale sobiva elemendi ja selle aktiveerida.

![](http://www.tlu.ee/~kodasma/baka/pildid/q2.jpg)

**PANE TÄHELE**, et tihti ühe elemendi peale vajutades aktiveerub ka mõni teine, mida meil vaja ei ole. Sellisel juhul tuleb nende peale uuesti vajutada, et need deaktiveerida, mille tagajärjel, muutub taust punaseks.

![](http://www.tlu.ee/~kodasma/baka/pildid/q3.jpg)

Eesmärgiks on, et lõpuks oleks aktiveeritud (rohelise või kollase taustaga) ainult pealkirjad. Järgmiseks kopeerid all ääres olevast lahtrist saadud rea.

![](http://www.tlu.ee/~kodasma/baka/pildid/q4.jpg)

Meie **_amazon_spider.py_** faili **_parse_** funktsiooni kirjutatav kood peaks välja nägema selline:

```python
 product_name = response.css('.a-color-base.a-text-normal::text').extract()
```

Deklareerime muutuja **_product_name_** ja anname talle väärtuseks **_css_** selektori, mille sulgudes on **_Amazon_**'i lehe all ääres olevast lahtrist kopeeritud rida. Kuna soovime kätte saada selles elemendis olevat teksti, on lõppu lisatud **_::text_**.
Järgmiseks tuleb täpselt sama korrata autori, hinna ja kaanepildi lingiga. Tuleb tähele panna, et kuna autori ja hinna **_GadgetSelector_**'ga saadud reas on mitu klassi, siis peab **_::text_** attribuudi eraldama punktiga ning kirjutama ta eelnevale sulule järgi eraldi selektorina:

```python
product_author = response.css('.a-color-secondary .a-size-base:nth-child(2)').css('::text').extract()
```

Peale kõigi kohta vastava rea kirjutamist peaks tulemus peaks olema selline:

aaaaaaaaaaaaaaaaaaaaaaa![](http://www.tlu.ee/~kodasma/baka/pildid/q6.PNG)

Võid näha, et kaanepildi lingi puhul me ei soovi saada mitte teksti **_(::text)_** vaid attribuuti **_(::attr(src))_**.

Edasi peame saadava info meie ajutistesse konteineritesse paigutama. Pealkirja paigutamiseks on järgmine koodirida:

```python
items['product_name'] = product_name
```

Korrata sama ka ülejäänutega. Lõpus oleva **_pass_** käskluse võib nüüd ära kustutada, kuna me enam ei soovi, et meie funktsioonist üle astutakse. Selle asemel peame **_yield_** käsklusega tagastama **_items_**'i.

```python
yield items
```

Tulemus on selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/q7.PNG)

***

Et oma progammi käima panna on vaja avada **_terminal_** ja veenduda, et asud **_amazon_**'i kaustas. Järgnevalt vaja anda käsk:
```python
scrapy crawl amazon_spider
```

![](http://www.tlu.ee/~kodasma/baka/pildid/q9.PNG)