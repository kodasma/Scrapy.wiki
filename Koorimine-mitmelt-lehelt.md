### Momendil saame andmed kätte esimesel lehel olevate raamatute kohta. Nüüd liigume edasi ja eesmärgiks oleks saada näiteks esimese kümne lehe raamatud.

Hetke kood on meil selline:

```python
import scrapy
from ..items import AmazonItem

class AmazonSpiderSpider(scrapy.Spider):
    name = 'amazon_spider'
    start_urls = [
        'https://www.amazon.com/b/ref=audible_BHP?ie=UTF8&node=18145289011&pf_rd_m=ATVPDKIKX0DER&pf_rd_s=merchandised-search-leftnav&pf_rd_r=TC0BEZEKWSVNYEFBSX2J&pf_rd_r=TC0BEZEKWSVNYEFBSX2J&pf_rd_t=101&pf_rd_p=d7492e89-3625-45d0-83d7-ecb412133ef1&pf_rd_p=d7492e89-3625-45d0-83d7-ecb412133ef1&pf_rd_i=283155'
    ]

    def parse(self, response):
        items = AmazonItem()

        product_name = response.css('.s-access-title::text').extract()
        product_author = response.css('.a-color-secondary .a-text-normal').css('::text').extract()
        product_imagelink = response.css('.cfMarker::attr(src)').extract()

        items['product_name'] = product_name
        items['product_author'] = product_author
        items['product_imagelink'] = product_imagelink

        yield items
```

Momendil saame me kõik andmed korraga üksteise otsa - kõik autorid, kõik lingid ja kõik pealkirjad. Esimeseks edasiarenduseks oleks **_for_**-tsükli loomine, mille abil saaksime iga raamatu kõik andmed koos - esimese raamatu autor, link ja pealkiri; teise raamatu autor, link, pealkiri jne. 

Selle jaoks loome meie **_parse()_** funktsiooni muutuja **_books_** ning anname talle väärtuseks **_CSS_** selektori, mis haarab lehelt **_li_** elemendi klassiga **_s-result-item_**. Selle järgi hakkab meie _**for**_-tsükkel jooksma.

```python
books = response.css('li.s-result-item')
```

Järgnevalt luua _**for**_-tsükkel ja kogu ülejäänud kood _**parse()**_ funktsiooni sees panna tsükli sisse.

![](http://www.tlu.ee/~kodasma/baka/pildid/r3.PNG)

Momendil meie kood siiski võtab iga tsükli korral kõik nimed, autorid, lingid korraga. Selle jaoks on vaja **_CSS_** selektori ees asuv **_response_** asendada tsüklimuutujaga **_book_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/r4.PNG)

Programmi käivitades näeme, et iga raamatu kogu info tuleb nüüd järjest.

![](http://www.tlu.ee/~kodasma/baka/pildid/r5.PNG)

Kuidas nüüd öelda meie programmile, et ta liiguks järgmistele lehtedele ja kooriks ka sealt andmeid. Asi hakkab toimima tegelikult väga lihtsalt - läbi **_URL_**'i. Esilehe **_URL_** on momendil selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/r6.PNG)

Sealt ei loe kuskilt välja mingit osa, mis võiks viidata lehekülje numbrile. Minnes, aga meie raamatute valiku teisele lehele näeb **_URL_** välja selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/r7.PNG)

Näeme, et lehekülje numbri jaoks on **_URL_**-is koht täiesti olemas. Samuti, kui antud number kaks asendada number ühega, viiakse meid tagasi esimesele lehele, kuid **_URL_** jääb samale kujule.

