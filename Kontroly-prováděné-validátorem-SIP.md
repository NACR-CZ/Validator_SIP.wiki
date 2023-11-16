Pravidla pro validaci SIP, verze 04.02.07

**Obsah**

[Přehled změn 7](#přehled-změn)

1 [Kontrola, zda je posuzovaný SIP adresář nebo ZIP
8](#__RefNumPara__51629_439631637)

2 [Kontrola, zda lze ZIP rozbalit
8](#__RefHeading___Toc11906_1604854354)

3 [Kontrola, zda ZIP obsahuje právě jeden adresář
8](#__RefHeading___Toc6501_2978758429)

4 [Kontrola, zda SIP obsahuje soubor mets.xml
9](#__RefHeading___Toc14361_189178154)

5 [Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než
mets.xml 9](#__RefHeading___Toc14364_189178154)

6 [Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje
komponenty 9](#__RefHeading___Toc13524_336557719)

7 [Kontrola, zda není použit BOM (Byte Order Mark)
9](#__RefNumPara__51627_439631637_kopie_1)

8 [Zjištění verze NSeSSS dle XML
10](#__RefHeading___Toc14311_2978758429)

9 [Kontrola délky názvu SIP
11](#__RefHeading___Toc47755_1706364036_kopie)

10 [Načtení XML 11](#__RefNumPara__8641_2978758429)

11 [Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v
UTF-8 12](#__RefNumPara__8711_2978758429)

12 [Kontrola, zda XML obsahuje právě jeden kořenový element
&lt;mets:mets&gt; 12](#__RefHeading___Toc14319_2978758429)

13 [Element &lt;mets:mets&gt; kontroly přítomnosti atributů a jejich
hodnot 12](#__RefHeading___Toc14321_2978758429)

13.1 [Kontrola atributu xsi:schemaLocation
12](#__RefHeading___Toc14323_2978758429)

13.2 [Kontrola atributu xmlns:nsesss
13](#__RefHeading___Toc14325_2978758429)

13.3 [Kontrola atributu xmlns:mets
13](#__RefHeading___Toc14327_2978758429)

13.4 [Kontrola atributu xmlns:tp
14](#__RefHeading___Toc18691_2978758429)

13.5 [Kontrola atributu xmlns:xlink
14](#__RefHeading___Toc18693_2978758429)

13.6 [Kontrola atributu LABEL 14](#__RefHeading___Toc18695_2978758429)

13.7 [Kontrola atributu OBJID 15](#__RefHeading___Toc18697_2978758429)

14 [Kontrola zda potomci elementu&lt;mets:mets&gt;, kromě elementu
&lt;nssess:jineudaje&gt; neobsahují atribut xmlns
15](#__RefHeading___Toc14331_2978758429)

15 [Kontrola validity xml dokumentu proti schématům mets.xsd a
nsesss.xsd 16](#__RefNumPara__20222_1795861371)

16 [Kontroly podle pravidel uvedených v příloze č. 2, jež upravují
pravidla uvedená ve schématu mets.xsd a další kontroly z toho
vyplývající 16](#__RefHeading___Toc14335_2978758429)

16.1 [Kontrola zda element &lt;mets:mets&gt; obsahuje dceřiný element
&lt;mets:metsHdr&gt; 17](#__RefNumPara__9296_2978758429)

16.2 [Kontrola atributů v &lt;mets:metsHdr&gt;
17](#__RefHeading___Toc18699_2978758429)

16.2.1 [Kontrola atributu LASTMODDATE, zda je v elementu
&lt;mets:metsHdr&gt; uveden. 17](#__RefNumPara__25021_2009956519)

16.2.2 [Kontrola atributu CREATEDATE, zda je v elementu
&lt;mets:metsHdr&gt; uveden. 17](#__RefNumPara__25019_2009956519)

16.3 [Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION“ nebo
„INDIVIDUAL“ 18](#__RefHeading___Toc68423_439631637)

16.4 [Kontrola atributu ROLE, že jeho hodnota je „CREATOR“
18](#__RefHeading___Toc68425_439631637)

16.5 [Kontrola, zda element &lt;mets:metsHdr&gt; obsahuje právě jeden
dceřiný element &lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION“ a
ROLE=“CREATOR“ 18](#__RefNumPara__25023_2009956519)

16.6 [Kontrola, zda element &lt;mets:metsHdr&gt; obsahuje dceřiný
element &lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“
18](#__RefNumPara__34767_584926172)

16.7 [Kontrola atributu ID, zda je v elementu &lt;mets:agent&gt; uveden
a jeho hodnota není prázdný řetězec 19](#__RefNumPara__25025_2009956519)

16.8 [Kontrola, zda element &lt;mets:name&gt; obsahuje hodnotu
19](#__RefNumPara__26878_2009956519)

17 [Kontroly logických chyb obsahu xml dokumentu
19](#__RefHeading___Toc14339_2978758429)

17.1 [Kontrola, zda element &lt;mets:mets&gt; obsahuje právě jeden
dceřiný element &lt;mets:dmdSec&gt;
20](#__RefHeading___Toc33975_584926172)

17.2 [Kontrola, zda element &lt;mets:dmdSec&gt; obsahuje právě jeden
dceřiný element &lt;mets:mdWrap&gt; 20](#__RefNumPara__15285_584926172)

17.3 [Element &lt;mets:mdWrap&gt; - kontrola přítomnosti atributů a
jejich hodnot 20](#__RefHeading___Toc33979_584926172)

17.3.1 [Kontrola atributu MDTYPEVERSION, zda je v elementu
&lt;mets:mdWrap&gt; uveden a jeho hodnota je "4.0"
20](#__RefHeading___Toc33981_584926172)

17.3.2 [Kontrola atributu OTHERMDTYPE, zda je v elementu
&lt;mets:mdWrap&gt; uveden a jeho hodnota je "NSESSS"
21](#__RefHeading___Toc27166_2721303823)

17.3.3 [Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"
21](#__RefHeading___Toc27168_2721303823)

17.3.4 [Kontrola atributu MIMETYPE, zda je v elementu
&lt;mets:mdWrap&gt; uveden a jeho hodnota je "text/xml"
21](#__RefHeading___Toc28643_2721303823)

17.4 [Kontrola, zda element &lt;mets:mdWrap&gt; obsahuje právě jeden
dceřiný element &lt;mets:xmlData&gt;
22](#__RefHeading___Toc28645_2721303823)

17.5 [Kontrola, zda element &lt;mets:xmlData&gt; obsahuje pouze elementy
&lt;nsesss:Dokument&gt; nebo &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;
22](#__RefNumPara__35337_2057745147)

18 [Kontrola, zda element &lt;mets:mets&gt; obsahuje alespoň jeden
dceřiný element &lt;mets:amdSec&gt; 23](#__RefNumPara__17559_2706622409)

18.1 [Kontrola, zda je atribut ID elementu &lt;mets:amdSec&gt; vyplněn
23](#__RefNumPara__17561_2706622409)

18.2 [Kontrola, zda element &lt;mets:amdSec&gt; obsahuje právě jeden
dceřiný element &lt;mets:digiprovMD&gt;
23](#__RefHeading___Toc21297_2706622409)

18.3 [Kontrola, zda element &lt;mets:digiprovMD&gt; obsahuje právě jeden
dceřiný element &lt;mets:mdWrap&gt; 24](#__RefNumPara__13406_1010860644)

18.3.1 [Kontrola atributu MDTYPEVERSION, zda je v elementu
&lt;mets:mdWrap&gt; uveden a jeho hodnota je "4.0"
24](#__RefNumPara__13408_1010860644)

18.3.2 [Kontrola atributu OTHERMDTYPE, zda je v elementu
&lt;mets:mdWrap&gt; uveden a jeho hodnota je "TP"
24](#__RefNumPara__13410_1010860644)

18.3.3 [Kontrola atributu MDTYPE, zda je jeho hodnota "OTHER"
25](#__RefNumPara__13412_1010860644)

18.3.4 [Kontrola atributu MIMETYPE, zda je v elementu
&lt;mets:mdWrap&gt; uveden a jeho hodnota je "text/xml"
25](#__RefNumPara__13414_1010860644)

18.4 [Kontrola, zda je obsažen transakční protokol
26](#__RefNumPara__13416_1010860644)

19 [Kontrola, zda se v &lt;mets:mets&gt; vyskytuje element
&lt;mets:fileSec&gt; 26](#__RefHeading___Toc68431_439631637)

19.1 [Kontrola, zda element &lt;mets:fileGrp&gt; obsahuje alespoň jeden
element &lt;mets:file&gt; 27](#__RefHeading___Toc17060_4091241178)

19.1.1 [Kontrola atributu ID elementu &lt;mets:file&gt;
27](#__RefNumPara__16376_1010860644)

19.1.2 [Kontrola atributu DMDID elementu &lt;mets:file&gt;
28](#__RefHeading___Toc17064_4091241178)

19.1.3 [Kontrola atributu MIMETYPE elementu &lt;mets:file&gt;
28](#__RefHeading___Toc17066_4091241178)

19.1.4 [Kontrola atributu CHECKSUMTYPE elementu &lt;mets:file&gt;
29](#__RefHeading___Toc68433_439631637)

19.1.5 [Kontrola atributu CHECKSUM elementu &lt;mets:file&gt;
29](#__RefNumPara__30570_2706622409)

19.1.6 [Kontrola atributu SIZE elementu &lt;mets:file&gt;
30](#__RefHeading___Toc17072_4091241178)

19.1.7 [Kontrola atributu CREATED elementu &lt;mets:file&gt;
30](#__RefNumPara__31351_2706622409)

19.2 [Kontrola, zda element &lt;mets:file&gt; obsahuje právě jeden
dceřiný element &lt;mets:FLocat&gt;
30](#__RefHeading___Toc17076_4091241178)

19.2.1 [Kontrola atributu xlink:type
30](#__RefHeading___Toc17078_4091241178)

19.2.2 [Kontrola atributu xlink:href
31](#__RefHeading___Toc17080_4091241178)

19.2.3 [Kontrola atributu LOCTYPE
31](#__RefHeading___Toc17082_4091241178)

19.3 [Kontrola, zda soubor uvedený v atributu xlink:href elementu FLocat
existuje 32](#__RefNumPara__34471_2706622409)

19.4 [Kontrola, zda je na soubor v adresáři komponenty odkazováno v
atributu xlink:href některého z elementů &lt;mets:FLocat&gt;
32](#__RefHeading___Toc17086_4091241178)

19.5 [Ověření kontrolních součtů souborů
32](#__RefNumPara__36053_2706622409)

19.6 [Ověření, zda je velikost souboru shodná s hodnotou v atributu SIZE
32](#__RefHeading___Toc17090_4091241178)

19.7 [Ověření, zda formát souboru odpovídá mimetype
33](#__RefHeading___Toc17092_4091241178)

20 [Kontrola, zda element &lt;mets:mets&gt; obsahuje právě jeden dceřiný
element &lt;mets:structMap&gt; 33](#__RefHeading___Toc33983_584926172)

20.1 [Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut DMDID
33](#__RefNumPara__21695_1010860644)

20.2 [Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut ADMID
a jeho hodnoty 34](#__RefHeading___Toc21324_2706622409)

20.3 [Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut Type
a obsahuje přípustnou hodnotu "spisový plán", "věcná skupina", "typový
spis", "součást", "dil", "spis", "dokument", "komponenta"
34](#__RefNumPara__21328_2706622409)

20.4 [Kontrola, zda mateřskou entitou elementu &lt;mets:fprt&gt; je
element &lt;mets:div&gt; s atributem Type=“komponenta“
35](#__RefHeading___Toc25238_527687288)

20.5 [Kontrola atributu FILEID v elementu &lt;mets:fptr&gt;
35](#__RefHeading___Toc17054_4091241178)

21 [Kontrola, zda zanoření elementů v sekci &lt;mets:structMap&gt;
odpovídá NS. Spisový plán má více věcných skupin. Věcné skupiny maj
spisy nebo typové spisy nebo dokumenty. Typové spisy mají díly. Spisy a
díly mají dokumenty. Dokumenty mají bin. Komponenty
36](#__RefNumPara__21291_2706622409)

22 [Kontrola, zda element &lt;nsesss:Dokument&gt;, jehož předkem je
element &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt; neobsahuje v sekci
&lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;
39](#__RefHeading___Toc68435_439631637)

23 [Porovnání zda část spisového plánu od entity spisový plán po entitu
dokument uvedená v sekci &lt;mets:structMap&gt; se shoduje s částí
spisového plánu uvedeného ve jmenném prostoru nsesss v sekci
&lt;mets:dmdSec&gt; 39](#__RefHeading___Toc68437_439631637)

24 [Kontrola, zda přiložený soubor uvedený v sekci &lt;mets:file&gt;
patří do stejné nsesss:Komponenta jako jeho obraz uveden ve strukturální
mapě v tagu &lt;mets:div&gt; 41](#__RefHeading___Toc53729_1795861371)

25 [Testy obsahu 41](#__RefHeading___Toc19712_1687973178)

25.1 [Kontrola duplicity identifikátorů (včetně zdroje)
42](#__RefHeading___Toc1829_1121532968)

25.2 [Kontrola vyplnění identifikátorů
42](#__RefNumPara__16020_2978758429)

25.3 [Kontrola vyplnění zdroje u &lt;nsesss:Identifikator&gt;
42](#__RefNumPara__17921_2978758429)

25.4 [Kontrola vyplnění evidenčního čísla spisu a dokumentu.
43](#__RefHeading___Toc47763_1706364036)

25.5 [Kontrola vyplnění pořadového čísla dokumentu, pod nímž je evidován
v elektronickém systému spisové služby
43](#__RefHeading___Toc47765_1706364036)

25.6 [Kontrola vyplnění jména ze jmenného rejstříku
44](#__RefHeading___Toc47769_1706364036)

25.7 [Kontrola ukládací jednotky u analogových dokumentů
44](#__RefNumPara__36744_2057745147)

25.8 [Kontrola umístění u spisu 45](#__RefHeading___Toc23966_527687288)

25.9 [Dokument bez komponent musí být označen jako analogový
45](#__RefNumPara__16443_2978758429)

25.10 [Seskupení obsahující analogový dokument musí mít element
&lt;nsesss:AnalogovyDokument&gt; s hodnotou ano
46](#__RefHeading___Toc1837_1121532968)

25.11 [Kontrola komponent u digitálního dokumentu
46](#__RefNumPara__66258_439631637)

26 [Kontroly související se skartační lhůtou
47](#__RefHeading___Toc19720_1687973178)

26.1 [Kontrola, zda je u základní entity uveden tag
&lt;nsesss:DataceVyrazeni&gt; 47](#__RefHeading___Toc53733_1795861371)

26.2 [Kontrola, zda je správně uveden rok skartační operace Dokumentu
48](#__RefHeading___Toc19722_1687973178)

26.3 [Kontrola, zda je správně uveden rok skartační operace Dílu nebo
Spisu 48](#__RefNumPara__85019_1786938960)

26.4 [Kontrola, zda nastal rok skartační operace základní entity
49](#__RefHeading___Toc19726_1687973178)

27 [Kontroly související se skartačním řízením
49](#__RefHeading___Toc53735_1795861371)

27.1 [Kontrola, zda jsou vyřešeny konflikty skartačních režimů –
skartační znaky 49](#__RefHeading___Toc19728_1687973178)

27.2 [Kontrola, zda mateřská entita obsahuje skartační režim
50](#__RefHeading___Toc19730_1687973178)

27.3 [Kontrola, zda dokument jako základní entita obsahuje element
Vyřízení 51](#__RefHeading___Toc19732_1687973178)

27.4 [Kontrola souslednosti data otevření a uzavření entity
51](#__RefHeading___Toc19734_1687973178)

27.5 [Kontrola použití elementu SkartacniRizeni u základní entity
51](#__RefHeading___Toc19736_1687973178)

27.6 [Kontrola souladu datace elementu SkartacniRizeni vs.
RokSkartacniOperace 52](#__RefHeading___Toc19738_1687973178)

27.7 [Kontrola roku skartačního řízení
53](#__RefHeading___Toc19740_1687973178)

27.8 [Kontrola časových údajů Určeného časového období
53](#__RefHeading___Toc19742_1687973178)

27.8.1 [Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden
dětský element &lt;nsesss:DatumDo&gt;, potom je jeho hodnota větší než
&lt;nsesss:DatumOd&gt;. 53](#__RefNumPara__62218_3243952077)

27.8.2 [Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden
dětský element &lt;nsesss:MesicDo&gt;, potom je jeho hodnota větší než
&lt;nsesss:MesicOd&gt;. 54](#__RefNumPara__63003_3243952077)

27.8.3 [Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden
dětský element &lt;nsesss:RokDo&gt;, potom je jeho hodnota větší než
&lt;nsesss:RokOd&gt;. 54](#__RefNumPara__63005_3243952077)

27.9 [Kontrola, zda je Dokument jako základní entita zatříděn
55](#__RefHeading___Toc19746_1687973178)

27.10 [Kontrola vyplnění příjemce u odeslaného dokumentu
55](#__RefHeading___Toc19748_1687973178)

27.10.1 [Pokud existuje element &lt;nsesss:Vyrizeni&gt; a obsahuje
dětský element &lt;nsesss:DatumOdeslani&gt;, pak současně obsahuje i
element &lt;nsesss:Prijemce&gt;. 56](#__RefNumPara__63011_3243952077)

27.10.2 [Pokud existuje element &lt;nsesss:Vyrizeni&gt; a obsahuje
dětský element &lt;nsesss:Prijemce&gt;, je uveden i element
&lt;nsesss:DatumOdeslani&gt;. 56](#__RefNumPara__63013_3243952077)

27.11 [Kontrola ověření autentizačních prvků
56](#__RefHeading___Toc19756_1687973178)

27.11.1 [Kontrola přítomnosti strojového zápisu času opatření komponenty
(počítačového souboru) elektronickým podpisem, elektronickou značkou
nebo časovým razítkem. 56](#__RefNumPara__63023_3243952077)

27.11.2 [Kontrola přítomnosti strojový zápis času ověření elektronického
podpisu, elektronické značky nebo časového razítka.
57](#__RefNumPara__63025_3243952077)

27.11.3 [Kontrola přítomnosti strojového zápisu času, k němuž je
vztaženo posuzování platnosti elektronického podpisu, elektronické
značky nebo časového razítka. 57](#__RefNumPara__63027_3243952077)

27.11.4 [Kontrola souladu rozsahu platnosti certifikátu elektronického
podpisu, elektronické značky nebo časového razítka.
57](#__RefNumPara__63029_3243952077)

27.12 [Kontrola vyplnění hodnot názvu
58](#__RefHeading___Toc19760_1687973178)

27.13 [Upozornění na použití prvku neevidence
58](#__RefHeading___Toc19762_1687973178)

27.14 [Kontrola, zda jsou vyřešeny konflikty skartačních režimů –
skartační lhůty 59](#__RefHeading___Toc19764_1687973178)

27.15 [Kontrola spisových znaků v seskupení
59](#__RefHeading___Toc19766_1687973178)

28 [Kontrola spisového znaku 60](#__RefHeading___Toc199151_1622069679)

28.1 [Kontrola vyplnění jednoduchého spisového znaku u věcných skupin
60](#__RefHeading___Toc199153_1622069679)

28.2 [Kontrola plně určeného spisového znaku u věcné skupiny
61](#__RefHeading___Toc199155_1622069679)

28.2.1 [Kontrola spisového znaku u nejvýše postavené věcné skupiny
61](#__RefHeading___Toc26936_4049285487)

28.2.2 [Kontrola spisového znaku dceřiné věcné skupiny
61](#__RefHeading___Toc26938_4049285487)

28.3 [Kontrola struktury spisového znaku u součásti
62](#__RefHeading___Toc199157_1622069679)

28.4 [Kontrola spisového znaku u typového spisu
62](#__RefHeading___Toc199159_1622069679)

28.5 [Kontrola přítomnosti tagu UrcenoProTypovéSpisy
62](#__RefHeading___Toc23968_527687288)

28.6 [Kontrola spisového znaku u základní entity
63](#__RefHeading___Toc199161_1622069679)

28.7 [Kontrola existence křížového odkazu
63](#__RefNumPara__14706_2589438302)

28.8 [Kontrola spisového znaku entit spojených křížovým odkazem
64](#__RefHeading___Toc26425_2995305414)

29 [Kontrola komponent 64](#__RefHeading___Toc31671_2037256604)

29.1 [Pořadí komponent 65](#__RefHeading___Toc31673_2037256604)

29.2 [Pořadí a verze komponenty 65](#__RefHeading___Toc31675_2037256604)

29.3 [Pořadí a druh komponenty 66](#__RefHeading___Toc31677_2037256604)

29.4 [Forma uchování a identifikace Výstupních datových formátů
66](#__RefHeading___Toc31679_2037256604)

29.4.1 [Kontejnerové formáty v SIPUKontejnerovými formáty jsou např.
ASiC, FO/ZFO, EML, ISDOCX, ZIP, PDF/A a lze je přidávat do SIP jako
samostatnou komponentu s vyznačením formy uchování „*kontejner*“
67](#__RefHeading___Toc25240_527687288)

29.4.2 [Kontrola formy uchování 68](#__RefHeading___Toc25242_527687288)

30 [Validace pro potřeby skartačního řízení
70](#__RefHeading___Toc31655_2721303823)

31 [SIP je validní 71](#__RefNumPara__63037_3243952077)

32 [Konec 71](#__RefNumPara__19244_1687973178)

# Přehled změn

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 82%" />
</colgroup>
<thead>
<tr class="header">
<th>verze</th>
<th>datum</th>
<th>popis změn</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>45</td>
<td></td>
<td>Výchozí podoba nové verze určené pro validaci SIP podle NSeSSS verze
4</td>
</tr>
<tr class="even">
<td>‍45.04</td>
<td></td>
<td>Zaneseny podněty P. Nimrichtrové</td>
</tr>
<tr class="odd">
<td>‍04.02.02</td>
<td>15. 9. 2023</td>
<td><p>Změna označování verze</p>
<p>Upraveny kontroly do Kontrola zda potomci elementu&lt;mets:mets&gt;,
kromě elementu &lt;nssess:jineudaje&gt; neobsahují atribut xmlns
včetně.</p></td>
</tr>
<tr class="even">
<td>‍04.02.03</td>
<td>22. 9. 2023</td>
<td>Přijaty starší změny. Doplněny nové úpravy do kapitoly 19.x
včetně</td>
</tr>
<tr class="odd">
<td>‍04.02.04</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>‍04.02.05</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>‍04.02.06</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>‍04.02.07</td>
<td></td>
<td>Odstraněny komentáře. Vypořádány změny.</td>
</tr>
<tr class="odd">
<td>‍04.02.08</td>
<td></td>
<td>Upravena podmínka 25.6 Kontrola vyplnění jména ze jmenného
rejstříku.</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__51629_439631637"
    class="anchor"></span>Kontrola, zda je posuzovaný SIP adresář nebo
    ZIP

Kontroluje se, zda má posuzovaný SIP podobu adresáře nebo je zabalen
metodou ZIP.

Požadavek NSESSS 9.2.11.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 9%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Posuzovaný SIP je adresář</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>4</td>
</tr>
<tr class="odd">
<td>Posuzovaný SIP je ZIP</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>3</td>
</tr>
<tr class="even">
<td>Posuzovaný SIP má jinou podobu</td>
<td>chyba</td>
<td>400110</td>
<td>Předložený SIP nemá podobu adresáře nebo ZIP balíku.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc11906_1604854354"
    class="anchor"></span>Kontrola, zda lze ZIP rozbalit

Kontroluje se, zda je došlý soubor typu zip. Zároveň se kontroluje, zda
přípona souboru odpovídá formátu.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 9%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>ZIP se podařilo rozbalit</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>3</td>
</tr>
<tr class="odd">
<td>ZIP se nepodařilo rozbalit</td>
<td>chyba</td>
<td>400120</td>
<td>Soubor ZIP se nepodařilo rozbalit.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc6501_2978758429"
    class="anchor"></span>Kontrola, zda ZIP obsahuje právě jeden adresář

Požadavek NSESSS 9.2.11.

<table style="width:100%;">
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno
je shodné snázvem ZIP souboru</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>4</td>
</tr>
<tr class="odd">
<td>Zip po rozbalení neobsahuje právě jeden adresář</td>
<td>chyba</td>
<td>400130</td>
<td>Obsah zip souboru není vjediném adresáři.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno
není shodné snázvem ZIP souboru</td>
<td>chyba</td>
<td>400140</td>
<td>Jméno root adresáře v zip souboru musí být shodné se jménem zip
souboru až na extenzi. Není tomu tak.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14361_189178154"
    class="anchor"></span>Kontrola, zda SIP obsahuje soubor mets.xml

Požadavek NSESSS 9.2.6.

<table style="width:100%;">
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>SIP obsahuje mets.xml</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>5</td>
</tr>
<tr class="odd">
<td>SIP neobsahuje mets.xml</td>
<td>chyba</td>
<td>400150</td>
<td>Soubor mets.xml na očekávaném místě nebyl nalezen.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14364_189178154"
    class="anchor"></span>Kontrola, zda SIP obsahuje mimo podadresář
    komponenty jiný soubor než mets.xml

Požadavek NSESSS 9.2.10.

<table style="width:100%;">
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>SIP neobsahuje mimo podadresář komponenty jiný soubor než
mets.xml</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>6</td>
</tr>
<tr class="odd">
<td>SIP obsahuje mimo podadresář komponenty jiný soubor než
mets.xml</td>
<td>chyba</td>
<td>400160</td>
<td>Na adresářové úrovni souboru mets.xml je jiný soubor nežli
mets.xml.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc13524_336557719"
    class="anchor"></span>Kontrola zda SIP obsahuje pouze jeden
    podadresář a zda se jmenuje komponenty

Požadavek NSESSS 9.2.10.

<table style="width:100%;">
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>SIP neobsahuje žádný podadresář</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>7</td>
</tr>
<tr class="odd">
<td>SIP obsahuje právě jeden podadresář komponenty</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>7</td>
</tr>
<tr class="even">
<td>SIP obsahuje jiný podadresář než komponenty</td>
<td>chyba</td>
<td>400170</td>
<td>Na adresářové úrovni souboru mets.xml je jiný adresář nežli
komponenty.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__51627_439631637_kopie_1"
    class="anchor"></span>Kontrola, zda není použit BOM (Byte Order
    Mark)

Dle NSeSSS je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8
bez BOM (Byte order mark). Ověřuje se, zda soubor nezačíná skvencí bytů
0xEF 0xBB 0xBF (UTF-8), 0xFE 0xFF (UTF-16 big endian) nebo 0xFF 0xFE
(UTF-16 little endian).

Požadavek NSESSS 9.2.9.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Nenalezen BOM</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>8</td>
</tr>
<tr class="odd">
<td>Nalezen BOM</td>
<td>chyba</td>
<td>400310</td>
<td>Nalezen BOM (Byte Order Mark). Dle NSeSSS (požadavek 9.2.9 ) je
znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14311_2978758429"
    class="anchor"></span>Zjištění verze NSeSSS dle XML

Zjišťuje se, zda je zaslaný SIP vytvořený dle verze 2, 3 či 4 NSESSS.
Zjišťuje se výskyt řetězce
xmlns:nsesss=“<http://www.mvcr.cz/nses>ss/v1“,
xmlns:nsesss=“<http://www.mvcr.cz/nsesss/v2>“,
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ velementu &lt;mets:mets&gt;
nebo xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td>chyba</td>
<td>400400</td>
<td>Nepodařilo se načíst mets.xml jako textový soubor.</td>
<td>32</td>
</tr>
<tr class="even">
<td></td>
<td>chyba</td>
<td>400410</td>
<td>mets.xml neobsahuje element &lt;mets:mets&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>XML obsahuje řetězec
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“</td>
<td>chyba</td>
<td>400420</td>
<td>SIP je vytvořen dle verze 1 NSESSS, což není přípustné.</td>
<td>32</td>
</tr>
<tr class="even">
<td>XML obsahuje řetězec
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“</td>
<td>chyba</td>
<td>400430</td>
<td>SIP je vytvořen dle verze 2 NSeSSS (VMV 64/2012), což není
přípustné. Od 4. 7. 2018 musí být SIP tvořen dle aktuální verze NSeSSS
(VMV 57/2017) nebo MV 42/2023).</td>
<td>32</td>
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
<td>9</td>
</tr>
<tr class="odd">
<td>XML neobsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“,
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“,
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ ani řetězec
xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“</td>
<td>chyba</td>
<td>400440</td>
<td>Nepodařilo se zjistit verzi NSeSSS</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc47755_1706364036_kopie"
    class="anchor"></span>Kontrola délky názvu SIP

Kontrola názvu SIP, že obsahuje pouze pouze písmena latinské abecedy bez
diakritiky, čísla a znaky „\_“ (podtržítko) a „–“ (pomlčka) a jeho délka
nepřekročí 64 znaků.

Požadavek NSESSS 9.2.12.

<table style="width:100%;">
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Název je kratší než 65 znaků a neobsahuje znaky s diakritikou</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>10</td>
</tr>
<tr class="odd">
<td>Název je delší než 64 znaků</td>
<td>chyba</td>
<td>400180</td>
<td>Délka názvu SIP je delší než povolených 64 znaků (NSESSS
9.2.12).</td>
<td>32</td>
</tr>
<tr class="even">
<td>Zip obsahuje znaky s diakritikou</td>
<td>chyba</td>
<td>400190</td>
<td>Jméno názvu SIP obsahuje nepovolené znaky.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__8641_2978758429"
    class="anchor"></span>Načtení XML

Spolu s načtením dojde k validaci proti XSD. Pokud je ve schemaLocation
správný odkaz, použijí se soubory z lokálního disku. V opačném případě
se pokusí načíst soubory z odkazů.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>XML načteno</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>11</td>
</tr>
<tr class="even">
<td>XML se nepodařilo načíst z důvodu chybné struktury XML</td>
<td>chyba</td>
<td>400450</td>
<td>Nepodařilo se načíst xml z důvodu chybné struktury xml.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__8711_2978758429"
    class="anchor"></span>Kontrola, zda je deklarováno kódování (znaková
    sada) xml dokumentu v UTF-8

Požadavek 9.2.9

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Deklarováno kódování UTF-8</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>12</td>
</tr>
<tr class="odd">
<td>Deklarováno je jiné kódování než UTF-8</td>
<td>chyba</td>
<td>400210</td>
<td>V dokumentu je deklarována jiná znaková sada než UTF8.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14319_2978758429"
    class="anchor"></span>Kontrola, zda XML obsahuje právě jeden
    kořenový element &lt;mets:mets&gt;

Požadavek NSESSS, příloha 2

Pakliže jde o elektronicky podepsaný XML soubor, posuzuje se až obsah
elementu &lt;ds:Object&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>XML obsahuje kořenový element &lt;mets:mets&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>13</td>
</tr>
<tr class="even">
<td>XML neobsahuje kořenový element &lt;mets:mets&gt;</td>
<td>chyba</td>
<td>410010</td>
<td>SIP XML neobsahuje element &lt;mets:mets&gt;</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14321_2978758429"
    class="anchor"></span>Element &lt;mets:mets&gt; kontroly přítomnosti
    atributů a jejich hodnot

Kapitola obsahuje testy atributů elementu &lt;mets:mets&gt;. Kompletní
testování může skončit dvěma výsledky a zahajuje se testem 13.1 Kontrola
atributu xsi:schemaLocation.

1.  <span id="__RefHeading___Toc14323_2978758429"
    class="anchor"></span>Kontrola atributu xsi:schemaLocation

Dle přílohy NSESSS č. 2, bod 1.1. má být hodnota atributu:

"<http://www.loc.gov/METS/> <http://www.loc.gov/standards/mets/mets.xsd>

<http://www.mvcr.cz/nsesss/v4>
<https://www.mvcr.cz/nsesss/v4/nsesss.xsd>

http://www.mvcr.cz/nsesss/2023/log
<https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd>“

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>SchemaLocation odpovídá výše uvedeným zněním</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>13.2</td>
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
<td>32</td>
</tr>
<tr class="odd">
<td>SchemaLocation není uvedeno</td>
<td>chyba</td>
<td>410020</td>
<td>Atribut xsi:schemaLocation není v elementu &lt;mets:mets&gt;
uveden</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14325_2978758429"
    class="anchor"></span>Kontrola atributu xmlns:nsesss

Atribut má mít hodnotu
"[http://www.mvcr.cz/nsesss/v4](https://www.mvcr.cz/nsesss/v4)".

Požadavek NSESSS, příloha č. 2, bod 1.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Atribut má hodnotu "https://www.mvcr.cz/nsesss/v4"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>13.3</td>
</tr>
<tr class="odd">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410050</td>
<td>Atribut xmlns:nsesss je uveden, ale nemá hodnotu
"http://www.mvcr.cz/nsesss/v4"</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410040</td>
<td>Atribut xmlns:nsesss není v elementu &lt;mets:mets&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14327_2978758429"
    class="anchor"></span>Kontrola atributu xmlns:mets

Atribut má mít hodnotu "<http://www.loc.gov/METS/>".

Požadavek NSESSS, příloha č. 2, bod 1.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Atribut má hodnotu "http://www.loc.gov/METS/"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>13.4</td>
</tr>
<tr class="odd">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410070</td>
<td>Atribut xmlns:mets je uveden, ale nemá hodnotu
"http://www.loc.gov/METS/"</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410060</td>
<td>Atribut xmlns:mets není v elementu &lt;mets:mets&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc18691_2978758429"
    class="anchor"></span>Kontrola atributu xmlns:tp

Atribut má mít hodnotu " <http://www.mvcr.cz/nsesss/2023/log>".

Požadavek NSESSS, příloha č. 2bod 1.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut má hodnotu "http://www.w3.org/2001/XMLSchema-instance"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>13.5</td>
</tr>
<tr class="even">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410150</td>
<td>Atribut xmlns:tp je uveden, ale nemá hodnotu
"http://www.mvcr.cz/nsesss/2023/log"</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410140</td>
<td>Atribut xmlns:tp není v elementu &lt;mets:mets&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc18693_2978758429"
    class="anchor"></span>Kontrola atributu xmlns:xlink

Atribut má mít hodnotu "<http://www.w3.org/1999/xlink>".

Požadavek NSESSS, příloha č. 2,bod 1.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut má hodnotu "http://www.w3.org/1999/xlink"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>13.6</td>
</tr>
<tr class="even">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410110</td>
<td>Atribut xmlns:xlink je uveden, ale nemá hodnotu
"http://www.w3.org/1999/xlink"</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410100</td>
<td>Atribut xmlns:xlink není v elementu &lt;mets:mets&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc18695_2978758429"
    class="anchor"></span>Kontrola atributu LABEL

Atribut má mít hodnotu „Datový balíček pro provedení skartačního řízení"
nebo "Datový balíček pro předávání dokumentů a jejich metadat do
archivu" . Požadavek NSESSS, příloha č. 2, bod 1.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut má hodnotu "Datový balíček pro předávání dokumentů a jejich
metadat do archivu"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>13.7</td>
</tr>
<tr class="even">
<td>Atribut má hodnotu „Datový balíček pro provedení skartačního řízení"
a jedná o posouzení SIPu pro skartační řízení</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>13.7</td>
</tr>
<tr class="odd">
<td>Atribut má hodnotu „Datový balíček pro provedení skartačního řízení"
a jedná se o předání do archivu</td>
<td>chyba</td>
<td>410180</td>
<td>SIP je kontrolován jako SIP pro předání do archivu, podle hodnoty
atributu LABEL je to skartační SIP (LABEL="Datový balíček pro provedení
skartačního řízení").</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut má jinou hodnotu</td>
<td>chyba</td>
<td>410170</td>
<td>Atribut LABEL je uveden, ale nemá hodnotu „Datový balíček pro
provedení skartačního řízení" nebo "Datový balíček pro předávání
dokumentů a jejich metadat do archivu"</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410160</td>
<td>Atribut LABEL není v elementu &lt;mets:mets&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc18697_2978758429"
    class="anchor"></span>Kontrola atributu OBJID

OBJID identifikuje balíček SIP. Jde o jedinečný identifikátor balíčku v
rámci původce. Jeho konstrukce není předepsána.

Požadavek NSESSS, příloha č. 2, bod 1.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Atribut je uveden a jeho hodnota není prázdná</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>14</td>
</tr>
<tr class="odd">
<td>Atribut je uveden, ale jeho hodnota je prázdná</td>
<td>chyba</td>
<td>410210</td>
<td>Atribut OBJID je uveden, ale jeho hodnota je prázdná.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut není uveden</td>
<td>chyba</td>
<td>410200</td>
<td>Atribut OBJID není v elementu &lt;mets:mets&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14331_2978758429"
    class="anchor"></span>Kontrola zda potomci
    elementu&lt;mets:mets&gt;, kromě elementu &lt;nssess:jineudaje&gt;
    neobsahují atribut xmlns

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Potomci elementu &lt;mets:mets&gt;, kromě elementu
&lt;nssess:jineudaje&gt;, neobsahují atribut xmlns</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>15</td>
</tr>
<tr class="odd">
<td>Alespoň jeden potomek elementu &lt;mets:mets&gt;, kromě elementu
&lt;nssess:jineudaje&gt;, obsahuje atribut xmlns</td>
<td>chyba</td>
<td>410500</td>
<td>Element <em>jmenoElementu</em> nesmí obsahovat atribut xmlns.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__20222_1795861371"
    class="anchor"></span>Kontrola validity xml dokumentu proti
    schématům mets.xsd a nsesss.xsd

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>XML dokument je validní vůči xsd schématům</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16</td>
</tr>
<tr class="odd">
<td>XML dokument není validní vůči xsd schématům</td>
<td>chyba</td>
<td>417010</td>
<td>Text hlášení poskytne Microsoft validátor a liší se případ od
případu.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Upozornění během validace XML dokumentu vůči xsd schématům</td>
<td>upozornění</td>
<td>417015</td>
<td>Text hlášení poskytne Microsoft validátor a liší se případ od
případu.</td>
<td>16</td>
</tr>
<tr class="odd">
<td>Digitální podpis XML dokument není validní vůči xsd schématům</td>
<td>chyba</td>
<td>417030</td>
<td>Text hlášení poskytne Microsoft validátor a liší se případ od
případu.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Upozornění během validace digitálního podpisu XML dokumentu vůči xsd
schématům</td>
<td>upozornění</td>
<td>417040</td>
<td>Text hlášení poskytne Microsoft validátor a liší se případ od
případu.</td>
<td>32</td>
</tr>
<tr class="odd">
<td><p>Time out při kontrole v alidity xml</p>
<p>dokumentu proti schématům mets.xsd a nsesss.xsd</p></td>
<td>chyba</td>
<td>417020</td>
<td><p>Time out při kontrole v alidity xml</p>
<p>dokumentu proti schématům mets.xsd a nsesss.xsd</p></td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14335_2978758429"
    class="anchor"></span>Kontroly podle pravidel uvedených v příloze č.
    2, jež upravují pravidla uvedená ve schématu mets.xsd a další
    kontroly z toho vyplývající

Kapitola obsahuje podle pravidel uvedených v příloze č. 3, jež upravují
pravidla uvedená ve schématu mets.xsd a další kontroly z toho
vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje
se testem 16.1 Kontrola zda element &lt;mets:mets&gt; obsahuje dceřiný
element &lt;mets:metsHdr&gt;.

1.  <span id="__RefNumPara__9296_2978758429"
    class="anchor"></span>Kontrola zda element &lt;mets:mets&gt;
    obsahuje dceřiný element &lt;mets:metsHdr&gt;

Požadavek NSESSS, příloha 2, bod 1.2.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>&lt;mets:metsHdr&gt; je obsažen</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16.2.1</td>
</tr>
<tr class="odd">
<td>&lt;mets:metsHdr&gt; není obsažen</td>
<td>chyba</td>
<td>420010</td>
<td>Element&lt;mets:mets&gt;neobsahuje dceřiný element
&lt;mets:metsHdr&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc18699_2978758429"
    class="anchor"></span>Kontrola atributů v &lt;mets:metsHdr&gt;

Požadavek NSESSS, příloha 2, bod 1.2.

1.  <span id="__RefNumPara__25021_2009956519"
    class="anchor"></span>Kontrola atributu LASTMODDATE, zda je v
    elementu &lt;mets:metsHdr&gt; uveden.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Atribut LASTMODDATE je v elementu &lt;mets:metsHdr&gt; uveden a
datum je validní dle normy ISO 8601</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16.2.2</td>
</tr>
<tr class="odd">
<td>Atribut LASTMODDATE není v elementu &lt;mets:metsHdr&gt;
uveden.</td>
<td>chyba</td>
<td>421010</td>
<td>Atribut LASTMODDATE není v elementu &lt;mets:metsHdr&gt;
uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__25019_2009956519"
    class="anchor"></span>Kontrola atributu CREATEDATE, zda je v
    elementu &lt;mets:metsHdr&gt; uveden.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut CREATEDATE je v elementu &lt;mets:metsHdr&gt; uveden a datum
je validní dle normy ISO 8601</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16.3</td>
</tr>
<tr class="even">
<td>Atribut CREATEDATE není v elementu &lt;mets:metsHdr&gt; uveden.</td>
<td>chyba</td>
<td>421030</td>
<td>Atribut CREATEDATE není v elementu &lt;mets:metsHdr&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc68423_439631637"
    class="anchor"></span>Kontrola atributu TYPE, že jeho hodnota je
    „ORGANIZATION“ nebo „INDIVIDUAL“

Požadavek NSESSS, příloha 2, bod 1.3.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>V elementu &lt;mets:agent&gt; je hodnota atributu TYPE rovna
„ORGANIZATION“ nebo „INDIVIDUAL“.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16.4</td>
</tr>
<tr class="odd">
<td>V elementu &lt;mets:agent&gt; hodnota atributu TYPE není
„ORGANIZATION“ nebo „INDIVIDUAL“.</td>
<td>chyba</td>
<td>422030</td>
<td>V elementu &lt;mets:agent&gt; není hodnota atributu TYPE rovna ani
„ORGANIZATION“ ani nebo „INDIVIDUAL“.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc68425_439631637"
    class="anchor"></span>Kontrola atributu ROLE, že jeho hodnota je
    „CREATOR“

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>V elementu &lt;mets:agent&gt; je hodnota atributu ROLE rovna
„CREATOR“.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16.5</td>
</tr>
<tr class="odd">
<td>V elementu &lt;mets:agent&gt; hodnota atributu ROLE není rovna
„CREATOR“.</td>
<td>chyba</td>
<td>422040</td>
<td>V elementu &lt;mets:agent&gt; hodnota atributu ROLE není rovna
„CREATOR“.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__25023_2009956519"
    class="anchor"></span>Kontrola, zda element &lt;mets:metsHdr&gt;
    obsahuje právě jeden dceřiný element &lt;mets:agent&gt; s atributy
    TYPE=“ORGANIZATION“ a ROLE=“CREATOR“

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Element &lt;mets:metsHdr&gt; obsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16.6</td>
</tr>
<tr class="even">
<td>Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR</td>
<td>chyba</td>
<td>422010</td>
<td>Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__34767_584926172"
    class="anchor"></span>Kontrola, zda element &lt;mets:metsHdr&gt;
    obsahuje dceřiný element &lt;mets:agent&gt; s atributy
    TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;mets:metsHdr&gt; obsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16.7</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“</td>
<td>chyba</td>
<td>422020</td>
<td>Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element
&lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__25025_2009956519"
    class="anchor"></span>Kontrola atributu ID, zda je v elementu
    &lt;mets:agent&gt; uveden a jeho hodnota není prázdný řetězec

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Atribut ID je v elementu &lt;mets:agent&gt; uveden</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>16.8</td>
</tr>
<tr class="odd">
<td>Atribut ID není v elementu &lt;mets:agent&gt; uveden.</td>
<td>chyba</td>
<td>422050</td>
<td>V elementu &lt;mets:agent&gt; není uveden atribut ID nebo jeho
hodnota je prázdný řetězec</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__26878_2009956519"
    class="anchor"></span>Kontrola, zda element &lt;mets:name&gt;
    obsahuje hodnotu

Element &lt;mets:name&gt; je dle NSESSS povinný a jako takový by měl
obsahovat neprázdnou hodnotu.

Požadavek NSESSS, příloha 2, bod 1.4.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Obsah elementu &lt;mets:name&gt; obsahuje hodnotu.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>17.1</td>
</tr>
<tr class="even">
<td>Obsah elementu &lt;mets:name&gt; je prázdný</td>
<td>chyba</td>
<td>422060</td>
<td>Element &lt;mets:name&gt; není uveden nebo obsahuje prázdnou
hodnotu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc14339_2978758429"
    class="anchor"></span>Kontroly logických chyb obsahu xml dokumentu

Kapitola obsahuje kontroly podle pravidel uvedených v příloze č. 2, jež
upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho
vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje
se testem [20](#__RefHeading___Toc33975_584926172)

1.  <span id="__RefHeading___Toc33975_584926172"
    class="anchor"></span>Kontrola, zda element &lt;mets:mets&gt;
    obsahuje právě jeden dceřiný element &lt;mets:dmdSec&gt;

Požadavek NSESSS, příloha 2, bod 1.6.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Element &lt;mets:mets&gt; obsahuje jeden dceřiný element
&lt;mets:dmdSec&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>17.2</td>
</tr>
<tr class="even">
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element
&lt;mets:dmdSec&gt;.</td>
<td>chyba</td>
<td>423010</td>
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element
&lt;mets:dmdSec&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element
&lt;mets:dmdSec&gt;.</td>
<td>chyba</td>
<td>423020</td>
<td>Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element
&lt;mets:dmdSec&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__15285_584926172"
    class="anchor"></span>Kontrola, zda element &lt;mets:dmdSec&gt;
    obsahuje právě jeden dceřiný element &lt;mets:mdWrap&gt;

Požadavek NSESSS, příloha 2, bod 1.6.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Element &lt;mets:dmdSec&gt; obsahuje jeden dceřiný element
&lt;mets:mdWrap&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>17.3.1</td>
</tr>
<tr class="even">
<td>Element &lt;mets:dmdSec&gt; neobsahuje dceřiný element
&lt;mets:mdWrap&gt;.</td>
<td>chyba</td>
<td>424000</td>
<td>Element &lt;mets:dmdSec&gt; neobsahuje dceřiný element
&lt;mets:mdWrap&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>‍Element &lt;mets:dmdSec&gt; obsahuje více než jeden dceřiný element
&lt;mets:mdWrap&gt;</td>
<td>chyba</td>
<td>424010</td>
<td>Element &lt;mets:dmdSec&gt; obsahuje více než jeden dceřiný element
&lt;mets:mdWrap&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc33979_584926172"
    class="anchor"></span>Element &lt;mets:mdWrap&gt; - kontrola
    přítomnosti atributů a jejich hodnot

Požadavek NSESSS, příloha 2, bod 1.7.

1.  <span id="__RefHeading___Toc33981_584926172"
    class="anchor"></span>Kontrola atributu MDTYPEVERSION, zda je v
    elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "4.0"

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden a
jeho hodnota je "4.0"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>17.3.2</td>
</tr>
<tr class="even">
<td>Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt;
uveden.</td>
<td>chyba</td>
<td>424020</td>
<td>Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt;
uveden.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "4.0".</td>
<td>chyba</td>
<td>424030</td>
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "4.0".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc27166_2721303823"
    class="anchor"></span>Kontrola atributu OTHERMDTYPE, zda je v
    elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "NSESSS"

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho
hodnota je "NSESSS"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>17.3.3</td>
</tr>
<tr class="even">
<td>Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>chyba</td>
<td>424040</td>
<td>Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "NSESSS".</td>
<td>chyba</td>
<td>424050</td>
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "NSESSS".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc27168_2721303823"
    class="anchor"></span>Kontrola atributu MDTYPE, zda je jeho hodnota
    "OTHER"

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodna
je "OTHER"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>17.3.4</td>
</tr>
<tr class="odd">
<td>‍Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden</td>
<td>chyba</td>
<td>424060</td>
<td>Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "OTHER".</td>
<td>chyba</td>
<td>424070</td>
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "OTHER".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc28643_2721303823"
    class="anchor"></span>Kontrola atributu MIMETYPE, zda je v elementu
    &lt;mets:mdWrap&gt; uveden a jeho hodnota je "text/xml"

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho
hodnota je "text/xml"</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>17.4</td>
</tr>
<tr class="even">
<td>Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>chyba</td>
<td>424080</td>
<td>Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "text/xml".</td>
<td>chyba</td>
<td>424090</td>
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "text/xml".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc28645_2721303823"
    class="anchor"></span>Kontrola, zda element &lt;mets:mdWrap&gt;
    obsahuje právě jeden dceřiný element &lt;mets:xmlData&gt;

Požadavek NSESSS, příloha 2, bod 1.8.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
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
<td>17.5</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:mdWrap&gt; neobsahuje dceřiný element
&lt;mets:xmlData&gt;.</td>
<td>chyba</td>
<td>425000</td>
<td>Element &lt;mets:mdWrap&gt; neobsahuje dceřiný element
&lt;mets:xmlData&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>‍Element &lt;mets:mdWrap&gt; obsahuje více než jeden dceřiný element
&lt;mets:xmlData&gt;.</td>
<td>chyba</td>
<td>425010</td>
<td>Element &lt;mets:mdWrap&gt; obsahuje více než jeden dceřiný element
&lt;mets:xmlData&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__35337_2057745147"
    class="anchor"></span>Kontrola, zda element &lt;mets:xmlData&gt;
    obsahuje pouze elementy &lt;nsesss:Dokument&gt; nebo
    &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;

Požadavek NSESSS, bod 1.4; příloha 2, bod 1.8.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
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
<td>18</td>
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
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__17559_2706622409"
    class="anchor"></span>Kontrola, zda element &lt;mets:mets&gt;
    obsahuje alespoň jeden dceřiný element &lt;mets:amdSec&gt;

Požadavek NSESSS, příloha 2, bod 1.9

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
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
<td>18.1</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element
&lt;mets:amdSec&gt;.</td>
<td>chyba</td>
<td>430010</td>
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element
&lt;mets:amdSec&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__17561_2706622409"
    class="anchor"></span>Kontrola, zda je atribut ID elementu
    &lt;mets:amdSec&gt; vyplněn

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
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
<td>18.2</td>
</tr>
<tr class="odd">
<td>Atribut ID TAGu &lt;mets:amdSec&gt; chybí nebo není vyplněn.</td>
<td>chyba</td>
<td>430020</td>
<td>Atribut ID elementu &lt;mets:amdSec&gt; chybí nebo není
vyplněn.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc21297_2706622409"
    class="anchor"></span>Kontrola, zda element &lt;mets:amdSec&gt;
    obsahuje právě jeden dceřiný element &lt;mets:digiprovMD&gt;

Požadavek NSESSS, příloha 2, bod 1.10

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;mets:amdSec&gt; obsahuje dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>18.3</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:amdSec&gt; neobsahuje dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td>chyba</td>
<td>431010</td>
<td>Element &lt;mets:amdSec&gt; neobsahuje dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:amdSec&gt; obsahuje více než jeden dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td>chyba</td>
<td>431020</td>
<td>Element &lt;mets:amdSec&gt; obsahuje více než jeden dceřiný element
&lt;mets:digiprovMD&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__13406_1010860644"
    class="anchor"></span>Kontrola, zda element &lt;mets:digiprovMD&gt;
    obsahuje právě jeden dceřiný element &lt;mets:mdWrap&gt;

Požadavek NSESSS, příloha 2, bod 1.11

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;mets:digiprovMD&gt; obsahuje jeden dceřiný element
&lt;mets:mdWrap&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>18.3.1</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:digiprovMD&gt; neobsahuje dceřiný element
&lt;mets:mdWrap&gt;.</td>
<td>chyba</td>
<td>432000</td>
<td>Element &lt;mets:digiprovMD&gt; neobsahuje dceřiný element
&lt;mets:mdWrap&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>‍Element &lt;mets:digiprovMD&gt; obsahuje více než jeden dceřiný
element &lt;mets:mdWrap&gt;.</td>
<td>chyba</td>
<td>432010</td>
<td>Element &lt;mets:digiprovMD&gt; obsahuje více než jeden dceřiný
element &lt;mets:mdWrap&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__13408_1010860644"
    class="anchor"></span>Kontrola atributu MDTYPEVERSION, zda je v
    elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "4.0"

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden a
jeho hodnota je "4.0".</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>18.3.2</td>
</tr>
<tr class="odd">
<td>Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt;
uveden.</td>
<td>chyba</td>
<td>432020</td>
<td>Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt;
uveden.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "4.0".</td>
<td>chyba</td>
<td>432030</td>
<td>Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "4.0".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__13410_1010860644"
    class="anchor"></span>Kontrola atributu OTHERMDTYPE, zda je v
    elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je "TP"

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>Výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho
hodnota je "TP".</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>18.3.3</td>
</tr>
<tr class="even">
<td>Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt;
uveden.</td>
<td>chyba</td>
<td>432040</td>
<td>Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt;
uveden.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "TP".</td>
<td>chyba</td>
<td>432050</td>
<td>Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale
jeho hodnota není rovna "TP".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__13412_1010860644"
    class="anchor"></span>Kontrola atributu MDTYPE, zda je jeho hodnota
    "OTHER"

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodna
je "OTHER".</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>18.3.4</td>
</tr>
<tr class="odd">
<td>‍Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>chyba</td>
<td>432060</td>
<td>Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "OTHER".</td>
<td>chyba</td>
<td>432070</td>
<td>Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "OTHER".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__13414_1010860644"
    class="anchor"></span>Kontrola atributu MIMETYPE, zda je v elementu
    &lt;mets:mdWrap&gt; uveden a jeho hodnota je "text/xml"

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho
hodnota je "text/xml".</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>18.4</td>
</tr>
<tr class="odd">
<td>Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>chyba</td>
<td>432080</td>
<td>Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "text/xml".</td>
<td>chyba</td>
<td>432190</td>
<td>Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho
hodnota není rovna "text/xml".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__13416_1010860644"
    class="anchor"></span>Kontrola, zda je obsažen transakční protokol

Požadavek NSESSS, příloha 2, bod 1.12

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:digiprovMD&gt; obsahuje v hierarchii dětských
elementů &lt;mets:mdWrap&gt;, &lt;mets:xmlData&gt; právě jeden dětský
element &lt;tp:TransakcniLogObjektu&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:digiprovMD&gt; neobsahuje v hierarchii dětských
elementů &lt;mets:mdWrap&gt;, &lt;mets:xmlData&gt; právě jeden dětský
element &lt;tp:TransakcniLogObjektu&gt;.</td>
<td>chyba</td>
<td>432110</td>
<td>Element &lt;tp:TransakcniLogObjektu&gt; není v hierarchii dětských
elementů &lt;mets:mdWrap&gt;, &lt;mets:xmlData&gt; obsažen právě
jednou.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc68431_439631637"
    class="anchor"></span>Kontrola, zda se v &lt;mets:mets&gt; vyskytuje
    element &lt;mets:fileSec&gt;

Požadavek NSESSS, kapitola 6.2 Skartační řízení; příloha 2, bod 1.13

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>V &lt;mets:mets&gt; je uveden &lt;mets:fileSec&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.1</td>
</tr>
<tr class="even">
<td>V &lt;mets:mets&gt; není uveden &lt;mets:fileSec&gt; a jedná se o
kontrolu pro skartační řízení</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>20</td>
</tr>
<tr class="odd">
<td>V &lt;mets:mets&gt; není uveden &lt;mets:fileSec&gt; a jedná se o
kontrolu pro předání do archivu a SIP neobsahuje digitální dokument ani
&lt;nsesss:Komponenta&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>20</td>
</tr>
<tr class="even">
<td>V &lt;mets:mets&gt; není uveden &lt;mets:fileSec&gt; a jedná se o
kontrolu pro předání do archivu a SIP obsahuje digitální dokument. (tj.
v hierarchii sekce mets:dmdSec existuje element nsesss:AnalogovyDokument
s hodnotou "ne").</td>
<td>chyba</td>
<td>441000</td>
<td>Element &lt;mets:mets&gt; neobsahuje &lt;mets:fileSec&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>V &lt;mets:mets&gt; není uveden &lt;mets:fileSec&gt; a jedná se o
kontrolu pro předání do archivu, SIP obsahuje analogový dokument (tj. v
hierarchii sekce mets:dmdSec existuje element nsesss:AnalogovyDokument s
hodnotou "ano" a element nsesss:Komponenta.</td>
<td>chyba</td>
<td>441005</td>
<td>Element &lt;mets:mets&gt; neobsahuje &lt;mets:fileSec&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17060_4091241178"
    class="anchor"></span>Kontrola, zda element &lt;mets:fileGrp&gt;
    obsahuje alespoň jeden element &lt;mets:file&gt;

Požadavek NSESSS, příloha 2, body 1.14 a 1.15

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:fileGrp&gt; obsahuje element
&lt;mets:file&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.1.1</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:fileGrp&gt; musí obsahovat alespoň jeden dceřiný
element &lt;mets:file&gt;.</td>
<td>chyba</td>
<td>441010</td>
<td>Element &lt;mets:fileGrp&gt; musí obsahovat alespoň jeden dceřiný
element &lt;mets:file&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__16376_1010860644"
    class="anchor"></span>Kontrola atributu ID elementu
    &lt;mets:file&gt;

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut ID je v elementu &lt;mets:file&gt; uveden a jeho hodnota
odpovídá hodnotě atributu FILEID v elementu &lt;mets:fptr&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.1.2</td>
</tr>
<tr class="odd">
<td>Atribut ID je v elementu &lt;mets:file&gt; uveden a jeho hodnota
neodpovídá žádné hodnotě atributu FILEID v elementech
&lt;mets:fptr&gt;.</td>
<td>chyba</td>
<td>441015</td>
<td>Atribut ID elementu &lt;mets:file&gt; neodpovídá žádnému atributu
FILEID elementů &lt;mets:fptr&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17064_4091241178"
    class="anchor"></span>Kontrola atributu DMDID elementu
    &lt;mets:file&gt;

Hodnotě atributu DMDID právě jednoho elementu &lt;mets:file&gt; musí
odpovídat hodnota atributu ID právě jednoho elementu
&lt;nsesss:Komponenta&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut DMDID je v elementu &lt;mets:file&gt; uveden a jeho hodnota
odpovídá hodnotě atributu ID v elementu &lt;nsesss:Komponenta&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.1.3</td>
</tr>
<tr class="even">
<td>Atribut DMDID je v elementu &lt;mets:file&gt; uveden a jeho hodnota
neodpovídá hodnotě atributu ID v
elementech&lt;nsesss:Komponenta&gt;.</td>
<td>chyba</td>
<td>441050</td>
<td>Atribut DMDID elementu &lt;mets:file&gt; neodpovídá žádnému z
atributu ID elementů &lt;nsesss:Komponenta&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut DMDID několika elementů &lt;mets:file&gt; je rovno stejné
hodnotě ID &lt;nsesss:Komponenta&gt;.</td>
<td>chyba</td>
<td>441055</td>
<td>Atributy DMDID = ... několika elementů &lt;mets:file&gt; jsou rovny
hodnotě ID = ... jediného elementu &lt;nsesss:Komponenta&gt;</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut DMDID není v elementu &lt;mets:file&gt; uveden nebo je
prázdný.</td>
<td>chyba</td>
<td>441040</td>
<td>Atribut DMDID není v elementu &lt;mets:file&gt; uveden nebo je
prázdný.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17066_4091241178"
    class="anchor"></span>Kontrola atributu MIMETYPE elementu
    &lt;mets:file&gt;

Použitý mimetype musí být registrován IANA
(http://www.iana.org/assignments/media-types/media-types.xhtml), obsažen
ve formátovém registru PRONOM
(<https://www.nationalarchives.gov.uk/PRONOM/Default.aspx>) nebo uveden
v následujícím výčtu: application/dbase, application/x-shockwave-flash,
application/vnd.etsi.asic-e+zip, application/vnd.etsi.asic-s+zip,
application/vnd.ms-outlook, audio/x-wav, message/rfc822, video/mpeg,
video/x-msvideo.

Neexistuje-li pro daný formát MIMETYPE, hodnota se neuvádí.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut MIMETYPE je v elementu &lt;mets:file&gt; uveden a jeho
hodnota odpovídá povoleným hodnotám.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.1.4</td>
</tr>
<tr class="even">
<td>Atribut MIMETYPE je v elementu &lt;mets:file&gt; uveden a jeho
hodnota neodpovídá povoleným hodnotám</td>
<td>chyba</td>
<td>441030</td>
<td>Atribut MIMETYPE elementu &lt;mets:file&gt; neodpovídá žádnému ze
záznamů v registru IANA
(http://www.iana.org/assignments/media-types/media-types.xhtml) nebo
PRONOM (<a
href="https://www.nationalarchives.gov.uk/PRONOM/Default.aspx">https://www.nationalarchives.gov.uk/PRONOM/Default.aspx</a>).</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut MIMETYPE není v elementu &lt;mets:file&gt; uveden a MIMETYPE
existuje..</td>
<td>chyba</td>
<td>441020</td>
<td>Atribut MIMETYPE není v elementu &lt;mets:file&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc68433_439631637"
    class="anchor"></span>Kontrola atributu CHECKSUMTYPE elementu
    &lt;mets:file&gt;

Povoleny jsou pouze hodnoty SHA-256 a SHA-512.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut CHECKSUMTYPE je v elementu &lt;mets:file&gt; uveden a jeho
hodnota je SHA-256 nebo SHA-512.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.1.5</td>
</tr>
<tr class="even">
<td>Atribut CHECKSUMTYPE je v elementu &lt;mets:file&gt; uveden a jeho
hodnota neodpovídá hodnotě SHA-256 nebo SHA-512</td>
<td>chyba</td>
<td>441070</td>
<td>Atribut CHECKSUMTYPE je v elementu &lt;mets:file&gt; uveden a jeho
hodnota neodpovídá hodnotě SHA-256 nebo SHA-512.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut CHECKSUMTYPE není v elementu &lt;mets:file&gt; uveden.</td>
<td>chyba</td>
<td>441060</td>
<td>Atribut CHECKSUMTYPE není v elementu &lt;mets:file&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__30570_2706622409"
    class="anchor"></span>Kontrola atributu CHECKSUM elementu
    &lt;mets:file&gt;

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut CHECKSUM je v elementu &lt;mets:file&gt; uveden</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.1.6</td>
</tr>
<tr class="odd">
<td>Atribut CHECKSUM není v elementu &lt;mets:file&gt; uveden.</td>
<td>chyba</td>
<td>441080</td>
<td>Atribut CHECKSUM není v elementu &lt;mets:file&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17072_4091241178"
    class="anchor"></span>Kontrola atributu SIZE elementu
    &lt;mets:file&gt;

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut SIZE je v elementu &lt;mets:file&gt; uveden</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.1.7</td>
</tr>
<tr class="odd">
<td>Atribut SIZE není v elementu &lt;mets:file&gt; uveden.</td>
<td>chyba</td>
<td>441100</td>
<td>Atribut SIZE není v elementu &lt;mets:file&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__31351_2706622409"
    class="anchor"></span>Kontrola atributu CREATED elementu
    &lt;mets:file&gt;

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut CREATED je v elementu &lt;mets:file&gt; uveden</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.2</td>
</tr>
<tr class="odd">
<td>Atribut CREATED není v elementu &lt;mets:file&gt; uveden.</td>
<td>chyba</td>
<td>441120</td>
<td>Atribut CREATED není v elementu &lt;mets:file&gt; uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17076_4091241178"
    class="anchor"></span>Kontrola, zda element &lt;mets:file&gt;
    obsahuje právě jeden dceřiný element &lt;mets:FLocat&gt;

Element &lt;mets:file&gt; musí obsahovat právě jeden dceřiný element a
tím musí být &lt;mets:Flocat&gt;.

Požadavek NSESSS, příloha 2, bod 1.16

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:file&gt; obsahuje právě jeden element
&lt;mets:FLocat&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.2.1</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:file&gt; obsahuje více než jeden jeden element
&lt;mets:FLocat&gt;</td>
<td>chyba</td>
<td>442010</td>
<td>Element &lt;mets:file&gt; obsahuje více než jeden jeden element
&lt;mets:FLocat&gt;</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:file&gt; neobsahuje element
&lt;mets:FLocat&gt;</td>
<td>chyba</td>
<td>442030</td>
<td>Element &lt;mets:file&gt; neobsahuje element
&lt;mets:FLocat&gt;</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17078_4091241178"
    class="anchor"></span>Kontrola atributu xlink:type

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut xlink:type je uveden a má hodnotu „simple“</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.2.2</td>
</tr>
<tr class="odd">
<td>Atribut xlink:type je uveden a nemá hodnotu „simple“</td>
<td>chyba</td>
<td>443030</td>
<td>Atribut xlink:type je uveden, ale nemá hodnotu „simple“</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut xlink:type není uveden.</td>
<td>chyba</td>
<td>443020</td>
<td>Atribut xlink:type není uveden.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17080_4091241178"
    class="anchor"></span>Kontrola atributu xlink:href

Ověřuje se, zda je atribut uveden, zda obsahuje hodnotu a zda neobsahuje
znaky nedovolené specifikací XSD:anyURI
(<https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#anyURI>

)

z RFC 3986:

reserved = gen-delims / sub-delims

gen-delims = ":" / "/" / "?" / "#" / "\[" / "\]" / "@"

sub-delims = "!" / "$" / "&" / "'" / "(" / ")" / "\*" / "+" / "," / ";"
/ "="

Zakázané sekvence: ../, ./, //

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Atribut xlink:href je uveden</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.2.3</td>
</tr>
<tr class="odd">
<td>Atribut xlink:href není uveden nebo je prázdný</td>
<td>chyba</td>
<td>443040</td>
<td>Atribut xlink:href není uveden nebo je prázdný</td>
<td>32</td>
</tr>
<tr class="even">
<td>Atribut xlink:href obsahuje nevhodné znaky <em>znak</em> (například
"[")</td>
<td>chyba</td>
<td>443050</td>
<td>Atribut xlink:href obsahuje nevhodný znak nebo sekvenci znaků
<em>'znak'</em> .</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17082_4091241178"
    class="anchor"></span>Kontrola atributu LOCTYPE

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut LOCTYPE je uveden a má hodnotu „URL“</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.3</td>
</tr>
<tr class="even">
<td>‍Atribut LOCTYPE není uveden.</td>
<td>chyba</td>
<td>443010</td>
<td>‍Atribut LOCTYPE není uveden.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut LOCTYPE je uveden a nemá hodnotu „URL“</td>
<td>chyba</td>
<td>443015</td>
<td>Atribut LOCTYPE je uveden, ale nemá hodnotu “URL“</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__34471_2706622409"
    class="anchor"></span>Kontrola, zda soubor uvedený v atributu
    xlink:href elementu FLocat existuje

Jako oddělovač v cestě k souboru se akceptuje pouze znak slash „/“.
Neakcepuje se backslash „\\“.

Podle specifikace xlink, rfc 3986
(<https://www.ietf.org/rfc/rfc3986.txt>).

Požadavek NSESSS, příloha 2, bod 1.16

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Soubor existuje</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.4</td>
</tr>
<tr class="odd">
<td>Soubor neexistuje</td>
<td>chyba</td>
<td>443060</td>
<td>Soubor … uvedený v atributu xlink:href elementu FLocat
neexistuje</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17086_4091241178"
    class="anchor"></span>Kontrola, zda je na soubor v adresáři
    komponenty odkazováno v atributu xlink:href některého z elementů
    &lt;mets:FLocat&gt;

V podadresáři komponenty nesmí být soubor, na který není odkazována z
FLocat.

Požadavek NSESSS, příloha 2, bod 1.16.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Na soubor je odkazováno</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.5</td>
</tr>
<tr class="odd">
<td>Na soubor neexistuje odkaz</td>
<td>chyba</td>
<td>443070</td>
<td>Na soubor … v adresáři komponenty není odkazováno z atributu
xlink:href elementu FLocat.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__36053_2706622409"
    class="anchor"></span>Ověření kontrolních součtů souborů

Kontrolní součet uvedený v atributu CHECKSUM se porovná s kontrolním
součtem spočítaným metodou uvedenou v atributu CHECKSUMTYPE.

Požadavek NSESSS, příloha 2, bod 1.15

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Kontrolní součty souhlasí.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.6</td>
</tr>
<tr class="odd">
<td>Kontrolní součty nesouhlasí.</td>
<td>chyba</td>
<td>444020</td>
<td>Kontrolní součty nesouhlasí.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17090_4091241178"
    class="anchor"></span>Ověření, zda je velikost souboru shodná s
    hodnotou v atributu SIZE

Požadavek NSESSS, příloha 2, bod 1.16

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Velikost souboru souhlasí</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>19.7</td>
</tr>
<tr class="odd">
<td>Velikost souboru se liší.</td>
<td>chyba</td>
<td>444010</td>
<td>Velikost souboru … v adresáři komponenty neodpovídá hodnotě uvedené
v atributu SIZE.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17092_4091241178"
    class="anchor"></span>Ověření, zda formát souboru odpovídá mimetype

Pomocí DROID se ověří, zda formát souboru odpovídá mimetype uvedené v
atributu MIMETYPE.

Požadavek NSESSS, příloha 2, bod 1.15

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Mimetype souboru souhlasí</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>20</td>
</tr>
<tr class="odd">
<td>Mimetype souboru se liší.</td>
<td>chyba</td>
<td>444030</td>
<td>Mimetype souboru … v adresáři komponenty neodpovídá hodnotě uvedené
v atributu MIMETYPE.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc33983_584926172"
    class="anchor"></span>Kontrola, zda element &lt;mets:mets&gt;
    obsahuje právě jeden dceřiný element &lt;mets:structMap&gt;

Požadavek NSESSS, příloha 2, bod 1.1

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:mets&gt; obsahuje právě jeden dceřiný element
&lt;mets:structMap&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>20.1</td>
</tr>
<tr class="odd">
<td>‍Element &lt;mets:mets&gt; neobsahuje dceřiný element
&lt;mets:structMap&gt;</td>
<td>chyba</td>
<td>451000</td>
<td>Element &lt;mets:mets&gt; neobsahuje dceřiný element
&lt;mets:structMap&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element
&lt;mets:structMap&gt;.</td>
<td>chyba</td>
<td>451010</td>
<td>Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element
&lt;mets:structMap&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__21695_1010860644"
    class="anchor"></span>Kontrola, zda je v elementu &lt;mets:div&gt;
    obsažen atribut DMDID

Element &lt;mets:div&gt; musí obsahovat atribut DMDID. Hodnota DMDID
musí odkazovat na existující element v části &lt;mets:dmdSec&gt; s
atributem ID.

Požadavek NSESSS, příloha 2, bod 1.18

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>V elementu &lt;mets:div&gt; je obsažen atribut DMDID</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>20.2</td>
</tr>
<tr class="even">
<td>Hodnota atributu DMDID elementu &lt;mets:div&gt; není rovna ID
nějakého objektu v části &lt;mets:dmdSec&gt;.</td>
<td>chyba</td>
<td>451015</td>
<td>Hodnota atribut DMDID elementu &lt;mets:div&gt; není rovna ID
nějakého objektu v části &lt;mets:dmdSec&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Atribut DMDID několika elementů &lt;mets:div&gt; je rovno stejné
hodnotě ID objektu v části &lt;dmdSec&gt;.</td>
<td>chyba</td>
<td>451030</td>
<td>Atributy DMDID několika elementů &lt;mets:div&gt; jsou rovny stejné
hodnotě ID objektu v části &lt;dmdSec&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; neobsahuje atribut DMDID.</td>
<td>chyba</td>
<td>451020</td>
<td>Element &lt;mets:div&gt; neobsahuje atribut DMDID.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc21324_2706622409"
    class="anchor"></span>Kontrola, zda je v elementu &lt;mets:div&gt;
    obsažen atribut ADMID a jeho hodnoty

Kontrola, zda ID uvedené v ADMID odpovídá ID některému z elementů
amdSec.

Požadavek NSESSS, příloha 2, bod 1.18

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>V elementu &lt;mets:div&gt; je obsažen atribut ADMID odpovídající ID
amdSecu</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>20.3</td>
</tr>
<tr class="odd">
<td>V elementu &lt;mets:div&gt; je obsažen atribut ADMID, ale jeho
hodnota neodpovídá ID amdSecu</td>
<td>chyba</td>
<td>451050</td>
<td>Atribut ADMID elementu &lt;mets:div&gt; neodkazuje na amdSec.</td>
<td>32</td>
</tr>
<tr class="even">
<td>ADMID několika elementů &lt;mets:div&gt; je rovno stejné hodnotě ID
amdSecu</td>
<td>chyba</td>
<td>451055</td>
<td>Atributy ADMID několika elementů &lt;mets:div&gt; jsou rovny stejné
hodnotě ID amdSecu.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; neobsahuje atribut ADMID.</td>
<td>chyba</td>
<td>451040</td>
<td>Element &lt;mets:div&gt; neobsahuje atribut ADMID.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__21328_2706622409"
    class="anchor"></span>Kontrola, zda je v elementu &lt;mets:div&gt;
    obsažen atribut Type a obsahuje přípustnou hodnotu "spisový plán",
    "věcná skupina", "typový spis", "součást", "dil", "spis",
    "dokument", "komponenta"

Kontrola přípustných hodnot bude case sensitive. Všechny hodnoty musí
být malými písmeny.

Hodnota atributu TYPE musí odpovídat typu objektu v &lt;mets:dmdSec&gt;,
na který odkazuje atribut DMDID. Např. TYPE „spisový plán“ musí
odpovídat element &lt;nsesss:SpisovyPlan&gt;.

Požadavek NSESSS, příloha 2, bod 1.18

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Kontroly proběhly bez chyb.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>20.4</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; neobsahuje atribut TYPE.</td>
<td>chyba</td>
<td>451060</td>
<td>Element &lt;mets:div&gt; neobsahuje atribut TYPE.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; neobsahuje přípustnou hodnotu "spisový
plán", "věcná skupina", "typový spis", "součást", "díl"", "spis",
"dokument", "komponenta". Hodnotou atributu TYPE je ...</td>
<td>chyba</td>
<td>451070</td>
<td>Element &lt;mets:div&gt; neobsahuje přípustnou hodnotu atributu TYPE
("spisový plán", "věcná skupina", "typový spis", "součást", "díl"",
"spis", "dokument", "komponenta"). Hodnotou atributu TYPE je ...</td>
<td>32</td>
</tr>
<tr class="even">
<td>Hodnota atributu TYPE neodpovídá typu objektu v &lt;mets:dmdSec&gt;,
na který je odkazováno.</td>
<td>chyba</td>
<td>451085</td>
<td>Hodnota atributu TYPE neodpovídá typu objektu v &lt;mets:dmdSec&gt;,
na který je odkazováno. Hodnota atributu TYPE je …, ale objekt je
...</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc25238_527687288"
    class="anchor"></span>Kontrola, zda mateřskou entitou elementu
    &lt;mets:fprt&gt; je element &lt;mets:div&gt; s atributem
    Type=“komponenta“

Požadavek NSESSS, příloha 2, bod 1.19

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Mateřskou entitou elementu &lt;mets:fprt&gt; je element
&lt;mets:div&gt; s atributem Type=“komponenta“</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>20.5</td>
</tr>
<tr class="even">
<td>Mateřskou entitou elementu &lt;mets:fprt&gt; není element
&lt;mets:div&gt; s atributem Type=“komponenta“</td>
<td>chyba</td>
<td>451090</td>
<td>Mateřskou entitou elementu &lt;mets:fprt&gt; musí být element
&lt;mets:div&gt; s atributem Type=“komponenta“</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc17054_4091241178"
    class="anchor"></span>Kontrola atributu FILEID v elementu
    &lt;mets:fptr&gt;

Požadavek NSESSS, příloha 2, bod 1.19

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;mets:fptr&gt; obsahuje atribut FILEID odkazující na
existující ID elementu &lt;mets:file&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>21</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:fptr&gt; obsahuje atribut FILEID, který neodkazuje
na existující ID elementu &lt;mets:file&gt;</td>
<td>chyba</td>
<td>451100</td>
<td>Atribut FILEID elementu &lt;mets:fptr&gt; odkazuje na neexistujíc
element &lt;mets:file&gt;</td>
<td>32</td>
</tr>
<tr class="even">
<td>Více než jeden element &lt;mets:fptr&gt; obsahuje atribut FILEID,
který odkazuje na stejné ID elementu &lt;mets:file&gt;</td>
<td>chyba</td>
<td>451110</td>
<td>Atributy FILEID několika elementů &lt;mets:fptr&gt; jsou rovny ID
jediného elementu &lt;mets:file&gt;</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:fptr&gt; neobsahuje atribut FILEID.</td>
<td>chyba</td>
<td>451080</td>
<td>Element &lt;mets:fptr&gt; neobsahuje atribut FILEID.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__21291_2706622409"
    class="anchor"></span>Kontrola, zda zanoření elementů v sekci
    &lt;mets:structMap&gt; odpovídá NS. Spisový plán má více věcných
    skupin. Věcné skupiny maj spisy nebo typové spisy nebo dokumenty.
    Typové spisy mají díly. Spisy a díly mají dokumenty. Dokumenty mají
    bin. **K**omponenty

Zejména podle § 65 odst. 1 Zákona; NSESSS, body 1.19, 1.37, 1.39, 1.47,
1.51.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Zanoření elementů &lt;mets:div&gt; dle atributu TYPE a elementů
&lt;mets:fptr&gt; v sekci &lt;mets:structMap&gt; odpovídá Národnímu
standardu.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>22</td>
</tr>
<tr class="even">
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:structMap&gt; není rovna "spisový plán".</td>
<td>chyba</td>
<td>452010</td>
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:structMap&gt; není rovna "spisový plán".</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; s atributem TYPE="spisový plán" neobsahuje
žádný dceřiný element.</td>
<td>chyba</td>
<td>452020</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="spisový plán" neobsahuje
žádný dceřiný element.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; s atributem TYPE="spisový plán" obsahuje
dceřiný element jiného typu než &lt;mets:div&gt;.</td>
<td>chyba</td>
<td>452030</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="spisový plán" obsahuje
dceřiný element jiného typu než &lt;mets:div&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="spisový plán"&gt; není rovna "věcná skupina".</td>
<td>chyba</td>
<td>452040</td>
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="spisový plán"&gt; není rovna "věcná skupina".</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; s atributem TYPE="věcná skupina" neobsahuje
žádný dceřiný element.</td>
<td>chyba</td>
<td>452050</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="věcná skupina" neobsahuje
žádný dceřiný element.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; s atributem TYPE="věcná skupina" obsahuje
dceřiný element jiného typu než &lt;mets:div&gt;.</td>
<td>chyba</td>
<td>452060</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="věcná skupina" obsahuje
dceřiný element jiného typu než &lt;mets:div&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="věcná skupina"&gt; není rovna "věcná skupina",
"typový spis", "spis" nebo "dokument".</td>
<td>chyba</td>
<td>452070</td>
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="věcná skupina"&gt; není rovna "věcná skupina",
"typový spis", "spis" nebo "dokument".</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; s atributem TYPE="spis" neobsahuje žádný
dceřiný element.</td>
<td>chyba</td>
<td>452080</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="spis" neobsahuje žádný
dceřiný element.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; s atributem TYPE="spis" obsahuje dceřiný
element jiného typu než &lt;mets:div&gt;.</td>
<td>chyba</td>
<td>452090</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="spis" obsahuje dceřiný
element jiného typu než &lt;mets:div&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="spis"&gt; není rovna "dokument".</td>
<td>chyba</td>
<td>452100</td>
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="spis"&gt; není rovna "dokument".</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; s atributem TYPE="typový spis" neobsahuje
žádný dceřiný element.</td>
<td>chyba</td>
<td>452110</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="typový spis" neobsahuje
žádný dceřiný element.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; s atributem TYPE="typový spis" obsahuje
dceřiný element jiného typu než &lt;mets:div&gt;.</td>
<td>chyba</td>
<td>452120</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="typový spis" obsahuje
dceřiný element jiného typu než &lt;mets:div&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="typový spis"&gt; není rovna "součást".</td>
<td>chyba</td>
<td>452130</td>
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="typový spis"&gt; není rovna "součást".</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; s atributem TYPE="součást" neobsahuje žádný
dceřiný element.</td>
<td>chyba</td>
<td>452140</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="součást" neobsahuje žádný
dceřiný element.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; s atributem TYPE="součást" obsahuje dceřiný
element jiného typu než &lt;mets:div&gt;.</td>
<td>chyba</td>
<td>452150</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="součást" obsahuje dceřiný
element jiného typu než &lt;mets:div&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="součást"&gt; není rovna "díl".</td>
<td>chyba</td>
<td>452160</td>
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="součást"&gt; není rovna "díl".</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; s atributem TYPE="díl" neobsahuje žádný
dceřiný element.</td>
<td>chyba</td>
<td>452170</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="díl" neobsahuje žádný
dceřiný element.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; s atributem TYPE="díl" obsahuje dceřiný
element jiného typu než &lt;mets:div&gt;.</td>
<td>chyba</td>
<td>452180</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="díl" obsahuje dceřiný
element jiného typu než &lt;mets:div&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="díl"&gt; není rovna "dokument".</td>
<td>chyba</td>
<td>452190</td>
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="díl"&gt; není rovna "dokument".</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Element &lt;mets:div&gt; s atributem TYPE="dokument" obsahuje
dceřiný element jiného typu než &lt;mets:div&gt;.</td>
<td>chyba</td>
<td>452200</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="dokument" obsahuje
dceřiný element jiného typu než &lt;mets:div&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div TYPE="dokument"&gt; obsahuje element
&lt;mets:fptr&gt;.</td>
<td>chyba</td>
<td>452210</td>
<td>Element &lt;mets:div TYPE="dokument"&gt; obsahuje element
&lt;mets:fptr&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="dokument"&gt; není rovna "komponenta".</td>
<td>chyba</td>
<td>452220</td>
<td>Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu
&lt;mets:div TYPE="dokument"&gt; není rovna "komponenta".</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;mets:div&gt; s atributem TYPE="komponenta" obsahuje
dceřiný element jiného typu než &lt;mets:fptr&gt;.</td>
<td>chyba</td>
<td>452230</td>
<td>Element &lt;mets:div&gt; s atributem TYPE="komponenta" obsahuje
dceřiný element jiného typu než &lt;mets:fptr&gt;.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc68435_439631637"
    class="anchor"></span>Kontrola, zda element &lt;nsesss:Dokument&gt;,
    jehož předkem je element &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;
    neobsahuje v sekci &lt;nsesss:Trideni&gt; element
    &lt;nsesss:MaterskeEntity&gt;

Požadavek NSESSS, příloha 2, komentář kprvku MaterskeEntity: Prvek je
povinný pouze v případě, že je entita "dokument" použita jako základní
entita.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Element &lt;nsesss:Dokument&gt;, jehož předkem je element
&lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt; neobsahuje v sekci
&lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>23</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss:Dokument&gt;, jehož předkem je element
&lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;, obsahuje v sekci
&lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;. Hodnota
atributu ID elementu &lt;nsesss:Dokument&gt; je ...</td>
<td>chyba</td>
<td>453010</td>
<td>Element &lt;nsesss:Dokument&gt;, jehož předkem je element
&lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;, obsahuje v sekci
&lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;. Hodnota
atributu ID elementu &lt;nsesss:Dokument&gt; je ...</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc68437_439631637"
    class="anchor"></span>Porovnání zda část spisového plánu od entity
    spisový plán po entitu dokument uvedená v sekci
    &lt;mets:structMap&gt; se shoduje s částí spisového plánu uvedeného
    ve jmenném prostoru nsesss v sekci &lt;mets:dmdSec&gt;

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 37%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Část spisového plánu od entity spisový plán po entitu dokument
uvedená v sekci &lt;mets:structMap&gt; se shoduje s částí spisového
plánu uvedeného ve jmenném prostoru nsesss v sekci
&lt;mets:dmdSec&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>24</td>
</tr>
<tr class="even">
<td>Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v
části dmdSec není, element &lt;mets:div&gt; s atributy TYPE=... a
DMDID=.… v části structMap je</td>
<td>chyba</td>
<td>454010</td>
<td>Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v
části dmdSec není, element &lt;mets:div&gt; s atributy TYPE=... a
DMDID=.… v části structMap je</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v
části dmdSec je, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=.…
v části structMap není.</td>
<td>chyba</td>
<td>454020</td>
<td>Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v
části dmdSec je, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=.…
v části structMap není.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Nesoulad mezi dmdSec a structMap. element &lt;nsesss:...&gt; s
atributem ID=... s podřízeným element em &lt;nsesss:...&gt; s atributem
ID=... v části dmdSec není, element &lt;mets:div&gt; s atributy TYPE=...
a DMDID=... s podřízeným element em &lt;mets:div&gt; s atributy TYPE=...
a DMDID=... v části structMap je.</td>
<td>chyba</td>
<td>454030</td>
<td>Nesoulad mezi dmdSec a structMap. Element &lt;nsesss:...&gt; s
atributem ID=... s podřízeným element em &lt;nsesss:...&gt; s atributem
ID=... v části dmdSec není, element &lt;mets:div&gt; s atributy TYPE=...
a DMDID=... s podřízeným element em &lt;mets:div&gt; s atributy TYPE=...
a DMDID=... v části structMap je.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Nesoulad mezi dmdSec a structMap. element &lt;nsesss:...&gt; s
atributem ID=... s podřízeným elementem &lt;nsesss:...&gt; s atributem
ID=... v části dmdSec je, element &lt;mets:div&gt; s atributy TYPE=... a
DMDID=... s podřízeným elementem &lt;mets:div&gt; s atributy TYPE=... a
DMDID=... v části structMap není.</td>
<td>chyba</td>
<td>454040</td>
<td>Nesoulad mezi dmdSec a structMap. Element &lt;nsesss:...&gt; s
atributem ID=... s podřízeným elementem &lt;nsesss:...&gt; s atributem
ID=... v části dmdSec je, element &lt;mets:div&gt; s atributy TYPE=... a
DMDID=... s podřízeným elementem &lt;mets:div&gt; s atributy TYPE=... a
DMDID=... v části structMap není.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc53729_1795861371"
    class="anchor"></span>Kontrola, zda přiložený soubor uvedený v sekci
    &lt;mets:file&gt; patří do stejné nsesss:Komponenta jako jeho obraz
    uveden ve strukturální mapě v tagu &lt;mets:div&gt;

Test se provádí jen v případě, kdy je přítomna sekce
&lt;mets:fileSec&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Přiložený soubor uvedený v sekci &lt;mets:file&gt; patří do stejného
nsesss:Komponenta jako její obraz uvedený ve strukturální mapě v tagu
&lt;mets:div&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25</td>
</tr>
<tr class="odd">
<td>Přiložený soubor uvedený v sekci &lt;mets:file&gt; nepatří do
stejného nsesss:Komponenta jako její obraz uvedený ve strukturální mapě
v tagu &lt;mets:div&gt;</td>
<td>chyba</td>
<td>455050</td>
<td>Komponenta uvedená v sekci &lt;mets:file&gt; nepatří do stejného
dokumentu jako její obraz uvedený ve strukturální mapě v elementu
&lt;mets:div&gt;. Atribut ID elementu &lt;mets:file&gt; je ...</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19712_1687973178"
    class="anchor"></span>Testy obsahu

Kapitola obsahuje testy faktického vyplnění některých elementů.
Kompletní testování může skončit dvěma výsledky a zahajuje se testem
25.1 Kontrola duplicity identifikátorů (včetně zdroje).

Požadavek NSESSS, bod 2.7.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Kontroly proběhly bez chyb</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>26</td>
</tr>
<tr class="odd">
<td>Při kontrole byly nalezeny chyby</td>
<td>chyba</td>
<td></td>
<td>Při kontrole obsahu byly nalezeny chyby.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc1829_1121532968"
    class="anchor"></span>Kontrola duplicity identifikátorů (včetně
    zdroje)

V SIPu se nesmí vyskytovat dvě entity, které mají stejný identifikátor
pocházející ze stejného zdroje, ale rozdílný obsah. Dle přílohy č.2
NSeSSS má být &lt;nsesss:Identifikátor&gt; jedinečný v celém systému
spisové služby a v rámci jednoho spisového plánu. Dvě entity se stejným
identifikátorem ze stejného zdroje a rozdílným obsahem tedy nemohou
existovat. Tato kontrola se netýká elementů typu &lt;nsesss:tOdkaz&gt;:
OdkazVstup, OdkazPuvodniKomponenta, OdkazPuvodniDokument, OdkazVystup,
OdkazVytah, OdkazZtvarneni, OdkazVyrizujiciDokument,
OdkazVyrizovanyDokument, KrizovyOdkaz

Požadavek NSESSS, bod 2.7.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Nevyskytují se duplicitní identifikátory</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.2</td>
</tr>
<tr class="odd">
<td>Nejméně dvě entity mají shodný identifikátor a zdroj, ale rozdílný
obsah.</td>
<td>chyba</td>
<td>471010</td>
<td>Nejméně dvě entity mají shodný identifikátor a zdroj
(nsesss:Identifikator) a rozdílný obsah.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__16020_2978758429"
    class="anchor"></span>Kontrola vyplnění identifikátorů

Každá entita ve spisové službě musí mít jedinečný identifikátor.

Požadavek NSESSS, bod 2.7.1.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Všechny elementy &lt;nsesss:Identifikator&gt; mají hodnotu.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.3</td>
</tr>
<tr class="odd">
<td>Alespoň jeden element &lt;nsesss:Identifikator&gt; je prázdný.</td>
<td>chyba</td>
<td>471020</td>
<td>Nejméně jeden element &lt;nsesss:Identifikator&gt; nemá
hodnotu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__17921_2978758429"
    class="anchor"></span>Kontrola vyplnění zdroje u
    &lt;nsesss:Identifikator&gt;

U každého identifikátoru by měl být vyplněn zdroj.

Požadavek NSESSS, Příloha 2, komentář katributu &lt;zdroj&gt;:
*„Povinný prvek pro zaznamenání názvu zdroje identifikátoru. V případě
identifikace entit nebo některých objektů je zdrojem ERMS, v případě
identifikace subjektů může být zdrojem například rodné číslo, klientské
číslo, zaměstnanecké označení, služební číslo oprávněné úřední osoby
(fyzické osoby) nebo IČ, DIČ (právnické osoby).“*

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Všechny elementy &lt;nsesss:Identifikator&gt; mají neprázdný atribut
zdroj.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.4</td>
</tr>
<tr class="odd">
<td>Alespoň jeden element &lt;nsesss:Identifikator&gt; postrádá atribut
zdroj nebo ho má prázdný.</td>
<td>upozornění</td>
<td>471030</td>
<td>Nejméně jeden element &lt;nsesss:Identifikator&gt; nemá uveden
zdroj.</td>
<td>25.4</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc47763_1706364036"
    class="anchor"></span>Kontrola vyplnění evidenčního čísla spisu a
    dokumentu.

Evidenční číslo může být vynecháno pro spisy uzavřené před 1. 8. 2012.

Požadavek podle Vyhlášky 259/2012 Sb. § 11, § 12; příloha 2 NSESSS,
komentář prvku &lt;EvidencniCislo&gt;

<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 12%" />
<col style="width: 8%" />
<col style="width: 35%" />
<col style="width: 16%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášen</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;nsesss: EvidencniCislo&gt; je vyplněn</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.5</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss: EvidencniCislo&gt; je přítomen a je prázdný</td>
<td>chyba</td>
<td>nová</td>
<td>Element &lt;nsesss: EvidencniCislo&gt; není vyplněn</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;nsesss: EvidencniCislo&gt; není přítomen</td>
<td>chyba</td>
<td>nová</td>
<td>Chybí element &lt;nsesss: EvidencniCislo&gt;</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc47765_1706364036"
    class="anchor"></span>Kontrola vyplnění pořadového čísla dokumentu,
    pod nímž je evidován v elektronickém systému spisové služby

Pořadové číslo musí být vyplněno, pokud se nejedná o samostatnou
evidenci.

Požadavek Vyhlášky 259/2012 Sb., § 10 odst. 1 písm. a), příloha 2

<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 12%" />
<col style="width: 8%" />
<col style="width: 35%" />
<col style="width: 16%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;nsesss: PoradoveCislo&gt; je vyplněn</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.6</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss: PoradoveCislo&gt; je přítomen a je prázdný</td>
<td>chyba</td>
<td>nová</td>
<td>Element &lt;nsesss: PoradoveCislo &gt; není vyplněn</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;nsesss: PoradoveCislo&gt; není přítomen</td>
<td>chyba</td>
<td>nová</td>
<td>Chybí element &lt;nsesss: PoradoveCislo &gt;</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc47769_1706364036"
    class="anchor"></span>Kontrola vyplnění jména ze jmenného rejstříku

-   

Při použití prvku "NazevFyzickeOsoby“ je nutné vyplnit skutečné jméno
osoby, nikoliv bezvýznamový identifikátor. Může se vyskytovat jako
Subjekt v prvku- Zpracovatel, Posuzovatel, Odesilatel, Autor, Prijemce,
Konzultant.

Požadavek Vyhlášky 259/2012 Sb. § 10 odst. 2 písm. f)

Kontrola předpokládá, že ve jméně se bude vyskytovat alespoň jedna
mezera, zatímco identifikátor bude bez mezery.

<table>
<colgroup>
<col style="width: 27%" />
<col style="width: 12%" />
<col style="width: 8%" />
<col style="width: 35%" />
<col style="width: 16%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>V elementu &lt;nsesss: NazevFyzickeOsoby &gt; je vyplněno jméno
osoby</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.7</td>
</tr>
<tr class="odd">
<td>V elementu &lt;nsesss: NazevFyzickeOsoby &gt; je použit
identifikátor</td>
<td>upozornění</td>
<td>nová</td>
<td>Místo jména fyzické osoby je použit bezvýznamový identifikátor</td>
<td>32</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__36744_2057745147"
    class="anchor"></span>Kontrola ukládací jednotky u analogových
    dokumentů

Je-li dokument označen jako analogový, musí být uvedena ukládací
jednotka. (podle přílohy č. 2 NSeSSS).

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do
31. 7. 2012 včetně.

Kontrola se provádí pouze, pokud je dokument základní entitou.

Požadavek NSESSS, příloha 2 (ManipulaceDokumentu/UkladaciJednotka )

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Ukládací jednotka je uvedena</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.8</td>
</tr>
<tr class="odd">
<td>Element je prázdný</td>
<td>upozornění</td>
<td>471120</td>
<td>Element &lt;nsesss:UkladaciJednotka&gt; je prázdný.</td>
<td>25.8</td>
</tr>
<tr class="even">
<td>Element není</td>
<td>upozornění</td>
<td>471130</td>
<td>Element &lt;nsesss:UkladaciJednotka&gt; není uveden.</td>
<td>25.8</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc23966_527687288"
    class="anchor"></span>Kontrola umístění u spisu

Pokud jsou ve spisu analogové dokumenty, včásti
Spis/EvidencniUdaje/Manipulace se vprvku &lt;nsesss: Umisteni“&gt;
uvádí údaj o ukládací jednotce pro spis.

Požadavek Vyhlášky 259/2012 SB. § 12 odst. 6 písm. i); NSESSS, bod.
6.2.3

Veřejnoprávní původce vede v elektronickém systému spisové služby nebo v
samostatné evidenci dokumentů vedené v elektronické podobě informace o
tom, zda spis obsahuje dokumenty v analogové podobě a jejich fyzické
umístění,(Vyhláška 259/2012 SB. § 12 odst. 6 písm. i; Příloha 2 NSESSS

ESSL vždy zaznamená v datovém balíčku SIP vazbu na uložení analogových
částí dokumentů a spisů, pokud existují.

Kontrola se neprovádí, pokud byl spis vyřízen/uzavřen do 31. 7. 2012
včetně.

Kontrola se provádí pouze, pokud jsou ve spisu analogové dokumenty.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Prvek &lt;Umisteni&gt; je vhierarchii
Spis/evidencniUdaje/Manipulace uveden a je vyplněn</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.9</td>
</tr>
<tr class="odd">
<td>Element &lt;Umisteni&gt; je prázdný.</td>
<td>chyba</td>
<td>nová</td>
<td>Ve spisu ……. se vyskytují analogové dokumenty, ale element
&lt;nsesss:Umisteni&gt; je prázdný.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Element &lt;Umisteni&gt; není uveden.</td>
<td>chyba</td>
<td>nová</td>
<td>Ve spisu ……. se vyskytují analogové dokumenty, ale element
&lt;nsesss:Umisteni&gt; není uveden,.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__16443_2978758429"
    class="anchor"></span>Dokument bez komponent musí být označen jako
    analogový

Neobsahuje-li dokument žádné komponenty, musí být analogový dokument =
ano.

Vyhláška 259/2012 Sb., § 10 odst. 2 písm. b - analogový dokument musí
být vyznačen).

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Dokument neobsahuje komponenty a je označen jako analogový</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.10</td>
</tr>
<tr class="odd">
<td>Dokument neobsahuje komponenty a není označen jako analogový
(element nsesss:AnalogovyDokument není uveden nebo nemá hodnotu
ano.</td>
<td>chyba</td>
<td>471140</td>
<td>Dokument neobsahuje komponenty a zároveň není označen jako
analogový.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc1837_1121532968"
    class="anchor"></span>Seskupení obsahující analogový dokument musí
    mít element &lt;nsesss:AnalogovyDokument&gt; s hodnotou ano

Obsahuje-li seskupení (věcná skupina, spis, typový spis, součást a díl)
alespoň jeden analogový dokument, musí mít element
nsesss:AnalogovyDokument hodnotu ano.

Požadavek Vyhlášky 259/2012 SB. § 12 odst. 6 písm. i); NSESSS, bod.
6.2.3

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Seskupení obsahuje analogový dokument a je označeno jako
analogové</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.11</td>
</tr>
<tr class="even">
<td>Seskupení obsahuje analogový dokument a není označeno jako analogové
(element nsesss:AnalogovyDokument není uveden nebo nemá hodnotu
ano.</td>
<td>upozornění</td>
<td>471150</td>
<td>Seskupení obsahuje analogový dokument a není označeno jako
analogové.</td>
<td>25.11</td>
</tr>
<tr class="odd">
<td>Seskupení neobsahuje analogový dokument a není označeno jako
analogové</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.11</td>
</tr>
<tr class="even">
<td>Seskupení neobsahuje analogový dokument a je označeno jako
analogové</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25.11</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__66258_439631637"
    class="anchor"></span>Kontrola komponent u digitálního dokumentu

Pokud element &lt;nsesss:Dokument&gt; obsahuje v hierarchii dětských
elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Manipulace&gt;
element &lt;nsesss:AnalogovyDokument&gt; s hodnotou „ne“ musí každá jeho
komponenta obsahovat dceřiným element &lt;mets:fptr&gt;. Atribut DMDID
se musí rovnat atributu ID elementu &lt;nsesss:Komponenta&gt;

Dále musí mít element &lt;mets:fptr&gt; atribut FILEID odkazující na
element &lt;mets:file&gt; s atributem DMDID rovnajícím se atributu ID
elementu &lt;nsesss:Komponenta&gt;.

Kontrola se provádí jen v případě, kdy je přítomna sekce
&lt;mets:fileSec&gt;.

Požadavek Vyhlášky 259/2012 Sb., § 10 odst. 2 písm. b - analogový
dokument musí být vyznačen; NSESSS bod 1.1 , 5.2.6

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Dokument je analogový</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>25</td>
</tr>
<tr class="even">
<td>Není odkaz z &lt;mets:file&gt;</td>
<td>chyba</td>
<td>472510</td>
<td>Dokument je deklarován jako digitální, ale na jeho komponentu
neexistuje odkaz z nějakého &lt;mets:file&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Je více než jeden odkaz z &lt;mets:file&gt;</td>
<td>chyba</td>
<td>472520</td>
<td>Dokument je deklarován jako digitální, ale na jeho komponentu je
více než jeden odkaz z objektu &lt;mets:file&gt;.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Není odkaz z &lt;mets:div&gt;</td>
<td>chyba</td>
<td>472530</td>
<td>Dokument je deklarován jako digitální, ale na jeho komponentu
neexistuje odkaz z nějakého &lt;mets:div&gt; TYPE=”komponenta”.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Je několik odkazů &lt;mets:div&gt;</td>
<td>chyba</td>
<td>472540</td>
<td>Dokument je deklarován jako digitální, ale na jeho komponentu
existuje více než jeden odkaz z některého &lt;mets:div&gt;
TYPE=”komponenta”.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Není odkaz z &lt;mets:fptr&gt; na &lt;mets:file&gt;</td>
<td>chyba</td>
<td>472550</td>
<td>Dokument je deklarován jako digitální, na jeho komponentu existují
odkazy z &lt;mets:div&gt; TYPE=”komponenta”, kterému není podřízen
&lt;mets:fptr&gt;.</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Není odkazů z &lt;mets:fptr&gt; na &lt;mets:file&gt;</td>
<td>chyba</td>
<td>472560</td>
<td>Dokument je deklarován jako digitální, na jeho komponentu je odkaz z
&lt;mets:div&gt; TYPE=”komponenta”, z &lt;mets:fptr&gt; podřízených tomu
&lt;mets:div&gt; jsou odkazy na více než jeden &lt;mets:file&gt;</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19720_1687973178"
    class="anchor"></span>Kontroly související se skartační lhůtou

    1.  <span id="__RefHeading___Toc53733_1795861371"
        class="anchor"></span>Kontrola, zda je u základní entity uveden
        tag &lt;nsesss:DataceVyrazeni&gt;

Dle NSeSSS musí být u základní entity uveden tag
&lt;nsesss:DataceVyrazeni&gt; (EvidencniUdaje→Vyrazovani→DataceVyrazeni)

Datace vyřazení musí být jen u základní entity (Díl/Spis/Dokument)

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>Stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Tag DataceVyrazeni je u základní entity uveden</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>26.2</td>
</tr>
<tr class="odd">
<td>Tag DataceVyrazeni není u základní entity uveden.</td>
<td>chyba</td>
<td>472005</td>
<td>U základní entity není uvedena datace vyřazení.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19722_1687973178"
    class="anchor"></span>Kontrola, zda je správně uveden rok skartační
    operace Dokumentu

V hierarchii dětských elementů &lt;nsesss:Dokument&gt;,
&lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;,
&lt;nsesss:DataceVyrazeni&gt; obsahuje element
&lt;nsesss:RokSkartacniOperace&gt; hodnotu, která je součtem hodnoty
elementu &lt;nsesss:RokSpousteciUdalosti&gt;, 1 a hodnoty elementu
&lt;nsesss:SkartacniLhuta&gt; uvedeného v elementu
&lt;nsesss:SkartaniRezim&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>Stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; je rovna součtu
hodnot elementu &lt;nsesss:RokSpousteciUdalosti&gt;, 1 a hodnoty
elementu &lt;nsesss:SkartacniLhuta&gt; uvedeného v elementu
&lt;nsesss:SkartaniRezim&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>26.3</td>
</tr>
<tr class="odd">
<td>Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; není rovna
součtu hodnot elementu &lt;nsesss:RokSpousteciUdalosti&gt;, 1 a hodnoty
elementu &lt;nsesss:SkartacniLhuta&gt; uvedeného v elementu
&lt;nsesss:SkartaniRezim&gt;</td>
<td>upozornění</td>
<td>472010</td>
<td>Rok skartační operace neodpovídá (počítá se jako rok spouštěcí
události + 1 + skartační lhůta).</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__85019_1786938960"
    class="anchor"></span>Kontrola, zda je správně uveden rok skartační
    operace Dílu nebo Spisu

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;) nebo spis
(&lt;nsesss:Spis&gt;), potom v hierarchii dětských elementů
&lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;,
&lt;nsesss:DataceVyrazeni&gt; obsahuje element
&lt;nsesss:RokSkartacniOperace&gt; hodnotu, která je rovna vyšší
hodnotě, přičemž jednou hodnotou je součet hodnoty elementu
&lt;nsesss:RokSpousteciUdalosti&gt;, 1 a hodnoty elementu
&lt;nsesss:SkartacniLhuta&gt; uvedeného v rodičovském elementu
&lt;nsesss:SkartacniRezim&gt; a druhou hodnotou nejvyšší hodnota roku
skartační operace dětské entity dokument (nsesss:Dokument&gt;).

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; dílu nebo spisu,
pokud jsou základní entitou, je rovna vyšší hodnotě</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>26.4</td>
</tr>
<tr class="even">
<td>Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; dílu nebo spisu,
pokud jsou základní entitou, není rovna vyšší hodnotě</td>
<td>upozornění</td>
<td>472020</td>
<td>Je chybně uveden rok skartační operace u dílu nebo spisu (počítá se
jak podle roku spouštěcí události + 1 + skartační lhůta, tak podle roku
skartační operace u dokumentů - záleží na tom, co je vyšší)</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19726_1687973178"
    class="anchor"></span>Kontrola, zda nastal rok skartační operace
    základní entity

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;), spis
(&lt;nsesss:Spis&gt; nebo dokument (&lt;nsesss:Dokument&gt;), potom v
hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;,
&lt;nsesss:Vyrazovani&gt;, &lt;nsesss:DataceVyrazeni&gt; obsahuje
element &lt;nsesss:RokSkartacniOperace&gt; hodnotu, která je menší nebo
rovna aktuálnímu roku.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>Stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; základní entity
je menší nebo rovna aktuálnímu roku.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.1</td>
</tr>
<tr class="odd">
<td>Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; základní entity
je větší než aktuální rok.</td>
<td>chyba</td>
<td>472030</td>
<td>U dílu, spisu nebo dokumentu nelze provést skartační řízení, protože
ještě nenadešel uváděný rok skartační operace.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc53735_1795861371"
    class="anchor"></span>Kontroly související se skartačním řízením

    1.  <span id="__RefHeading___Toc19728_1687973178"
        class="anchor"></span>Kontrola, zda jsou vyřešeny konflikty
        skartačních režimů – skartační znaky

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;) nebo spis
(&lt;nsesss:Spis&gt;), potom v hierarchii dětských elementů
&lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;,
&lt;nsesss:SkartacniRezim&gt; obsahuje element
&lt;nsesss:SkartacniZnak&gt; hodnotu, která je rovna nejvyššímu
skartačnímu znaku dětské entity dokument (&lt;nsesss:Dokument&gt;),
přičemž priorita skartačních znaků od nejvyšší po nejnižší je v pořadí
A, V, S.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>Stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Hodnota elementu &lt;nsesss:SkartacniZnak&gt; Dílu nebo Spisu je
rovna nejvyššímu skartačnímu znaku entity dokument
(&lt;nsesss:Dokument&gt;), přičemž priorita skartačních znaků od
nejvyšší po nejnižší je v pořadí A, V, S.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.2</td>
</tr>
<tr class="odd">
<td>Hodnota elementu &lt;nsesss:SkartacniZnak&gt; není rovna nejvyššímu
skartačnímu znaku entity dokument (&lt;nsesss:Dokument&gt;), přičemž
priorita skartačních znaků od nejvyšší po nejnižší je v pořadí A, V,
S.</td>
<td>chyba</td>
<td>473010</td>
<td>U dílu nebo spisu je chybně uveden skartační znak (stanovuje se
podle nejvyššího skartačního znaku dokumentu).</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19730_1687973178"
    class="anchor"></span>Kontrola, zda mateřská entita obsahuje
    skartační režim

Entita věcná skupina (&lt;nsesss:VecnaSkupina&gt;), která je rodičovskou
entitou dílu (&lt;nsesss:Dil&gt;), spisu (&lt;nsesss:Spis&gt;) nebo
dokumentu (&lt;nsesss:Dokument&gt;), obsahuje v hierarchii dětských
elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;
element &lt;nsesss:SkartacniRezim&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>Stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Entita věcná skupina (&lt;nsesss:VecnaSkupina&gt;) obsahuje v
elementu &lt;nsesss:Vyrazovani&gt; element
&lt;nsesss:SkartacniRezim&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.3</td>
</tr>
<tr class="even">
<td>Entita věcná skupina (&lt;nsesss:VecnaSkupina&gt;) neobsahuje v
elementu &lt;nsesss:Vyrazovani&gt; element
&lt;nsesss:SkartacniRezim&gt;.</td>
<td>upozornění</td>
<td>473020</td>
<td>Chybí skartační režim věcné skupiny</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19732_1687973178"
    class="anchor"></span>Kontrola, zda dokument jako základní entita
    obsahuje element Vyřízení

Pokud je základní entitou dokument (&lt;nsesss:Dokument&gt;), potom její
element &lt;nsesss:EvidencniUdaje&gt; obsahuje dětský element
&lt;nsesss:Vyrizeni&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>Stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Základní entita dokument (&lt;nsesss:Dokument&gt;) obsahuje v
elementu &lt;nsesss:EvidencniUdaje&gt; element
&lt;nsesss:Vyrizeni&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.4</td>
</tr>
<tr class="odd">
<td>Základní entita dokument (&lt;nsesss:Dokument&gt;) neobsahuje v
elementu &lt;nsesss:EvidencniUdaje&gt; element
&lt;nsesss:Vyrizeni&gt;</td>
<td>chyba</td>
<td>473030</td>
<td>Chybí vyřízení dokumentu</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19734_1687973178"
    class="anchor"></span>Kontrola souslednosti data otevření a uzavření
    entity

V elementu &lt;nsesss:Manipulace&gt; obsahuje dětský element
&lt;nsesss:DatumOtevreni&gt; stejnou nebo menší hodnotu, než je hodnota
elementu &lt;nsesss:DatumUzavreni&gt;, pokud poslední uvedený element
existuje.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>Stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Element &lt;nsesss:DatumOtevreni&gt; má stejnou nebo menší hodnotu,
než je hodnota elementu &lt;nsesss:DatumUzavreni&gt;, pokud poslední
uvedený element existuje</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.5</td>
</tr>
<tr class="even">
<td>Element &lt;nsesss:DatumOtevreni&gt; nemá stejnou nebo menší
hodnotu, než je hodnota elementu &lt;nsesss:DatumUzavreni&gt;, pokud
poslední uvedený element existuje</td>
<td>chyba</td>
<td>473040</td>
<td>Není v souladu datum otevření a datum uzavření spisového plánu,
věcné skupiny, typového spisu, součásti, dílu nebo spisu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19736_1687973178"
    class="anchor"></span>Kontrola použití elementu SkartacniRizeni u
    základní entity

Element &lt;nsesss:SkartacniRizeni&gt; je uveden v hierarchii dětských
elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;
základní entity.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>Stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Element &lt;nsesss:SkartacniRizeni&gt; je uveden v hierarchii
dětských elementů &lt;nsesss:EvidencniUdaje&gt;,
&lt;nsesss:Vyrazovani&gt; základní entity a jedná se o posouzení pro
předání do archivu.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.6</td>
</tr>
<tr class="even">
<td>Element &lt;nsesss:SkartacniRizeni&gt; není uveden v hierarchii
dětských elementů &lt;nsesss:EvidencniUdaje&gt;,
&lt;nsesss:Vyrazovani&gt; základní entity a jedná se o posouzení pro
skartační řízení</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.6</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss:SkartacniRizeni&gt; není uveden v hierarchii
dětských elementů &lt;nsesss:EvidencniUdaje&gt;,
&lt;nsesss:Vyrazovani&gt; základní entity a jedná se o posouzení pro
předání do archivu.</td>
<td>chyba</td>
<td>473050</td>
<td>Chybí informace o skartačním řízení základní entity (dokument, spis,
díl)</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19738_1687973178"
    class="anchor"></span>Kontrola souladu datace elementu
    SkartacniRizeni vs. RokSkartacniOperace

V elementu &lt;nsesss:SkartacniRizeni&gt; obsahuje element
&lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven
hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř
rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>Stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>V elementu &lt;nsesss:SkartacniRizeni&gt; obsahuje element
&lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven
hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř
rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.7</td>
</tr>
<tr class="odd">
<td>V elementu &lt;nsesss:SkartacniRizeni&gt; neobsahuje element
&lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven
hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř
rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.</td>
<td>chyba</td>
<td>473070</td>
<td>Není v souladu datum skartačního řízení a roku skartační
operace.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19740_1687973178"
    class="anchor"></span>Kontrola roku skartačního řízení

V elementu &lt;nsesss:SkartacniRizeni&gt; obsahuje element
&lt;nsesss:Datum&gt; hodnotu, která je menší nebo rovna aktuálnímu roku.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>Stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>V elementu &lt;nsesss:SkartacniRizeni&gt; obsahuje element
&lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven
hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř
rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.8.1</td>
</tr>
<tr class="odd">
<td>V elementu &lt;nsesss:SkartacniRizeni&gt; neobsahuje element
&lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven
hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř
rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.</td>
<td>chyba</td>
<td>473080</td>
<td>Není v souladu datum skartačního řízení a aktuální rok.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19742_1687973178"
    class="anchor"></span>Kontrola časových údajů Určeného časového
    období

    1.  <span id="__RefNumPara__62218_3243952077"
        class="anchor"></span>Pokud je v elementu
        &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element
        &lt;nsesss:DatumDo&gt;, potom je jeho hodnota větší než
        &lt;nsesss:DatumOd&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>Stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský
element &lt;nsesss:DatumDo&gt;, je jeho hodnota větší než
&lt;nsesss:DatumOd&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.8.2</td>
</tr>
<tr class="even">
<td>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský
element &lt;nsesss:DatumDo&gt;, jeho hodnota není větší než
&lt;nsesss:DatumOd&gt;.</td>
<td>chyba</td>
<td>474010</td>
<td>Není v souladu rozsah určeného časového období.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__63003_3243952077"
    class="anchor"></span>Pokud je v elementu
    &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element
    &lt;nsesss:MesicDo&gt;, potom je jeho hodnota větší než
    &lt;nsesss:MesicOd&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>Stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský
element &lt;nsesss:MesicDo&gt;, je jeho hodnota větší než
&lt;nsesss:MesicOd&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.8.3</td>
</tr>
<tr class="odd">
<td>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský
element &lt;nsesss:MesicDo&gt;, jeho hodnota není větší než
&lt;nsesss:MesicOd&gt;.</td>
<td>chyba</td>
<td>474020</td>
<td>Není v souladu rozsah určeného časového období.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__63005_3243952077"
    class="anchor"></span>Pokud je v elementu
    &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element
    &lt;nsesss:RokDo&gt;, potom je jeho hodnota větší než
    &lt;nsesss:RokOd&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th><em>výsledek</em></th>
<th><em>stav</em></th>
<th><em>kód stavu</em></th>
<th><em>vypsané hlášení</em></th>
<th><em>následující krok</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský
element &lt;nsesss:RokDo&gt;, je jeho hodnota větší než
&lt;nsesss:RokOd&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.9</td>
</tr>
<tr class="even">
<td>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský
element &lt;nsesss:RokDo&gt;, jeho hodnota není větší než
&lt;nsesss:RokOd&gt;.</td>
<td>chyba</td>
<td>474030</td>
<td>Není v souladu rozsah určeného časového období.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19746_1687973178"
    class="anchor"></span>Kontrola, zda je Dokument jako základní entita
    zatříděn

Pokud je základní entitou dokument (&lt;nsesss:Dokument&gt;), obsahuje v
hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;,
&lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Základní entita dokument (&lt;nsesss:Dokument&gt;), obsahuje v
hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;,
&lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.10.1</td>
</tr>
<tr class="odd">
<td>Základní entita dokument (&lt;nsesss:Dokument&gt;) neobsahuje v
hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;,
&lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;.</td>
<td>chyba</td>
<td>474060</td>
<td>Chybí zatřídění dokumentu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19748_1687973178"
    class="anchor"></span>Kontrola vyplnění příjemce u odeslaného
    dokumentu

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do
31. 7. 2012 včetně.

1.  <span id="__RefNumPara__63011_3243952077"
    class="anchor"></span>Pokud existuje element &lt;nsesss:Vyrizeni&gt;
    a obsahuje dětský element &lt;nsesss:DatumOdeslani&gt;, pak současně
    obsahuje i element &lt;nsesss:Prijemce&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>V elementu &lt;nsesss:Vyrizeni&gt;, který obsahuje dětský element
&lt;nsesss:DatumOdeslani&gt;, je i element &lt;nsesss:Prijemce&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.10.2</td>
</tr>
<tr class="odd">
<td>V elementu &lt;nsesss:Vyrizeni&gt;, který obsahuje dětský element
&lt;nsesss:DatumOdeslani&gt;, není element &lt;nsesss:Prijemce&gt;.</td>
<td>chyba</td>
<td>474070</td>
<td>Chybí příjemce odeslaného dokumentu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__63013_3243952077"
    class="anchor"></span>Pokud existuje element &lt;nsesss:Vyrizeni&gt;
    a obsahuje dětský element &lt;nsesss:Prijemce&gt;, je uveden i
    element &lt;nsesss:DatumOdeslani&gt;.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>V elementu &lt;nsesss:Vyrizeni&gt;, který obsahuje dětský element
&lt;nsesss:Prijemce&gt;, je i element &lt;nsesss:DatumOdeslani&gt;.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.11.1</td>
</tr>
<tr class="odd">
<td>V elementu &lt;nsesss:Vyrizeni&gt;, který obsahuje dětský element
&lt;nsesss:Prijemce&gt;, není element &lt;nsesss:DatumOdeslani&gt;.</td>
<td>chyba</td>
<td>474080</td>
<td>Chybí datum odeslaného dokumentu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19756_1687973178"
    class="anchor"></span>Kontrola ověření autentizačních prvků

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do
31. 7. 2012 včetně.

1.  <span id="__RefNumPara__63023_3243952077"
    class="anchor"></span>Kontrola přítomnosti strojového zápisu času
    opatření komponenty (počítačového souboru) elektronickým podpisem,
    elektronickou značkou nebo časovým razítkem.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;nsesss:CasPouziti&gt; obsahuje atribut datum</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.11.2</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss:CasPouziti&gt; neobsahuje atribut datum</td>
<td>chyba</td>
<td>475040</td>
<td>Chybí strojový zápis času opatření komponenty (počítačového souboru)
elektronickým podpisem, elektronickou značkou nebo časovým
razítkem.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__63025_3243952077"
    class="anchor"></span>Kontrola přítomnosti strojový zápis času
    ověření elektronického podpisu, elektronické značky nebo časového
    razítka.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;nsesss:CasOvereni&gt; obsahuje atribut datum.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.11.3</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss:CasOvereni&gt; neobsahuje atribut datum.</td>
<td>chyba</td>
<td>475050</td>
<td>Chybí strojový zápis času ověření elektronického podpisu,
elektronické značky nebo časového razítka.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__63027_3243952077"
    class="anchor"></span>Kontrola přítomnosti strojového zápisu času, k
    němuž je vztaženo posuzování platnosti elektronického podpisu,
    elektronické značky nebo časového razítka.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;nsesss:PosuzovanyOkamzik&gt; obsahuje atribut
datum.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.11.4</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss:PosuzovanyOkamzik&gt; neobsahuje atribut
datum.</td>
<td>chyba</td>
<td>475060</td>
<td>Chybí strojový zápis času, k němuž je vztaženo posuzování platnosti
elektronického podpisu, elektronické značky nebo časového razítka.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__63029_3243952077"
    class="anchor"></span>Kontrola souladu rozsahu platnosti certifikátu
    elektronického podpisu, elektronické značky nebo časového razítka.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>V elementu &lt;nsesss:Platnost&gt; obsahuje dětský element
&lt;nsesss:PlatnostOd&gt; menší hodnotu, než je hodnota elementu
&lt;nsesss:PlatnostDo&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.12</td>
</tr>
<tr class="odd">
<td>V elementu &lt;nsesss:Platnost&gt; neobsahuje dětský element
&lt;nsesss:PlatnostOd&gt; menší hodnotu, než je hodnota elementu
&lt;nsesss:PlatnostDo&gt;</td>
<td>chyba</td>
<td>475070</td>
<td>Není v souladu rozsah platnosti certifikátu elektronického podpisu,
elektronické značky nebo časového razítka.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19760_1687973178"
    class="anchor"></span>Kontrola vyplnění hodnot názvu

Tag &lt;nsesss:nazev&gt; musí být vyplněn – u entit Komponenta,
Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán, Typový
spis: Název obsahuje krátký popis entity nebo objektu vystihující jejich
stručný obsah.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Tag &lt;nsesss:nazev&gt; není prázdný u entit Komponenta, Dokument,
Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.13</td>
</tr>
<tr class="odd">
<td>Tag &lt;nsesss:nazev&gt; je prázdný u entit Komponenta, Dokument,
Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis</td>
<td>upozornění</td>
<td>475090</td>
<td>U entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim,
Spisový plán nebo Typový spis není vyplněn název (krátký popis entity
nebo objektu vystihující jejich stručný obsah).</td>
<td>27.13</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19762_1687973178"
    class="anchor"></span>Upozornění na použití prvku neevidence

Použití elementu &lt;nsesss:neevidence&gt; je možné pouze ve výjimečných
případech: „Sada elementů pro popis entit, které neprošly evidencí
dokumentů (např. jde o nalezené dokumenty, dokumenty politických
představitelů, publikace). Tento prvek řeší výjimečné případy podchycení
neevidovaných entit.“

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Element &lt;nsesss:neevidence&gt; není uveden.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.14</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss:neevidence&gt; je uveden.</td>
<td>upozornění</td>
<td>475100</td>
<td>Jde o neevidovaný dokument.</td>
<td>27.14</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19764_1687973178"
    class="anchor"></span>Kontrola, zda jsou vyřešeny konflikty
    skartačních režimů – skartační lhůty

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;) nebo spis
(&lt;nsesss:Spis&gt;), potom v hierarchii dětských elementů
&lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;,
&lt;nsesss:SkartacniRezim&gt; obsahuje element
&lt;nsesss:SkartacniLhuta&gt; hodnotu, která je rovna nejvyšší skartační
lhůtě dětské entity dokument (&lt;nsesss:Dokument&gt;).

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em>výsledek</em></td>
<td><em>stav</em></td>
<td><em>kód stavu</em></td>
<td><em>vypsané hlášení</em></td>
<td><em>následující krok</em></td>
</tr>
<tr class="even">
<td>Hodnota elementu &lt;nsesss:SkartacniLhuta&gt; Dílu nebo Spisu je
rovna nejvyšší skartační lhutě entity dokument
(&lt;nsesss:Dokument&gt;).</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>27.15</td>
</tr>
<tr class="odd">
<td>Hodnota elementu &lt;nsesss:SkartacniLhuta&gt; Dílu nebo Spisu není
rovna nejvyšší skartační lhutě entity dokument
(&lt;nsesss:Dokument&gt;).</td>
<td>chyba</td>
<td>476010</td>
<td>U dílu, spisu nebo dokumentu je chybně uvedena skartační lhůta
(nebyl vyřešen konflikt skartačních režimů při přetřídění)</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc19766_1687973178"
    class="anchor"></span>Kontrola spisových znaků v seskupení

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;) nebo spis
(&lt;nsesss:Spis&gt;), potom v hierarchii dětských elementů
&lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Trideni&gt;, obsahují elementy
&lt;nsesss:JednoduchySpisovyZnak&gt; a
&lt;nsesss:PlneUrcenySpisovyZnak&gt; hodnotu, která je shodná s
příslušnými hodnotami dětské entity dokument (&lt;nsesss:Dokument&gt;).

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Hodnoty elementů &lt;nsesss:JednoduchySpisovyZnak&gt; a
&lt;nsesss:PlneUrcenySpisovyZnak&gt; základních entit Díl nebo Spis se
shodují s příslušnými hodnotami dětské entity dokument
(&lt;nsesss:Dokument&gt;)</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.1</td>
</tr>
<tr class="even">
<td>Hodnoty elementů &lt;nsesss:JednoduchySpisovyZnak&gt; a
&lt;nsesss:PlneUrcenySpisovyZnak&gt; základních entit Díl nebo Spis se
neshodují s příslušnými hodnotami dětské entity dokument
(&lt;nsesss:Dokument&gt;)</td>
<td>chyba</td>
<td>476020</td>
<td>Dílu nebo spis má odlišný spisový znak než zatříděný dokument.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc199151_1622069679"
    class="anchor"></span>Kontrola spisového znaku

Při kontrole spisového znaku je uzavřená množina oddělovačů

„ “ (mezera),

b\) „–“ (pomlčka),

c\) „/“ (lomítko),

d\) „.“ (tečka).

podle NSESSS bod 3.1.12. Dále se předpokládá, že znak používaný v jedné
eSSl jako oddělovač tento význam v jiné eSSl mít nemusí. V důsledku toho
bude kontrola probíhat jako ověření, že spisový znak entity začíná
řetězcem A, který je roven spisovému znaku nadřazené věcné skupiny nebo
součásti, a končí řetězcem B, který je roven jednoduchému spisovému
znaku entity. Celková délka spisového znaku pak musí být větší než
součet délek řetězců A a B. U nejvýše postavené věcné skupiny je spisový
znak roven jednoduchému spisovému znaku.

1.  <span id="__RefHeading___Toc199153_1622069679"
    class="anchor"></span>Kontrola vyplnění jednoduchého spisového znaku
    u věcných skupin

Element &lt;nsesss:JednoduchySpisovyZnak&gt; a nesmí být prázdný.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 37%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Hodnoty elementů &lt;nsesss:JednoduchySpisovyZnak&gt; a
&lt;nsesss:PlneUrcenySpisovyZnak&gt; jsou vyplněny.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.2.1</td>
</tr>
<tr class="odd">
<td>Element &lt;nsesss:JednoduchySpisovyZnak&gt; není vyplněn.</td>
<td>chyba</td>
<td>476030</td>
<td>Některá zentit nemá uvedený jednoduchý spisový znak (některý
zelementů &lt;nsesss:JednoduchySpisovyZnak&gt; není vyplněn).</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc199155_1622069679"
    class="anchor"></span>Kontrola plně určeného spisového znaku u věcné
    skupiny

    1.  <span id="__RefHeading___Toc26936_4049285487"
        class="anchor"></span>Kontrola spisového znaku u nejvýše
        postavené věcné skupiny

Jednoduchý spisový znak musí být roven spisovému znaku.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Spisový znak je roven jednoduchému spisovému znaku</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.2.2</td>
</tr>
<tr class="odd">
<td>Spisový znak není roven jednoduchému spisovému znaku</td>
<td>chyba</td>
<td>476060</td>
<td>Spisový znak věcné skupiny <em>„skupinaX“</em> neodpovídá jejímu
postavení v hierarchické struktuře spisového plánu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc26938_4049285487"
    class="anchor"></span>Kontrola spisového znaku dceřiné věcné skupiny

Pro každou dceřinou věcnou skupinu uvedenou ve strukturální mapě musí
spisový znak vyhovovat následujícím podmínkám:

a\) Začíná řetězcem, který se roven spisovému znaku nadřazené věcné
skupiny

b\) Končí řetězcem, který se roven jednoduchému spisovému znaku.

c\) Je delší než součet spisového znaku nadřazené věcné skupiny a
jednoduchému spisovému znaku.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Spisový znak věcné skupiny splňuje definované podmínky</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.3</td>
</tr>
<tr class="odd">
<td>Spisový znak věcné skupiny nesplňuje definované podmínky</td>
<td>chyba</td>
<td>476060</td>
<td>Spisový znak věcné skupiny <em>„skupinaX“</em> neodpovídá jejímu
postavení v hierarchické struktuře spisového plánu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc199157_1622069679"
    class="anchor"></span>Kontrola struktury spisového znaku u součásti

Pro každou součást uvedenou ve strukturální mapě musí spisový znak
vyhovovat následujícím podmínkám:

a\) Začíná řetězcem, který se roven spisovému znaku nadřazené věcné
skupiny

b\) Končí řetězcem, který se roven jednoduchému spisovému znaku.

c\) Je delší než součet spisového znaku nadřazené věcné skupiny a
jednoduchému spisovému znaku.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Spisový znak součásti odpovídá definovaným podmínkám</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.4</td>
</tr>
<tr class="odd">
<td>Spisový znak součásti neodpovídá definovaným podmínkám</td>
<td>chyba</td>
<td>476070</td>
<td>Spisový znak součásti <em>„součástX“</em> neodpovídá jejímu
postavení v hierarchické struktuře spisového plánu.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc199159_1622069679"
    class="anchor"></span>Kontrola spisového znaku u typového spisu

Jednoduchý spisový znak a spisový znak typového spisu musí být shodný se
spisovým znakem a jednoduchým spisovým znakem nejbližší nadřazené věcné
skupiny.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Spisové znaky entity typový spis jsou stejné jako u nejbližší
nadřazené věcné skupiny .</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.5</td>
</tr>
<tr class="odd">
<td>Spisové znaky entity typový spis a nejbližší nadřazené věcné skupiny
se liší.</td>
<td>chyba</td>
<td>476080</td>
<td>Spisové znaky entity typový spis a nejbližší nadřazené věcné skupiny
se liší.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc23968_527687288"
    class="anchor"></span>Kontrola přítomnosti tagu UrcenoProTypovéSpisy

Jedná-li se o věcnou skupinu určenou pro typové spisy, musí být uveden v
hierarchnii VecnaSkupina/EvidencniUdaje atribut
&lt;UrcenoProTypoveSpisy&gt;. Jinak se předpokládá, že věná skupina
neobsahuje typové spisy.

Požadavek NSESSS, bod 1.51

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>Výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Jedná se o věcnou skupinu obsahující typové spisy a je označena
tagem &lt;UrcenoProTypoveSpisy&gt;</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.6</td>
</tr>
<tr class="odd">
<td>Ve věcné skupině nejsou typové spisy a je označena tagem
&lt;UrcenoProTypoveSpisy&gt;</td>
<td>chyba</td>
<td>nová</td>
<td>Věcná skupina je určena pro typové spisy, lae obsahuje pouze spisy
nebo dokumenty.</td>
<td>32</td>
</tr>
<tr class="even">
<td>‍Ve věcné skupině jsou typové spisy a není označena tagem
&lt;UrcenoProTypoveSpisy&gt;</td>
<td>chyba</td>
<td>nová</td>
<td>Věcná skupina, která není určena pro typové spisy, je obsahuje.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc199161_1622069679"
    class="anchor"></span>Kontrola spisového znaku u základní entity

Jednoduchý spisový znak a spisový znak základní entity musí být shodný
se spisovým znakem a jednoduchým spisovým znakem nejbližší nadřazené
entity (věcné skupiny pro spis a dokument nebo součásti pro díl).

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Spisové znaky základní entity a nejbližší nadřazené entity jsou
shodné.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.7</td>
</tr>
<tr class="odd">
<td>Spisové znaky základní entity a nejbližší nadřazené entity se
liší.</td>
<td>chyba</td>
<td>476090</td>
<td>Spisové znaky základní entity a nejbližší nadřazené entity se
liší.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefNumPara__14706_2589438302"
    class="anchor"></span>Kontrola existence křížového odkazu

Dle NSESSS, ustanovení 9.2.2. , obsahuje balíček SIP mimo jiné všechny
pevnými křížovými odkazy propojené spisy. Je proto třeba ověřit, zda
každý pevný křížový odkaz odkazuje na entitu umístěnou v SIP.

Požadavek NSESSS 4.1.2 („ESSL umožňuje uživatelské roli vytvořit pevný
křížový odkaz v případě připojení spisu k jinému spisu“)

Požadavek NSESSS 4.1.3 („ESSL nedovolí vytvářet pevné křížové odkazy na
spisy v dílu typového spisu“)

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Pevné křížové odkazy odkazují na entity, které jsou v SIP</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>28.8</td>
</tr>
<tr class="even">
<td>Pevný křížový odkaz odkazuje na entitu, která se v SIP
nevyskytuje</td>
<td>chyba</td>
<td>476100</td>
<td>Pevný křížový odkaz odkazuje na entitu,která se v SIP
nevyskytuje</td>
<td>32</td>
</tr>
<tr class="odd">
<td>Pevný křížový odkaz je umístěn na dokumentu</td>
<td>chyba</td>
<td>xxxxxx</td>
<td>Pevný křížový odkaz nelze použít na dokument.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Pevný křížový odkaz je připojen ke spisu, který je vložený do dílu
typového spisu.</td>
<td>chyba</td>
<td>xxxxxx</td>
<td>Pevným křížovým odkazem nelze propojovat spisy vložené do typových
spisů.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc26425_2995305414"
    class="anchor"></span>Kontrola spisového znaku entit spojených
    křížovým odkazem

ESSL nejpozději při uzavření spisu obsahujícího pevný křížový odkaz
přetřídí jeden ze spisů do věcné skupiny ke druhému spisu. Spisy spojené
pevným křížovým odkazem, tudíž mají stejný spisový znak.

Požadavek NSESSS, body 4.1.4, 4.1.5 ,

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Entity spojené pevným křížovým odkazem mají stejný spisový znak</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>29.1</td>
</tr>
<tr class="odd">
<td>Entity spojené pevným křížovým odkazem mají odlišný spisový
znak</td>
<td>chyba</td>
<td>476110</td>
<td>Entity spojené pevným křížovým odkazem mají odlišný spisový
znak</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc31671_2037256604"
    class="anchor"></span>Kontrola komponent

Při validaci probíhá kontrola přiložených komponent z hlediska popisných
metadat a identifikovaných datových formátů.

Každá komponenta musí být alespoň v jedné své verzi ve formátu, který
odpovídá Formátovým pravidlům Národního archivu; tzn. buď ve výstupním
datovém formátu dle § 23 vyhlášky 259/2012 Sb., o podrobnostech výkonu
spisové služby v platném znění, pokud výstupní datový formát pro daný
typ dokumentu existuje, nebo ve formátu nativním ev. ve formátu
doporučeném Formátovými pravidly NA.

1.  <span id="__RefHeading___Toc31673_2037256604"
    class="anchor"></span>Pořadí komponent

Pořadí komponent v rámci jednoho dokumentu tvoří vzestupnou a souvislou
řadu počínaje 1. Nuly na začátku se tolerují.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012
včetně; platí pro digitální i analogové dokumenty; platí pro výběr
archiválií i pro předání do archivu.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<tbody>
<tr class="odd">
<td>výsledek</td>
<td>stav</td>
<td>kód stavu</td>
<td>vypsané hlášení</td>
<td>následující krok</td>
</tr>
<tr class="even">
<td>Alespoň jedna z uvedených komponent dokumentu má číslo pořadí
1.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>29.2</td>
</tr>
<tr class="odd">
<td>Žádná z uvedených komponent dokumentu nemá číslo pořadí 1.</td>
<td>chyba</td>
<td>480010</td>
<td>V rámci jednoho dokumentu v komponentě s nejnižší hodnotou attributu
"poradi" není hodnota atributu "poradi" rovna 1.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc31675_2037256604"
    class="anchor"></span>Pořadí a verze komponenty

Všechny verze jedné komponenty musí mít stejné číslo pořadí.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012
včetně; platí pro digitální i analogové dokumenty; platí pro výběr
archiválií i pro předání do archivu.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Všechny komponenty s totožným číslem pořadí se v rámci jednoho
dokumentu liší číslem verze.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>29.3</td>
</tr>
<tr class="even">
<td>V rámci jednoho dokumentu se vyskytuje více komponent se stejným
číslem pořadí a neliší se číslem verze.</td>
<td>chyba</td>
<td>480020</td>
<td>V rámci jednoho dokumentu se vyskytuje více komponent se stejnou
hodnotou atributu "poradi", které se neliší hodnotou atributu
"verze".</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc31677_2037256604"
    class="anchor"></span>Pořadí a druh komponenty

Všechny komponenty se stejným číslem pořadí jsou označeny shodným textem
druhu komponenty. Druh komponenty musí být vyplněn.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012
včetně; platí pro digitální i analogové dokumenty; platí pro výběr
archiválií i pro předání do archivu.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Atribut „druh“ prvku „Komponenta“ je prázdný.</td>
<td>chyba</td>
<td>480030</td>
<td>Atribut „druh“ není vyplněn.</td>
<td>32</td>
</tr>
<tr class="even">
<td>Všechny komponenty se stejným číslem pořadí obsahují stejný text v
atributu „druh“ v rámci jednoho dokumentu.</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>29.4</td>
</tr>
<tr class="odd">
<td>Všechny komponenty se stejným číslem pořadí neobsahují stejný text v
atributu „druh“ v rámci jednoho dokumentu.</td>
<td>chyba</td>
<td>480040</td>
<td>V rámci jednoho dokumentu se vyskytuje více komponent se stejnou
hodnotou atributu „poradi“ a různými hodnotami atributu
„druh“<em>.</em></td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc31679_2037256604"
    class="anchor"></span>Forma uchování a identifikace Výstupních
    datových formátů

Nejedná-li se o formu uchování „*kontejner*“ nebo „*digitalizát*“
nejnovější verze komponenty digitálního dokumentu vSIP musí být ve
výstupním datovém formátu, pokud je stanoven (srv. Formátová pravidla
NA), amusí být označena formou uchování jako „*Originál*“ nebo
„*Originál ve výstupním datovém formátu*“.

Jedná-li se o formu uchování „*kontejner*“, pak musí být v dokumentu
přítomna alespoň jedna další komponenta s jiným pořadím (NSESSS, bod
2.4.3). (Z kontejneru musí být vždy samostatně zpracovány všechny
komponenty). Nejnovější verze této další komponenty/komponent
digitálního dokumentu vSIP musí být ve výstupním datovém formátu, pokud
je stanoven (srv. Formátová pravidla NA), amusí být označena/označeny
formou uchování jako „*Originál*“ nebo „*Originál ve výstupním datovém
formátu*“.

Jedná-li se o formu uchování „*digitalizát*“, musí jeho nejnovější verze
být ve výstupním datovém formátu, pokud je stanoven (srv. Formátová
pravidla NA).

Do SIP se povinně přidává verze s označením formy uchování „*Originál*“
a nejméně poslední verze komponenty.

„*Originál ve výstupním datovém formátu*“ musí být skutečně ve výstupním
datovém formátu.

Není-li „*Originál*“ ve výstupním datovém formátu, musí existovat
„*Originál ve výstupním datovém formátu*“.

Jestliže je „*Originál*“ ve výstupním datovém formátu, nemusí být
přidána verze sformou uchování „*Originál ve výstupním datovém
formátu*“.

„*Koncept*“ nemusí být ve výstupním datovém formátu.

Pokud pro komponentu neexistuje výstupní datový formát dle § 23
Vyhlášky, označí se jako „*Originál*“.

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do
31. 7. 2012 včetně; platí pro digitální dokumenty; platí pro předání do
archivu.

**Použití Formátových pravidel NA:**

Odpovídá Formátovým pravidlům = tzn. ve Formátových pravidlech je
alespoň v jednom ze sloupců „Výstupní formát“ nebo „Výstupní formát
alternativně“ označeno jako výstupní datový formát nebo možno ponechat.

Neodpovídá Formátovým pravidlům = tzn. ve Formátových pravidlech je ve
všech sloupcích „Výstupní formát“ a „Výstupní formát alternativně“,
pokud jsou vyplněny, uveden odkaz na odstavec §23 vyhlášky 259/2012
Sb., podle nějž je nutné daný formát převést na výstupní datový formát;
nebo je uveden jiný doporučený formát; nebo je vyžadováno rozbalení a
poté převedení jednotlivých komponent.

Očekávaný formát nebo akce = formát nebo akce, které jsou uvedeny ve
Formátových pravidlech ve sloupcích „Výstupní formát“ a „Výstupní formát
alternativně“

Individuální posouzení archivářem = uplatní se, pokud se v jednom ze
sloupců „Výstupní formát“ nebo „Výstupní formát alternativně“ vyskytuje
hodnota Individuální posouzení archivářem. Archiv musí posoudit hodnost
uložení komponenty v předloženém formátu ad hoc.

1.  <span id="__RefHeading___Toc25240_527687288"
    class="anchor"></span>Kontejnerové formáty v
    SIPUK<u>o</u>ntejnerovými formáty jsou např. ASiC, FO/ZFO, EML,
    ISDOCX, ZIP, PDF/A a lze je přidávat do SIP jako samostatnou
    komponentu s vyznačením formy uchování <u>„*kontejner*“</u>

Požadavky NSESSS kapitoly 2.4.

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Komponenta má formu uchování „<em>kontejner</em>“ a jedná se o
kontejnerový formát (srv. Formátová pravidla NA)</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>29.4.2</td>
</tr>
<tr class="even">
<td>Komponenta má formu uchování „<em>kontejner</em>“ a nejedná se o
kontejnerový formát (srv. Formátová pravidla NA)</td>
<td>chyba</td>
<td>nová</td>
<td>Komponenta má formu uchování „kontejner“ a nejedná se o kontejnerový
formát (srv. Formátová pravidla NA)</td>
<td>32</td>
</tr>
<tr class="odd">
<td>‍Komponenta má formu uchování „<em>kontejner</em>“ a v dokumentu je
alespoň jedna další komponenta s jiným pořadím, formou uchování
„<em>Originál</em>“ nebo „<em>Originál ve výstupním datovém
formátu</em>“</td>
<td>V pořádku</td>
<td></td>
<td></td>
<td>Přeskočit u „kontejneru kontroly Chyba: zdroj odkazu nenalezen</td>
</tr>
<tr class="even">
<td>‍‍Komponenta má formu uchování „<em>kontejner</em>“ a v dokumentu není
alespoň jedna další komponenta s jiným pořadím, formou uchování
„<em>Originál</em>“ nebo „<em>Originál ve výstupním datovém
formátu</em>“</td>
<td>chyba</td>
<td>nová</td>
<td>Kontejner xxxnázev souboruxxx není rozbalen.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc25242_527687288"
    class="anchor"></span>Kontrola formy uchování

<table style="width:100%;">
<colgroup>
<col style="width: 28%" />
<col style="width: 8%" />
<col style="width: 8%" />
<col style="width: 36%" />
<col style="width: 17%" />
</colgroup>
<thead>
<tr class="header">
<th>výsledek</th>
<th>stav</th>
<th>kód stavu</th>
<th>vypsané hlášení</th>
<th>následující krok</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Hodnota atributu &lt;forma_uchovani&gt; je <em>Originál</em> nebo
<em>digitalizát</em> a příslušný soubor odpovídá Formátovým
pravidlům</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>31</td>
</tr>
<tr class="even">
<td>Hodnota atributu &lt;forma_uchovani&gt; je <em>Originál ve výstupním
datovém formátu</em> a příslušný soubor odpovídá Formátovým pravidlům
(tzn. je ve výstupním datovém formátu).</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>31</td>
</tr>
<tr class="odd">
<td>Hodnota atributu &lt;forma_uchovani&gt; je <em>Originál ve výstupním
datovém formátu</em> a příslušný soubor neodpovídá Formátovým pravidlům
(tzn. není ve výstupním datovém formátu nebo nutno rozbalit).</td>
<td>chyba</td>
<td>480110</td>
<td><p>Komponenta …., poradi = ... s formou uchování "originál ve
výstupním datovém formátu" není ve výstupním datovém formátu:
identifikovaný formát/ očekávaný formát</p>
<p>popř.</p>
<p>Komponentu ..., poradi = ... nutno rozbalit.</p></td>
<td>32</td>
</tr>
<tr class="even">
<td>Hodnota atributu &lt;forma_uchovani&gt; je <em>Originál,</em>
příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě
existuje vyšší verze s &lt;formou_uchování&gt; <em>Originál</em> nebo
<em>Originál ve výstupním datovém formátu</em>, která odpovídá
Formátovým pravidlům</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td>32</td>
</tr>
<tr class="odd">
<td>Hodnota atributu &lt;forma_uchovani&gt; je <em>Originál</em>,
příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě
neexistuje vyšší verze s &lt;formou_uchování&gt; <em>Originál</em> nebo
<em>Originál ve výstupním datovém formátu.</em></td>
<td>chyba</td>
<td>480120</td>
<td><p>Komponenta ..., poradi = ... s formou uchování "originál"
nesplňuje Formátová pravidla NA. Komponenta splňující Formátová pravidla
NA se stejným "poradi" a formou uchování „originál“ nebo „originál ve
výstupním datovém formátu" v dokumentu není.</p>
<p>identifikovaný formát/očekávaný formát</p>
<p>popř.</p>
<p>Komponentu …., poradi = ... nutno rozbalit.</p></td>
<td>32</td>
</tr>
<tr class="even">
<td>‍Hodnota atributu &lt;forma_uchovani&gt; je „<em>digitalizát“,</em>
příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě
existuje vyšší verze s &lt;formou_uchování&gt; <em>digitalizát</em> nebo
<em>Originál ve výstupním datovém formátu</em>, která odpovídá
Formátovým pravidlům</td>
<td>V pořádku</td>
<td></td>
<td></td>
<td>31</td>
</tr>
<tr class="odd">
<td>‍Hodnota atributu &lt;forma_uchovani&gt; je „<em>digitalizát“,</em>
příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě
existuje vyšší verze s &lt;formou_uchování&gt; d<em>igitalizát</em> nebo
<em>Originál ve výstupním datovém formátu</em>, která odpovídá
Formátovým pravidlům</td>
<td>chyba</td>
<td>nová</td>
<td></td>
<td>32</td>
</tr>
<tr class="even">
<td>Pro „<em>koncept</em>“ není „<em>Originál</em>“, není “<em>Originál
ve výstupním datovém formátu</em>”</td>
<td>chyba</td>
<td>480130</td>
<td><p>Pro komponentu ..., poradi = ... v dokumentu není komponenta se
stejným "poradi" a formou uchování "originál" nebo "originál ve
výstupním datovém formátu“.</p>
<p>identifikovaný formát/očekávaný formát</p></td>
<td>32</td>
</tr>
<tr class="odd">
<td>Hodnota atributu &lt;forma_uchovani&gt; je <em>Originál,</em> jedná
se o nejvyšší verzi dané komponenty a podle Formátových pravidel je
vyžadováno individuální posouzení archivářem.</td>
<td>chyba</td>
<td>480140</td>
<td><p>U komponenty ... je vyžadováno individuální posouzení
archivářem.</p>
<p>identifikovaný formát/ očekávaný formát</p></td>
<td>32</td>
</tr>
<tr class="even">
<td>Formát nebyl identifikován</td>
<td>chyba</td>
<td>480150</td>
<td>U komponenty ... se nepodařilo identifikovat formát, je vyžadováno
individuální posouzení archivářem.</td>
<td>32</td>
</tr>
</tbody>
</table>

1.  <span id="__RefHeading___Toc31655_2721303823"
    class="anchor"></span>Validace pro potřeby skartačního řízení

Samostatná validace pro potřeby skartačního řízení vypuštěna. Odchylky
od celé validace byly zapracovány do existujících testů.

1.  <span id="__RefNumPara__63037_3243952077" class="anchor"></span>SIP
    je validní

2.  <span id="__RefNumPara__19244_1687973178"
    class="anchor"></span>Konec
