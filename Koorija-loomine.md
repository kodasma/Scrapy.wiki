## Näiteprogrammi eesmärgiks on _**User-Agent**_'i abil saada **_Amazon_**'st kätte esimese kümne lehe audioraamatute pealkirjad, autorid ja kaanepildi lingid. Andmed salvestatakse _**MySQL**_ andmebaasi.

Meie projekti jaoks vajalike failide automaatseks genereerimiseks ava alt vasakult nurgast **_Terminal_**. **_Terminal_**'i kirjutame käsu
```python
scrapy startproject amazon
```
![](http://www.tlu.ee/~kodasma/baka/pildid/scr7_2.jpg)

Järgnevalt tuleb ämbliku genereerimiseks liikuda **_amazon_** kausta:
```python
cd amazon
```

Seejärel anda käsklus: 
```python
scrapy genspider amazon_spider amazon.com
```

Käskluses on **_amazon_spider_** meie poolt antud nimi ja **_amazon.com_** on lehekülg, kust soovime koorima hakata.

![](http://www.tlu.ee/~kodasma/baka/pildid/scr9.PNG)

Nüüd võime näha oma failipuus **_spiders_** kaustas uut faili nimega **_amazon_spider.py_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/scr10.PNG)

Et hoida meie koodis ainult vajalikke ja kasutatavaid osi kustutame tekkinud failist ära rea:
```python
allowed_domains = ['amazon.com']
```
![](http://www.tlu.ee/~kodasma/baka/pildid/g1.PNG)

Allowed_domains on list koorijale lubatud lehekülgede jaoks. Kui lehekülge, mida hakatakse koorima ei ole antud listis, siis seda ei koorita. Meil on ainult üks veebileht, kust koorime ja muid piiranguid me seadma ei hakka.

![](http://www.tlu.ee/~kodasma/baka/pildid/g4.PNG)

Muudame ka **_start_urls_**'i väärtuseks lingi, kus asuvad **_Amazon_**'i audioraamatud:

https://www.amazon.com/b/ref=audible_BHP?ie=UTF8&node=18145289011&pf_rd_m=ATVPDKIKX0DER&pf_rd_s=merchandised-search-leftnav&pf_rd_r=D74741YZA7BRQ9KYAF9Z&pf_rd_r=D74741YZA7BRQ9KYAF9Z&pf_rd_t=101&pf_rd_p=d7492e89-3625-45d0-83d7-ecb412133ef1&pf_rd_p=d7492e89-3625-45d0-83d7-ecb412133ef1&pf_rd_i=283155

![](http://www.tlu.ee/~kodasma/baka/pildid/w3.PNG)

***
**Tervikliku koodiseisu selle peatüki lõpuks leiad siit:** [Koodiseis](https://github.com/kodasma/Scrapy/tree/master/Scrapy%20-%20Andmete%20hankimine)

**Järgmiseks:** [Andmete hankimine](https://github.com/kodasma/Scrapy/wiki/Andmete-hankimine)