![](http://www.tlu.ee/~kodasma/baka/pildid/r8.png)

Et me oma koodi muretumalt tööle saaks, võtame selle sama lingi ja anname hoopis selle **_start_urls_**'i väärtuseks.

https://www.amazon.com/s?rh=n%3A18145289011&page=1&qid=1586342266&ref=lp_18145289011_pg_2

![](http://www.tlu.ee/~kodasma/baka/pildid/r9.png)

Nüüd deklareerime muutuja **_page_number_** ja anname talle väärtuseks ühe. Peale seda loome muutuja **_next_page_** millele anname väärtuseks sama _**URL**_'i, aga **_URL_**'is oleva lehenumbri asendame **_page_number_** muutujaga. Muutujua **_page_number_** peab olema viidatud meie **_AmazonSpiderSpider_** klassile ja muudetud **_string_**'ks. Asi näeks välja nii:

![](http://www.tlu.ee/~kodasma/baka/pildid/x4.jpg)

Kuna momendil soovime esimese kümne lehe raamatud kätte saada loome selle jaoks vastava if lause ja selle sisse koodi, ütlemaks programmile, mis loodud next_page muutujaga peale hakata. 

```python
        if AmazonSpiderSpider.page_number < 11:
            AmazonSpiderSpider.page_number += 1
            yield response.follow(next_page, callback=self.parse)
```

Sõnadesse pandult kui lehenumber on väiksem kui 11, siis liidame lehenumbrile ühe juurde ja tagastame **_yield_** käsuga **_response.follow_**'i. **_Response.follow_** on mõeldud linkide liikumiseks ja ta saab sisse kaks argumenti. Esimene ütleb kuhu minna - antud juhul meie **_next.page_** muutujas olevale lehele. Teine ütleb mida teha - antud juhul käivitab uuesti meie **_parse()_** funktsiooni.

![](http://www.tlu.ee/~kodasma/baka/pildid/s2.png)

Pannes meie ämbliku käima, näeme et esimese lehe raamatute andmed on ilusti kätte saadud, kuid edasi ei midagi. 

![](http://www.tlu.ee/~kodasma/baka/pildid/s3.png)

Tuleb välja, et _**Amazon**_ on üritanud meie elu võimalikult raskeks teha ja alatest teisest leheküljest on pealkirjade, autorite ja pildilinkide elemendid ja klassid erinevad. Nii siis kõige lihtsam ja arvatavasti ka labasem lahendus sellele on duubeldada meie **_parse()_** funktsiooni nimetades ta näiteks **_parse2()_**'ks. Mõlema **_parse()_** lõpus muuta tagasikutse funktsiooni väärtuseks **_self.parse2()_** ja otsida **_parse2()_**'s asuvatele muutujatale õiged klassid selektorite sulgudesse. Kuna peale esimest _**parse()**_ funktsiooni läbi käimist liigub meie programm kohe edasi _**parse2()**_ funktsiooni, ei ole _**parse()**_ funktsiooni enam _**if**_ võrdust vaja.

```python
# -*- coding: utf-8 -*-
import scrapy
from ..items import AmazonItem

class AmazonSpiderSpider(scrapy.Spider):
    name = 'amazon_spider'
    page_number = 1
    start_urls = [
        'https://www.amazon.com/s?rh=n%3A18145289011&page=1&qid=1586280480&ref=lp_18145289011_pg_2'
    ]

    def parse(self, response):
        items = AmazonItem()

        books = response.css('li.s-result-item')

        for book in books:
            product_name = book.css('.s-access-title::text').extract()
            product_author = book.css('.a-color-secondary .a-text-normal').css('::text').extract()
            product_imagelink = book.css('.cfMarker::attr(src)').extract()

            items['product_name'] = product_name
            items['product_author'] = product_author
            items['product_imagelink'] = product_imagelink

            yield items

        next_page = 'https://www.amazon.com/s?rh=n%3A18145289011&page=' + str(AmazonSpiderSpider.page_number) + '&qid=1586280480&ref=lp_18145289011_pg_2'
        AmazonSpiderSpider.page_number += 1
        yield response.follow(next_page, callback=self.parse2)


    def parse2(self, response):
        items = AmazonItem()

        books = response.css('li.s-result-item')

        for book in books:
            product_name = book.css('.s-access-title::text').extract()
            product_author = book.css('.a-color-secondary .a-text-normal').css('::text').extract()
            product_imagelink = book.css('.cfMarker::attr(src)').extract()

            items['product_name'] = product_name
            items['product_author'] = product_author
            items['product_imagelink'] = product_imagelink

            yield items

        next_page = 'https://www.amazon.com/s?rh=n%3A18145289011&page=' + str(AmazonSpiderSpider.page_number) + '&qid=1586280480&ref=lp_18145289011_pg_2'

        if AmazonSpiderSpider.page_number < 11:
            AmazonSpiderSpider.page_number += 1
            yield response.follow(next_page, callback=self.parse2)
```

Esiteks tahame saada korrektseid klasse meie books muutujale, mille najal töötab meie **_for_**-tsükkel. Olles **_Amazon_**'i teisel lehel kasutame **_GadgetSelector_**'t ja märgime elemendi, mille sees on kogu ülejäänud meile vajalik info ja mida on iga tulemuse jaoks üks.

![](http://www.tlu.ee/~kodasma/baka/pildid/s4.png)

**_GadgetSelector_**'i lahtrist kopeerime saadud rea ja asendame meie **_parse2_** funktsiooni **_books_** muutujas oleva reaga.

```python
        books = response.css('.s-latency-cf-section')
```

Aga nagu esimeses **_parse()_** funktsioonis, peab sulgude sisu algama elemendi nimetusega, mille klassid seal sulgudes on. Inspekteerime **_Amazon_**'i lehel ennist märgistatud elementi ja saame teada, et tegemist on **_div_** elemendiga.

![](http://www.tlu.ee/~kodasma/baka/pildid/s5.png)

Kirjutame elemendi nimetuse selektori sulgudesse kõige ette.

```python
        books = response.css('div.s-latency-cf-section')
```

Nime, autori ja kaanepildi lingi klasside muutmisel toimub kõik vanaviisi ja lõplik tulemus peaks välja nägema selline:

```python
# -*- coding: utf-8 -*-
import scrapy
from ..items import AmazonItem

class AmazonSpiderSpider(scrapy.Spider):
    name = 'amazon_spider'
    page_number = 1
    start_urls = [
        'https://www.amazon.com/s?rh=n%3A18145289011&page=1&qid=1586280480&ref=lp_18145289011_pg_2'
    ]

    def parse(self, response):
        items = AmazonItem()

        books = response.css('li.s-result-item')

        for book in books:
            product_name = book.css('.s-access-title::text').extract()
            product_author = book.css('.a-color-secondary .a-text-normal').css('::text').extract()
            product_imagelink = book.css('.cfMarker::attr(src)').extract()

            items['product_name'] = product_name
            items['product_author'] = product_author
            items['product_imagelink'] = product_imagelink

            yield items

        next_page = 'https://www.amazon.com/s?rh=n%3A18145289011&page=' + str(AmazonSpiderSpider.page_number) + '&qid=1586280480&ref=lp_18145289011_pg_2'
        AmazonSpiderSpider.page_number += 1
        yield response.follow(next_page, callback=self.parse2)


    def parse2(self, response):
        items = AmazonItem()

        books = response.css('div.s-latency-cf-section')

        for book in books:
            product_name = book.css('.a-color-base.a-text-normal').css('::text').extract()
            product_author = book.css('.a-color-secondary .a-size-base:nth-child(2)').css('::text').extract()
            product_imagelink = book.css('.s-image-fixed-height .s-image::attr(src)').extract()

            items['product_name'] = product_name
            items['product_author'] = product_author
            items['product_imagelink'] = product_imagelink

            yield items

        next_page = 'https://www.amazon.com/s?rh=n%3A18145289011&page=' + str(AmazonSpiderSpider.page_number) + '&qid=1586280480&ref=lp_18145289011_pg_2'

        if AmazonSpiderSpider.page_number < 11:
            AmazonSpiderSpider.page_number += 1
            yield response.follow(next_page, callback=self.parse2)
```

Sellega olema lõpuks jõudnud nii kaugele, et saame ilusti kätte esimese kümne lehe raamatute pealkirjad, autorid ja kaanepildi lingid.

***
**Tervikliku koodiseisu selle peatüki lõpuks leiad siit:** [Koodiseis](https://github.com/kodasma/Scrapy/tree/master/Scrapy%20-%20Koorimine%20mitmelt%20lehelt)

**Järgmiseks:** [Andmete aslvestamine](https://github.com/kodasma/Scrapy/wiki/Andmete-salvestamine)