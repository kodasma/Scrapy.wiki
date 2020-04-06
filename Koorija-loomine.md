### Idee antud näite juures on saada _**Amazon**_'i lehelt kätte viimase 30 päeva jooksul lehele lisatud raamatute pealkirjad, autorid, nende hinnad ja kaanepildi link. Kogu kupatus salvestatakse **_MySQL_** andmebaasi. Lisaks räägime, mis on **_Proxy_** ja mis on **_User-Agent_** ning kuidas neid kasutada.

***

Ava alt vasakult nurgast **_Terminal_**. **_Terminal_**'i kirjutame käsu

`scrapy startproject amazon`

Ja vajutame **_enter_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/scr7_2.jpg)

Sellega loob **_Scrapy_** meie projekti vajaminevad failid.

![](http://www.tlu.ee/~kodasma/baka/pildid/scr8_2.png)

Nagu **_terminal_**'is öeldud tuleb oma ämbliku loomiseks liikuda loodud kausta **_amazon_**

`cd amazon`

Seejärel anda käsklus 

`scrapy genspider amazon_spider amazon.com`

Käsklus **_genspider_** on meie ämbliku genereerimiseks, **_amazon_spider_** on meie poolt antud nimi ja **_amazon.com_** on lehekülg, kust soovime koorima hakata.

![](http://www.tlu.ee/~kodasma/baka/pildid/scr9.PNG)

Nüüd võime näha oma failipuus **_spiders_** kaustas uut faili nimega **_amazon_spider.py_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/scr10.PNG)

Avades tekkinud faili võime kohe kustutada ära rea

`allowed_domains = ['amazon.com']`

![](http://www.tlu.ee/~kodasma/baka/pildid/g1.PNG)

Sest seda me ei vaja. 

![](http://www.tlu.ee/~kodasma/baka/pildid/g4.PNG)

Muudame ka **_start_urls_**'i väärtuseks lingi, kus asuvad **_Amazon_**'i raamatud:

https://www.amazon.com/s?bbn=283155&rh=n%3A283155%2Cp_n_publication_date%3A1250226011&dc&fst=as%3Aoff&qid=1586100353&rnid=1250225011&ref=lp_283155_nr_p_n_publication_date_0

![](http://www.tlu.ee/~kodasma/baka/pildid/g6.PNG)

***
**Järgmine:** [Andmete hankimine](https://github.com/kodasma/Scrapy/wiki/Andmete-hankimine)