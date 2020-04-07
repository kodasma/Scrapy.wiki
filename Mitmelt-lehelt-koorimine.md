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

Momendil saame me kõik andmed korraga üksteise otsa - kõik autorid, kõik lingid ja kõik pealkirjad. Esimeseks edasiarenduseks oleks **_for_**-tsükli loomine, mille abil saaksime iga raamatu kõik andmed koos - esimese raamatu autor, link ja pealkiri; teise raamatu autor, link jne. 

Selle jaoks loome meie **_parse_** funktsiooni muutuja **_books_** ning anname talle väärtuseks **_css_** selektori, mis haarab lehelt **_li_** elemendi klassiga **_s-result-item_**.

```python
books = response.css('li.s-result-item')
```