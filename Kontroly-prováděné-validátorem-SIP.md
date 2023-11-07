# <span id="anchor"></span>Kontroly struktury SIP

## <span id="anchor-1"></span><span id="anchor-2"></span>1 Kontrola, zda je posuzovaný SIP adresář nebo ZIP

<td>Kontroluje se, zda má posuzovaný SIP podobu adresáře nebo je zabalen
metodou ZIP.</td>

Požadavek NSESSS 9.2.11.

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Posuzovaný SIP je adresář</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#7-kontrola-zda-není-použit-bom-byte-order-mark">7</td>
</tr>
<tr class="odd">
<td>Posuzovaný SIP je ZIP</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#7-kontrola-zda-není-použit-bom-byte-order-mark">7</td>
</tr>
<tr class="even">
<td>Posuzovaný SIP má jinou podobu</td>
<td>chyba</td>
<td>400110</td>
<td>Předložený SIP nemá podobu adresáře nebo ZIP balíku.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-3"></span><span id="anchor-5"></span>2 Kontrola, zda lze ZIP rozbalit

<td>Kontroluje se, zda je došlý soubor typu zip. Zároveň se kontroluje, zda přípona souboru odpovídá formátu.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>ZIP se podařilo rozbalit</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#7-kontrola-zda-není-použit-bom-byte-order-mark">7</td>
</tr>
<tr class="odd">
<td>ZIP se nepodařilo rozbalit</td>
<td>chyba</td>
<td>400120</td>
<td>Soubor ZIP se nepodařilo rozbalit.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-6"></span><span id="anchor-7"></span>3 Kontrola, zda ZIP obsahuje právě jeden adresář

<td>Požadavek NSESSS 9.2.11.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno
je shodné s názvem ZIP souboru</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#4-kontrola-zda-sip-obsahuje-soubor-metsxml">4</td>
</tr>
<tr class="odd">
<td>Zip po rozbalení neobsahuje právě jeden adresář</td>
<td>chyba</td>
<td>400130</td>
<td>Obsah zip souboru není v jediném adresáři.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno
není shodné s názvem ZIP souboru</td>
<td>chyba</td>
<td>400140</td>
<td>Jméno root adresáře v zip souboru musí být shodné se jménem zip
souboru až na extenzi. Není tomu tak.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-8"></span>4 Kontrola, zda SIP obsahuje soubor mets.xml

<td>Požadavek NSESSS 9.2.6.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>SIP obsahuje mets.xml</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#5-kontrola-zda-sip-obsahuje-mimo-podadresář-komponenty-jiný-soubor-než-metsxml">5</a></td>
</tr>
<tr class="odd">
<td>SIP neobsahuje mets.xml</td>
<td>chyba</td>
<td>400150</td>
<td>Soubor mets.xml na očekávaném místě nebyl nalezen.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-9"></span>5 Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml

<td>Požadavek NSESSS 9.2.10.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>SIP neobsahuje mimo podadresář komponenty jiný soubor než
mets.xml</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#6-kontrola-zda-sip-obsahuje-pouze-jeden-podadresář-a-zda-se-jmenuje-komponenty">6</a></td>
</tr>
<tr class="odd">
<td>SIP obsahuje mimo podadresář komponenty jiný soubor než
mets.xml</td>
<td>chyba</td>
<td>400160</td>
<td>Na adresářové úrovni souboru mets.xml je jiný soubor nežli
mets.xml.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-10"></span>6 Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje komponenty

<td>Požadavek NSESSS 9.2.10.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>SIP neobsahuje žádný podadresář</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#7-kontrola-zda-není-použit-bom-byte-order-mark">7</td>
</tr>
<tr class="odd">
<td>SIP obsahuje právě jeden podadresář komponenty</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#7-kontrola-zda-není-použit-bom-byte-order-mark">7</td>
</tr>
<tr class="even">
<td>SIP obsahuje jiný podadresář než komponenty</td>
<td>chyba</td>
<td>400170</td>
<td>Na adresářové úrovni souboru mets.xml je jiný adresář nežli
komponenty.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

# <span id="anchor"></span>Kontroly souboru mets.xml uvnitř SIP

## <span id="anchor-11"></span><span id="anchor-12"></span>7 Kontrola, zda není použit BOM (Byte Order Mark)

<td>Požadavek NSESSS 9.2.9.</td>

