Pravidla pro validaci SIP, verze 04.02.07

'''Obsah'''

[[#přehled-změn|Přehled změn 7]]

1 [[#__RefNumPara__51629_439631637|Kontrola, zda je posuzovaný SIP adresář nebo ZIP 8]]

2 [[#__RefHeading___Toc11906_1604854354|Kontrola, zda lze ZIP rozbalit 8]]

3 [[#__RefHeading___Toc6501_2978758429|Kontrola, zda ZIP obsahuje právě jeden adresář 8]]

4 [[#__RefHeading___Toc14361_189178154|Kontrola, zda SIP obsahuje soubor mets.xml 9]]

5 [[#__RefHeading___Toc14364_189178154|Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml 9]]

6 [[#__RefHeading___Toc13524_336557719|Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje komponenty 9]]

7 [[#__RefNumPara__51627_439631637_kopie_1|Kontrola, zda není použit BOM (Byte Order Mark) 9]]

8 [[#__RefHeading___Toc14311_2978758429|Zjištění verze NSeSSS dle XML 10]]

9 [[#__RefHeading___Toc47755_1706364036_kopie|Kontrola délky názvu SIP 11]]

10 [[#__RefNumPara__8641_2978758429|Načtení XML 11]]

11 [[#__RefNumPara__8711_2978758429|Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8 12]]

12 [[#__RefHeading___Toc14319_2978758429|Kontrola, zda XML obsahuje právě jeden kořenový element &lt;mets:mets&gt; 12]]

13 [[#__RefHeading___Toc14321_2978758429|Element &lt;mets:mets&gt; kontroly přítomnosti atributů a jejich hodnot 12]]

13.1 [[#__RefHeading___Toc14323_2978758429|Kontrola atributu xsi:schemaLocation 12]]

13.2 [[#__RefHeading___Toc14325_2978758429|Kontrola atributu xmlns:nsesss 13]]

13.3 [[#__RefHeading___Toc14327_2978758429|Kontrola atributu xmlns:mets 13]]

13.4 [[#__RefHeading___Toc18691_2978758429|Kontrola atributu xmlns:tp 14]]

13.5 [[#__RefHeading___Toc18693_2978758429|Kontrola atributu xmlns:xlink 14]]

13.6 [[#__RefHeading___Toc18695_2978758429|Kontrola atributu LABEL 14]]

13.7 [[#__RefHeading___Toc18697_2978758429|Kontrola atributu OBJID 15]]

14 [[#__RefHeading___Toc14331_2978758429|Kontrola zda potomci elementu&lt;mets:mets&gt;, kromě elementu &lt;nssess:jineudaje&gt; neobsahují atribut xmlns 15]]

15 [[#__RefNumPara__20222_1795861371|Kontrola validity xml dokumentu proti schématům mets.xsd a nsesss.xsd 16]]

16 [[#__RefHeading___Toc14335_2978758429|Kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající 16]]

16.1 [[#__RefNumPara__9296_2978758429|Kontrola zda element &lt;mets:mets&gt; obsahuje dceřiný element &lt;mets:metsHdr&gt; 17]]

16.2 [[#__RefHeading___Toc18699_2978758429|Kontrola atributů v &lt;mets:metsHdr&gt; 17]]

16.2.1 [[#__RefNumPara__25021_2009956519|Kontrola atributu LASTMODDATE, zda je v elementu &lt;mets:metsHdr&gt; uveden. 17]]

16.2.2 [[#__RefNumPara__25019_2009956519|Kontrola atributu CREATEDATE, zda je v elementu &lt;mets:metsHdr&gt; uveden. 17]]

16.3 [[#__RefHeading___Toc68423_439631637|Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION“ nebo „INDIVIDUAL“ 18]]

16.4 [[#__RefHeading___Toc68425_439631637|Kontrola atributu ROLE, že jeho hodnota je „CREATOR“ 18]]

16.5 [[#__RefNumPara__25023_2009956519|Kontrola, zda element &lt;mets:metsHdr&gt; obsahuje právě jeden dceřiný element &lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“ 18]]

16.6 [[#__RefNumPara__34767_584926172|Kontrola, zda element &lt;mets:metsHdr&gt; obsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“ 18]]

16.7 [[#__RefNumPara__25025_2009956519|Kontrola atributu ID, zda je v elementu &lt;mets:agent&gt; uveden a jeho hodnota není prázdný řetězec 19]]

16.8 [[#__RefNumPara__26878_2009956519|Kontrola, zda element &lt;mets:name&gt; obsahuje hodnotu 19]]

17 [[#__RefHeading___Toc14339_2978758429|Kontroly logických chyb obsahu xml dokumentu 19]]

17.1 [[#__RefHeading___Toc33975_584926172|Kontrola, zda element &lt;mets:mets&gt; obsahuje právě jeden dceřiný element &lt;mets:dmdSec&gt; 20]]

17.2 [[#__RefNumPara__15285_584926172|Kontrola, zda element &lt;mets:dmdSec&gt; obsahuje právě jeden dceřiný element &lt;mets:mdWrap&gt; 20]]

17.3 [[#__RefHeading___Toc33979_584926172|Element &lt;mets:mdWrap&gt; - kontrola přítomnosti atributů a jejich hodnot  20]]

17.3.1 [[#__RefHeading___Toc33981_584926172|Kontrola atributu MDTYPEVERSION, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;4.0&quot; 20]]

17.3.2 [[#__RefHeading___Toc27166_2721303823|Kontrola atributu OTHERMDTYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;NSESSS&quot; 21]]

17.3.3 [[#__RefHeading___Toc27168_2721303823|Kontrola atributu MDTYPE, zda je jeho hodnota &quot;OTHER&quot; 21]]

17.3.4 [[#__RefHeading___Toc28643_2721303823|Kontrola atributu MIMETYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;text/xml&quot; 21]]

17.4 [[#__RefHeading___Toc28645_2721303823|Kontrola, zda element &lt;mets:mdWrap&gt; obsahuje právě jeden dceřiný element &lt;mets:xmlData&gt; 22]]

17.5 [[#__RefNumPara__35337_2057745147|Kontrola, zda element &lt;mets:xmlData&gt; obsahuje pouze elementy &lt;nsesss:Dokument&gt; nebo &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt; 22]]

18 [[#__RefNumPara__17559_2706622409|Kontrola, zda element &lt;mets:mets&gt; obsahuje alespoň jeden dceřiný element &lt;mets:amdSec&gt; 23]]

18.1 [[#__RefNumPara__17561_2706622409|Kontrola, zda je atribut ID elementu &lt;mets:amdSec&gt; vyplněn 23]]

18.2 [[#__RefHeading___Toc21297_2706622409|Kontrola, zda element &lt;mets:amdSec&gt; obsahuje právě jeden dceřiný element &lt;mets:digiprovMD&gt; 23]]

18.3 [[#__RefNumPara__13406_1010860644|Kontrola, zda element &lt;mets:digiprovMD&gt; obsahuje právě jeden dceřiný element &lt;mets:mdWrap&gt; 24]]

18.3.1 [[#__RefNumPara__13408_1010860644|Kontrola atributu MDTYPEVERSION, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;4.0&quot; 24]]

18.3.2 [[#__RefNumPara__13410_1010860644|Kontrola atributu OTHERMDTYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;TP&quot; 24]]

18.3.3 [[#__RefNumPara__13412_1010860644|Kontrola atributu MDTYPE, zda je jeho hodnota &quot;OTHER&quot; 25]]

18.3.4 [[#__RefNumPara__13414_1010860644|Kontrola atributu MIMETYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;text/xml&quot; 25]]

18.4 [[#__RefNumPara__13416_1010860644|Kontrola, zda je obsažen transakční protokol 26]]

19 [[#__RefHeading___Toc68431_439631637|Kontrola, zda se v &lt;mets:mets&gt; vyskytuje element &lt;mets:fileSec&gt; 26]]

19.1 [[#__RefHeading___Toc17060_4091241178|Kontrola, zda element &lt;mets:fileGrp&gt; obsahuje alespoň jeden element &lt;mets:file&gt; 27]]

19.1.1 [[#__RefNumPara__16376_1010860644|Kontrola atributu ID elementu &lt;mets:file&gt; 27]]

19.1.2 [[#__RefHeading___Toc17064_4091241178|Kontrola atributu DMDID elementu &lt;mets:file&gt; 28]]

19.1.3 [[#__RefHeading___Toc17066_4091241178|Kontrola atributu MIMETYPE elementu &lt;mets:file&gt; 28]]

19.1.4 [[#__RefHeading___Toc68433_439631637|Kontrola atributu CHECKSUMTYPE elementu &lt;mets:file&gt; 29]]

19.1.5 [[#__RefNumPara__30570_2706622409|Kontrola atributu CHECKSUM elementu &lt;mets:file&gt; 29]]

19.1.6 [[#__RefHeading___Toc17072_4091241178|Kontrola atributu SIZE elementu &lt;mets:file&gt; 30]]

19.1.7 [[#__RefNumPara__31351_2706622409|Kontrola atributu CREATED elementu &lt;mets:file&gt; 30]]

19.2 [[#__RefHeading___Toc17076_4091241178|Kontrola, zda element &lt;mets:file&gt; obsahuje právě jeden dceřiný element &lt;mets:FLocat&gt; 30]]

19.2.1 [[#__RefHeading___Toc17078_4091241178|Kontrola atributu xlink:type 30]]

19.2.2 [[#__RefHeading___Toc17080_4091241178|Kontrola atributu xlink:href 31]]

19.2.3 [[#__RefHeading___Toc17082_4091241178|Kontrola atributu LOCTYPE 31]]

19.3 [[#__RefNumPara__34471_2706622409|Kontrola, zda soubor uvedený v atributu xlink:href elementu FLocat existuje 32]]

19.4 [[#__RefHeading___Toc17086_4091241178|Kontrola, zda je na soubor v adresáři komponenty odkazováno v atributu xlink:href některého z elementů &lt;mets:FLocat&gt; 32]]

19.5 [[#__RefNumPara__36053_2706622409|Ověření kontrolních součtů souborů 32]]

19.6 [[#__RefHeading___Toc17090_4091241178|Ověření, zda je velikost souboru shodná s hodnotou v atributu SIZE 32]]

19.7 [[#__RefHeading___Toc17092_4091241178|Ověření, zda formát souboru odpovídá mimetype 33]]

20 [[#__RefHeading___Toc33983_584926172|Kontrola, zda element &lt;mets:mets&gt; obsahuje právě jeden dceřiný element &lt;mets:structMap&gt; 33]]

20.1 [[#__RefNumPara__21695_1010860644|Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut DMDID 33]]

20.2 [[#__RefHeading___Toc21324_2706622409|Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut ADMID a jeho hodnoty 34]]

20.3 [[#__RefNumPara__21328_2706622409|Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut Type a obsahuje přípustnou hodnotu &quot;spisový plán&quot;, &quot;věcná skupina&quot;, &quot;typový spis&quot;, &quot;součást&quot;, &quot;dil&quot;, &quot;spis&quot;, &quot;dokument&quot;, &quot;komponenta&quot; 34]]

20.4 [[#__RefHeading___Toc25238_527687288|Kontrola, zda mateřskou entitou elementu &lt;mets:fprt&gt; je element &lt;mets:div&gt; s atributem Type=“komponenta“ 35]]

20.5 [[#__RefHeading___Toc17054_4091241178|Kontrola atributu FILEID v elementu &lt;mets:fptr&gt; 35]]

21 [[#__RefNumPara__21291_2706622409|Kontrola, zda zanoření elementů v sekci &lt;mets:structMap&gt; odpovídá NS. Spisový plán má více věcných skupin. Věcné skupiny maj spisy nebo typové spisy nebo dokumenty. Typové spisy mají díly. Spisy a díly mají dokumenty. Dokumenty mají bin. Komponenty 36]]

22 [[#__RefHeading___Toc68435_439631637|Kontrola, zda element &lt;nsesss:Dokument&gt;, jehož předkem je element &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt; neobsahuje v sekci &lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt; 39]]

23 [[#__RefHeading___Toc68437_439631637|Porovnání zda část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci &lt;mets:structMap&gt; se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci &lt;mets:dmdSec&gt; 39]]

24 [[#__RefHeading___Toc53729_1795861371|Kontrola, zda přiložený soubor uvedený v sekci &lt;mets:file&gt; patří do stejné nsesss:Komponenta jako jeho obraz uveden ve strukturální mapě v tagu &lt;mets:div&gt; 41]]

25 [[#__RefHeading___Toc19712_1687973178|Testy obsahu 41]]

25.1 [[#__RefHeading___Toc1829_1121532968|Kontrola duplicity identifikátorů (včetně zdroje) 42]]

25.2 [[#__RefNumPara__16020_2978758429|Kontrola vyplnění identifikátorů 42]]

25.3 [[#__RefNumPara__17921_2978758429|Kontrola vyplnění zdroje u &lt;nsesss:Identifikator&gt; 42]]

25.4 [[#__RefHeading___Toc47763_1706364036|Kontrola vyplnění evidenčního čísla spisu a dokumentu. 43]]

25.5 [[#__RefHeading___Toc47765_1706364036|Kontrola vyplnění pořadového čísla dokumentu, pod nímž je evidován v elektronickém systému spisové služby 43]]

25.6 [[#__RefHeading___Toc47769_1706364036|Kontrola vyplnění jména ze jmenného rejstříku 44]]

25.7 [[#__RefNumPara__36744_2057745147|Kontrola ukládací jednotky u analogových dokumentů 44]]

25.8 [[#__RefHeading___Toc23966_527687288|Kontrola umístění u spisu 45]]

25.9 [[#__RefNumPara__16443_2978758429|Dokument bez komponent musí být označen jako analogový 45]]

25.10 [[#__RefHeading___Toc1837_1121532968|Seskupení obsahující analogový dokument musí mít element &lt;nsesss:AnalogovyDokument&gt; s hodnotou ano 46]]

25.11 [[#__RefNumPara__66258_439631637|Kontrola komponent u digitálního dokumentu 46]]

26 [[#__RefHeading___Toc19720_1687973178|Kontroly související se skartační lhůtou 47]]

26.1 [[#__RefHeading___Toc53733_1795861371|Kontrola, zda je u základní entity uveden tag &lt;nsesss:DataceVyrazeni&gt; 47]]

26.2 [[#__RefHeading___Toc19722_1687973178|Kontrola, zda je správně uveden rok skartační operace Dokumentu 48]]

26.3 [[#__RefNumPara__85019_1786938960|Kontrola, zda je správně uveden rok skartační operace Dílu nebo Spisu 48]]

26.4 [[#__RefHeading___Toc19726_1687973178|Kontrola, zda nastal rok skartační operace základní entity 49]]

27 [[#__RefHeading___Toc53735_1795861371|Kontroly související se skartačním řízením 49]]

27.1 [[#__RefHeading___Toc19728_1687973178|Kontrola, zda jsou vyřešeny konflikty skartačních režimů – skartační znaky 49]]

27.2 [[#__RefHeading___Toc19730_1687973178|Kontrola, zda mateřská entita obsahuje skartační režim 50]]

27.3 [[#__RefHeading___Toc19732_1687973178|Kontrola, zda dokument jako základní entita obsahuje element Vyřízení 51]]

27.4 [[#__RefHeading___Toc19734_1687973178|Kontrola souslednosti data otevření a uzavření entity 51]]

27.5 [[#__RefHeading___Toc19736_1687973178|Kontrola použití elementu SkartacniRizeni u základní entity 51]]

27.6 [[#__RefHeading___Toc19738_1687973178|Kontrola souladu datace elementu SkartacniRizeni vs. RokSkartacniOperace 52]]

27.7 [[#__RefHeading___Toc19740_1687973178|Kontrola roku skartačního řízení 53]]

27.8 [[#__RefHeading___Toc19742_1687973178|Kontrola časových údajů Určeného časového období 53]]

27.8.1 [[#__RefNumPara__62218_3243952077|Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:DatumDo&gt;, potom je jeho hodnota větší než &lt;nsesss:DatumOd&gt;. 53]]

27.8.2 [[#__RefNumPara__63003_3243952077|Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:MesicDo&gt;, potom je jeho hodnota větší než &lt;nsesss:MesicOd&gt;. 54]]

27.8.3 [[#__RefNumPara__63005_3243952077|Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:RokDo&gt;, potom je jeho hodnota větší než &lt;nsesss:RokOd&gt;. 54]]

27.9 [[#__RefHeading___Toc19746_1687973178|Kontrola, zda je Dokument jako základní entita zatříděn 55]]

27.10 [[#__RefHeading___Toc19748_1687973178|Kontrola vyplnění příjemce u odeslaného dokumentu 55]]

27.10.1 [[#__RefNumPara__63011_3243952077|Pokud existuje element &lt;nsesss:Vyrizeni&gt; a obsahuje dětský element &lt;nsesss:DatumOdeslani&gt;, pak současně obsahuje i element &lt;nsesss:Prijemce&gt;. 56]]

27.10.2 [[#__RefNumPara__63013_3243952077|Pokud existuje element &lt;nsesss:Vyrizeni&gt; a obsahuje dětský element &lt;nsesss:Prijemce&gt;, je uveden i element &lt;nsesss:DatumOdeslani&gt;. 56]]

27.11 [[#__RefHeading___Toc19756_1687973178|Kontrola ověření autentizačních prvků 56]]

27.11.1 [[#__RefNumPara__63023_3243952077|Kontrola přítomnosti strojového zápisu času opatření komponenty (počítačového souboru) elektronickým podpisem, elektronickou značkou nebo časovým razítkem. 56]]

27.11.2 [[#__RefNumPara__63025_3243952077|Kontrola přítomnosti strojový zápis času ověření elektronického podpisu, elektronické značky nebo časového razítka. 57]]

27.11.3 [[#__RefNumPara__63027_3243952077|Kontrola přítomnosti strojového zápisu času, k němuž je vztaženo posuzování platnosti elektronického podpisu, elektronické značky nebo časového razítka. 57]]

27.11.4 [[#__RefNumPara__63029_3243952077|Kontrola souladu rozsahu platnosti certifikátu elektronického podpisu, elektronické značky nebo časového razítka. 57]]

27.12 [[#__RefHeading___Toc19760_1687973178|Kontrola vyplnění hodnot názvu 58]]

27.13 [[#__RefHeading___Toc19762_1687973178|Upozornění na použití prvku neevidence 58]]

27.14 [[#__RefHeading___Toc19764_1687973178|Kontrola, zda jsou vyřešeny konflikty skartačních režimů – skartační lhůty 59]]

27.15 [[#__RefHeading___Toc19766_1687973178|Kontrola spisových znaků v seskupení 59]]

28 [[#__RefHeading___Toc199151_1622069679|Kontrola spisového znaku 60]]

28.1 [[#__RefHeading___Toc199153_1622069679|Kontrola vyplnění jednoduchého spisového znaku u věcných skupin 60]]

28.2 [[#__RefHeading___Toc199155_1622069679|Kontrola plně určeného spisového znaku u věcné skupiny 61]]

28.2.1 [[#__RefHeading___Toc26936_4049285487|Kontrola spisového znaku u nejvýše postavené věcné skupiny 61]]

28.2.2 [[#__RefHeading___Toc26938_4049285487|Kontrola spisového znaku dceřiné věcné skupiny 61]]

28.3 [[#__RefHeading___Toc199157_1622069679|Kontrola struktury spisového znaku u součásti 62]]

28.4 [[#__RefHeading___Toc199159_1622069679|Kontrola spisového znaku u typového spisu 62]]

28.5 [[#__RefHeading___Toc23968_527687288|Kontrola přítomnosti tagu UrcenoProTypovéSpisy 62]]

28.6 [[#__RefHeading___Toc199161_1622069679|Kontrola spisového znaku u základní entity 63]]

28.7 [[#__RefNumPara__14706_2589438302|Kontrola existence křížového odkazu 63]]

28.8 [[#__RefHeading___Toc26425_2995305414|Kontrola spisového znaku entit spojených křížovým odkazem 64]]

29 [[#__RefHeading___Toc31671_2037256604|Kontrola komponent 64]]

29.1 [[#__RefHeading___Toc31673_2037256604|Pořadí komponent 65]]

29.2 [[#__RefHeading___Toc31675_2037256604|Pořadí a verze komponenty 65]]

29.3 [[#__RefHeading___Toc31677_2037256604|Pořadí a druh komponenty 66]]

29.4 [[#__RefHeading___Toc31679_2037256604|Forma uchování a identifikace Výstupních datových formátů 66]]

29.4.1 [[#__RefHeading___Toc25240_527687288|Kontejnerové formáty v SIPUKontejnerovými formáty jsou např. ASiC, FO/ZFO, EML, ISDOCX, ZIP, PDF/A a lze je přidávat do SIP jako samostatnou komponentu s vyznačením formy uchování „''kontejner''“ 67]]

29.4.2 [[#__RefHeading___Toc25242_527687288|Kontrola formy uchování 68]]

30 [[#__RefHeading___Toc31655_2721303823|Validace pro potřeby skartačního řízení 70]]

31 [[#__RefNumPara__63037_3243952077|SIP je validní 71]]

32 [[#__RefNumPara__19244_1687973178|Konec 71]]

<span id="přehled-změn"></span>
= Přehled změn =

{|
!width="8%"| verze
!width="8%"| datum
!width="82%"| popis změn
|-
| 45
|
| Výchozí podoba nové verze určené pro validaci SIP podle NSeSSS verze 4
|-
| ‍45.04
|
| Zaneseny podněty P. Nimrichtrové
|-
| ‍04.02.02
| 15. 9. 2023
|
Změna označování verze

Upraveny kontroly do Kontrola zda potomci elementu&lt;mets:mets&gt;, kromě elementu &lt;nssess:jineudaje&gt; neobsahují atribut xmlns včetně.
|-
| ‍04.02.03
| 22. 9. 2023
| Přijaty starší změny. Doplněny nové úpravy do kapitoly 19.x včetně
|-
| ‍04.02.04
|
|
|-
| ‍04.02.05
|
|
|-
| ‍04.02.06
|
|
|-
| ‍04.02.07
|
| Odstraněny komentáře. Vypořádány změny.
|-
| ‍04.02.08
|
| Upravena podmínka 25.6 Kontrola vyplnění jména ze jmenného rejstříku.
|}

# <span id="__RefNumPara__51629_439631637" class="anchor"></span>Kontrola, zda je posuzovaný SIP adresář nebo ZIP

Kontroluje se, zda má posuzovaný SIP podobu adresáře nebo je zabalen metodou ZIP.

Požadavek NSESSS 9.2.11.

{|
|width="28%"| ''výsledek''
|width="9%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Posuzovaný SIP je adresář
| v pořádku
|
|
| 4
|-
| Posuzovaný SIP je ZIP
| v pořádku
|
|
| 3
|-
| Posuzovaný SIP má jinou podobu
| chyba
| 400110
| Předložený SIP nemá podobu adresáře nebo ZIP balíku.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc11906_1604854354" class="anchor"></span>Kontrola, zda lze ZIP rozbalit</p></li></ol>

Kontroluje se, zda je došlý soubor typu zip. Zároveň se kontroluje, zda přípona souboru odpovídá formátu.

{|
|width="28%"| ''výsledek''
|width="9%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| ZIP se podařilo rozbalit
| v pořádku
|
|
| 3
|-
| ZIP se nepodařilo rozbalit
| chyba
| 400120
| Soubor ZIP se nepodařilo rozbalit.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc6501_2978758429" class="anchor"></span>Kontrola, zda ZIP obsahuje právě jeden adresář</p></li></ol>

Požadavek NSESSS 9.2.11.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno je shodné s názvem ZIP souboru
| v pořádku
|
|
| 4
|-
| Zip po rozbalení neobsahuje právě jeden adresář
| chyba
| 400130
| Obsah zip souboru není v jediném adresáři.
| 32
|-
| Zip po rozbalení obsahuje v kořeni právě jeden adresář, jehož jméno není shodné s názvem ZIP souboru
| chyba
| 400140
| Jméno root adresáře v zip souboru musí být shodné se jménem zip souboru až na extenzi. Není tomu tak.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14361_189178154" class="anchor"></span>Kontrola, zda SIP obsahuje soubor mets.xml</p></li></ol>

Požadavek NSESSS 9.2.6.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| SIP obsahuje mets.xml
| v pořádku
|
|
| 5
|-
| SIP neobsahuje mets.xml
| chyba
| 400150
| Soubor mets.xml na očekávaném místě nebyl nalezen.
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14364_189178154" class="anchor"></span>Kontrola, zda SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml</p></li></ol>

Požadavek NSESSS 9.2.10.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| SIP neobsahuje mimo podadresář komponenty jiný soubor než mets.xml
| v pořádku
|
|
| 6
|-
| SIP obsahuje mimo podadresář komponenty jiný soubor než mets.xml
| chyba
| 400160
| Na adresářové úrovni souboru mets.xml je jiný soubor nežli mets.xml.
| 32
|}

<ol start="6" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc13524_336557719" class="anchor"></span>Kontrola zda SIP obsahuje pouze jeden podadresář a zda se jmenuje komponenty</p></li></ol>

Požadavek NSESSS 9.2.10.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| SIP neobsahuje žádný podadresář
| v pořádku
|
|
| 7
|-
| SIP obsahuje právě jeden podadresář komponenty
| v pořádku
|
|
| 7
|-
| SIP obsahuje jiný podadresář než komponenty
| chyba
| 400170
| Na adresářové úrovni souboru mets.xml je jiný adresář nežli komponenty.
| 32
|}

<ol start="7" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__51627_439631637_kopie_1" class="anchor"></span>Kontrola, zda není použit BOM (Byte Order Mark)</p></li></ol>

Dle NSeSSS je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM (Byte order mark). Ověřuje se, zda soubor nezačíná skvencí bytů 0xEF 0xBB 0xBF (UTF-8), 0xFE 0xFF (UTF-16 big endian) nebo 0xFF 0xFE (UTF-16 little endian).

Požadavek NSESSS 9.2.9.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Nenalezen BOM
| v pořádku
|
|
| 8
|-
| Nalezen BOM
| chyba
| 400310
| Nalezen BOM (Byte Order Mark). Dle NSeSSS (požadavek 9.2.9 ) je znakovou sadou souboru XML Unicode/UCS v kódování UTF 8 bez BOM.
| 32
|}

<ol start="8" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14311_2978758429" class="anchor"></span>Zjištění verze NSeSSS dle XML</p></li></ol>

Zjišťuje se, zda je zaslaný SIP vytvořený dle verze 2, 3 či 4 NSESSS. Zjišťuje se výskyt řetězce xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ v elementu &lt;mets:mets&gt; nebo xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
|
| chyba
| 400400
| Nepodařilo se načíst mets.xml jako textový soubor.
| 32
|-
|
| chyba
| 400410
| mets.xml neobsahuje element &lt;mets:mets&gt;.
| 32
|-
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“
| chyba
| 400420
| SIP je vytvořen dle verze 1 NSESSS, což není přípustné.
| 32
|-
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“
| chyba
| 400430
| SIP je vytvořen dle verze 2 NSeSSS (VMV 64/2012), což není přípustné. Od 4. 7. 2018 musí být SIP tvořen dle aktuální verze NSeSSS (VMV 57/2017) nebo MV 42/2023).
| 32
|-
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“
| v pořádku
|
|
| Kontroly pokračují podle pravidel podle VMV 57/2017
|-
| XML obsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“
| v pořádku
|
|
| 9
|-
| XML neobsahuje řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v1“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v2“, xmlns:nsesss=“http://www.mvcr.cz/nsesss/v3“ ani řetězec xmlns:nsesss=“http://www.mvcr.cz/nsesss/v4“
| chyba
| 400440
| Nepodařilo se zjistit verzi NSeSSS
| 32
|}

<ol start="9" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc47755_1706364036_kopie" class="anchor"></span>Kontrola délky názvu SIP</p></li></ol>

Kontrola názvu SIP, že obsahuje pouze pouze písmena latinské abecedy bez diakritiky, čísla a znaky „_“ (podtržítko) a „–“ (pomlčka) a jeho délka nepřekročí 64 znaků.

Požadavek NSESSS 9.2.12.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Název je kratší než 65 znaků a neobsahuje znaky s diakritikou
| v pořádku
|
|
| 10
|-
| Název je delší než 64 znaků
| chyba
| 400180
| Délka názvu SIP je delší než povolených 64 znaků (NSESSS 9.2.12).
| 32
|-
| Zip obsahuje znaky s diakritikou
| chyba
| 400190
| Jméno názvu SIP obsahuje nepovolené znaky.
| 32
|}

<ol start="10" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__8641_2978758429" class="anchor"></span>Načtení XML</p></li></ol>

Spolu s načtením dojde k validaci proti XSD. Pokud je ve schemaLocation správný odkaz, použijí se soubory z lokálního disku. V opačném případě se pokusí načíst soubory z odkazů.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| XML načteno
| v pořádku
|
|
| 11
|-
| XML se nepodařilo načíst z důvodu chybné struktury XML
| chyba
| 400450
| Nepodařilo se načíst xml z důvodu chybné struktury xml.
| 32
|}

<ol start="11" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__8711_2978758429" class="anchor"></span>Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8</p></li></ol>

Požadavek 9.2.9

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Deklarováno kódování UTF-8
| v pořádku
|
|
| 12
|-
| Deklarováno je jiné kódování než UTF-8
| chyba
| 400210
| V dokumentu je deklarována jiná znaková sada než UTF8.
| 32
|}

<ol start="12" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14319_2978758429" class="anchor"></span>Kontrola, zda XML obsahuje právě jeden kořenový element &lt;mets:mets&gt;</p></li></ol>

Požadavek NSESSS, příloha 2

Pakliže jde o elektronicky podepsaný XML soubor, posuzuje se až obsah elementu &lt;ds:Object&gt;.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| XML obsahuje kořenový element &lt;mets:mets&gt;
| v pořádku
|
|
| 13
|-
| XML neobsahuje kořenový element &lt;mets:mets&gt;
| chyba
| 410010
| SIP XML neobsahuje element &lt;mets:mets&gt;
| 32
|}

<ol start="13" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14321_2978758429" class="anchor"></span>Element &lt;mets:mets&gt; kontroly přítomnosti atributů a jejich hodnot</p></li></ol>

Kapitola obsahuje testy atributů elementu &lt;mets:mets&gt;. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 13.1 Kontrola atributu xsi:schemaLocation.

# <span id="__RefHeading___Toc14323_2978758429" class="anchor"></span>Kontrola atributu xsi:schemaLocation

Dle přílohy NSESSS č. 2, bod 1.1. má být hodnota atributu:

&quot;http://www.loc.gov/METS/ http://www.loc.gov/standards/mets/mets.xsd

http://www.mvcr.cz/nsesss/v4 https://www.mvcr.cz/nsesss/v4/nsesss.xsd

http://www.mvcr.cz/nsesss/2023/log https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd“

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| SchemaLocation odpovídá výše uvedeným zněním
| v pořádku
|
|
| 13.2
|-
| SchemaLocation se liší.
| chyba
| 410030
| Atribut xsi:schemaLocation je v elementu &lt;mets:mets&gt; uveden, ale jeho hodnota není rovna &quot;http://www.loc.gov/METS/ http://www.loc.gov/standards/mets/mets.xsd http://www.mvcr.cz/nsesss/v4 http://www.mvcr.cz/nsesss/v4/nsesss.xsd http://www.mvcr.cz/nsesss/2023/log https://www.mvcr.cz/nsesss/v4/nsesss-TrP.xsd“
| 32
|-
| SchemaLocation není uvedeno
| chyba
| 410020
| Atribut xsi:schemaLocation není v elementu &lt;mets:mets&gt; uveden
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14325_2978758429" class="anchor"></span>Kontrola atributu xmlns:nsesss</p></li></ol>

Atribut má mít hodnotu &quot;[https://www.mvcr.cz/nsesss/v4 http://www.mvcr.cz/nsesss/v4]&quot;.

Požadavek NSESSS, příloha č. 2, bod 1.1.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Atribut má hodnotu &quot;https://www.mvcr.cz/nsesss/v4&quot;
| v pořádku
|
|
| 13.3
|-
| Atribut má jinou hodnotu
| chyba
| 410050
| Atribut xmlns:nsesss je uveden, ale nemá hodnotu &quot;http://www.mvcr.cz/nsesss/v4&quot;
| 32
|-
| Atribut není uveden
| chyba
| 410040
| Atribut xmlns:nsesss není v elementu &lt;mets:mets&gt; uveden.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14327_2978758429" class="anchor"></span>Kontrola atributu xmlns:mets</p></li></ol>

Atribut má mít hodnotu &quot;http://www.loc.gov/METS/&quot;.

Požadavek NSESSS, příloha č. 2, bod 1.1.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Atribut má hodnotu &quot;http://www.loc.gov/METS/&quot;
| v pořádku
|
|
| 13.4
|-
| Atribut má jinou hodnotu
| chyba
| 410070
| Atribut xmlns:mets je uveden, ale nemá hodnotu &quot;http://www.loc.gov/METS/&quot;
| 32
|-
| Atribut není uveden
| chyba
| 410060
| Atribut xmlns:mets není v elementu &lt;mets:mets&gt; uveden.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc18691_2978758429" class="anchor"></span>Kontrola atributu xmlns:tp</p></li></ol>

Atribut má mít hodnotu &quot; http://www.mvcr.cz/nsesss/2023/log&quot;.

Požadavek NSESSS, příloha č. 2bod 1.1.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Atribut má hodnotu &quot;http://www.w3.org/2001/XMLSchema-instance&quot;
| v pořádku
|
|
| 13.5
|-
| Atribut má jinou hodnotu
| chyba
| 410150
| Atribut xmlns:tp je uveden, ale nemá hodnotu &quot;http://www.mvcr.cz/nsesss/2023/log&quot;
| 32
|-
| Atribut není uveden
| chyba
| 410140
| Atribut xmlns:tp není v elementu &lt;mets:mets&gt; uveden.
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc18693_2978758429" class="anchor"></span>Kontrola atributu xmlns:xlink</p></li></ol>

Atribut má mít hodnotu &quot;http://www.w3.org/1999/xlink&quot;.

Požadavek NSESSS, příloha č. 2,bod 1.1.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Atribut má hodnotu &quot;http://www.w3.org/1999/xlink&quot;
| v pořádku
|
|
| 13.6
|-
| Atribut má jinou hodnotu
| chyba
| 410110
| Atribut xmlns:xlink je uveden, ale nemá hodnotu &quot;http://www.w3.org/1999/xlink&quot;
| 32
|-
| Atribut není uveden
| chyba
| 410100
| Atribut xmlns:xlink není v elementu &lt;mets:mets&gt; uveden.
| 32
|}

<ol start="6" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc18695_2978758429" class="anchor"></span>Kontrola atributu LABEL</p></li></ol>

Atribut má mít hodnotu „Datový balíček pro provedení skartačního řízení&quot; nebo &quot;Datový balíček pro předávání dokumentů a jejich metadat do archivu&quot; . Požadavek NSESSS, příloha č. 2, bod 1.1.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Atribut má hodnotu &quot;Datový balíček pro předávání dokumentů a jejich metadat do archivu&quot;
| v pořádku
|
|
| 13.7
|-
| Atribut má hodnotu „Datový balíček pro provedení skartačního řízení&quot; a jedná o posouzení SIPu pro skartační řízení
| v pořádku
|
|
| 13.7
|-
| Atribut má hodnotu „Datový balíček pro provedení skartačního řízení&quot; a jedná se o předání do archivu
| chyba
| 410180
| SIP je kontrolován jako SIP pro předání do archivu, podle hodnoty atributu LABEL je to skartační SIP (LABEL=&quot;Datový balíček pro provedení skartačního řízení&quot;).
| 32
|-
| Atribut má jinou hodnotu
| chyba
| 410170
| Atribut LABEL je uveden, ale nemá hodnotu „Datový balíček pro provedení skartačního řízení&quot; nebo &quot;Datový balíček pro předávání dokumentů a jejich metadat do archivu&quot;
| 32
|-
| Atribut není uveden
| chyba
| 410160
| Atribut LABEL není v elementu &lt;mets:mets&gt; uveden.
| 32
|}

<ol start="7" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc18697_2978758429" class="anchor"></span>Kontrola atributu OBJID</p></li></ol>

OBJID identifikuje balíček SIP. Jde o jedinečný identifikátor balíčku v rámci původce. Jeho konstrukce není předepsána.

Požadavek NSESSS, příloha č. 2, bod 1.1.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Atribut je uveden a jeho hodnota není prázdná
| v pořádku
|
|
| 14
|-
| Atribut je uveden, ale jeho hodnota je prázdná
| chyba
| 410210
| Atribut OBJID je uveden, ale jeho hodnota je prázdná.
| 32
|-
| Atribut není uveden
| chyba
| 410200
| Atribut OBJID není v elementu &lt;mets:mets&gt; uveden.
| 32
|}

<ol start="14" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14331_2978758429" class="anchor"></span>Kontrola zda potomci elementu&lt;mets:mets&gt;, kromě elementu &lt;nssess:jineudaje&gt; neobsahují atribut xmlns</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Potomci elementu &lt;mets:mets&gt;, kromě elementu &lt;nssess:jineudaje&gt;, neobsahují atribut xmlns
| v pořádku
|
|
| 15
|-
| Alespoň jeden potomek elementu &lt;mets:mets&gt;, kromě elementu &lt;nssess:jineudaje&gt;, obsahuje atribut xmlns
| chyba
| 410500
| Element ''jmenoElementu'' nesmí obsahovat atribut xmlns.
| 32
|}

<ol start="15" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__20222_1795861371" class="anchor"></span>Kontrola validity xml dokumentu proti schématům mets.xsd a nsesss.xsd</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| XML dokument je validní vůči xsd schématům
| v pořádku
|
|
| 16
|-
| XML dokument není validní vůči xsd schématům
| chyba
| 417010
| Text hlášení poskytne Microsoft validátor a liší se případ od případu.
| 32
|-
| Upozornění během validace XML dokumentu vůči xsd schématům
| upozornění
| 417015
| Text hlášení poskytne Microsoft validátor a liší se případ od případu.
| 16
|-
| Digitální podpis XML dokument není validní vůči xsd schématům
| chyba
| 417030
| Text hlášení poskytne Microsoft validátor a liší se případ od případu.
| 32
|-
| Upozornění během validace digitálního podpisu XML dokumentu vůči xsd schématům
| upozornění
| 417040
| Text hlášení poskytne Microsoft validátor a liší se případ od případu.
| 32
|-
|
Time out při kontrole v alidity xml

dokumentu proti schématům mets.xsd a nsesss.xsd
| chyba
| 417020
|
Time out při kontrole v alidity xml

dokumentu proti schématům mets.xsd a nsesss.xsd
| 32
|}

<ol start="16" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14335_2978758429" class="anchor"></span>Kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající</p></li></ol>

Kapitola obsahuje podle pravidel uvedených v příloze č. 3, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 16.1 Kontrola zda element &lt;mets:mets&gt; obsahuje dceřiný element &lt;mets:metsHdr&gt;.

# <span id="__RefNumPara__9296_2978758429" class="anchor"></span>Kontrola zda element &lt;mets:mets&gt; obsahuje dceřiný element &lt;mets:metsHdr&gt;

Požadavek NSESSS, příloha 2, bod 1.2.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| &lt;mets:metsHdr&gt; je obsažen
| v pořádku
|
|
| 16.2.1
|-
| &lt;mets:metsHdr&gt; není obsažen
| chyba
| 420010
| Element&lt;mets:mets&gt;neobsahuje dceřiný element &lt;mets:metsHdr&gt;.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc18699_2978758429" class="anchor"></span>Kontrola atributů v &lt;mets:metsHdr&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.2.

# <span id="__RefNumPara__25021_2009956519" class="anchor"></span>Kontrola atributu LASTMODDATE, zda je v elementu &lt;mets:metsHdr&gt; uveden.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Atribut LASTMODDATE je v elementu &lt;mets:metsHdr&gt; uveden a datum je validní dle normy ISO 8601
| v pořádku
|
|
| 16.2.2
|-
| Atribut LASTMODDATE není v elementu &lt;mets:metsHdr&gt; uveden.
| chyba
| 421010
| Atribut LASTMODDATE není v elementu &lt;mets:metsHdr&gt; uveden.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__25019_2009956519" class="anchor"></span>Kontrola atributu CREATEDATE, zda je v elementu &lt;mets:metsHdr&gt; uveden.</p></li></ol>

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Atribut CREATEDATE je v elementu &lt;mets:metsHdr&gt; uveden a datum je validní dle normy ISO 8601
| v pořádku
|
|
| 16.3
|-
| Atribut CREATEDATE není v elementu &lt;mets:metsHdr&gt; uveden.
| chyba
| 421030
| Atribut CREATEDATE není v elementu &lt;mets:metsHdr&gt; uveden.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc68423_439631637" class="anchor"></span>Kontrola atributu TYPE, že jeho hodnota je „ORGANIZATION“ nebo „INDIVIDUAL“</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.3.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| V elementu &lt;mets:agent&gt; je hodnota atributu TYPE rovna „ORGANIZATION“ nebo „INDIVIDUAL“.
| v pořádku
|
|
| 16.4
|-
| V elementu &lt;mets:agent&gt; hodnota atributu TYPE není „ORGANIZATION“ nebo „INDIVIDUAL“.
| chyba
| 422030
| V elementu &lt;mets:agent&gt; není hodnota atributu TYPE rovna ani „ORGANIZATION“ ani nebo „INDIVIDUAL“.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc68425_439631637" class="anchor"></span>Kontrola atributu ROLE, že jeho hodnota je „CREATOR“</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| V elementu &lt;mets:agent&gt; je hodnota atributu ROLE rovna „CREATOR“.
| v pořádku
|
|
| 16.5
|-
| V elementu &lt;mets:agent&gt; hodnota atributu ROLE není rovna „CREATOR“.
| chyba
| 422040
| V elementu &lt;mets:agent&gt; hodnota atributu ROLE není rovna „CREATOR“.
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__25023_2009956519" class="anchor"></span>Kontrola, zda element &lt;mets:metsHdr&gt; obsahuje právě jeden dceřiný element &lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“</p></li></ol>

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Element &lt;mets:metsHdr&gt; obsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR
| v pořádku
|
|
| 16.6
|-
| Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR
| chyba
| 422010
| Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION a ROLE=CREATOR
| 32
|}

<ol start="6" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__34767_584926172" class="anchor"></span>Kontrola, zda element &lt;mets:metsHdr&gt; obsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Element &lt;mets:metsHdr&gt; obsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“
| v pořádku
|
|
| 16.7
|-
| Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“ORGANIZATION“ a ROLE=“CREATOR“
| chyba
| 422020
| Element &lt;mets:metsHdr&gt; neobsahuje dceřiný element &lt;mets:agent&gt; s atributy TYPE=“INDIVIDUAL“ a ROLE=“CREATOR“
| 32
|}

<ol start="7" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__25025_2009956519" class="anchor"></span>Kontrola atributu ID, zda je v elementu &lt;mets:agent&gt; uveden a jeho hodnota není prázdný řetězec</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Atribut ID je v elementu &lt;mets:agent&gt; uveden
| v pořádku
|
|
| 16.8
|-
| Atribut ID není v elementu &lt;mets:agent&gt; uveden.
| chyba
| 422050
| V elementu &lt;mets:agent&gt; není uveden atribut ID nebo jeho hodnota je prázdný řetězec
| 32
|}

<ol start="8" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__26878_2009956519" class="anchor"></span>Kontrola, zda element &lt;mets:name&gt; obsahuje hodnotu</p></li></ol>

Element &lt;mets:name&gt; je dle NSESSS povinný a jako takový by měl obsahovat neprázdnou hodnotu.

Požadavek NSESSS, příloha 2, bod 1.4.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Obsah elementu &lt;mets:name&gt; obsahuje hodnotu.
| v pořádku
|
|
| 17.1
|-
| Obsah elementu &lt;mets:name&gt; je prázdný
| chyba
| 422060
| Element &lt;mets:name&gt; není uveden nebo obsahuje prázdnou hodnotu.
| 32
|}

<ol start="17" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc14339_2978758429" class="anchor"></span>Kontroly logických chyb obsahu xml dokumentu</p></li></ol>

Kapitola obsahuje kontroly podle pravidel uvedených v příloze č. 2, jež upravují pravidla uvedená ve schématu mets.xsd a další kontroly z toho vyplývající. Kompletní testování může skončit dvěma výsledky a zahajuje se testem [[#__RefHeading___Toc33975_584926172|20]]

# <span id="__RefHeading___Toc33975_584926172" class="anchor"></span>Kontrola, zda element &lt;mets:mets&gt; obsahuje právě jeden dceřiný element &lt;mets:dmdSec&gt;

Požadavek NSESSS, příloha 2, bod 1.6.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Element &lt;mets:mets&gt; obsahuje jeden dceřiný element &lt;mets:dmdSec&gt; 
| v pořádku
|
|
| 17.2
|-
| Element &lt;mets:mets&gt; neobsahuje dceřiný element &lt;mets:dmdSec&gt;. 
| chyba
| 423010
| Element &lt;mets:mets&gt; neobsahuje dceřiný element &lt;mets:dmdSec&gt;. 
| 32
|-
| Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element &lt;mets:dmdSec&gt;.
| chyba
| 423020
| Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element &lt;mets:dmdSec&gt;.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__15285_584926172" class="anchor"></span>Kontrola, zda element &lt;mets:dmdSec&gt; obsahuje právě jeden dceřiný element &lt;mets:mdWrap&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.6.

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Element &lt;mets:dmdSec&gt; obsahuje jeden dceřiný element &lt;mets:mdWrap&gt;
| v pořádku
|
|
| 17.3.1
|-
| Element &lt;mets:dmdSec&gt; neobsahuje dceřiný element &lt;mets:mdWrap&gt;.
| chyba
| 424000
| Element &lt;mets:dmdSec&gt; neobsahuje dceřiný element &lt;mets:mdWrap&gt;.
| 32
|-
| ‍Element &lt;mets:dmdSec&gt; obsahuje více než jeden dceřiný element &lt;mets:mdWrap&gt;
| chyba
| 424010
| Element &lt;mets:dmdSec&gt; obsahuje více než jeden dceřiný element &lt;mets:mdWrap&gt;.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc33979_584926172" class="anchor"></span>Element &lt;mets:mdWrap&gt; - kontrola přítomnosti atributů a jejich hodnot </p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.7.

# <span id="__RefHeading___Toc33981_584926172" class="anchor"></span>Kontrola atributu MDTYPEVERSION, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;4.0&quot;

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;4.0&quot;
| v pořádku
|
|
| 17.3.2
|-
| Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt; uveden.
| chyba
| 424020
| Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt; uveden.
| 32
|-
| Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;4.0&quot;.
| chyba
| 424030
| Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;4.0&quot;.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc27166_2721303823" class="anchor"></span>Kontrola atributu OTHERMDTYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;NSESSS&quot;</p></li></ol>

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;NSESSS&quot;
| v pořádku
|
|
| 17.3.3
|-
| Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.
| chyba
| 424040
| Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.
| 32
|-
| Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;NSESSS&quot;.
| chyba
| 424050
| Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;NSESSS&quot;.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc27168_2721303823" class="anchor"></span>Kontrola atributu MDTYPE, zda je jeho hodnota &quot;OTHER&quot;</p></li></ol>

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodna je &quot;OTHER&quot;
| v pořádku
|
|
| 17.3.4
|-
| ‍Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden
| chyba
| 424060
| Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.
| 32
|-
| Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;OTHER&quot;.
| chyba
| 424070
| Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;OTHER&quot;.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc28643_2721303823" class="anchor"></span>Kontrola atributu MIMETYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;text/xml&quot;</p></li></ol>

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;text/xml&quot;
| v pořádku
|
|
| 17.4
|-
| Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden. 
| chyba
| 424080
| Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden. 
| 32
|-
| Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;text/xml&quot;.
| chyba
| 424090
| Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;text/xml&quot;.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc28645_2721303823" class="anchor"></span>Kontrola, zda element &lt;mets:mdWrap&gt; obsahuje právě jeden dceřiný element &lt;mets:xmlData&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.8.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;mets:mdWrap&gt; obsahuje jeden dceřiný element &lt;mets:xmlData&gt;.
| v pořádku
|
|
| 17.5
|-
| Element &lt;mets:mdWrap&gt; neobsahuje dceřiný element &lt;mets:xmlData&gt;.
| chyba
| 425000
| Element &lt;mets:mdWrap&gt; neobsahuje dceřiný element &lt;mets:xmlData&gt;.
| 32
|-
| ‍Element &lt;mets:mdWrap&gt; obsahuje více než jeden dceřiný element &lt;mets:xmlData&gt;.
| chyba
| 425010
| Element &lt;mets:mdWrap&gt; obsahuje více než jeden dceřiný element &lt;mets:xmlData&gt;.
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__35337_2057745147" class="anchor"></span>Kontrola, zda element &lt;mets:xmlData&gt; obsahuje pouze elementy &lt;nsesss:Dokument&gt; nebo &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;</p></li></ol>

Požadavek NSESSS, bod 1.4; příloha 2, bod 1.8.

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;mets:xmlData&gt; neobsahuje jiný typ dceřiného elementu, než je &lt;nsesss:Dokument&gt; nebo &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;.
| v pořádku
|
|
| 18
|-
| Element &lt;mets:xmlData&gt; obsahuje jiný typ elementu, než je element typu &lt;nsesss:Dokument&gt;, &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;.
| chyba
| 425020
| Element &lt;mets:xmlData&gt; obsahuje jiný typ elementu, než je element typu &lt;nsesss:Dokument&gt;, &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;.
| 32
|}

<ol start="18" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__17559_2706622409" class="anchor"></span>Kontrola, zda element &lt;mets:mets&gt; obsahuje alespoň jeden dceřiný element &lt;mets:amdSec&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.9

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;mets:mets&gt; obsahuje alespoň jeden dceřiný element &lt;mets:amdSec&gt;.
| v pořádku
|
|
| 18.1
|-
| Element &lt;mets:mets&gt; neobsahuje dceřiný element &lt;mets:amdSec&gt;.
| chyba
| 430010
| Element &lt;mets:mets&gt; neobsahuje dceřiný element &lt;mets:amdSec&gt;.
| 32
|}

# <span id="__RefNumPara__17561_2706622409" class="anchor"></span>Kontrola, zda je atribut ID elementu &lt;mets:amdSec&gt; vyplněn

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut ID TAGu &lt;mets:amdSec&gt; je vyplněn.
| v pořádku
|
|
| 18.2
|-
| Atribut ID TAGu &lt;mets:amdSec&gt; chybí nebo není vyplněn.
| chyba
| 430020
| Atribut ID elementu &lt;mets:amdSec&gt; chybí nebo není vyplněn.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc21297_2706622409" class="anchor"></span>Kontrola, zda element &lt;mets:amdSec&gt; obsahuje právě jeden dceřiný element &lt;mets:digiprovMD&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.10

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Element &lt;mets:amdSec&gt; obsahuje dceřiný element &lt;mets:digiprovMD&gt;.
| v pořádku
|
|
| 18.3
|-
| Element &lt;mets:amdSec&gt; neobsahuje dceřiný element &lt;mets:digiprovMD&gt;.
| chyba
| 431010
| Element &lt;mets:amdSec&gt; neobsahuje dceřiný element &lt;mets:digiprovMD&gt;.
| 32
|-
| Element &lt;mets:amdSec&gt; obsahuje více než jeden dceřiný element &lt;mets:digiprovMD&gt;.
| chyba
| 431020
| Element &lt;mets:amdSec&gt; obsahuje více než jeden dceřiný element &lt;mets:digiprovMD&gt;.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__13406_1010860644" class="anchor"></span>Kontrola, zda element &lt;mets:digiprovMD&gt; obsahuje právě jeden dceřiný element &lt;mets:mdWrap&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.11

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Element &lt;mets:digiprovMD&gt; obsahuje jeden dceřiný element &lt;mets:mdWrap&gt;. 
| v pořádku
|
|
| 18.3.1
|-
| Element &lt;mets:digiprovMD&gt; neobsahuje dceřiný element &lt;mets:mdWrap&gt;. 
| chyba
| 432000
| Element &lt;mets:digiprovMD&gt; neobsahuje dceřiný element &lt;mets:mdWrap&gt;. 
| 32
|-
| ‍Element &lt;mets:digiprovMD&gt; obsahuje více než jeden dceřiný element &lt;mets:mdWrap&gt;. 
| chyba
| 432010
| Element &lt;mets:digiprovMD&gt; obsahuje více než jeden dceřiný element &lt;mets:mdWrap&gt;. 
| 32
|}

# <span id="__RefNumPara__13408_1010860644" class="anchor"></span>Kontrola atributu MDTYPEVERSION, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;4.0&quot;

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;4.0&quot;.
| v pořádku
|
|
| 18.3.2
|-
| Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt; uveden. 
| chyba
| 432020
| Atribut MDTYPEVERSION není v elementu &lt;mets:mdWrap&gt; uveden. 
| 32
|-
| Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;4.0&quot;.
| chyba
| 432030
| Atribut MDTYPEVERSION je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;4.0&quot;.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__13410_1010860644" class="anchor"></span>Kontrola atributu OTHERMDTYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;TP&quot;</p></li></ol>

{|
!width="28%"| Výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;TP&quot;.
| v pořádku
|
|
| 18.3.3
|-
| Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt; uveden. 
| chyba
| 432040
| Atribut OTHERMDTYPE není v elementu &lt;mets:mdWrap&gt; uveden. 
| 32
|-
| Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;TP&quot;. 
| chyba
| 432050
| Atribut OTHERMDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;TP&quot;. 
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__13412_1010860644" class="anchor"></span>Kontrola atributu MDTYPE, zda je jeho hodnota &quot;OTHER&quot;</p></li></ol>

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodna je &quot;OTHER&quot;.
| v pořádku
|
|
| 18.3.4
|-
| ‍Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.
| chyba
| 432060
| Atribut MDTYPE není v elementu &lt;mets:mdWrap&gt; uveden.
| 32
|-
| Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;OTHER&quot;.
| chyba
| 432070
| Atribut MDTYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;OTHER&quot;.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__13414_1010860644" class="anchor"></span>Kontrola atributu MIMETYPE, zda je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;text/xml&quot;</p></li></ol>

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden a jeho hodnota je &quot;text/xml&quot;.
| v pořádku
|
|
| 18.4
|-
| Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden.
| chyba
| 432080
| Atribut MIMETYPE není v elementu &lt;mets:mdWrap&gt; uveden.
| 32
|-
| Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;text/xml&quot;.
| chyba
| 432190
| Atribut MIMETYPE je v elementu &lt;mets:mdWrap&gt; uveden, ale jeho hodnota není rovna &quot;text/xml&quot;.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__13416_1010860644" class="anchor"></span>Kontrola, zda je obsažen transakční protokol</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.12

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;mets:digiprovMD&gt; obsahuje v hierarchii dětských elementů &lt;mets:mdWrap&gt;, &lt;mets:xmlData&gt; právě jeden dětský element &lt;tp:TransakcniLogObjektu&gt;.
| v pořádku
|
|
| 19
|-
| Element &lt;mets:digiprovMD&gt; neobsahuje v hierarchii dětských elementů &lt;mets:mdWrap&gt;, &lt;mets:xmlData&gt; právě jeden dětský element &lt;tp:TransakcniLogObjektu&gt;.
| chyba
| 432110
| Element &lt;tp:TransakcniLogObjektu&gt; není v hierarchii dětských elementů &lt;mets:mdWrap&gt;, &lt;mets:xmlData&gt; obsažen právě jednou.
| 32
|}

<ol start="19" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc68431_439631637" class="anchor"></span>Kontrola, zda se v &lt;mets:mets&gt; vyskytuje element &lt;mets:fileSec&gt;</p></li></ol>

Požadavek NSESSS, kapitola 6.2 Skartační řízení; příloha 2, bod 1.13

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| V &lt;mets:mets&gt; je uveden &lt;mets:fileSec&gt;
| v pořádku
|
|
| 19.1
|-
| V &lt;mets:mets&gt; není uveden &lt;mets:fileSec&gt; a jedná se o kontrolu pro skartační řízení
| v pořádku
|
|
| 20
|-
| V &lt;mets:mets&gt; není uveden &lt;mets:fileSec&gt; a jedná se o kontrolu pro předání do archivu a SIP neobsahuje digitální dokument ani &lt;nsesss:Komponenta&gt;.
| v pořádku
|
|
| 20
|-
| V &lt;mets:mets&gt; není uveden &lt;mets:fileSec&gt; a jedná se o kontrolu pro předání do archivu a SIP obsahuje digitální dokument. (tj. v hierarchii sekce mets:dmdSec existuje element nsesss:AnalogovyDokument s hodnotou &quot;ne&quot;).
| chyba
| 441000
| Element &lt;mets:mets&gt; neobsahuje &lt;mets:fileSec&gt;.
| 32
|-
| V &lt;mets:mets&gt; není uveden &lt;mets:fileSec&gt; a jedná se o kontrolu pro předání do archivu, SIP obsahuje analogový dokument (tj. v hierarchii sekce mets:dmdSec existuje element nsesss:AnalogovyDokument s hodnotou &quot;ano&quot; a element nsesss:Komponenta.
| chyba
| 441005
| Element &lt;mets:mets&gt; neobsahuje &lt;mets:fileSec&gt;.
| 32
|}

# <span id="__RefHeading___Toc17060_4091241178" class="anchor"></span>Kontrola, zda element &lt;mets:fileGrp&gt; obsahuje alespoň jeden element &lt;mets:file&gt;

Požadavek NSESSS, příloha 2, body 1.14 a 1.15

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;mets:fileGrp&gt; obsahuje element &lt;mets:file&gt;.
| v pořádku
|
|
| 19.1.1
|-
| Element &lt;mets:fileGrp&gt; musí obsahovat alespoň jeden dceřiný element &lt;mets:file&gt;. 
| chyba
| 441010
| Element &lt;mets:fileGrp&gt; musí obsahovat alespoň jeden dceřiný element &lt;mets:file&gt;. 
| 32
|}

# <span id="__RefNumPara__16376_1010860644" class="anchor"></span>Kontrola atributu ID elementu &lt;mets:file&gt;

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut ID je v elementu &lt;mets:file&gt; uveden a jeho hodnota odpovídá hodnotě atributu FILEID v elementu &lt;mets:fptr&gt;. 
| v pořádku
|
|
| 19.1.2
|-
| Atribut ID je v elementu &lt;mets:file&gt; uveden a jeho hodnota neodpovídá žádné hodnotě atributu FILEID v elementech &lt;mets:fptr&gt;. 
| chyba
| 441015
| Atribut ID elementu &lt;mets:file&gt; neodpovídá žádnému atributu FILEID elementů &lt;mets:fptr&gt;.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17064_4091241178" class="anchor"></span>Kontrola atributu DMDID elementu &lt;mets:file&gt;</p></li></ol>

Hodnotě atributu DMDID právě jednoho elementu &lt;mets:file&gt; musí odpovídat hodnota atributu ID právě jednoho elementu &lt;nsesss:Komponenta&gt;.

{|
!width="28%"| výsledek
!width="8%"| stav
!width="8%"| kód stavu
!width="36%"| vypsané hlášení
!width="18%"| následující krok
|-
| Atribut DMDID je v elementu &lt;mets:file&gt; uveden a jeho hodnota odpovídá hodnotě atributu ID v elementu &lt;nsesss:Komponenta&gt;. 
| v pořádku
|
|
| 19.1.3
|-
| Atribut DMDID je v elementu &lt;mets:file&gt; uveden a jeho hodnota neodpovídá hodnotě atributu ID v elementech&lt;nsesss:Komponenta&gt;. 
| chyba
| 441050
| Atribut DMDID elementu &lt;mets:file&gt; neodpovídá žádnému z atributu ID elementů &lt;nsesss:Komponenta&gt;.
| 32
|-
| Atribut DMDID několika elementů &lt;mets:file&gt; je rovno stejné hodnotě ID &lt;nsesss:Komponenta&gt;. 
| chyba
| 441055
| Atributy DMDID = ... několika elementů &lt;mets:file&gt; jsou rovny hodnotě ID = ... jediného elementu &lt;nsesss:Komponenta&gt;
| 32
|-
| Atribut DMDID není v elementu &lt;mets:file&gt; uveden nebo je prázdný.
| chyba
| 441040
| Atribut DMDID není v elementu &lt;mets:file&gt; uveden nebo je prázdný.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17066_4091241178" class="anchor"></span>Kontrola atributu MIMETYPE elementu &lt;mets:file&gt;</p></li></ol>

Použitý mimetype musí být registrován IANA (http://www.iana.org/assignments/media-types/media-types.xhtml), obsažen ve formátovém registru PRONOM (https://www.nationalarchives.gov.uk/PRONOM/Default.aspx) nebo uveden v následujícím výčtu: application/dbase, application/x-shockwave-flash, application/vnd.etsi.asic-e+zip, application/vnd.etsi.asic-s+zip, application/vnd.ms-outlook, audio/x-wav, message/rfc822, video/mpeg, video/x-msvideo.

Neexistuje-li pro daný formát MIMETYPE, hodnota se neuvádí.

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Atribut MIMETYPE je v elementu &lt;mets:file&gt; uveden a jeho hodnota odpovídá povoleným hodnotám.
| v pořádku
|
|
| 19.1.4
|-
| Atribut MIMETYPE je v elementu &lt;mets:file&gt; uveden a jeho hodnota neodpovídá povoleným hodnotám 
| chyba
| 441030
| Atribut MIMETYPE elementu &lt;mets:file&gt; neodpovídá žádnému ze záznamů v registru IANA (http://www.iana.org/assignments/media-types/media-types.xhtml) nebo PRONOM (https://www.nationalarchives.gov.uk/PRONOM/Default.aspx).
| 32
|-
| Atribut MIMETYPE není v elementu &lt;mets:file&gt; uveden a MIMETYPE existuje..
| chyba
| 441020
| Atribut MIMETYPE není v elementu &lt;mets:file&gt; uveden.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc68433_439631637" class="anchor"></span>Kontrola atributu CHECKSUMTYPE elementu &lt;mets:file&gt;</p></li></ol>

Povoleny jsou pouze hodnoty SHA-256 a SHA-512.

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Atribut CHECKSUMTYPE je v elementu &lt;mets:file&gt; uveden a jeho hodnota je SHA-256 nebo SHA-512. 
| v pořádku
|
|
| 19.1.5
|-
| Atribut CHECKSUMTYPE je v elementu &lt;mets:file&gt; uveden a jeho hodnota neodpovídá hodnotě SHA-256 nebo SHA-512
| chyba
| 441070
| Atribut CHECKSUMTYPE je v elementu &lt;mets:file&gt; uveden a jeho hodnota neodpovídá hodnotě SHA-256 nebo SHA-512.
| 32
|-
| Atribut CHECKSUMTYPE není v elementu &lt;mets:file&gt; uveden.
| chyba
| 441060
| Atribut CHECKSUMTYPE není v elementu &lt;mets:file&gt; uveden.
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__30570_2706622409" class="anchor"></span>Kontrola atributu CHECKSUM elementu &lt;mets:file&gt;</p></li></ol>

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut CHECKSUM je v elementu &lt;mets:file&gt; uveden
| v pořádku
|
|
| 19.1.6
|-
| Atribut CHECKSUM není v elementu &lt;mets:file&gt; uveden.
| chyba
| 441080
| Atribut CHECKSUM není v elementu &lt;mets:file&gt; uveden.
| 32
|}

<ol start="6" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17072_4091241178" class="anchor"></span>Kontrola atributu SIZE elementu &lt;mets:file&gt;</p></li></ol>

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut SIZE je v elementu &lt;mets:file&gt; uveden
| v pořádku
|
|
| 19.1.7
|-
| Atribut SIZE není v elementu &lt;mets:file&gt; uveden.
| chyba
| 441100
| Atribut SIZE není v elementu &lt;mets:file&gt; uveden.
| 32
|}

<ol start="7" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__31351_2706622409" class="anchor"></span>Kontrola atributu CREATED elementu &lt;mets:file&gt;</p></li></ol>

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut CREATED je v elementu &lt;mets:file&gt; uveden
| v pořádku
|
|
| 19.2
|-
| Atribut CREATED není v elementu &lt;mets:file&gt; uveden.
| chyba
| 441120
| Atribut CREATED není v elementu &lt;mets:file&gt; uveden.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17076_4091241178" class="anchor"></span>Kontrola, zda element &lt;mets:file&gt; obsahuje právě jeden dceřiný element &lt;mets:FLocat&gt;</p></li></ol>

Element &lt;mets:file&gt; musí obsahovat právě jeden dceřiný element a tím musí být &lt;mets:Flocat&gt;.

Požadavek NSESSS, příloha 2, bod 1.16

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;mets:file&gt; obsahuje právě jeden element &lt;mets:FLocat&gt;
| v pořádku
|
|
| 19.2.1
|-
| Element &lt;mets:file&gt; obsahuje více než jeden jeden element &lt;mets:FLocat&gt;
| chyba
| 442010
| Element &lt;mets:file&gt; obsahuje více než jeden jeden element &lt;mets:FLocat&gt;
| 32
|-
| Element &lt;mets:file&gt; neobsahuje element &lt;mets:FLocat&gt;
| chyba
| 442030
| Element &lt;mets:file&gt; neobsahuje element &lt;mets:FLocat&gt;
| 32
|}

# <span id="__RefHeading___Toc17078_4091241178" class="anchor"></span>Kontrola atributu xlink:type

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut xlink:type je uveden a má hodnotu „simple“
| v pořádku
|
|
| 19.2.2
|-
| Atribut xlink:type je uveden a nemá hodnotu „simple“
| chyba
| 443030
| Atribut xlink:type je uveden, ale nemá hodnotu „simple“
| 32
|-
| Atribut xlink:type není uveden.
| chyba
| 443020
| Atribut xlink:type není uveden.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17080_4091241178" class="anchor"></span>Kontrola atributu xlink:href</p></li></ol>

Ověřuje se, zda je atribut uveden, zda obsahuje hodnotu a zda neobsahuje znaky nedovolené specifikací XSD:anyURI (https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#anyURI

)

z RFC 3986:

reserved = gen-delims / sub-delims

gen-delims = &quot;:&quot; / &quot;/&quot; / &quot;?&quot; / &quot;#&quot; / &quot;[&quot; / &quot;]&quot; / &quot;@&quot;

sub-delims = &quot;!&quot; / &quot;$&quot; / &quot;&amp;&quot; / &quot;'&quot; / &quot;(&quot; / &quot;)&quot; / &quot;*&quot; / &quot;+&quot; / &quot;,&quot; / &quot;;&quot; / &quot;=&quot;

Zakázané sekvence: ../, ./, //

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Atribut xlink:href je uveden
| v pořádku
|
|
| 19.2.3
|-
| Atribut xlink:href není uveden nebo je prázdný
| chyba
| 443040
| Atribut xlink:href není uveden nebo je prázdný
| 32
|-
| Atribut xlink:href obsahuje nevhodné znaky ''znak'' (například &quot;[&quot;)
| chyba
| 443050
| Atribut xlink:href obsahuje nevhodný znak nebo sekvenci znaků '''znak''' .
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17082_4091241178" class="anchor"></span>Kontrola atributu LOCTYPE</p></li></ol>

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Atribut LOCTYPE je uveden a má hodnotu „URL“
| v pořádku
|
|
| 19.3
|-
| ‍Atribut LOCTYPE není uveden.
| chyba
| 443010
| ‍Atribut LOCTYPE není uveden.
| 32
|-
| Atribut LOCTYPE je uveden a nemá hodnotu „URL“
| chyba
| 443015
| Atribut LOCTYPE je uveden, ale nemá hodnotu “URL“
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__34471_2706622409" class="anchor"></span>Kontrola, zda soubor uvedený v atributu xlink:href elementu FLocat existuje</p></li></ol>

Jako oddělovač v cestě k souboru se akceptuje pouze znak slash „/“. Neakcepuje se backslash „\“.

Podle specifikace xlink, rfc 3986 (https://www.ietf.org/rfc/rfc3986.txt).

Požadavek NSESSS, příloha 2, bod 1.16

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Soubor existuje
| v pořádku
|
|
| 19.4
|-
| Soubor neexistuje
| chyba
| 443060
| Soubor … uvedený v atributu xlink:href elementu FLocat neexistuje
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17086_4091241178" class="anchor"></span>Kontrola, zda je na soubor v adresáři komponenty odkazováno v atributu xlink:href některého z elementů &lt;mets:FLocat&gt;</p></li></ol>

V podadresáři komponenty nesmí být soubor, na který není odkazována z FLocat.

Požadavek NSESSS, příloha 2, bod 1.16.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Na soubor je odkazováno
| v pořádku
|
|
| 19.5
|-
| Na soubor neexistuje odkaz
| chyba
| 443070
| Na soubor … v adresáři komponenty není odkazováno z atributu xlink:href elementu FLocat.
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__36053_2706622409" class="anchor"></span>Ověření kontrolních součtů souborů</p></li></ol>

Kontrolní součet uvedený v atributu CHECKSUM se porovná s kontrolním součtem spočítaným metodou uvedenou v atributu CHECKSUMTYPE.

Požadavek NSESSS, příloha 2, bod 1.15

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Kontrolní součty souhlasí.
| v pořádku
|
|
| 19.6
|-
| Kontrolní součty nesouhlasí.
| chyba
| 444020
| Kontrolní součty nesouhlasí.
| 32
|}

<ol start="6" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17090_4091241178" class="anchor"></span>Ověření, zda je velikost souboru shodná s hodnotou v atributu SIZE</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.16

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Velikost souboru souhlasí
| v pořádku
|
|
| 19.7
|-
| Velikost souboru se liší.
| chyba
| 444010
| Velikost souboru … v adresáři komponenty neodpovídá hodnotě uvedené v atributu SIZE.
| 32
|}

<ol start="7" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17092_4091241178" class="anchor"></span>Ověření, zda formát souboru odpovídá mimetype</p></li></ol>

Pomocí DROID se ověří, zda formát souboru odpovídá mimetype uvedené v atributu MIMETYPE.

Požadavek NSESSS, příloha 2, bod 1.15

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Mimetype souboru souhlasí
| v pořádku
|
|
| 20
|-
| Mimetype souboru se liší.
| chyba
| 444030
| Mimetype souboru … v adresáři komponenty neodpovídá hodnotě uvedené v atributu MIMETYPE.
| 32
|}

<ol start="20" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc33983_584926172" class="anchor"></span>Kontrola, zda element &lt;mets:mets&gt; obsahuje právě jeden dceřiný element &lt;mets:structMap&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.1

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;mets:mets&gt; obsahuje právě jeden dceřiný element &lt;mets:structMap&gt;.
| v pořádku
|
|
| 20.1
|-
| ‍Element &lt;mets:mets&gt; neobsahuje dceřiný element &lt;mets:structMap&gt;
| chyba
| 451000
| Element &lt;mets:mets&gt; neobsahuje dceřiný element &lt;mets:structMap&gt;.
| 32
|-
| Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element &lt;mets:structMap&gt;.
| chyba
| 451010
| Element &lt;mets:mets&gt; obsahuje více než jeden dceřiný element &lt;mets:structMap&gt;.
| 32
|}

# <span id="__RefNumPara__21695_1010860644" class="anchor"></span>Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut DMDID

Element &lt;mets:div&gt; musí obsahovat atribut DMDID. Hodnota DMDID musí odkazovat na existující element v části &lt;mets:dmdSec&gt; s atributem ID.

Požadavek NSESSS, příloha 2, bod 1.18

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| V elementu &lt;mets:div&gt; je obsažen atribut DMDID
| v pořádku
|
|
| 20.2
|-
| Hodnota atributu DMDID elementu &lt;mets:div&gt; není rovna ID nějakého objektu v části &lt;mets:dmdSec&gt;.
| chyba
| 451015
| Hodnota atribut DMDID elementu &lt;mets:div&gt; není rovna ID nějakého objektu v části &lt;mets:dmdSec&gt;.
| 32
|-
| Atribut DMDID několika elementů &lt;mets:div&gt; je rovno stejné hodnotě ID objektu v části &lt;dmdSec&gt;.
| chyba
| 451030
| Atributy DMDID několika elementů &lt;mets:div&gt; jsou rovny stejné hodnotě ID objektu v části &lt;dmdSec&gt;.
| 32
|-
| Element &lt;mets:div&gt; neobsahuje atribut DMDID. 
| chyba
| 451020
| Element &lt;mets:div&gt; neobsahuje atribut DMDID.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc21324_2706622409" class="anchor"></span>Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut ADMID a jeho hodnoty</p></li></ol>

Kontrola, zda ID uvedené v ADMID odpovídá ID některému z elementů amdSec.

Požadavek NSESSS, příloha 2, bod 1.18

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| V elementu &lt;mets:div&gt; je obsažen atribut ADMID odpovídající ID amdSecu
| v pořádku
|
|
| 20.3
|-
| V elementu &lt;mets:div&gt; je obsažen atribut ADMID, ale jeho hodnota neodpovídá ID amdSecu
| chyba
| 451050
| Atribut ADMID elementu &lt;mets:div&gt; neodkazuje na amdSec.
| 32
|-
| ADMID několika elementů &lt;mets:div&gt; je rovno stejné hodnotě ID amdSecu
| chyba
| 451055
| Atributy ADMID několika elementů &lt;mets:div&gt; jsou rovny stejné hodnotě ID amdSecu.
| 32
|-
| Element &lt;mets:div&gt; neobsahuje atribut ADMID. 
| chyba
| 451040
| Element &lt;mets:div&gt; neobsahuje atribut ADMID.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__21328_2706622409" class="anchor"></span>Kontrola, zda je v elementu &lt;mets:div&gt; obsažen atribut Type a obsahuje přípustnou hodnotu &quot;spisový plán&quot;, &quot;věcná skupina&quot;, &quot;typový spis&quot;, &quot;součást&quot;, &quot;dil&quot;, &quot;spis&quot;, &quot;dokument&quot;, &quot;komponenta&quot;</p></li></ol>

Kontrola přípustných hodnot bude case sensitive. Všechny hodnoty musí být malými písmeny.

Hodnota atributu TYPE musí odpovídat typu objektu v &lt;mets:dmdSec&gt;, na který odkazuje atribut DMDID. Např. TYPE „spisový plán“ musí odpovídat element &lt;nsesss:SpisovyPlan&gt;.

Požadavek NSESSS, příloha 2, bod 1.18

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Kontroly proběhly bez chyb.
| v pořádku
|
|
| 20.4
|-
| Element &lt;mets:div&gt; neobsahuje atribut TYPE.
| chyba
| 451060
| Element &lt;mets:div&gt; neobsahuje atribut TYPE. 
| 32
|-
| Element &lt;mets:div&gt; neobsahuje přípustnou hodnotu &quot;spisový plán&quot;, &quot;věcná skupina&quot;, &quot;typový spis&quot;, &quot;součást&quot;, &quot;díl&quot;&quot;, &quot;spis&quot;, &quot;dokument&quot;, &quot;komponenta&quot;. Hodnotou atributu TYPE je ...
| chyba
| 451070
| Element &lt;mets:div&gt; neobsahuje přípustnou hodnotu atributu TYPE (&quot;spisový plán&quot;, &quot;věcná skupina&quot;, &quot;typový spis&quot;, &quot;součást&quot;, &quot;díl&quot;&quot;, &quot;spis&quot;, &quot;dokument&quot;, &quot;komponenta&quot;). Hodnotou atributu TYPE je ...
| 32
|-
| Hodnota atributu TYPE neodpovídá typu objektu v &lt;mets:dmdSec&gt;, na který je odkazováno.
| chyba
| 451085
| Hodnota atributu TYPE neodpovídá typu objektu v &lt;mets:dmdSec&gt;, na který je odkazováno. Hodnota atributu TYPE je …, ale objekt je ...
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc25238_527687288" class="anchor"></span>Kontrola, zda mateřskou entitou elementu &lt;mets:fprt&gt; je element &lt;mets:div&gt; s atributem Type=“komponenta“</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.19

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Mateřskou entitou elementu &lt;mets:fprt&gt; je element &lt;mets:div&gt; s atributem Type=“komponenta“
| v pořádku
|
|
| 20.5
|-
| Mateřskou entitou elementu &lt;mets:fprt&gt; není element &lt;mets:div&gt; s atributem Type=“komponenta“
| chyba
| 451090
| Mateřskou entitou elementu &lt;mets:fprt&gt; musí být element &lt;mets:div&gt; s atributem Type=“komponenta“
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc17054_4091241178" class="anchor"></span>Kontrola atributu FILEID v elementu &lt;mets:fptr&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, bod 1.19

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;mets:fptr&gt; obsahuje atribut FILEID odkazující na existující ID elementu &lt;mets:file&gt;
| v pořádku
|
|
| 21
|-
| Element &lt;mets:fptr&gt; obsahuje atribut FILEID, který neodkazuje na existující ID elementu &lt;mets:file&gt;
| chyba
| 451100
| Atribut FILEID elementu &lt;mets:fptr&gt; odkazuje na neexistujíc element &lt;mets:file&gt;
| 32
|-
| Více než jeden element &lt;mets:fptr&gt; obsahuje atribut FILEID, který odkazuje na stejné ID elementu &lt;mets:file&gt;
| chyba
| 451110
| Atributy FILEID několika elementů &lt;mets:fptr&gt; jsou rovny ID jediného elementu &lt;mets:file&gt;
| 32
|-
| Element &lt;mets:fptr&gt; neobsahuje atribut FILEID. 
| chyba
| 451080
| Element &lt;mets:fptr&gt; neobsahuje atribut FILEID. 
| 32
|}

<ol start="21" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__21291_2706622409" class="anchor"></span>Kontrola, zda zanoření elementů v sekci &lt;mets:structMap&gt; odpovídá NS. Spisový plán má více věcných skupin. Věcné skupiny maj spisy nebo typové spisy nebo dokumenty. Typové spisy mají díly. Spisy a díly mají dokumenty. Dokumenty mají bin. '''K'''omponenty</p></li></ol>

Zejména podle § 65 odst. 1 Zákona; NSESSS, body 1.19, 1.37, 1.39, 1.47, 1.51.

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Zanoření elementů &lt;mets:div&gt; dle atributu TYPE a elementů &lt;mets:fptr&gt; v sekci &lt;mets:structMap&gt; odpovídá Národnímu standardu. 
| v pořádku
|
|
| 22
|-
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:structMap&gt; není rovna &quot;spisový plán&quot;. 
| chyba
| 452010
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:structMap&gt; není rovna &quot;spisový plán&quot;. 
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;spisový plán&quot; neobsahuje žádný dceřiný element. 
| chyba
| 452020
| Element &lt;mets:div&gt; s atributem TYPE=&quot;spisový plán&quot; neobsahuje žádný dceřiný element. 
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;spisový plán&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| chyba
| 452030
| Element &lt;mets:div&gt; s atributem TYPE=&quot;spisový plán&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| 32
|-
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;spisový plán&quot;&gt; není rovna &quot;věcná skupina&quot;.
| chyba
| 452040
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;spisový plán&quot;&gt; není rovna &quot;věcná skupina&quot;.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;věcná skupina&quot; neobsahuje žádný dceřiný element.
| chyba
| 452050
| Element &lt;mets:div&gt; s atributem TYPE=&quot;věcná skupina&quot; neobsahuje žádný dceřiný element.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;věcná skupina&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| chyba
| 452060
| Element &lt;mets:div&gt; s atributem TYPE=&quot;věcná skupina&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| 32
|-
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;věcná skupina&quot;&gt; není rovna &quot;věcná skupina&quot;, &quot;typový spis&quot;, &quot;spis&quot; nebo &quot;dokument&quot;.
| chyba
| 452070
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;věcná skupina&quot;&gt; není rovna &quot;věcná skupina&quot;, &quot;typový spis&quot;, &quot;spis&quot; nebo &quot;dokument&quot;.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;spis&quot; neobsahuje žádný dceřiný element.
| chyba
| 452080
| Element &lt;mets:div&gt; s atributem TYPE=&quot;spis&quot; neobsahuje žádný dceřiný element.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;spis&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| chyba
| 452090
| Element &lt;mets:div&gt; s atributem TYPE=&quot;spis&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| 32
|-
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;spis&quot;&gt; není rovna &quot;dokument&quot;.
| chyba
| 452100
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;spis&quot;&gt; není rovna &quot;dokument&quot;.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;typový spis&quot; neobsahuje žádný dceřiný element. 
| chyba
| 452110
| Element &lt;mets:div&gt; s atributem TYPE=&quot;typový spis&quot; neobsahuje žádný dceřiný element. 
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;typový spis&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| chyba
| 452120
| Element &lt;mets:div&gt; s atributem TYPE=&quot;typový spis&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| 32
|-
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;typový spis&quot;&gt; není rovna &quot;součást&quot;.
| chyba
| 452130
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;typový spis&quot;&gt; není rovna &quot;součást&quot;.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;součást&quot; neobsahuje žádný dceřiný element.
| chyba
| 452140
| Element &lt;mets:div&gt; s atributem TYPE=&quot;součást&quot; neobsahuje žádný dceřiný element.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;součást&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| chyba
| 452150
| Element &lt;mets:div&gt; s atributem TYPE=&quot;součást&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| 32
|-
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;součást&quot;&gt; není rovna &quot;díl&quot;.
| chyba
| 452160
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;součást&quot;&gt; není rovna &quot;díl&quot;.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;díl&quot; neobsahuje žádný dceřiný element.
| chyba
| 452170
| Element &lt;mets:div&gt; s atributem TYPE=&quot;díl&quot; neobsahuje žádný dceřiný element.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;díl&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| chyba
| 452180
| Element &lt;mets:div&gt; s atributem TYPE=&quot;díl&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| 32
|-
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;díl&quot;&gt; není rovna &quot;dokument&quot;.
| chyba
| 452190
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;díl&quot;&gt; není rovna &quot;dokument&quot;.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;dokument&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| chyba
| 452200
| Element &lt;mets:div&gt; s atributem TYPE=&quot;dokument&quot; obsahuje dceřiný element jiného typu než &lt;mets:div&gt;.
| 32
|-
| Element &lt;mets:div TYPE=&quot;dokument&quot;&gt; obsahuje element &lt;mets:fptr&gt;.
| chyba
| 452210
| Element &lt;mets:div TYPE=&quot;dokument&quot;&gt; obsahuje element &lt;mets:fptr&gt;.
| 32
|-
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;dokument&quot;&gt; není rovna &quot;komponenta&quot;.
| chyba
| 452220
| Hodnota atributu TYPE dceřiného elementu &lt;mets:div&gt; elementu &lt;mets:div TYPE=&quot;dokument&quot;&gt; není rovna &quot;komponenta&quot;.
| 32
|-
| Element &lt;mets:div&gt; s atributem TYPE=&quot;komponenta&quot; obsahuje dceřiný element jiného typu než &lt;mets:fptr&gt;.
| chyba
| 452230
| Element &lt;mets:div&gt; s atributem TYPE=&quot;komponenta&quot; obsahuje dceřiný element jiného typu než &lt;mets:fptr&gt;.
| 32
|}

<ol start="22" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc68435_439631637" class="anchor"></span>Kontrola, zda element &lt;nsesss:Dokument&gt;, jehož předkem je element &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt; neobsahuje v sekci &lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;</p></li></ol>

Požadavek NSESSS, příloha 2, komentář k prvku MaterskeEntity: Prvek je povinný pouze v případě, že je entita &quot;dokument&quot; použita jako základní entita.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Element &lt;nsesss:Dokument&gt;, jehož předkem je element &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt; neobsahuje v sekci &lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;.
| v pořádku
|
|
| 23
|-
| Element &lt;nsesss:Dokument&gt;, jehož předkem je element &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;, obsahuje v sekci &lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;. Hodnota atributu ID elementu &lt;nsesss:Dokument&gt; je ... 
| chyba
| 453010
| Element &lt;nsesss:Dokument&gt;, jehož předkem je element &lt;nsesss:Spis&gt; nebo &lt;nsesss:Dil&gt;, obsahuje v sekci &lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;. Hodnota atributu ID elementu &lt;nsesss:Dokument&gt; je ... 
| 32
|}

<ol start="23" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc68437_439631637" class="anchor"></span>Porovnání zda část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci &lt;mets:structMap&gt; se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci &lt;mets:dmdSec&gt;</p></li></ol>

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="8%"| ''kód stavu''
!width="37%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Část spisového plánu od entity spisový plán po entitu dokument uvedená v sekci &lt;mets:structMap&gt; se shoduje s částí spisového plánu uvedeného ve jmenném prostoru nsesss v sekci &lt;mets:dmdSec&gt;. 
| v pořádku
|
|
| 24
|-
| Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec není, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=.… v části structMap je
| chyba
| 454010
| Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec není, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=.… v části structMap je
| 32
|-
| Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec je, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=.… v části structMap není.
| chyba
| 454020
| Nesoulad mezi dmdSec a structMap. element ... s atributem ID= .. v části dmdSec je, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=.… v části structMap není.
| 32
|-
| Nesoulad mezi dmdSec a structMap. element &lt;nsesss:...&gt; s atributem ID=... s podřízeným element em &lt;nsesss:...&gt; s atributem ID=... v části dmdSec není, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=... s podřízeným element em &lt;mets:div&gt; s atributy TYPE=... a DMDID=... v části structMap je. 
| chyba
| 454030
| Nesoulad mezi dmdSec a structMap. Element &lt;nsesss:...&gt; s atributem ID=... s podřízeným element em &lt;nsesss:...&gt; s atributem ID=... v části dmdSec není, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=... s podřízeným element em &lt;mets:div&gt; s atributy TYPE=... a DMDID=... v části structMap je. 
| 32
|-
| Nesoulad mezi dmdSec a structMap. element &lt;nsesss:...&gt; s atributem ID=... s podřízeným elementem &lt;nsesss:...&gt; s atributem ID=... v části dmdSec je, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=... s podřízeným elementem &lt;mets:div&gt; s atributy TYPE=... a DMDID=... v části structMap není. 
| chyba
| 454040
| Nesoulad mezi dmdSec a structMap. Element &lt;nsesss:...&gt; s atributem ID=... s podřízeným elementem &lt;nsesss:...&gt; s atributem ID=... v části dmdSec je, element &lt;mets:div&gt; s atributy TYPE=... a DMDID=... s podřízeným elementem &lt;mets:div&gt; s atributy TYPE=... a DMDID=... v části structMap není. 
| 32
|}

<ol start="24" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc53729_1795861371" class="anchor"></span>Kontrola, zda přiložený soubor uvedený v sekci &lt;mets:file&gt; patří do stejné nsesss:Komponenta jako jeho obraz uveden ve strukturální mapě v tagu &lt;mets:div&gt;</p></li></ol>

Test se provádí jen v případě, kdy je přítomna sekce &lt;mets:fileSec&gt;.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Přiložený soubor uvedený v sekci &lt;mets:file&gt; patří do stejného nsesss:Komponenta jako její obraz uvedený ve strukturální mapě v tagu &lt;mets:div&gt;
| v pořádku
|
|
| 25
|-
| Přiložený soubor uvedený v sekci &lt;mets:file&gt; nepatří do stejného nsesss:Komponenta jako její obraz uvedený ve strukturální mapě v tagu &lt;mets:div&gt;
| chyba
| 455050
| Komponenta uvedená v sekci &lt;mets:file&gt; nepatří do stejného dokumentu jako její obraz uvedený ve strukturální mapě v elementu &lt;mets:div&gt;. Atribut ID elementu &lt;mets:file&gt; je ...
| 32
|}

<ol start="25" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19712_1687973178" class="anchor"></span>Testy obsahu</p></li></ol>

Kapitola obsahuje testy faktického vyplnění některých elementů. Kompletní testování může skončit dvěma výsledky a zahajuje se testem 25.1 Kontrola duplicity identifikátorů (včetně zdroje).

Požadavek NSESSS, bod 2.7.1.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Kontroly proběhly bez chyb
| v pořádku
|
|
| 26
|-
| Při kontrole byly nalezeny chyby
| chyba
|
| Při kontrole obsahu byly nalezeny chyby.
| 32
|}

# <span id="__RefHeading___Toc1829_1121532968" class="anchor"></span>Kontrola duplicity identifikátorů (včetně zdroje)

V SIPu se nesmí vyskytovat dvě entity, které mají stejný identifikátor pocházející ze stejného zdroje, ale rozdílný obsah. Dle přílohy č.2 NSeSSS má být &lt;nsesss:Identifikátor&gt; jedinečný v celém systému spisové služby a v rámci jednoho spisového plánu. Dvě entity se stejným identifikátorem ze stejného zdroje a rozdílným obsahem tedy nemohou existovat. Tato kontrola se netýká elementů typu &lt;nsesss:tOdkaz&gt;: OdkazVstup, OdkazPuvodniKomponenta, OdkazPuvodniDokument, OdkazVystup, OdkazVytah, OdkazZtvarneni, OdkazVyrizujiciDokument, OdkazVyrizovanyDokument, KrizovyOdkaz

Požadavek NSESSS, bod 2.7.1.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Nevyskytují se duplicitní identifikátory
| v pořádku
|
|
| 25.2
|-
| Nejméně dvě entity mají shodný identifikátor a zdroj, ale rozdílný obsah.
| chyba
| 471010
| Nejméně dvě entity mají shodný identifikátor a zdroj (nsesss:Identifikator) a rozdílný obsah.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__16020_2978758429" class="anchor"></span>Kontrola vyplnění identifikátorů</p></li></ol>

Každá entita ve spisové službě musí mít jedinečný identifikátor.

Požadavek NSESSS, bod 2.7.1.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Všechny elementy &lt;nsesss:Identifikator&gt; mají hodnotu.
| v pořádku
|
|
| 25.3
|-
| Alespoň jeden element &lt;nsesss:Identifikator&gt; je prázdný.
| chyba
| 471020
| Nejméně jeden element &lt;nsesss:Identifikator&gt; nemá hodnotu.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__17921_2978758429" class="anchor"></span>Kontrola vyplnění zdroje u &lt;nsesss:Identifikator&gt;</p></li></ol>

U každého identifikátoru by měl být vyplněn zdroj.

Požadavek NSESSS, Příloha 2, komentář k atributu &lt;zdroj&gt;: ''„Povinný prvek pro zaznamenání názvu zdroje identifikátoru. V případě identifikace entit nebo některých objektů je zdrojem ERMS, v případě identifikace subjektů může být zdrojem například rodné číslo, klientské číslo, zaměstnanecké označení, služební číslo oprávněné úřední osoby (fyzické osoby) nebo IČ, DIČ (právnické osoby).“''

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Všechny elementy &lt;nsesss:Identifikator&gt; mají neprázdný atribut zdroj.
| v pořádku
|
|
| 25.4
|-
| Alespoň jeden element &lt;nsesss:Identifikator&gt; postrádá atribut zdroj nebo ho má prázdný.
| upozornění
| 471030
| Nejméně jeden element &lt;nsesss:Identifikator&gt; nemá uveden zdroj.
| 25.4
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc47763_1706364036" class="anchor"></span>Kontrola vyplnění evidenčního čísla spisu a dokumentu.</p></li></ol>

Evidenční číslo může být vynecháno pro spisy uzavřené před 1. 8. 2012.

Požadavek podle Vyhlášky 259/2012 Sb. § 11, § 12; příloha 2 NSESSS, komentář prvku &lt;EvidencniCislo&gt;

{|
|width="27%"| ''výsledek''
|width="12%"| ''stav''
|width="8%"| ''kód stavu''
|width="35%"| ''vypsané hlášen''
|width="16%"| ''následující krok''
|-
| Element &lt;nsesss: EvidencniCislo&gt; je vyplněn
| v pořádku
|
|
| 25.5
|-
| Element &lt;nsesss: EvidencniCislo&gt; je přítomen a je prázdný
| chyba
| nová
| Element &lt;nsesss: EvidencniCislo&gt; není vyplněn
| 32
|-
| Element &lt;nsesss: EvidencniCislo&gt; není přítomen
| chyba
| nová
| Chybí element &lt;nsesss: EvidencniCislo&gt;
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc47765_1706364036" class="anchor"></span>Kontrola vyplnění pořadového čísla dokumentu, pod nímž je evidován v elektronickém systému spisové služby</p></li></ol>

Pořadové číslo musí být vyplněno, pokud se nejedná o samostatnou evidenci.

Požadavek Vyhlášky 259/2012 Sb., § 10 odst. 1 písm. a), příloha 2

{|
|width="27%"| ''výsledek''
|width="12%"| ''stav''
|width="8%"| ''kód stavu''
|width="35%"| ''vypsané hlášení''
|width="16%"| ''následující krok''
|-
| Element &lt;nsesss: PoradoveCislo&gt; je vyplněn
| v pořádku
|
|
| 25.6
|-
| Element &lt;nsesss: PoradoveCislo&gt; je přítomen a je prázdný
| chyba
| nová
| Element &lt;nsesss: PoradoveCislo &gt; není vyplněn
| 32
|-
| Element &lt;nsesss: PoradoveCislo&gt; není přítomen
| chyba
| nová
| Chybí element &lt;nsesss: PoradoveCislo &gt;
| 32
|}

<ol start="6" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc47769_1706364036" class="anchor"></span>Kontrola vyplnění jména ze jmenného rejstříku</p></li></ol>

* 

Při použití prvku &quot;NazevFyzickeOsoby“ je nutné vyplnit skutečné jméno osoby, nikoliv bezvýznamový identifikátor. Může se vyskytovat jako Subjekt v prvku- Zpracovatel, Posuzovatel, Odesilatel, Autor, Prijemce, Konzultant.

Požadavek Vyhlášky 259/2012 Sb. § 10 odst. 2 písm. f)

Kontrola předpokládá, že ve jméně se bude vyskytovat alespoň jedna mezera, zatímco identifikátor bude bez mezery.

{|
|width="27%"| ''výsledek''
|width="12%"| ''stav''
|width="8%"| ''kód stavu''
|width="35%"| ''vypsané hlášení''
|width="16%"| ''následující krok''
|-
| V elementu &lt;nsesss: NazevFyzickeOsoby &gt; je vyplněno jméno osoby
| v pořádku
|
|
| 25.7
|-
| V elementu &lt;nsesss: NazevFyzickeOsoby &gt; je použit identifikátor
| upozornění
| nová
| Místo jména fyzické osoby je použit bezvýznamový identifikátor
| 32
|-
|
|
|
|
|
|}

# <span id="__RefNumPara__36744_2057745147" class="anchor"></span>Kontrola ukládací jednotky u analogových dokumentů

Je-li dokument označen jako analogový, musí být uvedena ukládací jednotka. (podle přílohy č. 2 NSeSSS).

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně.

Kontrola se provádí pouze, pokud je dokument základní entitou.

Požadavek NSESSS, příloha 2 (ManipulaceDokumentu/UkladaciJednotka )

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Ukládací jednotka je uvedena
| v pořádku
|
|
| 25.8
|-
| Element je prázdný
| upozornění
| 471120
| Element &lt;nsesss:UkladaciJednotka&gt; je prázdný.
| 25.8
|-
| Element není
| upozornění
| 471130
| Element &lt;nsesss:UkladaciJednotka&gt; není uveden.
| 25.8
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc23966_527687288" class="anchor"></span>Kontrola umístění u spisu</p></li></ol>

Pokud jsou ve spisu analogové dokumenty, v části Spis/EvidencniUdaje/Manipulace se v prvku &lt;nsesss: Umisteni“&gt; uvádí údaj o ukládací jednotce pro spis.

Požadavek Vyhlášky 259/2012 SB. § 12 odst. 6 písm. i); NSESSS, bod. 6.2.3

Veřejnoprávní původce vede v elektronickém systému spisové služby nebo v samostatné evidenci dokumentů vedené v elektronické podobě informace o tom, zda spis obsahuje dokumenty v analogové podobě a jejich fyzické umístění,(Vyhláška 259/2012 SB. § 12 odst. 6 písm. i; Příloha 2 NSESSS

ESSL vždy zaznamená v datovém balíčku SIP vazbu na uložení analogových částí dokumentů a spisů, pokud existují.

Kontrola se neprovádí, pokud byl spis vyřízen/uzavřen do 31. 7. 2012 včetně.

Kontrola se provádí pouze, pokud jsou ve spisu analogové dokumenty.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Prvek &lt;Umisteni&gt; je v hierarchii Spis/evidencniUdaje/Manipulace uveden a je vyplněn
| v pořádku
|
|
| 25.9
|-
| Element &lt;Umisteni&gt; je prázdný.
| chyba
| nová
| Ve spisu ……. se vyskytují analogové dokumenty, ale element &lt;nsesss:Umisteni&gt; je prázdný.
| 32
|-
| Element &lt;Umisteni&gt; není uveden.
| chyba
| nová
| Ve spisu ……. se vyskytují analogové dokumenty, ale element &lt;nsesss:Umisteni&gt; není uveden,.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__16443_2978758429" class="anchor"></span>Dokument bez komponent musí být označen jako analogový</p></li></ol>

Neobsahuje-li dokument žádné komponenty, musí být analogový dokument = ano.

Vyhláška 259/2012 Sb., § 10 odst. 2 písm. b - analogový dokument musí být vyznačen).

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Dokument neobsahuje komponenty a je označen jako analogový
| v pořádku
|
|
| 25.10
|-
| Dokument neobsahuje komponenty a není označen jako analogový (element nsesss:AnalogovyDokument není uveden nebo nemá hodnotu ano.
| chyba
| 471140
| Dokument neobsahuje komponenty a zároveň není označen jako analogový.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc1837_1121532968" class="anchor"></span>Seskupení obsahující analogový dokument musí mít element &lt;nsesss:AnalogovyDokument&gt; s hodnotou ano</p></li></ol>

Obsahuje-li seskupení (věcná skupina, spis, typový spis, součást a díl) alespoň jeden analogový dokument, musí mít element nsesss:AnalogovyDokument hodnotu ano.

Požadavek Vyhlášky 259/2012 SB. § 12 odst. 6 písm. i); NSESSS, bod. 6.2.3

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Seskupení obsahuje analogový dokument a je označeno jako analogové
| v pořádku
|
|
| 25.11
|-
| Seskupení obsahuje analogový dokument a není označeno jako analogové (element nsesss:AnalogovyDokument není uveden nebo nemá hodnotu ano.
| upozornění
| 471150
| Seskupení obsahuje analogový dokument a není označeno jako analogové.
| 25.11
|-
| Seskupení neobsahuje analogový dokument a není označeno jako analogové
| v pořádku
|
|
| 25.11
|-
| Seskupení neobsahuje analogový dokument a je označeno jako analogové
| v pořádku
|
|
| 25.11
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__66258_439631637" class="anchor"></span>Kontrola komponent u digitálního dokumentu</p></li></ol>

Pokud element &lt;nsesss:Dokument&gt; obsahuje v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Manipulace&gt; element &lt;nsesss:AnalogovyDokument&gt; s hodnotou „ne“ musí každá jeho komponenta obsahovat dceřiným element &lt;mets:fptr&gt;. Atribut DMDID se musí rovnat atributu ID elementu &lt;nsesss:Komponenta&gt;

Dále musí mít element &lt;mets:fptr&gt; atribut FILEID odkazující na element &lt;mets:file&gt; s atributem DMDID rovnajícím se atributu ID elementu &lt;nsesss:Komponenta&gt;.

Kontrola se provádí jen v případě, kdy je přítomna sekce &lt;mets:fileSec&gt;.

Požadavek Vyhlášky 259/2012 Sb., § 10 odst. 2 písm. b - analogový dokument musí být vyznačen; NSESSS bod 1.1 , 5.2.6

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Dokument je analogový
| v pořádku
|
|
| 25
|-
| Není odkaz z &lt;mets:file&gt;
| chyba
| 472510
| Dokument je deklarován jako digitální, ale na jeho komponentu neexistuje odkaz z nějakého &lt;mets:file&gt;.
| 32
|-
| Je více než jeden odkaz z &lt;mets:file&gt;
| chyba
| 472520
| Dokument je deklarován jako digitální, ale na jeho komponentu je více než jeden odkaz z objektu &lt;mets:file&gt;.
| 32
|-
| Není odkaz z &lt;mets:div&gt;
| chyba
| 472530
| Dokument je deklarován jako digitální, ale na jeho komponentu neexistuje odkaz z nějakého &lt;mets:div&gt; TYPE=”komponenta”.
| 32
|-
| Je několik odkazů &lt;mets:div&gt;
| chyba
| 472540
| Dokument je deklarován jako digitální, ale na jeho komponentu existuje více než jeden odkaz z některého &lt;mets:div&gt; TYPE=”komponenta”.
| 32
|-
| Není odkaz z &lt;mets:fptr&gt; na &lt;mets:file&gt;
| chyba
| 472550
| Dokument je deklarován jako digitální, na jeho komponentu existují odkazy z &lt;mets:div&gt; TYPE=”komponenta”, kterému není podřízen &lt;mets:fptr&gt;.
| 32
|-
| Není odkazů z &lt;mets:fptr&gt; na &lt;mets:file&gt;
| chyba
| 472560
| Dokument je deklarován jako digitální, na jeho komponentu je odkaz z &lt;mets:div&gt; TYPE=”komponenta”, z &lt;mets:fptr&gt; podřízených tomu &lt;mets:div&gt; jsou odkazy na více než jeden &lt;mets:file&gt;
| 32
|}

<ol start="26" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19720_1687973178" class="anchor"></span>Kontroly související se skartační lhůtou</p>
<ol style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc53733_1795861371" class="anchor"></span>Kontrola, zda je u základní entity uveden tag &lt;nsesss:DataceVyrazeni&gt;</p></li></ol>
</li></ol>

Dle NSeSSS musí být u základní entity uveden tag &lt;nsesss:DataceVyrazeni&gt; (EvidencniUdaje→Vyrazovani→DataceVyrazeni)

Datace vyřazení musí být jen u základní entity (Díl/Spis/Dokument)

{|
|width="28%"| ''výsledek''
|width="8%"| ''Stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Tag DataceVyrazeni je u základní entity uveden
| v pořádku
|
|
| 26.2
|-
| Tag DataceVyrazeni není u základní entity uveden.
| chyba
| 472005
| U základní entity není uvedena datace vyřazení.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19722_1687973178" class="anchor"></span>Kontrola, zda je správně uveden rok skartační operace Dokumentu</p></li></ol>

V hierarchii dětských elementů &lt;nsesss:Dokument&gt;, &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;, &lt;nsesss:DataceVyrazeni&gt; obsahuje element &lt;nsesss:RokSkartacniOperace&gt; hodnotu, která je součtem hodnoty elementu &lt;nsesss:RokSpousteciUdalosti&gt;, 1 a hodnoty elementu &lt;nsesss:SkartacniLhuta&gt; uvedeného v elementu &lt;nsesss:SkartaniRezim&gt;.

{|
|width="28%"| ''výsledek''
|width="8%"| ''Stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; je rovna součtu hodnot elementu &lt;nsesss:RokSpousteciUdalosti&gt;, 1 a hodnoty elementu &lt;nsesss:SkartacniLhuta&gt; uvedeného v elementu &lt;nsesss:SkartaniRezim&gt;
| v pořádku
|
|
| 26.3
|-
| Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; není rovna součtu hodnot elementu &lt;nsesss:RokSpousteciUdalosti&gt;, 1 a hodnoty elementu &lt;nsesss:SkartacniLhuta&gt; uvedeného v elementu &lt;nsesss:SkartaniRezim&gt;
| upozornění
| 472010
| Rok skartační operace neodpovídá (počítá se jako rok spouštěcí události + 1 + skartační lhůta).
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__85019_1786938960" class="anchor"></span>Kontrola, zda je správně uveden rok skartační operace Dílu nebo Spisu</p></li></ol>

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;) nebo spis (&lt;nsesss:Spis&gt;), potom v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;, &lt;nsesss:DataceVyrazeni&gt; obsahuje element &lt;nsesss:RokSkartacniOperace&gt; hodnotu, která je rovna vyšší hodnotě, přičemž jednou hodnotou je součet hodnoty elementu &lt;nsesss:RokSpousteciUdalosti&gt;, 1 a hodnoty elementu &lt;nsesss:SkartacniLhuta&gt; uvedeného v rodičovském elementu &lt;nsesss:SkartacniRezim&gt; a druhou hodnotou nejvyšší hodnota roku skartační operace dětské entity dokument (nsesss:Dokument&gt;).

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; dílu nebo spisu, pokud jsou základní entitou, je rovna vyšší hodnotě
| v pořádku
|
|
| 26.4
|-
| Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; dílu nebo spisu, pokud jsou základní entitou, není rovna vyšší hodnotě
| upozornění
| 472020
| Je chybně uveden rok skartační operace u dílu nebo spisu (počítá se jak podle roku spouštěcí události + 1 + skartační lhůta, tak podle roku skartační operace u dokumentů - záleží na tom, co je vyšší)
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19726_1687973178" class="anchor"></span>Kontrola, zda nastal rok skartační operace základní entity</p></li></ol>

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;), spis (&lt;nsesss:Spis&gt; nebo dokument (&lt;nsesss:Dokument&gt;), potom v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;, &lt;nsesss:DataceVyrazeni&gt; obsahuje element &lt;nsesss:RokSkartacniOperace&gt; hodnotu, která je menší nebo rovna aktuálnímu roku.

{|
|width="28%"| ''výsledek''
|width="8%"| ''Stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; základní entity je menší nebo rovna aktuálnímu roku.
| v pořádku
|
|
| 27.1
|-
| Hodnota elementu &lt;nsesss:RokSkartacniOperace&gt; základní entity je větší než aktuální rok.
| chyba
| 472030
| U dílu, spisu nebo dokumentu nelze provést skartační řízení, protože ještě nenadešel uváděný rok skartační operace.
| 32
|}

<ol start="27" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc53735_1795861371" class="anchor"></span>Kontroly související se skartačním řízením</p>
<ol style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19728_1687973178" class="anchor"></span>Kontrola, zda jsou vyřešeny konflikty skartačních režimů – skartační znaky</p></li></ol>
</li></ol>

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;) nebo spis (&lt;nsesss:Spis&gt;), potom v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;, &lt;nsesss:SkartacniRezim&gt; obsahuje element &lt;nsesss:SkartacniZnak&gt; hodnotu, která je rovna nejvyššímu skartačnímu znaku dětské entity dokument (&lt;nsesss:Dokument&gt;), přičemž priorita skartačních znaků od nejvyšší po nejnižší je v pořadí A, V, S.

{|
|width="28%"| ''výsledek''
|width="8%"| ''Stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Hodnota elementu &lt;nsesss:SkartacniZnak&gt; Dílu nebo Spisu je rovna nejvyššímu skartačnímu znaku entity dokument (&lt;nsesss:Dokument&gt;), přičemž priorita skartačních znaků od nejvyšší po nejnižší je v pořadí A, V, S.
| v pořádku
|
|
| 27.2
|-
| Hodnota elementu &lt;nsesss:SkartacniZnak&gt; není rovna nejvyššímu skartačnímu znaku entity dokument (&lt;nsesss:Dokument&gt;), přičemž priorita skartačních znaků od nejvyšší po nejnižší je v pořadí A, V, S.
| chyba
| 473010
| U dílu nebo spisu je chybně uveden skartační znak (stanovuje se podle nejvyššího skartačního znaku dokumentu).
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19730_1687973178" class="anchor"></span>Kontrola, zda mateřská entita obsahuje skartační režim</p></li></ol>

Entita věcná skupina (&lt;nsesss:VecnaSkupina&gt;), která je rodičovskou entitou dílu (&lt;nsesss:Dil&gt;), spisu (&lt;nsesss:Spis&gt;) nebo dokumentu (&lt;nsesss:Dokument&gt;), obsahuje v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt; element &lt;nsesss:SkartacniRezim&gt;.

{|
!width="28%"| ''výsledek''
!width="8%"| ''Stav''
!width="9%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Entita věcná skupina (&lt;nsesss:VecnaSkupina&gt;) obsahuje v elementu &lt;nsesss:Vyrazovani&gt; element &lt;nsesss:SkartacniRezim&gt;.
| v pořádku
|
|
| 27.3
|-
| Entita věcná skupina (&lt;nsesss:VecnaSkupina&gt;) neobsahuje v elementu &lt;nsesss:Vyrazovani&gt; element &lt;nsesss:SkartacniRezim&gt;.
| upozornění
| 473020
| Chybí skartační režim věcné skupiny
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19732_1687973178" class="anchor"></span>Kontrola, zda dokument jako základní entita obsahuje element Vyřízení</p></li></ol>

Pokud je základní entitou dokument (&lt;nsesss:Dokument&gt;), potom její element &lt;nsesss:EvidencniUdaje&gt; obsahuje dětský element &lt;nsesss:Vyrizeni&gt;.

{|
|width="28%"| ''výsledek''
|width="8%"| ''Stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Základní entita dokument (&lt;nsesss:Dokument&gt;) obsahuje v elementu &lt;nsesss:EvidencniUdaje&gt; element &lt;nsesss:Vyrizeni&gt;
| v pořádku
|
|
| 27.4
|-
| Základní entita dokument (&lt;nsesss:Dokument&gt;) neobsahuje v elementu &lt;nsesss:EvidencniUdaje&gt; element &lt;nsesss:Vyrizeni&gt;
| chyba
| 473030
| Chybí vyřízení dokumentu
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19734_1687973178" class="anchor"></span>Kontrola souslednosti data otevření a uzavření entity</p></li></ol>

V elementu &lt;nsesss:Manipulace&gt; obsahuje dětský element &lt;nsesss:DatumOtevreni&gt; stejnou nebo menší hodnotu, než je hodnota elementu &lt;nsesss:DatumUzavreni&gt;, pokud poslední uvedený element existuje.

{|
!width="28%"| ''výsledek''
!width="8%"| ''Stav''
!width="8%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Element &lt;nsesss:DatumOtevreni&gt; má stejnou nebo menší hodnotu, než je hodnota elementu &lt;nsesss:DatumUzavreni&gt;, pokud poslední uvedený element existuje
| v pořádku
|
|
| 27.5
|-
| Element &lt;nsesss:DatumOtevreni&gt; nemá stejnou nebo menší hodnotu, než je hodnota elementu &lt;nsesss:DatumUzavreni&gt;, pokud poslední uvedený element existuje
| chyba
| 473040
| Není v souladu datum otevření a datum uzavření spisového plánu, věcné skupiny, typového spisu, součásti, dílu nebo spisu.
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19736_1687973178" class="anchor"></span>Kontrola použití elementu SkartacniRizeni u základní entity</p></li></ol>

Element &lt;nsesss:SkartacniRizeni&gt; je uveden v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt; základní entity.

{|
!width="28%"| ''výsledek''
!width="8%"| ''Stav''
!width="8%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Element &lt;nsesss:SkartacniRizeni&gt; je uveden v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt; základní entity a jedná se o posouzení pro předání do archivu.
| v pořádku
|
|
| 27.6
|-
| Element &lt;nsesss:SkartacniRizeni&gt; není uveden v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt; základní entity a jedná se o posouzení pro skartační řízení
| v pořádku
|
|
| 27.6
|-
| Element &lt;nsesss:SkartacniRizeni&gt; není uveden v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt; základní entity a jedná se o posouzení pro předání do archivu.
| chyba
| 473050
| Chybí informace o skartačním řízení základní entity (dokument, spis, díl)
| 32
|}

<ol start="6" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19738_1687973178" class="anchor"></span>Kontrola souladu datace elementu SkartacniRizeni vs. RokSkartacniOperace</p></li></ol>

V elementu &lt;nsesss:SkartacniRizeni&gt; obsahuje element &lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.

{|
|width="28%"| ''výsledek''
|width="8%"| ''Stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| V elementu &lt;nsesss:SkartacniRizeni&gt; obsahuje element &lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.
| v pořádku
|
|
| 27.7
|-
| V elementu &lt;nsesss:SkartacniRizeni&gt; neobsahuje element &lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.
| chyba
| 473070
| Není v souladu datum skartačního řízení a roku skartační operace.
| 32
|}

<ol start="7" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19740_1687973178" class="anchor"></span>Kontrola roku skartačního řízení</p></li></ol>

V elementu &lt;nsesss:SkartacniRizeni&gt; obsahuje element &lt;nsesss:Datum&gt; hodnotu, která je menší nebo rovna aktuálnímu roku.

{|
|width="28%"| ''výsledek''
|width="8%"| ''Stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| V elementu &lt;nsesss:SkartacniRizeni&gt; obsahuje element &lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.
| v pořádku
|
|
| 27.8.1
|-
| V elementu &lt;nsesss:SkartacniRizeni&gt; neobsahuje element &lt;nsesss:Datum&gt; hodnotu, v níž je uvedený rok větší nebo roven hodnotě uvedené v elementu &lt;nsesss:RokSkartacniOperace&gt; uvnitř rodičovského elementu &lt;nsesss:DataceVyrazeni&gt; stejné entity.
| chyba
| 473080
| Není v souladu datum skartačního řízení a aktuální rok.
| 32
|}

<ol start="8" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19742_1687973178" class="anchor"></span>Kontrola časových údajů Určeného časového období</p>
<ol style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__62218_3243952077" class="anchor"></span>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:DatumDo&gt;, potom je jeho hodnota větší než &lt;nsesss:DatumOd&gt;.</p></li></ol>
</li></ol>

{|
!width="28%"| ''výsledek''
!width="8%"| ''Stav''
!width="8%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:DatumDo&gt;, je jeho hodnota větší než &lt;nsesss:DatumOd&gt;.
| v pořádku
|
|
| 27.8.2
|-
| Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:DatumDo&gt;, jeho hodnota není větší než &lt;nsesss:DatumOd&gt;.
| chyba
| 474010
| Není v souladu rozsah určeného časového období.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__63003_3243952077" class="anchor"></span>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:MesicDo&gt;, potom je jeho hodnota větší než &lt;nsesss:MesicOd&gt;.</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''Stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:MesicDo&gt;, je jeho hodnota větší než &lt;nsesss:MesicOd&gt;.
| v pořádku
|
|
| 27.8.3
|-
| Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:MesicDo&gt;, jeho hodnota není větší než &lt;nsesss:MesicOd&gt;.
| chyba
| 474020
| Není v souladu rozsah určeného časového období.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__63005_3243952077" class="anchor"></span>Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:RokDo&gt;, potom je jeho hodnota větší než &lt;nsesss:RokOd&gt;.</p></li></ol>

{|
!width="28%"| ''výsledek''
!width="8%"| ''stav''
!width="8%"| ''kód stavu''
!width="36%"| ''vypsané hlášení''
!width="17%"| ''následující krok''
|-
| Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:RokDo&gt;, je jeho hodnota větší než &lt;nsesss:RokOd&gt;.
| v pořádku
|
|
| 27.9
|-
| Pokud je v elementu &lt;nsesss:UrceneCasoveObdobi&gt; uveden dětský element &lt;nsesss:RokDo&gt;, jeho hodnota není větší než &lt;nsesss:RokOd&gt;.
| chyba
| 474030
| Není v souladu rozsah určeného časového období.
| 32
|}

<ol start="9" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19746_1687973178" class="anchor"></span>Kontrola, zda je Dokument jako základní entita zatříděn</p></li></ol>

Pokud je základní entitou dokument (&lt;nsesss:Dokument&gt;), obsahuje v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Základní entita dokument (&lt;nsesss:Dokument&gt;), obsahuje v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;.
| v pořádku
|
|
| 27.10.1
|-
| Základní entita dokument (&lt;nsesss:Dokument&gt;) neobsahuje v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Trideni&gt; element &lt;nsesss:MaterskeEntity&gt;.
| chyba
| 474060
| Chybí zatřídění dokumentu.
| 32
|}

<ol start="10" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19748_1687973178" class="anchor"></span>Kontrola vyplnění příjemce u odeslaného dokumentu</p></li></ol>

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně.

# <span id="__RefNumPara__63011_3243952077" class="anchor"></span>Pokud existuje element &lt;nsesss:Vyrizeni&gt; a obsahuje dětský element &lt;nsesss:DatumOdeslani&gt;, pak současně obsahuje i element &lt;nsesss:Prijemce&gt;.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| V elementu &lt;nsesss:Vyrizeni&gt;, který obsahuje dětský element &lt;nsesss:DatumOdeslani&gt;, je i element &lt;nsesss:Prijemce&gt;.
| v pořádku
|
|
| 27.10.2
|-
| V elementu &lt;nsesss:Vyrizeni&gt;, který obsahuje dětský element &lt;nsesss:DatumOdeslani&gt;, není element &lt;nsesss:Prijemce&gt;.
| chyba
| 474070
| Chybí příjemce odeslaného dokumentu.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__63013_3243952077" class="anchor"></span>Pokud existuje element &lt;nsesss:Vyrizeni&gt; a obsahuje dětský element &lt;nsesss:Prijemce&gt;, je uveden i element &lt;nsesss:DatumOdeslani&gt;.</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| V elementu &lt;nsesss:Vyrizeni&gt;, který obsahuje dětský element &lt;nsesss:Prijemce&gt;, je i element &lt;nsesss:DatumOdeslani&gt;.
| v pořádku
|
|
| 27.11.1
|-
| V elementu &lt;nsesss:Vyrizeni&gt;, který obsahuje dětský element &lt;nsesss:Prijemce&gt;, není element &lt;nsesss:DatumOdeslani&gt;.
| chyba
| 474080
| Chybí datum odeslaného dokumentu.
| 32
|}

<ol start="11" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19756_1687973178" class="anchor"></span>Kontrola ověření autentizačních prvků</p></li></ol>

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně.

# <span id="__RefNumPara__63023_3243952077" class="anchor"></span>Kontrola přítomnosti strojového zápisu času opatření komponenty (počítačového souboru) elektronickým podpisem, elektronickou značkou nebo časovým razítkem.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Element &lt;nsesss:CasPouziti&gt; obsahuje atribut datum
| v pořádku
|
|
| 27.11.2
|-
| Element &lt;nsesss:CasPouziti&gt; neobsahuje atribut datum
| chyba
| 475040
| Chybí strojový zápis času opatření komponenty (počítačového souboru) elektronickým podpisem, elektronickou značkou nebo časovým razítkem.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__63025_3243952077" class="anchor"></span>Kontrola přítomnosti strojový zápis času ověření elektronického podpisu, elektronické značky nebo časového razítka.</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Element &lt;nsesss:CasOvereni&gt; obsahuje atribut datum.
| v pořádku
|
|
| 27.11.3
|-
| Element &lt;nsesss:CasOvereni&gt; neobsahuje atribut datum.
| chyba
| 475050
| Chybí strojový zápis času ověření elektronického podpisu, elektronické značky nebo časového razítka.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__63027_3243952077" class="anchor"></span>Kontrola přítomnosti strojového zápisu času, k němuž je vztaženo posuzování platnosti elektronického podpisu, elektronické značky nebo časového razítka.</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Element &lt;nsesss:PosuzovanyOkamzik&gt; obsahuje atribut datum.
| v pořádku
|
|
| 27.11.4
|-
| Element &lt;nsesss:PosuzovanyOkamzik&gt; neobsahuje atribut datum.
| chyba
| 475060
| Chybí strojový zápis času, k němuž je vztaženo posuzování platnosti elektronického podpisu, elektronické značky nebo časového razítka.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__63029_3243952077" class="anchor"></span>Kontrola souladu rozsahu platnosti certifikátu elektronického podpisu, elektronické značky nebo časového razítka.</p></li></ol>

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| V elementu &lt;nsesss:Platnost&gt; obsahuje dětský element &lt;nsesss:PlatnostOd&gt; menší hodnotu, než je hodnota elementu &lt;nsesss:PlatnostDo&gt;
| v pořádku
|
|
| 27.12
|-
| V elementu &lt;nsesss:Platnost&gt; neobsahuje dětský element &lt;nsesss:PlatnostOd&gt; menší hodnotu, než je hodnota elementu &lt;nsesss:PlatnostDo&gt;
| chyba
| 475070
| Není v souladu rozsah platnosti certifikátu elektronického podpisu, elektronické značky nebo časového razítka.
| 32
|}

<ol start="12" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19760_1687973178" class="anchor"></span>Kontrola vyplnění hodnot názvu</p></li></ol>

Tag &lt;nsesss:nazev&gt; musí být vyplněn – u entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis: Název obsahuje krátký popis entity nebo objektu vystihující jejich stručný obsah.

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Tag &lt;nsesss:nazev&gt; není prázdný u entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis
| v pořádku
|
|
| 27.13
|-
| Tag &lt;nsesss:nazev&gt; je prázdný u entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán, Typový spis
| upozornění
| 475090
| U entit Komponenta, Dokument, Spis, Věcná skupina, Skartační režim, Spisový plán nebo Typový spis není vyplněn název (krátký popis entity nebo objektu vystihující jejich stručný obsah).
| 27.13
|}

<ol start="13" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19762_1687973178" class="anchor"></span>Upozornění na použití prvku neevidence</p></li></ol>

Použití elementu &lt;nsesss:neevidence&gt; je možné pouze ve výjimečných případech: „Sada elementů pro popis entit, které neprošly evidencí dokumentů (např. jde o nalezené dokumenty, dokumenty politických představitelů, publikace). Tento prvek řeší výjimečné případy podchycení neevidovaných entit.“

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="8%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Element &lt;nsesss:neevidence&gt; není uveden.
| v pořádku
|
|
| 27.14
|-
| Element &lt;nsesss:neevidence&gt; je uveden.
| upozornění
| 475100
| Jde o neevidovaný dokument.
| 27.14
|}

<ol start="14" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19764_1687973178" class="anchor"></span>Kontrola, zda jsou vyřešeny konflikty skartačních režimů – skartační lhůty</p></li></ol>

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;) nebo spis (&lt;nsesss:Spis&gt;), potom v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Vyrazovani&gt;, &lt;nsesss:SkartacniRezim&gt; obsahuje element &lt;nsesss:SkartacniLhuta&gt; hodnotu, která je rovna nejvyšší skartační lhůtě dětské entity dokument (&lt;nsesss:Dokument&gt;).

{|
|width="28%"| ''výsledek''
|width="8%"| ''stav''
|width="9%"| ''kód stavu''
|width="36%"| ''vypsané hlášení''
|width="17%"| ''následující krok''
|-
| Hodnota elementu &lt;nsesss:SkartacniLhuta&gt; Dílu nebo Spisu je rovna nejvyšší skartační lhutě entity dokument (&lt;nsesss:Dokument&gt;).
| v pořádku
|
|
| 27.15
|-
| Hodnota elementu &lt;nsesss:SkartacniLhuta&gt; Dílu nebo Spisu není rovna nejvyšší skartační lhutě entity dokument (&lt;nsesss:Dokument&gt;).
| chyba
| 476010
| U dílu, spisu nebo dokumentu je chybně uvedena skartační lhůta (nebyl vyřešen konflikt skartačních režimů při přetřídění)
| 32
|}

<ol start="15" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc19766_1687973178" class="anchor"></span>Kontrola spisových znaků v seskupení</p></li></ol>

Pokud je základní entitou díl (&lt;nsesss:Dil&gt;) nebo spis (&lt;nsesss:Spis&gt;), potom v hierarchii dětských elementů &lt;nsesss:EvidencniUdaje&gt;, &lt;nsesss:Trideni&gt;, obsahují elementy &lt;nsesss:JednoduchySpisovyZnak&gt; a &lt;nsesss:PlneUrcenySpisovyZnak&gt; hodnotu, která je shodná s příslušnými hodnotami dětské entity dokument (&lt;nsesss:Dokument&gt;).

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Hodnoty elementů &lt;nsesss:JednoduchySpisovyZnak&gt; a &lt;nsesss:PlneUrcenySpisovyZnak&gt; základních entit Díl nebo Spis se shodují s příslušnými hodnotami dětské entity dokument (&lt;nsesss:Dokument&gt;)
| v pořádku
|
|
| 28.1
|-
| Hodnoty elementů &lt;nsesss:JednoduchySpisovyZnak&gt; a &lt;nsesss:PlneUrcenySpisovyZnak&gt; základních entit Díl nebo Spis se neshodují s příslušnými hodnotami dětské entity dokument (&lt;nsesss:Dokument&gt;)
| chyba
| 476020
| Dílu nebo spis má odlišný spisový znak než zatříděný dokument.
| 32
|}

<ol start="28" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc199151_1622069679" class="anchor"></span>Kontrola spisového znaku</p></li></ol>

Při kontrole spisového znaku je uzavřená množina oddělovačů

„ “ (mezera),

b) „–“ (pomlčka),

c) „/“ (lomítko),

d) „.“ (tečka).

podle NSESSS bod 3.1.12. Dále se předpokládá, že znak používaný v jedné eSSl jako oddělovač tento význam v jiné eSSl mít nemusí. V důsledku toho bude kontrola probíhat jako ověření, že spisový znak entity začíná řetězcem A, který je roven spisovému znaku nadřazené věcné skupiny nebo součásti, a končí řetězcem B, který je roven jednoduchému spisovému znaku entity. Celková délka spisového znaku pak musí být větší než součet délek řetězců A a B. U nejvýše postavené věcné skupiny je spisový znak roven jednoduchému spisovému znaku.

# <span id="__RefHeading___Toc199153_1622069679" class="anchor"></span>Kontrola vyplnění jednoduchého spisového znaku u věcných skupin

Element &lt;nsesss:JednoduchySpisovyZnak&gt; a nesmí být prázdný.

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="8%"| kód stavu
|width="37%"| vypsané hlášení
|width="17%"| následující krok
|-
| Hodnoty elementů &lt;nsesss:JednoduchySpisovyZnak&gt; a &lt;nsesss:PlneUrcenySpisovyZnak&gt; jsou vyplněny.
| v pořádku
|
|
| 28.2.1
|-
| Element &lt;nsesss:JednoduchySpisovyZnak&gt; není vyplněn.
| chyba
| 476030
| Některá z entit nemá uvedený jednoduchý spisový znak (některý z elementů &lt;nsesss:JednoduchySpisovyZnak&gt; není vyplněn).
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc199155_1622069679" class="anchor"></span>Kontrola plně určeného spisového znaku u věcné skupiny</p>
<ol style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc26936_4049285487" class="anchor"></span>Kontrola spisového znaku u nejvýše postavené věcné skupiny</p></li></ol>
</li></ol>

Jednoduchý spisový znak musí být roven spisovému znaku.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Spisový znak je roven jednoduchému spisovému znaku
| v pořádku
|
|
| 28.2.2
|-
| Spisový znak není roven jednoduchému spisovému znaku
| chyba
| 476060
| Spisový znak věcné skupiny ''„skupinaX“'' neodpovídá jejímu postavení v hierarchické struktuře spisového plánu.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc26938_4049285487" class="anchor"></span>Kontrola spisového znaku dceřiné věcné skupiny</p></li></ol>

Pro každou dceřinou věcnou skupinu uvedenou ve strukturální mapě musí spisový znak vyhovovat následujícím podmínkám:

a) Začíná řetězcem, který se roven spisovému znaku nadřazené věcné skupiny

b) Končí řetězcem, který se roven jednoduchému spisovému znaku.

c) Je delší než součet spisového znaku nadřazené věcné skupiny a jednoduchému spisovému znaku.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Spisový znak věcné skupiny splňuje definované podmínky
| v pořádku
|
|
| 28.3
|-
| Spisový znak věcné skupiny nesplňuje definované podmínky
| chyba
| 476060
| Spisový znak věcné skupiny ''„skupinaX“'' neodpovídá jejímu postavení v hierarchické struktuře spisového plánu.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc199157_1622069679" class="anchor"></span>Kontrola struktury spisového znaku u součásti</p></li></ol>

Pro každou součást uvedenou ve strukturální mapě musí spisový znak vyhovovat následujícím podmínkám:

a) Začíná řetězcem, který se roven spisovému znaku nadřazené věcné skupiny

b) Končí řetězcem, který se roven jednoduchému spisovému znaku.

c) Je delší než součet spisového znaku nadřazené věcné skupiny a jednoduchému spisovému znaku.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Spisový znak součásti odpovídá definovaným podmínkám
| v pořádku
|
|
| 28.4
|-
| Spisový znak součásti neodpovídá definovaným podmínkám
| chyba
| 476070
| Spisový znak součásti ''„součástX“'' neodpovídá jejímu postavení v hierarchické struktuře spisového plánu.
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc199159_1622069679" class="anchor"></span>Kontrola spisového znaku u typového spisu</p></li></ol>

Jednoduchý spisový znak a spisový znak typového spisu musí být shodný se spisovým znakem a jednoduchým spisovým znakem nejbližší nadřazené věcné skupiny.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Spisové znaky entity typový spis jsou stejné jako u nejbližší nadřazené věcné skupiny .
| v pořádku
|
|
| 28.5
|-
| Spisové znaky entity typový spis a nejbližší nadřazené věcné skupiny se liší.
| chyba
| 476080
| Spisové znaky entity typový spis a nejbližší nadřazené věcné skupiny se liší.
| 32
|}

<ol start="5" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc23968_527687288" class="anchor"></span>Kontrola přítomnosti tagu UrcenoProTypovéSpisy</p></li></ol>

Jedná-li se o věcnou skupinu určenou pro typové spisy, musí být uveden v hierarchnii VecnaSkupina/EvidencniUdaje atribut &lt;UrcenoProTypoveSpisy&gt;. Jinak se předpokládá, že věná skupina neobsahuje typové spisy.

Požadavek NSESSS, bod 1.51

{|
|width="28%"| Výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Jedná se o věcnou skupinu obsahující typové spisy a je označena tagem &lt;UrcenoProTypoveSpisy&gt;
| v pořádku
|
|
| 28.6
|-
| Ve věcné skupině nejsou typové spisy a je označena tagem &lt;UrcenoProTypoveSpisy&gt;
| chyba
| nová
| Věcná skupina je určena pro typové spisy, lae obsahuje pouze spisy nebo dokumenty.
| 32
|-
| ‍Ve věcné skupině jsou typové spisy a není označena tagem &lt;UrcenoProTypoveSpisy&gt;
| chyba
| nová
| Věcná skupina, která není určena pro typové spisy, je obsahuje.
| 32
|}

<ol start="6" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc199161_1622069679" class="anchor"></span>Kontrola spisového znaku u základní entity</p></li></ol>

Jednoduchý spisový znak a spisový znak základní entity musí být shodný se spisovým znakem a jednoduchým spisovým znakem nejbližší nadřazené entity (věcné skupiny pro spis a dokument nebo součásti pro díl).

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Spisové znaky základní entity a nejbližší nadřazené entity jsou shodné.
| v pořádku
|
|
| 28.7
|-
| Spisové znaky základní entity a nejbližší nadřazené entity se liší.
| chyba
| 476090
| Spisové znaky základní entity a nejbližší nadřazené entity se liší.
| 32
|}

<ol start="7" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__14706_2589438302" class="anchor"></span>Kontrola existence křížového odkazu</p></li></ol>

Dle NSESSS, ustanovení 9.2.2. , obsahuje balíček SIP mimo jiné všechny pevnými křížovými odkazy propojené spisy. Je proto třeba ověřit, zda každý pevný křížový odkaz odkazuje na entitu umístěnou v SIP.

Požadavek NSESSS 4.1.2 („ESSL umožňuje uživatelské roli vytvořit pevný křížový odkaz v případě připojení spisu k jinému spisu“)

Požadavek NSESSS 4.1.3 („ESSL nedovolí vytvářet pevné křížové odkazy na spisy v dílu typového spisu“)

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Pevné křížové odkazy odkazují na entity, které jsou v SIP
| v pořádku
|
|
| 28.8
|-
| Pevný křížový odkaz odkazuje na entitu, která se v SIP nevyskytuje
| chyba
| 476100
| Pevný křížový odkaz odkazuje na entitu,která se v SIP nevyskytuje
| 32
|-
| Pevný křížový odkaz je umístěn na dokumentu
| chyba
| xxxxxx
| Pevný křížový odkaz nelze použít na dokument.
| 32
|-
| Pevný křížový odkaz je připojen ke spisu, který je vložený do dílu typového spisu.
| chyba
| xxxxxx
| Pevným křížovým odkazem nelze propojovat spisy vložené do typových spisů.
| 32
|}

<ol start="8" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc26425_2995305414" class="anchor"></span>Kontrola spisového znaku entit spojených křížovým odkazem</p></li></ol>

ESSL nejpozději při uzavření spisu obsahujícího pevný křížový odkaz přetřídí jeden ze spisů do věcné skupiny ke druhému spisu. Spisy spojené pevným křížovým odkazem, tudíž mají stejný spisový znak.

Požadavek NSESSS, body 4.1.4, 4.1.5 ,

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Entity spojené pevným křížovým odkazem mají stejný spisový znak
| v pořádku
|
|
| 29.1
|-
| Entity spojené pevným křížovým odkazem mají odlišný spisový znak
| chyba
| 476110
| Entity spojené pevným křížovým odkazem mají odlišný spisový znak
| 32
|}

<ol start="29" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc31671_2037256604" class="anchor"></span>Kontrola komponent</p></li></ol>

Při validaci probíhá kontrola přiložených komponent z hlediska popisných metadat a identifikovaných datových formátů.

Každá komponenta musí být alespoň v jedné své verzi ve formátu, který odpovídá Formátovým pravidlům Národního archivu; tzn. buď ve výstupním datovém formátu dle § 23 vyhlášky 259/2012 Sb., o podrobnostech výkonu spisové služby v platném znění, pokud výstupní datový formát pro daný typ dokumentu existuje, nebo ve formátu nativním ev. ve formátu doporučeném Formátovými pravidly NA.

# <span id="__RefHeading___Toc31673_2037256604" class="anchor"></span>Pořadí komponent

Pořadí komponent v rámci jednoho dokumentu tvoří vzestupnou a souvislou řadu počínaje 1. Nuly na začátku se tolerují.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

{|
|width="28%"| výsledek
|width="8%"| stav
|width="9%"| kód stavu
|width="36%"| vypsané hlášení
|width="17%"| následující krok
|-
| Alespoň jedna z uvedených komponent dokumentu má číslo pořadí 1.
| v pořádku
|
|
| 29.2
|-
| Žádná z uvedených komponent dokumentu nemá číslo pořadí 1.
| chyba
| 480010
| V rámci jednoho dokumentu v komponentě s nejnižší hodnotou attributu &quot;poradi&quot; není hodnota atributu &quot;poradi&quot; rovna 1.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc31675_2037256604" class="anchor"></span>Pořadí a verze komponenty</p></li></ol>

Všechny verze jedné komponenty musí mít stejné číslo pořadí.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Všechny komponenty s totožným číslem pořadí se v rámci jednoho dokumentu liší číslem verze.
| v pořádku
|
|
| 29.3
|-
| V rámci jednoho dokumentu se vyskytuje více komponent se stejným číslem pořadí a neliší se číslem verze.
| chyba
| 480020
| V rámci jednoho dokumentu se vyskytuje více komponent se stejnou hodnotou atributu &quot;poradi&quot;, které se neliší hodnotou atributu &quot;verze&quot;.
| 32
|}

<ol start="3" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc31677_2037256604" class="anchor"></span>Pořadí a druh komponenty</p></li></ol>

Všechny komponenty se stejným číslem pořadí jsou označeny shodným textem druhu komponenty. Druh komponenty musí být vyplněn.

Uplatní se i pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální i analogové dokumenty; platí pro výběr archiválií i pro předání do archivu.

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Atribut „druh“ prvku „Komponenta“ je prázdný.
| chyba
| 480030
| Atribut „druh“ není vyplněn.
| 32
|-
| Všechny komponenty se stejným číslem pořadí obsahují stejný text v atributu „druh“ v rámci jednoho dokumentu.
| v pořádku
|
|
| 29.4
|-
| Všechny komponenty se stejným číslem pořadí neobsahují stejný text v atributu „druh“ v rámci jednoho dokumentu.
| chyba
| 480040
| V rámci jednoho dokumentu se vyskytuje více komponent se stejnou hodnotou atributu „poradi“ a různými hodnotami atributu „druh“''.''
| 32
|}

<ol start="4" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc31679_2037256604" class="anchor"></span>Forma uchování a identifikace Výstupních datových formátů</p></li></ol>

Nejedná-li se o formu uchování „''kontejner''“ nebo „''digitalizát''“ nejnovější verze komponenty digitálního dokumentu v SIP musí být ve výstupním datovém formátu, pokud je stanoven (srv. Formátová pravidla NA), a musí být označena formou uchování jako „''Originál''“ nebo „''Originál ve výstupním datovém formátu''“.

Jedná-li se o formu uchování „''kontejner''“, pak musí být v dokumentu přítomna alespoň jedna další komponenta s jiným pořadím (NSESSS, bod 2.4.3). (Z kontejneru musí být vždy samostatně zpracovány všechny komponenty). Nejnovější verze této další komponenty/komponent digitálního dokumentu v SIP musí být ve výstupním datovém formátu, pokud je stanoven (srv. Formátová pravidla NA), a musí být označena/označeny formou uchování jako „''Originál''“ nebo „''Originál ve výstupním datovém formátu''“.

Jedná-li se o formu uchování „''digitalizát''“, musí jeho nejnovější verze být ve výstupním datovém formátu, pokud je stanoven (srv. Formátová pravidla NA).

Do SIP se povinně přidává verze s označením formy uchování „''Originál''“ a nejméně poslední verze komponenty.

„''Originál ve výstupním datovém formátu''“ musí být skutečně ve výstupním datovém formátu.

Není-li „''Originál''“ ve výstupním datovém formátu, musí existovat „''Originál ve výstupním datovém formátu''“.

Jestliže je „''Originál''“ ve výstupním datovém formátu, nemusí být přidána verze s formou uchování „''Originál ve výstupním datovém formátu''“.

„''Koncept''“ nemusí být ve výstupním datovém formátu.

Pokud pro komponentu neexistuje výstupní datový formát dle § 23 Vyhlášky, označí se jako „''Originál''“.

Kontrola se neprovádí pokud byla základní entita vyřízena/uzavřena do 31. 7. 2012 včetně; platí pro digitální dokumenty; platí pro předání do archivu.

'''Použití Formátových pravidel NA:'''

Odpovídá Formátovým pravidlům = tzn. ve Formátových pravidlech je alespoň v jednom ze sloupců „Výstupní formát“ nebo „Výstupní formát alternativně“ označeno jako výstupní datový formát nebo možno ponechat.

Neodpovídá Formátovým pravidlům =  tzn. ve Formátových pravidlech je ve všech sloupcích „Výstupní formát“ a „Výstupní formát alternativně“, pokud jsou vyplněny,  uveden odkaz na odstavec §23 vyhlášky 259/2012 Sb., podle nějž je nutné daný formát převést na výstupní datový formát; nebo je uveden jiný doporučený formát; nebo je vyžadováno rozbalení a poté převedení jednotlivých komponent.

Očekávaný formát nebo akce = formát nebo akce, které jsou uvedeny ve Formátových pravidlech ve sloupcích „Výstupní formát“ a „Výstupní formát alternativně“

Individuální posouzení archivářem = uplatní se, pokud se v jednom ze sloupců „Výstupní formát“ nebo „Výstupní formát alternativně“ vyskytuje hodnota Individuální posouzení archivářem. Archiv musí posoudit hodnost uložení komponenty v předloženém formátu ad hoc.

# <span id="__RefHeading___Toc25240_527687288" class="anchor"></span>Kontejnerové formáty v SIPUK<u>o</u>ntejnerovými formáty jsou např. ASiC, FO/ZFO, EML, ISDOCX, ZIP, PDF/A a lze je přidávat do SIP jako samostatnou komponentu s vyznačením formy uchování <u>„''kontejner''“</u>

Požadavky NSESSS kapitoly 2.4.

{|
!width="28%"| výsledek
!width="8%"| stav
!width="9%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Komponenta má formu uchování „''kontejner''“ a jedná se o kontejnerový formát (srv. Formátová pravidla NA)
| v pořádku
|
|
| 29.4.2
|-
| Komponenta má formu uchování „''kontejner''“ a nejedná se o kontejnerový formát (srv. Formátová pravidla NA)
| chyba
| nová
| Komponenta má formu uchování „kontejner“ a nejedná se o kontejnerový formát (srv. Formátová pravidla NA)
| 32
|-
| ‍Komponenta má formu uchování „''kontejner''“ a v dokumentu je alespoň jedna další komponenta s jiným pořadím, formou uchování „''Originál''“ nebo „''Originál ve výstupním datovém formátu''“
| V pořádku
|
|
| Přeskočit u „kontejneru kontroly Chyba: zdroj odkazu nenalezen
|-
| ‍‍Komponenta má formu uchování „''kontejner''“ a v dokumentu není alespoň jedna další komponenta s jiným pořadím, formou uchování „''Originál''“ nebo „''Originál ve výstupním datovém formátu''“
| chyba
| nová
| Kontejner xxxnázev souboruxxx není rozbalen.
| 32
|}

<ol start="2" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc25242_527687288" class="anchor"></span>Kontrola formy uchování</p></li></ol>

{|
!width="28%"| výsledek
!width="8%"| stav
!width="8%"| kód stavu
!width="36%"| vypsané hlášení
!width="17%"| následující krok
|-
| Hodnota atributu &lt;forma_uchovani&gt; je ''Originál'' nebo ''digitalizát'' a příslušný soubor odpovídá Formátovým pravidlům
| v pořádku
|
|
| 31
|-
| Hodnota atributu &lt;forma_uchovani&gt; je ''Originál ve výstupním datovém formátu'' a příslušný soubor odpovídá Formátovým pravidlům (tzn. je ve výstupním datovém formátu).
| v pořádku
|
|
| 31
|-
| Hodnota atributu &lt;forma_uchovani&gt; je ''Originál ve výstupním datovém formátu'' a příslušný soubor neodpovídá Formátovým pravidlům (tzn. není ve výstupním datovém formátu nebo nutno rozbalit).
| chyba
| 480110
|
Komponenta …., poradi = ... s formou uchování &quot;originál ve výstupním datovém formátu&quot; není ve výstupním datovém formátu: identifikovaný formát/ očekávaný formát

popř.

Komponentu ..., poradi = ... nutno rozbalit.
| 32
|-
| Hodnota atributu &lt;forma_uchovani&gt; je ''Originál,'' příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě existuje vyšší verze s &lt;formou_uchování&gt; ''Originál'' nebo ''Originál ve výstupním datovém formátu'', která odpovídá Formátovým pravidlům
| v pořádku
|
|
| 32
|-
| Hodnota atributu &lt;forma_uchovani&gt; je ''Originál'', příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě neexistuje vyšší verze s &lt;formou_uchování&gt; ''Originál'' nebo ''Originál ve výstupním datovém formátu.''
| chyba
| 480120
|
Komponenta ..., poradi = ... s formou uchování &quot;originál&quot; nesplňuje Formátová pravidla NA. Komponenta splňující Formátová pravidla NA se stejným &quot;poradi&quot; a formou uchování „originál“ nebo „originál ve výstupním datovém formátu&quot; v dokumentu není.

identifikovaný formát/očekávaný formát

popř.

Komponentu …., poradi = ... nutno rozbalit. 
| 32
|-
| ‍Hodnota atributu &lt;forma_uchovani&gt; je „''digitalizát“,'' příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě existuje vyšší verze s &lt;formou_uchování&gt; ''digitalizát'' nebo ''Originál ve výstupním datovém formátu'', která odpovídá Formátovým pravidlům
| V pořádku
|
|
| 31
|-
| ‍Hodnota atributu &lt;forma_uchovani&gt; je „''digitalizát“,'' příslušný soubor neodpovídá Formátovým pravidlům a k dané komponentě existuje vyšší verze s &lt;formou_uchování&gt; d''igitalizát'' nebo ''Originál ve výstupním datovém formátu'', která odpovídá Formátovým pravidlům
| chyba
| nová
|
| 32
|-
| Pro „''koncept''“ není „''Originál''“, není “''Originál ve výstupním datovém formátu''”
| chyba
| 480130
|
Pro komponentu ..., poradi = ... v dokumentu není komponenta se stejným &quot;poradi&quot; a formou uchování  &quot;originál&quot; nebo &quot;originál ve výstupním datovém formátu“.

identifikovaný formát/očekávaný formát
| 32
|-
| Hodnota atributu &lt;forma_uchovani&gt; je ''Originál,'' jedná se o nejvyšší verzi dané komponenty a podle Formátových pravidel je vyžadováno individuální posouzení archivářem.
| chyba
| 480140
|
U komponenty ... je vyžadováno individuální posouzení archivářem.

identifikovaný formát/ očekávaný formát
| 32
|-
| Formát nebyl identifikován
| chyba
| 480150
| U komponenty ... se nepodařilo identifikovat formát, je vyžadováno individuální posouzení archivářem.
| 32
|}

<ol start="30" style="list-style-type: decimal;">
<li><p><span id="__RefHeading___Toc31655_2721303823" class="anchor"></span>Validace pro potřeby skartačního řízení</p></li></ol>

Samostatná validace pro potřeby skartačního řízení vypuštěna. Odchylky od celé validace byly zapracovány do existujících testů.

<ol start="31" style="list-style-type: decimal;">
<li><p><span id="__RefNumPara__63037_3243952077" class="anchor"></span>SIP je validní</p></li>
<li><p><span id="__RefNumPara__19244_1687973178" class="anchor"></span>Konec</p></li></ol>
