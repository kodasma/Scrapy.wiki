### Hetkel on meie kooritud andmed mitte nii ilusal kujul vaadatavad ainult terminalist. Järgnevalt arendame oma programmi edasi nii, et kõik kooritud andmed salvestatakse otse MySQL andmebaasi.

***

Allolevalt lingilt laeme alla **_MySQL Installer_**'i.

https://dev.mysql.com/downloads/installer/

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/t1.png)

Peale download nupu vajutamist jääb mulje jusktui peaks sisse logima või registreeruma, aga allpool on olemas link **_"No thanks, just start my download"_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/t2.png)

Ava **_installer_** ja paigaldusprotsessi igas aknas, kus on võimalik, tuleb valida **_"execute"_**, ülejäänud juhtudel **_"next"_**. Ühel momendil küsitakse teilt **_root_** parooli.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/waaat/q14.png)

Sisestage endale sobiv ja ärge seda ära unustage, muidu tuleb **_MySQL_** koos sinnakuuluvaga uuesti installida.

Avame **_MySQL Workbench_**'i ja loome meie andmebaasi jaoks uue ühenduse. Selle jaoks vajutame väikest **_+_** märki pealkirja **_"MySQL Connections"_** kõrval.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z4.png)

Anname nimeks näiteks **_"scrapydb"_** ja vajutame **_OK_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z5.png)

Järgnevalt avame meie loodud ühenduse tehes selle peal topeltkliki. Nüüd on vaja sisestada **_MySQL_**'i installimise käigus valitud parool ning vajutada **_OK_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z6.png)

Uue andmebaasi loomiseks tuleb veenduda, et asume vasakul ääres oleva **_Navigator_** sektsiooni **_Schemas_** lahtris/vahelehel. Parem klikk valgel taustal ja valime **_"Create Schema..."_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z7.png)

Edasi anname andmebaasile nime **_"amazonbooks"_**. Ja vajutame alt äärest **_Apply_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z8.png)

Avaneb uus aken. Vajutame uuesti **_Apply_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z9.png)

Peale seda **_Finish_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z10.png)

### Suundume meie PyCharm'i projekti.

***

Enne kui jõuame meie andmete salvestamiseni, peame rääkima failipuus asuvast failist nimega **_pipelines.py_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z1.png)

**_Pipeline_** on meetod, kus kooritud andmeid töödeldakse. Kui **_pipeline_** saab andmed sisse tehakse üks järgnevatest otsustest:
* Töödeldakse andmeid edasi
* Visatakse andmed pipeline'st välja
* Lõpetatakse andmete töötlemine

**_Pipeline_**'i kasutatakse järgnevatel eesmärkidel:
* Kontrollimaks, et ei oleks korduvaid andmeid
* Kontrollimaks, kas on olemas kõik vajalikud väljad
* Andmete andmebaasi salvestamiseks
* HTML andmete puhastamiseks

Nagu juba räägitud, meie hakkame andmeid andmebaasi salvestama. Selleks, et **_pipeline_**'i kasutada saaks peame selle ka **_settings.py_** failist lubama. Failis on selle jaoks vajalikud read olemas, tuleb lihtsalt need kommentaarist välja tuua.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z2.png)

Järgmiseks on vaja paigaldada meie projekti tööriist nimega **_mysql-connector-python_**. Selle jaoks avame **_PyCharm_**'s:

**_File -> Settings -> Project: Scrapy -> Project Interpreter_**

Ja üleval paremal nurgas vajutame _**+**_ märgile.

![](http://www.tlu.ee/~kodasma/baka/pildid/e8.PNG)

Trükime sisse **_"mysql-connector-python"_** ja vajutame **_"Install Package"_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z3.png)

**Nüüd kui kõik vajalik olemas, kirjutame vajalikud koodiread.**

Avame **_pipelines.py_** faili ja esimese asjana importime installitud **_mysql connector_**'i faili ülaosas.

```python
import mysql.connector
```

Esimesena teeme funktsiooni ühenduse loomise jaoks.