<td>Dle NSeSSS je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM (Byte order mark). Ověřuje se, zda soubor nezačíná skvencí bytů 0xEF 0xBB 0xBF (UTF-8), 0xFE 0xFF (UTF-16 big endian) nebo 0xFF0xFE (UTF-16 little endian).</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Nenalezen BOM</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#8-zjištění-verze-nsesss-dle-xml">8</a></td>
</tr>
<tr class="odd">
<td>Nalezen BOM</td>
<td>chyba</td>
<td>400310</td>
<td>Nalezen BOM (Byte Order Mark). Dle NSeSSS (požadavek 9.2.9 ) je
znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-13"></span><span id="anchor-14"></span>8 Zjištění verze NSeSSS dle XML

<td>Zjišťuje se, zda je zaslaný SIP vytvořený dle verze 2, 3 či 4 NSESSS. Zjišťuje se výskyt řetězce xmlns:nsesss=“<http://www.mvcr.cz/nses>
ss/v1“, xmlns:nsesss=“<http://www.mvcr.cz/nsesss/v2>“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ v elementu &lt;mets:mets&gt;
nebo xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“.</td>

<table>
<tbody>
<tr class="odd">
<td></td>
<td>chyba</td>
<td>400400</td>
<td>Nepodařilo se načíst mets.xml jako textový soubor.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td></td>
<td>chyba</td>
<td>400410</td>
<td>mets.xml neobsahuje element &lt;mets:mets&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>XML obsahuje řetězec
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“</td>
<td>chyba</td>
<td>400420</td>
<td>SIP je vytvořen dle verze 1 NSESSS, což není přípustné.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>XML obsahuje řetězec
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“</td>
<td>chyba</td>
<td>400430</td>
<td>SIP je vytvořen dle verze 2 NSeSSS (VMV 64/2012), což není
přípustné. Od 4. 7. 2018 musí být SIP tvořen dle aktuální verze NSeSSS
(VMV 57/2017) nebo MV 42/2023).</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>XML obsahuje řetězec
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>Kontroly pokračují podle pravidel podle VMV 57/2017</td>
</tr>
<tr class="even">
<td>XML obsahuje řetězec
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#9-kontrola-délky-názvu-sip">9</a></td>
</tr>
<tr class="odd">
<td>XML neobsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“,
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“,
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ ani řetězec
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“</td>
<td>chyba</td>
<td>400440</td>
<td>Nepodařilo se zjistit verzi NSeSSS</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-15"></span>9 Kontrola délky názvu SIP

<td>SIP, že obsahuje pouze pouze písmena latinské abecedy bez diakritiky, čísla a znaky „\_“ (podtržítko) a „–“ (pomlčka) a jeho délka nepřekročí 64 znaků.<td>

<span id="anchor-18"></span>Požadavek NSESSS 9.2.12.

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Název je kratší než 65 znaků a neobsahuje znaky s diakritikou</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#10-načtení-xml">10</a></td>
</tr>
<tr class="odd">
<td>Název je delší než 64 znaků</td>
<td>chyba</td>
<td>400180</td>
<td>Délka názvu SIP je delší než povolených 64 znaků (NSESSS
9.2.12).</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Zip obsahuje znaky s diakritikou</td>
<td>chyba</td>
<td>400190</td>
<td>Jméno názvu SIP obsahuje nepovolené znaky.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-19"></span><span id="anchor-20"></span>10 Načtení XML

<td>Spolu s načtením dojde k validaci proti XSD. Pokud je ve schemaLocation správný odkaz, použijí se soubory z lokálního disku. V opačném případě se pokusí načíst soubory z odkazů.</td>

<table>
<tbody>
<tr class="odd">
<td>XML načteno</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#11-kontrola-zda-je-deklarováno-kódování-znaková-sada-xml-dokumentu-v-utf-8">11</a></td>
</tr>
<tr class="even">
<td>Timeout při načítání</td>
<td>chyba</td>
<td>400330</td>
<td>Time out při čtení xml souboru.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>XML se nepodařilo načíst z důvodu chybné struktury XML</td>
<td>chyba</td>
<td>400450</td>
<td>Nepodařilo se načíst xml z důvodu chybné struktury xml.</td>
<<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Nepodařilo se načíst XML</td>
<td>chyba</td>
<td>400310</td>
<td>Nepodařilo se načíst XML</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-21"></span><span id="anchor-22"></span>11 Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8

<td>Požadavek NSESSS 9.2.9</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Deklarováno kódování UTF-8</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#12-kontrola-zda-xml-obsahuje-právě-jeden-kořenový-element">12</a></td>
</tr>
<tr class="odd">
<td>Deklarováno je jiné kódování než UTF-8</td>
<td>chyba</td>
<td>400210</td>
<td>V dokumentu je deklarována jiná znaková sada než UTF8.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-23"></span><span id="anchor-24"></span>12 Kontrola, zda XML obsahuje právě jeden kořenový element

