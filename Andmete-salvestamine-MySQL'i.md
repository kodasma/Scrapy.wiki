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

### Järgnevalt jätame MySQL'i korraks sinnapaika ja suundume tagasi meie PyCharm'i projekti.

***

Enne kui jõuame meie andmete salvestamiseni, peame rääkima failipuus asuvast failist nimega **_pipelines.py_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z1.png)

Pipeline on meetod, kus kooritud andmeid töödeldakse. Kui pipeline saab andmed sisse tehakse üks järgnevatest otsustest:
* Töödeldakse andmeid edasi
* Visatakse andmed pipeline'st välja
* Lõpetatakse andmete töötlemine

Pipeline'i kasutatakse järgnevatel eesmärkidel:
* Kontrollimaks, et ei oleks korduvaid andmeid
* Kontrollimaks, kas on olemas kõik vajalikud väljad
* Andmete andmebaasi salvestamiseks
* HTML andmete puhastamiseks

Nagu juba räägitud, meie hakkame andmeid andmebaasi salvestama. Selleks, et **_pipeline_**'i kasutada saaks peame selle ka **_settings.py_** failist lubama. Failis on selle jaoks vajalikud read olemas, tuleb lihtsalt need kommentaarist välja tuua.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/z2.png)

Järgmiseks on vaja paigaldada meie projekti tööriist nimega **_mysql-connector-python_**.