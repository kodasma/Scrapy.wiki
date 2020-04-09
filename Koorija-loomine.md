### Idee antud näite juures on saada _**Amazon**_'i lehelt kätte lehele lisatud audioraamatute pealkirjad, autorid ja kaanepildi lingid. Kogu kupatus salvestatakse **_MySQL_** andmebaasi. Lisaks räägime, mis on **_Proxy_** ja mis on **_User-Agent_** ning kuidas neid kasutada.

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

https://www.amazon.com/b/ref=audible_BHP?ie=UTF8&node=18145289011&pf_rd_m=ATVPDKIKX0DER&pf_rd_s=merchandised-search-leftnav&pf_rd_r=D74741YZA7BRQ9KYAF9Z&pf_rd_r=D74741YZA7BRQ9KYAF9Z&pf_rd_t=101&pf_rd_p=d7492e89-3625-45d0-83d7-ecb412133ef1&pf_rd_p=d7492e89-3625-45d0-83d7-ecb412133ef1&pf_rd_i=283155

![](http://www.tlu.ee/~kodasma/baka/pildid/w3.PNG)

***
**Järgmiseks:** [Andmete hankimine](https://github.com/kodasma/Scrapy/wiki/Andmete-hankimine)