<td>Požadavek NSESSS, příloha 2</td>

<td>Pakliže jde o elektronicky podepsaný XML soubor, posuzuje se až obsah
elementu &lt;ds:Object&gt;.</td>

<table>
<tbody>
<tr class="odd">
<td>XML obsahuje kořenový element &lt;mets:mets&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#13-element-metsmets-kontroly-přítomnosti-atributů-a-jejich-hodnot">13</a></td>
</tr>
<tr class="even">
<td>XML neobsahuje kořenový element &lt;mets:mets&gt;</td>
<td>chyba</td>
<td>410010</td>
<td>SIP XML neobsahuje element &lt;mets:mets&gt;</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-25"></span><span id="anchor-26"></span>13 Element &lt;mets:mets&gt; kontroly přítomnosti atributů a jejich hodnot

<td>Kapitola obsahuje testy atributů elementu &lt;mets:mets&gt;. Kompletní testování může skončit dvěma výsledky a zahajuje se testem <a href="#131-kontrola-atributu-xsischemalocation">13.1</a><td>

### <span id="anchor-27"></span><span id="anchor-28"></span>13.1 Kontrola atributu xsi:schemaLocation

<td>Dle přílohy NSESSS č. 2, bod 1.1. má být hodnota atributu:</td>

<td>"<http://www.loc.gov/METS/></td>
<td><http://www.loc.gov/standards/mets/mets.xsd></td>

<td><http://www.mvcr.cz/nsesss/v4><td>
<td><https://www.mvcr.cz/nsesss/v4/nsesss.xsd></td>

<td>http://www.mvcr.cz/nsesss/2023/log<td>
<td><https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd></td>

<table>
<tbody>
<tr class="odd">
<td>SchemaLocation odpovídá výše uvedeným zněním</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#132-kontrola-atributu-xmlnsnsesss">13.2</a></td>
</tr>
<tr class="even">
<td>SchemaLocation se liší.</td>
<td>chyba</td>
<td>410030</td>
<td>Atribut xsi:schemaLocation je v elementu &lt;mets:mets&gt; uveden,
ale jeho hodnota není rovna "http://www.loc.gov/METS/
http://www.loc.gov/standards/mets/mets.xsd http://www.mvcr.cz/nsesss/v4
http://www.mvcr.cz/nsesss/v4/nsesss.xsd
http://www.mvcr.cz/nsesss/2023/log
https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd“</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>SchemaLocation není uvedeno</td>
<td>chyba</td>
<td>410020</td>
<td>Atribut xsi:schemaLocation není v elementu &lt;mets:mets&gt;uveden</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-29"></span><span id="anchor-30"></span>13.2 Kontrola atributu xmlns:nsesss

<td>Atribut má mít hodnotu: "[http://www.mvcr.cz/nsesss/v4](https://www.mvcr.cz/nsesss/v4)".</td>
<td>Požadavek NSESSS, příloha č. 2, bod 1.1.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut má hodnotu "https://www.mvcr.cz/nsesss/v4"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#133-kontrola-atributu-xmlnsmets">13.3</a></td>
</tr>
<tr class="odd">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410050</td>
<td>Atribut xmlns:nsesss je uveden, ale nemá hodnotu
"http://www.mvcr.cz/nsesss/v4"</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410040</td>
<td>Atribut xmlns:nsesss není v elementu &lt;mets:mets&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-31"></span><span id="anchor-32"></span>13.3 Kontrola atributu xmlns:mets

<td>Atribut má mít hodnotu "<http://www.loc.gov/METS/>".</td>

<td>Požadavek NSESSS, příloha č. 2, bod 1.1.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut má hodnotu "http://www.loc.gov/METS/"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#134-kontrola-atributu-xmlnstp">13.4</a></td>
</tr>
<tr class="odd">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410070</td>
<td>Atribut xmlns:mets je uveden, ale nemá hodnotu
"http://www.loc.gov/METS/"</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410060</td>
<td>Atribut xmlns:mets není v elementu &lt;mets:mets&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-33"></span><span id="anchor-34"></span>13.4 Kontrola atributu xmlns:tp

<td>Atribut má mít hodnotu " <http://www.mvcr.cz/nsesss/2023/log>". Požadavek NSESSS, příloha č. 2bod 1.1.<td>