```python
    def create_connection(self):
        self.conn = mysql.connector.connect(
            host = 'localhost',
            user = 'root',
            passwd = 'bakascrapy',
            database = 'amazonbooks'
        )
        self.curr = self.conn.cursor()
```

Funktsiooni _**create_connection()**_ sees loome muutuja **_self.conn_**, milles saab **_mysql.connector_** sisse **_host_**'i, **_user_**'i, **_passwd_**' ja **_database_**'i väärtused. Parooliks on **_MySQL_**'i installimisel sätestatud **_root_** kasutaja parool - antud juhul **_"bakascrapy"_** ning andmebaasiks on meie loodud andmebaas nimega **_"amazonbooks"_**.

Teine muutuja **_self.curr_** teeb **_cursor()_** abil kindlaks, et ühendus luuakse kasutades teisi **_mysql.connector_** teegis olevaid funktsionaalsusi.

Edasi on meil vaja luua funktsioon tabeli loomiseks, mille sisse lähevad meie kooritud andmed.

```python
    def create_table(self):
        self.curr.execute("""DROP TABLE IF EXISTS books""")
        self.curr.execute("""CREATE TABLE books(
                        title text,
                        author text,
                        imagelink text
                        )""")
```

Funktsiooni sees esimesel real kontrollime, kas sellise nimega tabel on juba olemas. Kui on, siis kustutame selle ära. Seda selleks, et muidu õnnestuks meie programmi sellisel viisil ainult esimene kord antud tabeli loomine.

Teisel real on klassikaline **_SQL_** tabeli loomine. Tulpadeks raamatu pealkiri **_(title)_**, raamatu autor **_(author)_** ja kaanepildilink **_(imagelink)_**.

Puudu on veel funktsioon, mis võtab meie kooritud andmed ja need loodud tabelisse paigutab.

```python
    def store_db(self, item):
        self.curr.execute("""INSERT INTO books VALUES (%s, %s, %s)""", (
            item['product_name'][0],
            item['product_author'][0],
            item['product_imagelink'][0]
        ))
        self.conn.commit()
```

Funktsioonis on jällegi klassikaline **_SQL_**'i väärtuste sisestamine tabelisse - antud juhul meie kooritud raamatu pealkiri, autor ja kaanepildi link. Väärtused tulevad **_item_** sõnastikust (ingl. k. dictionary) vastavalt kohalt, mis on kantsulgudes sisse antud. Kantsulgudes olevad võtmed peavad olema samad, mis me oleme **_amazon_spider.py_** failis juba deklareerinud.

Ning lõpus andes **_commit()_** käskluse, kinnitame andmete tabelisse lisamise ja muudame sellega muutused nähtavaks ka teistele peale meie kasutaja.

Lisamata on veel funktsiooni **_process_item_** rida, mille abil andmed jõuavad **_store_db_** funktsiooni.

```python
self.store_db(item)
```

Ja kõige viimasena peame looma **___init___** funktsiooni, mis kutsub meie **_create_connection()_** ja **_create_table()_** funktsioonid välja.

```python
    def __init__(self):
        self.create_connection()
        self.create_table()
```

Kood **_pipelines.py_** failis peaks lõpuks välja nägema selline:

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z12.png)

Paneme meie programmi käima ja laseme tal lõpuni töötada. Nüüd võtame lahti **_MySQL Workbench_**'i. Tehes vasakus **_Navigator_** sektsioonis valge ala peal parema hiirekliki ja valides **_"Refresh All"_** näeme, et **_Tables_** valiku ette tekkis linnuke. Seda laiendades näeme, et on loodud **_books_** tabel. Tehes **_books_** tabeli peal parema kliki ning valides **_"Select Rows - Limit 1000"_** avaneb meile vaade, kus näeme enda kooritud andmeid kenasti tabelis.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z11.png)

***

### Sellega oleme enda eesmärgi saavutanud - õnnestus koorida Amazoni lehelt esimese kümne lehe audioraamatud ning need MySQL andmebaasi salvestada.