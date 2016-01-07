# Instalace
Instalace je snadná, na stránce https://github.com/jeleniste/islh_parser použijte tlačítko "Download ZIP". Na pravém kraji, nad seztnamem složek. Tuto složku pak stačí rozbalit do adresáře s pluginy qgisu. Obvykle je to složka .qgis2/python/plugins ve vašem domovském adresáři.

Poté by se vám měl objevit nový plugin v nabídce instalovaných pluginů nový plugin "prohlížečka LHPO".

![Pluginy](https://raw.githubusercontent.com/jeleniste/islh_parser/master/help/source/img/prohlizecka_2.png)

![Pluginy2](https://raw.githubusercontent.com/jeleniste/islh_parser/master/help/source/img/prohlizecka_1.png)

Pro správné fungování (repektive, pro jakékoliv fungování) jsou nezbytné dva důležité moduly. Modul [simplejson](https://pypi.python.org/pypi/simplejson/) a modul [lxml](http://lxml.de/). Pokud pracujete na linuxu, snadno je nainstalujete pomocí vašeho balíčkovacího systému, případně pomocí [pip](https://pip.pypa.io/en/stable/).

Pokud je máte, měli byste být schopni v pythonové konzoli qgisu napsat `from lxml import etree` a `import simplejson` bez toho, aby konzole vyplodila jakoukoliv otravnou hlášku.

Poté stačí pouze zašrtnout plugin v nabídce instalovaných pluginů a na horní konzoli by vám měla přibýt roztomilá ionka. ![ikonka](https://raw.githubusercontent.com/jeleniste/islh_parser/master/icon.png]


## Instalace na Windows