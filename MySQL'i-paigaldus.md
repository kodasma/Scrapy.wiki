## Hetkel on meie kooritud andmed mitte nii ilusal kujul vaadatavad ainult terminalist. Järgnevalt arendame oma programmi edasi nii, et kõik kooritud andmed salvestatakse otse MySQL andmebaasi.

### MySQL-i installimine

Allolevalt lingilt laeme alla **_MySQL Installer_**'i.

https://dev.mysql.com/downloads/installer/

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/t1.png)

Peale download nupu vajutamist jääb mulje jusktui peaks sisse logima või registreeruma, aga allpool on olemas link **_"No thanks, just start my download"_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/t2.png)

Ava **_installer_** ja paigaldusprotsess valida ainult **_Yes_**, **_Next_** ja **_Execute_**. Kui paigaldamise käigus, peaks mõne paigaldatava vahendi installimine põruma, siis tuleb lihtsalt rea lõpus vajutada "**_Try again_**". Võib juhtuda, et millegipärast põrub ka **_MySQL Server_**'i paigaldamine.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/t3.png)

Sellisel juhul sule oma **_installer_** ja ava see uuesti. Nüüd avaneb teistsugune aken.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/t4.png)

Paremalt äärest valida **_"Add ..."_**. Lahtrist **_"Available Products"_** laiendada **_MySQL Servers_** valikut nii palju, et saab valida **_"MySQL Server 8.0.19 - X64"_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/t5-2.png)

Peale seda liigutada see kahe lahtri vahel oleva rohelise noole abil paremasse lahtrisse ning vajutada tema ees oleva **_+_** märgi peale. Tuleb eemaldada linnuke **_"Server data files"_** eest. 

![](http://www.tlu.ee/~kodasma/baka/pildid/salvestamine/t6.png)

Peale seda vajutada **_"Next"_** ja **_"Execute"_**.

Ideeliselt võiks nüüd üht või teistmoodi olla vajalikud vahendid installitud. Järgnevalt kirjutame **_Start_** menüüsse **_"MySQL Workbench"_** ja avame selle.