<table>
<tbody>
<tr class="odd">
<td>Atribut má hodnotu "http://www.w3.org/2001/XMLSchema-instance"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#135-kontrola-atributu-xmlnsxlink">13.5</a></td>
</tr>
<tr class="even">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410150</td>
<td>Atribut xmlns:tp je uveden, ale nemá hodnotu
"http://www.mvcr.cz/nsesss/2023/log"</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410140</td>
<td>Atribut xmlns:tp není v elementu &lt;mets:mets&gt; uveden.</td>
<td><a href="#30-konec">30</a></td></tr>
</tbody>
</table>

### <span id="anchor-35"></span><span id="anchor-36"></span>13.5 Kontrola atributu xmlns:xlink

<td>Atribut má mít hodnotu "<http://www.w3.org/1999/xlink>".</td>

<td>Požadavek NSESSS, příloha č. 2,bod 1.1.</td>

<table>
<tbody>
<tr class="odd">
<td>Atribut má hodnotu "http://www.w3.org/1999/xlink"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#136-kontrola-atributu-label">13.6</a></td>
</tr>
<tr class="even">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410110</td>
<td>Atribut xmlns:xlink je uveden, ale nemá hodnotu
"http://www.w3.org/1999/xlink"</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410100</td>
<td>Atribut xmlns:xlink není v elementu &lt;mets:mets&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-37"></span><span id="anchor-38"></span>13.6 Kontrola atributu LABEL

<td>Atribut má mít hodnotu „Datový balíček pro provedení skartačního řízení" nebo "Datový balíček pro předávání dokumentů a jejich metadat do archivu". Požadavek NSESSS, příloha č. 2, bod 1.1.</td>

