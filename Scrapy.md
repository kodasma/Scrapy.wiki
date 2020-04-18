_Scrapy_ on tasuta ja avatud lähtekoodiga _Python_'i veebiraamistik. See võimaldab saata taotlusi veebilehtedele ja vajalikud andmed läbi **HTML**-koodi eraldada. Et asjast paremini aru saada, on näitena toodud kõige lihtsam **Scrapy ämblik** ehk veebikoorimise programm. Eesmärgiks on _Scrapy_ loojate poolt tekitatud kuulsate ütlustega veebilehelt http://quotes.toscrape.com andmeid kätte saada. Programm koorib autori ja tema tsitaadi kõikidelt lehekülgedelt, kus infot on.

<a href="https://www.w3schools.com" target="_blank">Visit W3Schools</a>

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

Peale _Scrapy_ raamistiku importimist luuakse klass nimega **QuotesSpider** ja sellele antakse sisse argumendina **scrapy.Spider**. Tähendab see seda, et _QuotesSpider_ päritakse (ingl. k. _inherit_) klassist _Spider_, mis on _Scrapy_ raamistikus kirjeldatud. Tema ülesandeks ei ole midagi muud, kui saata taotlusi listi **start_urls** sisse antud lehekülgedelt ja käivitada meetod **parse()**. Selle järgi programm teab, et hakkame looma oma ämblikku ja läheb veebikoorimiseks.

````python
import scrapy

class QuotesSpider(scrapy.Spider):
````

Järgnevalt antakse meie ämblikule nimi **quotes** ning link kust veebi koorima hakatakse -  http://quotes.toscrape.com/tag/humor/.

````python
name = 'quotes'
start_urls = [
        'http://quotes.toscrape.com/tag/humor/',
]
````

***

Enne kui liigume edasi, tuleb selgeks teha, mille järgi _Scrapy_ veebilehelt andmeid leiab. Selle jaoks on olemas  **CSS selektorid**. Lühidalt öeldes, tuleb meie koorimisprogrammi kirjutades esmalt üle vaadata meie kooritava lehe lähtekood ja leida meie vajaminevale infole vastavad **HTML** ja **CSS** märgendid.

![](http://www.tlu.ee/~kodasma/baka/pildid/divquote.PNG)

Eelneval kuvatõmmisel võime näha, et iga tsitaadi kohta koos tema andmetega on oma **< div >** element klassiga **quote**. _CSS_ selektoris kirjutatakse esmalt _HTML_ element, mille seest me infot soovime saada ning seejärel eraldatakse punktiga tema klassi nimetus.
```python
('div.quote')
```
Nüüd info kättesaamiseks peab _CSS_ selektori ette lisama ka _Scrapy_ tagastamisobjekti **response** ja kuna antud näites leitakse info _CSS_ seletoritega, siis ka **.css**. Tulemus näeb välja selline:
```python
response.css('div.quote')
```
Veelkord sõnadesse ümberkirjutatult - leitakse vaste **_< div >_** elemendist, mille klassiks on _**quote**_.
***

Meie koodi teises pooles on vaikimisi tagasikutse (ingl. k. _callback_) meetod **parse()**, millele antakse argumendina sisse **response** objekt. 
```python
    def parse(self, response):
```
Funktsiooni sees on **for**-tsükkel, tagastamaks kõik tsitaadid, mis lehel on. Kuna meil on _quote_ klassiga _< div >_ elemente sama palju, kui on tsitaate, siis saame kasutada seda _for_-tsükli pikkuse määrajana.
```python
        for quote in response.css('div.quote'):
```
_For_-tsükli sees tagastatakse **yield** käsuga autor ja tema lausutud tekst. Autori nime leidmiseks suundutakse _< div >_-i sees omakorda **author** klassiga **< small >** elemendi sisse. 
![](http://www.tlu.ee/~kodasma/baka/pildid/x1.jpg)

Teksti leiame **< span >** elemendi seest, mille klassiks on **text**.
![](http://www.tlu.ee/~kodasma/baka/pildid/x2.jpg)

_CSS_ selektori lõppu lisatakse pseudoelement **::text** määramaks, et soovime tagasi saada teksti, mitte _HTML_ ja _CSS_ märgendeid. Et reaalselt lehelt tekstilisi andmeid välja võtta tuleb lisada _CSS_ selektori sulu lõppu selektori meetod **.get()**. Meetod _.get()_ tagastab üksiku, esimese elemendi. 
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