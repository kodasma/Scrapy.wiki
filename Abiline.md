Siin lehel on välja toodud ja lahti seletatud meie projektis kasutatavad olulisemad ja võib-olla kõige rohkem küsimusi tekitavad elemendid. Kui projekti loomise käigus on mõne elemendi kasutamise eesmärk selgusetuks jäänud või ununenud, saab kõrvalolevast menüüst alati siia lehele naaseda.

## 1. css selektorid
```python
response.css('div.quote')
```

Veebi lehelt väärtuste kätte saamiseks. HTML lehelt tuleb leida soovitava väärtuse element ja selle klass, ning response.css meetodi sulgudesse kirjutada. Esimesena element ning järgi eraldatakse punktiga tema klass. Juhul kui on unikaalne klass ei pea elementi ette kirjutama.


## 2. .get() ja .getall()
**.get()** on meetod, mis tagastab üksiku esimese tekstilise väärtuse

**.getall()** on meetod, tagastab kõik tekstilised väärtused listist


## 3. .extract_first() ja .extract()
**.extract_first()** on vanem meetod, mis tagastab üsiku esimese tekstilise väärtuse

**.extract()** on vanem meetod, mis tagastab kõik tekstilised väärtused listist


## 4. items.py andme konteinerid
Luuakse ämbliku kooritud andmete jaoks ajutised konteinerid.
```python
product_name = scrapy.Field()
```
Järgnevalt amazon_spider.py failis parse() meetodi sees deklareeritakse items objekt, mis on klassi AmazonItem isend (ingl. k. instance).
```python
items = AmazonItem()
```
Klass AmazonItem on items.py failis asuv klass, mille sisse ajutised konteinerid lõime.

Hiljem amazon_spider.py failis parse() meetodis eraldatakse veebilehelt väärtus.
```python
product_name = book.css('.s-access-title::text').extract()
```
Ja peale seda pannakse ta items sõnastikku (ingl. k. _dictionary_).
```python
items['product_name'] = product_name
```


## 5. andmekonveier ehk Item Pipeline (pipelines.py)
**_Pipeline_** on meetod, kus kooritud andmeid töödeldakse. Kui **_pipeline_** saab andmed sisse tehakse üks järgnevatest otsustest:
* Töödeldakse andmeid edasi
* Visatakse andmed pipeline'st välja
* Lõpetatakse andmete töötlemine

**_Pipeline_**'i kasutatakse järgnevatel eesmärkidel:
* Kontrollimaks, et ei oleks korduvaid andmeid
* Kontrollimaks, kas on olemas kõik vajalikud väljad
* Andmete andmebaasi salvestamiseks
* HTML andmete puhastamiseks

Meie projektis kasutatakse andmekonveierit just andmete andmebaasi salvestamiseks.

***
**Järgmiseks:** [Paigaldus](https://github.com/kodasma/Scrapy/wiki/Paigaldus)