<table>
<tbody>
<tr class="odd">
<td>Atribut má hodnotu "Datový balíček pro předávání dokumentů a jejich
metadat do archivu"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut má hodnotu „Datový balíček pro provedení skartačního řízení"
a jedná o posouzení SIPu pro skartační řízení</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#137-kontrola-atributu-objid">13.7</a></td>
</tr>
<tr class="odd">
<td>Atribut má hodnotu „Datový balíček pro provedení skartačního řízení"
a jedná se o předání do archivu</td>
<td>chyba</td>
<td>410180</td>
<td>SIP je kontrolován jako SIP pro předání do archivu, podle hodnoty
atributu LABEL je to skartační SIP (LABEL="Datový balíček pro provedení
skartačního řízení").</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410170</td>
<td>Atribut LABEL je uveden, ale nemá hodnotu „Datový balíček pro
provedení skartačního řízení" nebo "Datový balíček pro předávání
dokumentů a jejich metadat do archivu"</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410160</td>
<td>Atribut LABEL není v elementu &lt;mets:mets&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-39"></span><span id="anchor-40"></span>13.7 Kontrola atributu OBJID

<td>OBJID identifikuje balíček SIP. Jde o jedinečný identifikátor balíčku v rámci původce. Jeho konstrukce není předepsána.</td>

<td>Požadavek NSESSS, příloha č. 2, bod 1.1.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut je uveden a jeho hodnota není prázdná</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#14-kontrola-zda-potomci-elementumetsmets-kromě-elementu-nssessjineudaje-neobsahují-atribut-xmlns">14</a></td>
</tr>
<tr class="odd">
<td>Atribut je uveden, ale jeho hodnota je prázdná</td>
<td>chyba</td>
<td>410210</td>
<td>Atribut OBJID je uveden, ale jeho hodnota je prázdná.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410200</td>
<td>Atribut OBJID není v elementu &lt;mets:mets&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-41"></span><span id="anchor-42"></span>14 Kontrola zda potomci elementu&lt;mets:mets&gt;, kromě elementu &lt;nssess:jineudaje&gt; neobsahují atribut xmlns

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Potomci elementu &lt;mets:mets&gt;, kromě elementu
&lt;nssess:jineudaje&gt;, neobsahují atribut xmlns</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#15-kontrola-validity-xml-dokumentu-proti-schématům-metsxsd-a-nsesssxsd">15</a></td>
</tr>
<tr class="odd">
<td>Alespoň jeden potomek elementu &lt;mets:mets&gt;, kromě elementu
&lt;nssess:jineudaje&gt;, obsahuje atribut xmlns</td>
<td>chyba</td>
<td>410500</td>
<td>Element <em>jmenoElementu</em> nesmí obsahovat atribut xmlns.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-43"></span><span id="anchor-44"></span>15 Kontrola validity xml dokumentu proti schématům mets.xsd a nsesss.xsd

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>XML dokument je validní vůči xsd schématům</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#16-kontroly-podle-pravidel-uvedených-v-příloze-č-2-jež-upravují-pravidla-uvedená-ve-schématu-metsxsd-a-další-kontroly-z-toho-vyplývající">16</a></td>
</tr>
<tr class="odd">
<td>XML dokument není validní vůči xsd schématům</td>
<td>chyba</td>
<td>417010</td>
<td>Text hlášení poskytne Microsoft validátor a liší se případ od
případu.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Upozornění během validace XML dokumentu vůči xsd schématům</td>
<td>upozornění</td>
<td>417015</td>
<td>Text hlášení poskytne Microsoft validátor a liší se případ od
případu.</td>
<td><a href="#16-kontroly-podle-pravidel-uvedených-v-příloze-č-2-jež-upravují-pravidla-uvedená-ve-schématu-metsxsd-a-další-kontroly-z-toho-vyplývající">16</a></td>
</tr>
<tr class="odd">
<td>Digitální podpis XML dokument není validní vůči xsd schématům</td>
<td>chyba</td>
<td>417030</td>
<td>Text hlášení poskytne Microsoft validátor a liší se případ od
případu.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Upozornění během validace digitálního podpisu XML dokumentu vůči xsd
schématům</td>
<td>upozornění</td>
<td>417040</td>
<td>Text hlášení poskytne Microsoft validátor a liší se případ od
případu.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td><p>Time out při kontrole v alidity xml</p>
<p>dokumentu proti schématům mets.xsd a nsesss.xsd</p></td>
<td>chyba</td>
<td>417020</td>
<td><p>Time out při kontrole v alidity xml</p>
<p>dokumentu proti schématům mets.xsd a nsesss.xsd</p></td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-45"></span><span id="anchor-46"></span>16 Kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající

<td>Kapitola obsahuje podle pravidel uvedených v příloze č. 3, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem <td><a href="#161-kontrola-zda-element-metsmets-obsahuje-dceřiný-element-metsmetshdr">16.1</a></td> kontrolou zda element &lt;mets:mets&gt; obsahuje dceřiný element &lt;mets:metsHdr&gt;.<td>

### <span id="anchor-48"></span><span id="anchor-47"></span>16.1 Kontrola zda element &lt;mets:mets&gt; obsahuje dceřiný element &lt;mets:metsHdr&gt;

<td>Požadavek NSESSS, příloha 2, bod 1.2.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>&lt;mets:metsHdr&gt; je obsažen</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1611-kontrola-atributu-lastmoddate-zda-je-v-elementu-metsmetshdr-uveden">16.1.1</a></td>
</tr>
<tr class="odd">
<td>&lt;mets:metsHdr&gt; není obsažen</td>
<td>chyba</td>
<td>420010</td>
<td>Element&lt;mets:mets&gt;neobsahuje dceřiný element
&lt;mets:metsHdr&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-49"></span><span id="anchor-50"></span>16.1.1 Kontrola atributů v &lt;mets:metsHdr&gt;

<td>Požadavek NSESSS, příloha 2, bod 1.2.</td>

#### <span id="anchor-51"></span><span id="anchor-52"></span>16.1.1 Kontrola atributu LASTMODDATE, zda je v elementu &lt;mets:metsHdr&gt; uveden.

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut LASTMODDATE je v elementu &lt;mets:metsHdr&gt; uveden a
datum je validní dle normy ISO 8601</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1612-kontrola-atributu-createdate-zda-je-v-elementu-metsmetshdr-uveden">16.1.2</a></td>
</tr>
<tr class="odd">
<td>Atribut LASTMODDATE není v elementu &lt;mets:metsHdr&gt;
uveden.</td>
<td>chyba</td>
<td>421010</td>
<td>Atribut LASTMODDATE není v elementu &lt;mets:metsHdr&gt;
uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-53"></span><span id="anchor-54"></span>16.1.2 Kontrola atributu CREATEDATE, zda je v elementu &lt;mets:metsHdr&gt; uveden.

<table>
<tbody>
<tr class="odd">
<td>Atribut CREATEDATE je v elementu &lt;mets:metsHdr&gt; uveden a datum je validní dle normy ISO 8601</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1613-kontrola-atributu-type-že-jeho-hodnota-je-organization-nebo-individual">16.1.3</a></td>
</tr>
<tr class="even">
<td>Atribut CREATEDATE není v elementu &lt;mets:metsHdr&gt; uveden.</td>
<td>chyba</td>
<td>421030</td>
<td>Atribut CREATEDATE není v elementu &lt;mets:metsHdr&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-55"></span><span id="anchor-56"></span>16.1.3 Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION“ nebo „INDIVIDUAL“

<td>Požadavek NSESSS, příloha 2, bod 1.3.</td>

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>V elementu &lt;mets:agent&gt; je hodnota atributu TYPE rovna
„ORGANIZATION“ nebo „INDIVIDUAL“.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1614-kontrola-atributu-role-že-jeho-hodnota-je-creator">16.1.4</a></td>
</tr>
<tr class="odd">
<td>V elementu &lt;mets:agent&gt; hodnota atributu TYPE není
„ORGANIZATION“ nebo „INDIVIDUAL“.</td>
<td>chyba</td>
<td>422030</td>
<td>V elementu &lt;mets:agent&gt; není hodnota atributu TYPE rovna ani
„ORGANIZATION“ ani nebo „INDIVIDUAL“.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-57"></span><span id="anchor-58"></span>16.1.4 Kontrola atributu ROLE, že jeho hodnota je „CREATOR“

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>V elementu &lt;mets:agent&gt; je hodnota atributu ROLE rovna
„CREATOR“.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1615-kontrola-zda-element-metsmetshdr-obsahuje-právě-jeden-dceřiný-element-metsagent-s-atributy-typeorganization-a-rolecreator">16.1.5</a></td>
</tr>
<tr class="odd">
<td>V elementu &lt;mets:agent&gt; hodnota atributu ROLE není rovna
„CREATOR“.</td>
<td>chyba</td>
<td>422040</td>
<td>V elementu &lt;mets:agent&gt; hodnota atributu ROLE není rovna
„CREATOR“.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-60"></span><span id="anchor-59"></span>16.1.5 Kontrola, zda element &lt;mets:metsHdr&gt; obsahuje právě jeden dceřiný element &lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“

<table>
<tbody>
<tr class="odd">
<td>Element &lt;mets:metsHdr&gt; obsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1616-kontrola-zda-element-metsmetshdr-obsahuje-dceřiný-element-metsagent-s-atributy-typeindividual-a-rolecreator">16.1.6</a></td>
</tr>
<tr class="even">
<td>Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR</td>
<td>chyba</td>
<td>422010</td>
<td>Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-62"></span><span id="anchor-61"></span>16.1.6 Kontrola, zda element &lt;mets:metsHdr&gt; obsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:metsHdr&gt; obsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1617-kontrola-atributu-id-zda-je-v-elementu-metsagent-uveden-a-jeho-hodnota-není-prázdný-řetězec">16.1.7</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“</td>
<td>chyba</td>
<td>422020</td>
<td>Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-63"></span><span id="anchor-64"></span>16.1.7 Kontrola atributu ID, zda je v elementu &lt;mets:agent&gt; uveden a jeho hodnota není prázdný řetězec

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut ID je v elementu &lt;mets:agent&gt; uveden</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1618-kontrola-zda-element-metsname-obsahuje-hodnotu">16.1.8</a></td>
</tr>
<tr class="odd">
<td>Atribut ID není v elementu &lt;mets:agent&gt; uveden.</td>
<td>chyba</td>
<td>422050</td>
<td>V elementu &lt;mets:agent&gt; není uveden atribut ID nebo jeho
hodnota je prázdný řetězec</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-66"></span><span id="anchor-65"></span>16.1.8 Kontrola, zda element &lt;mets:name&gt; obsahuje hodnotu

<td>Element &lt;mets:name&gt; je dle NSESSS povinný a jako takový by měl obsahovat neprázdnou hodnotu.</td>

<td>Požadavek NSESSS, příloha 2, bod 1.4.</td>

<table>
<tbody>
<tr class="odd">
<td>Obsah elementu &lt;mets:name&gt; obsahuje hodnotu.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#17-kontroly-logických-chyb-obsahu-xml-dokumentu">17</a></td>
</tr>
<tr class="even">
<td>Obsah elementu &lt;mets:name&gt; je prázdný</td>
<td>chyba</td>
<td>422060</td>
<td>Element &lt;mets:name&gt; není uveden nebo obsahuje prázdnou hodnotu.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-67"></span><span id="anchor-68"></span>17 Kontroly logických chyb obsahu xml dokumentu

<td>Kapitola obsahuje kontroly dle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem <a href="#171-kontrola-zda-element-metsmets-obsahuje-právě-jeden-dceřiný-element-metsdmdSec">17.1</a> kontrolou zda element &lt;mets:mets&gt; obsahuje právě jeden dceřiný element &lt;mets:dmdSec&gt;</td>

## <span id="anchor-69"></span><span id="anchor-70"></span>17.1 Kontrola, zda element &lt;mets:mets&gt; obsahuje právě jeden dceřiný element &lt;mets:dmdSec&gt;

<td>Požadavek NSESSS, příloha 2, bod 1.6.</td>

<table>
<tbody>
<tr class="odd">
<td>Element &lt;mets:mets&gt; obsahuje jeden dceřiný element&lt;mets:dmdSec&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#172-kontrola-zda-element-metsdmdsec-obsahuje-právě-jeden-dceřiný-element-metsmdwrap">17.2</a></td>
</tr>
<tr class="even">
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element&lt;mets:dmdSec&gt;.</td>
<td>chyba</td>
<td>423010</td>
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element&lt;mets:dmdSec&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element &lt;mets:dmdSec&gt;.</td>
<td>chyba</td>
<td>423020</td>
<td>Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element &lt;mets:dmdSec&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-72"></span><span id="anchor-71"></span>17.2 Kontrola, zda element &lt;mets:dmdSec&gt; obsahuje právě jeden dceřiný element &lt;mets:mdWrap&gt;

<td>Požadavek NSESSS, příloha 2, bod 1.6.</td>

<table>
<tbody>
<tr class="odd">
<td>Element &lt;mets:dmdSec&gt; obsahuje jeden dceřiný element &lt;mets:mdWrap&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1731-SIP#element-metsmdwrap---kontrola-přítomnosti-atributů-a-jejich-hodnot">17.3.1</a></td>
</tr>
<tr class="even">
<td>Element &lt;mets:dmdSec&gt; neobsahuje dceřiný element &lt;mets:mdWrap&gt;.</td>
<td>chyba</td>
<td>424000</td>
<td>Element &lt;mets:dmdSec&gt; neobsahuje dceřiný element &lt;mets:mdWrap&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>Element &lt;mets:dmdSec&gt; obsahuje více než jeden dceřiný element &lt;mets:mdWrap&gt;</td>
<td>chyba</td>
<td>424010</td>
<td>Element &lt;mets:dmdSec&gt; obsahuje více než jeden dceřiný element &lt;mets:mdWrap&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-74"></span>17.3 Element &lt;mets:mdWrap&gt; - kontrola přítomnosti atributů a jejich hodnot

<td>Požadavek NSESSS, příloha 2, bod 1.7.</td>

#### <span id="anchor-73"></span><span id="anchor-75"></span>17.3.1 Kontrola atributu MDTYPEVERSION, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "4.0"

<table>
<tbody>
<tr class="odd">
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "4.0"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1732-kontrola-atributu-othermdtype-zda-je-v-elementu-metsmdwrap-uveden-a-jeho-hodnota-je-nsesss">17.3.2</a></td>
</tr>
<tr class="even">
<td>Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt;
uveden.</td>
<td>chyba</td>
<td>424020</td>
<td>Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt;
uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "4.0".</td>
<td>chyba</td>
<td>424030</td>
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "4.0".</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-76"></span><span id="anchor-77"></span>17.3.2 Kontrola atributu OTHERMDTYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "NSESSS"

<table>
<tbody>
<tr class="odd">
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho
hodnota je "NSESSS"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1733-kontrola-atributu-mdtype-zda-je-jeho-hodnota-other"</a>17.3.3</td>
</tr>
<tr class="even">
<td>Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>chyba</td>
<td>424040</td>
<td>Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "NSESSS".</td>
<td>chyba</td>
<td>424050</td>
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "NSESSS".</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-78"></span><span id="anchor-79"></span>1.7.3.3 Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "OTHER"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#1734-kontrola-atributu-mimetype-zda-je-v-elementu-metsmdwrap-uveden-a-jeho-hodnota-je-textxml"></a>17.3.4</td>
</tr>
<tr class="odd">
<td>Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden</td>
<td>chyba</td>
<td>424060</td>
<td>Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "OTHER".</td>
<td>chyba</td>
<td>424070</td>
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "OTHER".</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

#### <span id="anchor-80"></span><span id="anchor-81"></span>17.3.4 Kontrola atributu MIMETYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "text/xml"

<table>
<tbody>
<tr class="odd">
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho
hodnota je "text/xml"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#174-kontrola-zda-element-metsmdwrap-obsahuje-právě-jeden-dceřiný-element-metsxmldata"></a>17.4</td>
</tr>
<tr class="even">
<td>Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>chyba</td>
<td>424080</td>
<td>Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="odd">
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "text/xml".</td>
<td>chyba</td>
<td>424090</td>
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "text/xml".</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-82"></span><span id="anchor-83"></span>17.4 Kontrola, zda element &lt;mets:mdWrap&gt; obsahuje právě jeden dceřiný element &lt;mets:xmlData&gt;

Požadavek NSESSS, příloha 2, bod 1.8.

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:mdWrap&gt; obsahuje jeden dceřiný element
&lt;mets:xmlData&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#175-kontrola-zda-element-metsxmldata-obsahuje-pouze-elementy-nsesssdokument-nebo-nsesssspis-nebo-nsesssdil">17.5</a></td>
</tr>
<tr class="odd">
<td>Element &lt;mets:mdWrap&gt; neobsahuje dceřiný element
&lt;mets:xmlData&gt;.</td>
<td>chyba</td>
<td>425000</td>
<td>Element &lt;mets:mdWrap&gt; neobsahuje dceřiný element
&lt;mets:xmlData&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Element &lt;mets:mdWrap&gt; obsahuje více než jeden dceřiný element
&lt;mets:xmlData&gt;.</td>
<td>chyba</td>
<td>425010</td>
<td>Element &lt;mets:mdWrap&gt; obsahuje více než jeden dceřiný element
&lt;mets:xmlData&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-87"></span><span id="anchor-84"></span>17.5 Kontrola, zda element &lt;mets:xmlData&gt; obsahuje pouze elementy &lt;nsesss:Dokument&gt; nebo &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;

Požadavek NSESSS, bod 1.4; příloha 2, bod 1.8.

<table>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:xmlData&gt; neobsahuje jiný typ dceřiného elementu,
než je &lt;nsesss:Dokument&gt; nebo &lt;nsesss:Spis&gt; nebo
&lt;nsesss:Dil&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#18-kontrola-zda-element-metsmets-obsahuje-alespoň-jeden-dceřiný-element-metsamdsec"><a/>18</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:xmlData&gt; obsahuje jiný typ elementu, než je
element typu &lt;nsesss:Dokument&gt;, &lt;nsesss:Spis&gt; nebo
&lt;nsesss:Dil&gt;.</td>
<td>chyba</td>
<td>425020</td>
<td>Element &lt;mets:xmlData&gt; obsahuje jiný typ elementu, než je
element typu &lt;nsesss:Dokument&gt;, &lt;nsesss:Spis&gt; nebo
&lt;nsesss:Dil&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

## <span id="anchor-88"></span><span id="anchor-89"></span>18 Kontrola, zda element &lt;mets:mets&gt; obsahuje alespoň jeden dceřiný element &lt;mets:amdSec&gt;

Požadavek NSESSS, příloha 2, bod 1.9

<table>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:mets&gt; obsahuje alespoň jeden dceřiný element
&lt;mets:amdSec&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#181-kontrola-zda-je-atribut-id-elementu-metsamdsec-vyplněn">18.1</a></td>
</tr>
<tr class="odd">
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element
&lt;mets:amdSec&gt;.</td>
<td>chyba</td>
<td>430010</td>
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element
&lt;mets:amdSec&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-91"></span><span id="anchor-90"></span>18.1 Kontrola, zda je atribut ID elementu &lt;mets:amdSec&gt; vyplněn

<table>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut ID TAGu &lt;mets:amdSec&gt; je vyplněn.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#182-kontrola-zda-element-metsamdsec-obsahuje-právě-jeden-dceřiný-element-metsdigiprovmd">18.2</a></td>
</tr>
<tr class="odd">
<td>Atribut ID TAGu &lt;mets:amdSec&gt; chybí nebo není vyplněn.</td>
<td>chyba</td>
<td>430020</td>
<td>Atribut ID elementu &lt;mets:amdSec&gt; chybí nebo není
vyplněn.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>

### <span id="anchor-92"></span><span id="anchor-93"></span>18.2 Kontrola, zda element &lt;mets:amdSec&gt; obsahuje právě jeden dceřiný element &lt;mets:digiprovMD&gt;

Požadavek NSESSS, příloha 2, bod 1.10

<table>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:amdSec&gt; obsahuje dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#anchor-94">TBD</a></td>
</tr>
<tr class="odd">
<td>Element &lt;mets:amdSec&gt; neobsahuje dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td>chyba</td>
<td>431010</td>
<td>Element &lt;mets:amdSec&gt; neobsahuje dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
<tr class="even">
<td>Element &lt;mets:amdSec&gt; obsahuje více než jeden dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td>chyba</td>
<td>431020</td>
<td>Element &lt;mets:amdSec&gt; obsahuje více než jeden dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td><a href="#30-konec">30</a></td>
</tr>
</tbody>
</table>