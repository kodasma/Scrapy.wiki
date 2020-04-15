_Scrapy_ on tasuta ja avatud lähtekoodiga _Python_'i veebiraamistik. See võimaldab saata taotlusi veebilehtedele ja vajalikud andmed läbi _HTML_-koodi eraldada. Et asjast paremini aru saada, on näitena toodud kõige lihtsam _Scrapy_ ämblik ehk veebikoorimise programm. Programm koorib veebilehelt http://quotes.toscrape.com autori ja tema tsitaadi kõikidelt lehtedelt, kus infot on. http://quotes.toscrape.com on lehekülg kuulsate inimeste tsitaatidega, mis on loodud just _Scrapy_ raamistikuga tutvumiseks.

````python
import scrapy

class QuotesSpider(scrapy.Spider):

    name = 'quotes'
    start_urls = [
        'http://quotes.toscrape.com/tag/humor/',
    ]

    def parse(self, response):
        for quote in response.css('div.quote'):
            yield {
                'author': quote.css('small.author::text').get(),
                'text': quote.css('span.text::text').get(),
            }

        next_page = response.css('li.next a::attr("href")').get()
        if next_page is not None:
            yield response.follow(next_page, self.parse)
````

### Mis siis täpselt koodis toimub?

Peale **_scrapy_** teegi importimist luuakse klass nimega **_QuotesSpider_** ja sellele antakse sisse argumendina **_scrapy.Spider_**. Too argument on **_Scrapy_** sisse ehitatud ämblik, millele kõik teised ämblikud toetuvad. Tema ülesandeks ei ole midagi muud, kui saata taotlusi **_start_urls_**'i sisse antud lehekülgedelt ja käivitada **_parse_** funktsioon. Selle järgi programm teab, et hakkame looma oma ämblikut ja läheb veebikoorimiseks.

````python
import scrapy

class QuotesSpider(scrapy.Spider):
````

Järgnevalt antakse meie ämblikule nimi **_quotes_** ning link kust veebi koorima hakatakse -  http://quotes.toscrape.com/tag/humor/.

````python
name = 'quotes'
start_urls = [
        'http://quotes.toscrape.com/tag/humor/',
]
````

***

Enne kui liigume edasi, tuleb selgeks teha, mille järgi **_Scrapy_** veebilehelt andmeid leiab. Selle jaoks on olemas  **_css selektorid_**. Lühidalt öeldes inspekteerib meie ämblik veebilehte ja leiab meie soovitud **_html_** elemendi järgi vastavad andmed. 

![](http://www.tlu.ee/~kodasma/baka/pildid/divquote.PNG)

Inspekteerides üht tsitaati saame teada, et see asub **_div_** elemendi sees, mille klass on **_quote_**. Alloleval real näeme klassikalise **_css selektori_** vormi. Andmete tagastamiseks on **_response.css_** ja sulgudes on märgitud, miliseid andmeid täpselt soovime. Klassi tähistatakse css selektorites punktiga( . ).

```python
response.css('div.quote')
```

***

Meie koodi teises pooles on vaikimisi callback meetod **_parse_**, millele antakse argumendina sisse **_response_** objekt. Funktsiooni sees on **_for_**-tsükkel, mis käib läbi kõik **_div_** elemendid ja tagastab **_yield_**-i abil autori ning tsitaadi. Autori puhul võite näha kuidas meie ämblik suundub **_div_**-i sees omakorda **_small_** elemendi sisse, mille klassiks on **_author_**. Teksti puhul **_span_** elemendi sisse, mille klassiks on **_text_**.

````python
    def parse(self, response):
        for quote in response.css('div.quote'):
            yield {
                'author': quote.css('small.author::text').get(),
                'text': quote.css('span.text::text').get(),
            }
````

Sulgude sees peale klassi nimetust peame **_::text_**-i abil näitama, et soovime just teksti, vastasel juhul on tulemus selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/divauthor.PNG)

Kasutades **_::text_**-i on tulemus selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/divauthor2.PNG)


***


Jõuame meie koodi viimase osani, kus leitakse ka järgmistelt lehtedelt autorid ja nende tsitaadid.

Inspekteerides antud lehel **_next_** nuppu, näeme et see on määratud **_a_** elemendina, mis asub **_li_** elemendis klassiga **_next_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/scr1.PNG)

Näeme, et **_next_page_** väärtuseks määratakse **_css_** selektori vastus, mis saadakse atribuut **_href_**-i kohalt, mis asub elemendi **_a_** sees, mis omakorda asub elemendi **_li_** sees, mille klassiks on **_next_**. Sellest järgmisel real kontrollitakse **_if_** lausega, kui **_next_page_**-i väärtus ei ole **_None_**, siis liigutakse **_response.follow_** abiga järgmisele lehele ja käivitatakse **_self.parse_**. 
````python
        next_page = response.css('li.next a::attr("href")').get()
        if next_page is not None:
            yield response.follow(next_page, self.parse)
````

***

**Järgmiseks:** [Paigaldus](https://github.com/kodasma/Scrapy/wiki/Paigaldus)