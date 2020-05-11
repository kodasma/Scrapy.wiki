## Python

Esiteks märgin ära, et installida tuleb ka **_Python_**, aga julgen arvata et igal **_Python_**'i huvilisel on see juba olemas.

https://www.python.org/downloads/

## PyCharm

Meelepäraseks vahendiks meie veebikoorija loomisel valisin ma **_Pycharm_**'i. Põhjuseks võimalusterohkus, kergesti mõistetavus ja tasuta **_community_** versioon.

https://www.jetbrains.com/pycharm/download/#section=windows

Installimise käigus ei ole vaja midagi üleliigset muuta ega puutuda.

## Scrapy

Kui **_Python_** ja **_Pycharm_** on installitud, ava **_Pycharm_** ja silme ees peaks olema midagi sellist:

![](http://www.tlu.ee/~kodasma/baka/pildid/scr3.PNG)

Järgnevalt vali **_File_** menüüst **_New Project_** ja anna oma projektile nimi. Mina valisin selleks momendil **_Scrapy_**.

![](http://www.tlu.ee/~kodasma/baka/pildid/scr4.PNG)

Vajuta **_Create_** ja ongi sinu projekt loodud.

### Edasi **_Scrapy_** raamistiku lisamiseks meie projekti on kaks võimalust.

* Esimese puhul tuleb **_File_** menüüst valida **_Settings_**. Vasakult alammenüü **_Project: Scrapy_** alt valida **_Project Interpreter_**. Ja paremal üleval nurgas vajutada **+** märgi peale.

   ![](http://www.tlu.ee/~kodasma/baka/pildid/scr5.PNG)

   Avanenud aknas kirjutada otsingulahtrisse **_Scrapy_** ning vasakul all nurgas vajutada **_Install Package_**. Võtab mõne hetke, aga sellega on **_Scrapy_** raamistik meie projekti installitud.

   ![](http://www.tlu.ee/~kodasma/baka/pildid/scr6.PNG)

   Kui installimine on lõpule jõudnud, võid sätete aknad sulgeda.

* Teise variandina tuleb avada terminal ning anda käsklus
   ```python
   pip install scrapy
   ```
   ![](http://www.tlu.ee/~kodasma/baka/pildid/x3.jpg)

   Samuti läheb mõni hetk, aga Scrapy saab installitud.
***
**Tervikliku koodiseisu selle peatüki lõpuks leiad siit:** [Koodiseis](https://github.com/kodasma/Scrapy/tree/master/Scrapy%20-%20Koorija%20loomine)

**Järgmiseks:** [Koorija loomine](https://github.com/kodasma/Scrapy/wiki/Koorija-loomine)