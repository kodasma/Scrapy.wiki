_Scrapy_ on tasuta ja avatud lähtekoodiga _Python_'i veebiraamistik. See võimaldab saata taotlusi veebilehtedele ja vajalikud andmed läbi _**HTML**_-koodi eraldada. Et asjast paremini aru saada, on näitena toodud kõige lihtsam _**Scrapy**_ ämblik ehk veebikoorimise programm. Eesmärgiks on _**Scrapy**_ loojate poolt tekitatud kuulsate ütlustega veebilehelt http://quotes.toscrape.com andmeid kätte saada. Programm koorib autori ja tema tsitaadi kõikidelt lehekülgedelt, kus infot on.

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
````

### Mis siis täpselt koodis toimub?

Peale **_scrapy_** raamistiku importimist luuakse klass nimega **_QuotesSpider_** ja sellele antakse sisse argumendina **_scrapy.Spider_**. Tähendab see seda, et **_QuotesSpider_** päritakse (ingl. k. _inherit_) klassist _**Spider**_, mis on **_scrapy_** raamistikus kirjeldatud. Tema ülesandeks ei ole midagi muud, kui saata taotlusi listi **_start_urls_** sisse antud lehekülgedelt ja käivitada meetod **_parse()_**. Selle järgi programm teab, et hakkame looma oma ämblikku ja läheb veebikoorimiseks.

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

Enne kui liigume edasi, tuleb selgeks teha, mille järgi **_Scrapy_** veebilehelt andmeid leiab. Selle jaoks on olemas  **_CSS selektorid_**. Lühidalt öeldes, tuleb meie koorimisprogrammi kirjutades esmalt üle vaadata meie kooritava lehe lähtekood ja leida meie vajaminevale infole vastavad _**HTML**_ ja _**CSS**_ märgendid.

![](http://www.tlu.ee/~kodasma/baka/pildid/divquote.PNG)

Eelneval kuvatõmmisel võime näha, et iga tsitaadi kohta koos tema andmetega on oma _**< div >**_ element klassiga **_quote_**. _**CSS**_ selektoris kirjutatakse esmalt _**HTML**_ element, mille seest me infot soovime saada ning seejärel eraldatakse punktiga tema klassi nimetus.
```python
('div.quote')
```
Nüüd info kättesaamiseks peab _**CSS**_ selektori ette lisama ka _**scrapy**_ tagastamisobjekti **_response_** ja kuna antud näites leitakse info _**CSS**_ seletoritega, siis ka _**.css**_. Tulemus näeb välja selline:
```python
response.css('div.quote')
```
Veelkord sõnadesse ümberkirjutatult - leitakse vaste **_< div >_** elemendist, mille klassiks on _**quote**_.
***

Meie koodi teises pooles on vaikimisi tagasikutse (ingl. k. _callback_) meetod **_parse()_**, millele antakse argumendina sisse **_response_** objekt. 
```python
    def parse(self, response):
```
Funktsiooni sees on **_for_**-tsükkel, tagastamaks kõik tsitaadid, mis lehel on. Kuna meil on _**quote**_ klassiga _**< div >**_ elemente sama palju, kui on tsitaate, siis saame kasutada seda _**for**_-tsükli pikkuse määrajana.
```python
        for quote in response.css('div.quote'):
```
_**For**_-tsükli sees tagastatakse _**yield**_ käsuga autor ja tema lausutud tekst. Autori nime leidmiseks suundutakse **_div_**-i sees omakorda **_author_** klassiga **_small_** elemendi sisse. 
![](http://www.tlu.ee/~kodasma/baka/pildid/x1.jpg)

Teksti leiame **_span_** elemendi seest, mille klassiks on **_text_**.
![](http://www.tlu.ee/~kodasma/baka/pildid/x2.jpg)

_**CSS**_ selektori lõppu lisatakse pseudoelement _**::text**_ määramaks, et soovime tagasi saada teksti, mitte _**HTML**_ ja _**CSS**_ märgendeid. Et reaalselt lehelt tekstilisi andmeid välja võtta tuleb lisada **_CSS_** selektori sulu lõppu selektori meetod **_.get()_**. Meetod _**.get()**_ tagastab üksiku, esimese elemendi. 
```python
            yield {
                'author': quote.css('small.author::text').get(),
                'text': quote.css('span.text::text').get(),
            }
```
Terviklik kood veelkord.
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
````
***

**Järgmiseks:** [Paigaldus](https://github.com/kodasma/Scrapy/wiki/Paigaldus)