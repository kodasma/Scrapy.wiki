### Momendil saame andmed kätte esimesel lehel olevate raamatute kohta. Nüüd liigume edasi ja eesmärgiks oleks saada näiteks esimese kümne lehe raamatud.

Hetke kood on meil selline:

```python
import scrapy
from ..items import AmazonItem

class AmazonSpiderSpider(scrapy.Spider):
    name = 'amazon_spider'
    start_urls = [
        ''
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