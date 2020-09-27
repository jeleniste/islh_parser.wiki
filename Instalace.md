# Stará verze WIKI - plugin byl přepsán pro verzi Qgisu 3 - pluginy jsou uloženy jinde a je třeba instalovat balíčky pro python 3
Balíčky jsou (na linuxu) uloženy ve složce ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/

# Závislosti

Plugin funguje v Qgisu 2.12 Lyon. Pro nižší verze není testován a 2.12 je v metadatech balíčku nastaveno jako nejnižší požadovaná verze, takže na nižším Qgisu se Vám plugin nepodaří spustit.

# Instalace

Instalace je snadná, na stránce https://github.com/jeleniste/islh_parser použijte tlačítko "Download ZIP". Na pravém kraji, nad seznamem složek. Tuto složku pak stačí rozbalit do adresáře s pluginy qgisu. Obvykle je to složka .qgis2/python/plugins ve vašem domovském adresáři.

Poté by se vám měl objevit nový plugin v nabídce instalovaných pluginů nový plugin "prohlížečka LHPO".

![Pluginy](https://raw.githubusercontent.com/jeleniste/islh_parser/master/help/source/img/prohlizecka_2.png)

![Pluginy2](https://raw.githubusercontent.com/jeleniste/islh_parser/master/help/source/img/prohlizecka_1.png)

Pro správné fungování (repektive, pro jakékoliv fungování) jsou nezbytné dva důležité moduly. Modul [simplejson](https://pypi.python.org/pypi/simplejson/) a modul [lxml](http://lxml.de/). Pokud pracujete na linuxu, snadno je nainstalujete pomocí vašeho balíčkovacího systému, případně pomocí [pip](https://pip.pypa.io/en/stable/).

Pokud je máte, měli byste být schopni v pythonové konzoli qgisu napsat `from lxml import etree` a `import simplejson` bez toho, aby konzole vyplodila jakoukoliv otravnou hlášku.

Poté stačí pouze zašrtnout plugin v nabídce instalovaných pluginů a na horní konzoli by vám měla přibýt roztomilá ionka. 
![ikonka](https://raw.githubusercontent.com/jeleniste/islh_parser/master/icon.png)


## Instalace na Windows

Instalace na windows je poněkud zapeklitá. Problém je v pluginu lxml, který není úplně triviální do windows dostat. Existuje několik způsobů, jak plugin do windows dostat, nicméně, z různých důvodů, ne všechny vedou k úspěchu.

Mě se osvědčil následující způsob:

Qgis je nejvýhodnější nainstalovat pomocí [osgeo4w](https://trac.osgeo.org/osgeo4w/). Zároveň s qgisem nainstalujte také knihovnu libxml2 (lxml jsou pythoní bindingy do této knihovny). Poté do osgea potřebujeme dostat pip. Postupujte podle [tohoto](https://trac.osgeo.org/osgeo4w/wiki/ExternalPythonPackages) návodu. Tedy, v nabídce start rozklikneme složku osgeo4w a pustíme *osgeo4w shell*, tedy příkazový řádek osgeo4w. Příkazem `curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py` stáhneme instalační skript pipu a příkazem `python get-pip.py` ho spustíme.

V některých případech se může stát, že curl nestáhne nic a vrátí error kvůli neplatným certifikátům. Potom je možné stáhnout soubor `get-pip.py` ručně. Další možnost je aktualizování certifikátů, případně použití přepínače `-k` k přepnutí curl do módu `insecure`.

V tuto chvíli můžeme příkazem `pip install simplejson` nainstalovat modul *simplejson* (fungovalo by i použití příkazu *easy_install* `easy_install simplejson`, který je součástí balíčku *setuptools*, který je přímo v nabídce osgeo4w). Balíček *lxml* bohužel takto snadno nainstalovat nejde, protože vyžaduje kompilaci a pro tu je potřeba běhové prostředí, buď mingw32, nebo visual studia a mě se to přes veškerou snahu nepodařilo. Rovněž použití easy_install a egg souboru pythonu nepovede ke kýženému výsledku. Lxml vám sice půjde spusti v pythonu jako takovém, ne však v qgis konzoli, které má problémy s pythoními knihovnami s koncovkou *pyd*. Je proto třeba použít [neoficiální předkompilované soubory](http://www.lfd.uci.edu/~gohlke/pythonlibs/#lxml), které se dají nainstalovat pomocí pipu. Je třeba vybrat verzi pro python 2.7 a architekturu, ve které máte nainstalované osgeo4w. Příkaz potom bude vypadat zhruba takto `pip install lxml-3.5.0-cp27-none-win_amd64.whl`.

V tuto chvíli by mělo již stačit rozzipovat stažený obsah repozitáře do vaší složky s pluginy, povolit plugin, jak je uvedeno výše a začít pracovat.