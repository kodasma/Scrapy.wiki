## Mis on veebikoorimine?

**Veebikoorimine** või **veebikraapimine** tuleb inglise keelsest mõistest _web scraping_. Kõige üldisemas mõttes saab veebikoorimiseks nimetatada veebist vajalike andmete hankimist. Sellegi poolest, kui rääkida veebikoorimisest, siis peetakse eelkõige silmas automatiseeritult veebisaidilt struktureerimata andmete muutmist struktureeritud andmeteks, nende puhastamist ja salvestamist.

Kuna andmed on üks tähtsamaid varasid, siis kasutatakse veebikoorimist sõltuvalt kontekstist väga laialdaselt. Näiteks kõikvõimalike veebilehtede otsingumootorid töötavad veebikoorimise näol.

Teine levinud mõiste antud teema kohta on _web crawling_. Otsetõlkes võiks ta olla **_veebi roomamine_**. Andmekaitse ja infoturbe leksikon annab vasteks **_veebisorimine_** (https://akit.cyber.ee/term/9286-web-crawling). Olenevalt tõlkest tähendus jääb samaks. Kuna ämblik on üks põhiline loom, kes roomab (ingl. k. _crawl_) ja oma paljude koibadega justkui saaki (andmeid) enda poole tiriks, kujuneski veebikoorimise/-sorimise programmi nimeks ämblik (ingl. k. _spider_).

## robots.txt

**_Robots.txt_** on fail, mis tehniliselt ütleb mis kohtades veebilehel on veebikoorjatel lubatud ringi liigelda ja millistes mitte. Selle lihtsa failiga on võimalik veebikoorjate jaoks välja jätta nii üksikuid faile, kui ka terveid domeene. Sellegi poolest, tuleb arvestada, et see ei kaitse volitamata ligipääsu eest. 

Aastal 1994 avaldati robotikeelu standardi protokoll (ingl. k. _Robots Exclusion Standard Protocol (REP)_). Selle protokolliga lepiti kokku reegel, et kõik otsingumootori veebikoorijad peavad esimese asjana otsima robots.txt faili. Et fail töötaks ja veebikoorijad sellega arvestaks, peab ta asuma juurkataloogis. Tuleb ka tähele panna, et robots.txt failinimi peab olema väiketähtedes. Suureb otsingumootorid nagu _Bing_, _Yahoo_ ja _Google_ jälgivad ilusti kõikide lehekülgede etteantud reegleid.

***

**Järgmiseks:** Mis on [Scrapy](https://github.com/kodasma/Scrapy/wiki/Scrapy)?

