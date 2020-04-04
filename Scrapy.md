## Scrapy
Scrapy on tasuta ja avatud lähtekoodiga Pythoni veebiraamistik. See võimaldab saata taotlusi veebilehtedele ja vajalikud andmed läbi HTML-koodi erldada. Et asjast paremini aru saada, on näitena toodud kõige lihtsam Scrapy ämblik ehk veebikoorimise programm. Programm koorib veebilehelt http://quotes.toscrape.com autori ja tema tsitaadi kõikidelt lehtedelt, kus infot on.

````
import scrapy

class QuotesSpider(scrapy.Spider):

    name = 'quotes'
    start_urls = [
        'http://quotes.toscrape.com/tag/humor/',
    ]

    def parse(self, response):
        for quote in response.css('div.quote'):
            yield {
                'author': quote.xpath('span/small/text()').get(),
                'text': quote.css('span.text::text').get(),
            }

        next_page = response.css('li.next a::attr("href")').get()
        if next_page is not None:
            yield response.follow(next_page, self.parse)
````

### Mis siis täpselt koodis toimub?

Peale _scrapy_ teegi importimist luuakse klass nimega _QuotesSpider_ ja sellele antakse sisse _scrapy.Spider_. Selle järgi programm teab, et hakkame looma oma ämblikut ja läheb veebikoorimiseks.

````
import scrapy

class QuotesSpider(scrapy.Spider):
````

Järgnevalt antakse meie ämblikule nimi _quotes_.

````
name = 'quotes'
````