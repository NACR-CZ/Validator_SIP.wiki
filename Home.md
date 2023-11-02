# Vítejte na wiki stránce Validátoru SIP NAČR!
## Pravidla pro validaci SIP dle NSESSS
Aktuální verze: 46
[Přehled kontrol včetně posledních změn](https://github.com/NACR-CZ/Validator_SIP/files/13241949/Validace_SIP_II_V44_6_2.pdf)

[ Národní standard pro elektronické systémy spisové služby](https://www.mvcr.cz/clanek/narodni-standard-pro-elektronicke-systemy-spisove-sluzby.aspx)

[INFORMAČNÍ LIST pro otázky elektronické spisové služby a dokumentů v digitální podobě](https://www.nacr.cz/verejnost/2-predarchivni-pece/verejnopravni-puvodci/informacni-list)

''Pravidla pro validaci SIP, verze 45'''__NOTOC__
== '''Obsah''' ==

[[#RefHeadingToc33973584926172|Přehled změn]]

'''1 [[#RefHeadingToc497911687973178|Kontrola, zda je došlý soubor typu xml]]

'''2 [[#RefHeadingToc119061604854354|Kontrola, zda je došlý soubor typu zip]]

:2.1 [[#RefHeadingToc65012978758429|Kontrola, zda zip obsahuje xml]]

'''3 [[#RefHeadingToc143112978758429|Zjištění verze NSeSSS dle XML]]

'''4 [[#RefHeadingToc415124134516571|vyřazena]]

'''5 [[#RefHeadingToc11563673925625|Kontrola, zda je při verzi 3 došlý soubor typu zip]]

:5.1 [[#RefHeadingToc497931687973178|Rozbalení zip a kontrola jeho struktury]]

'''6 [[#RefHeadingToc143152978758429|Načtení XML]]

'''7 [[#RefHeadingToc68421439631637|Kontrola, zda není použit BOM (Byte Order Mark)]]

'''8 [[#RefHeadingToc143172978758429|Kontrola, zda je deklarováno kódování (znaková sada) xml dokumentu v UTF-8]]

'''9 [[#RefHeadingToc143192978758429|Kontrola, zda XML obsahuje právě jeden kořenový element <mets:mets>]]

'''10 [[#RefHeadingToc143212978758429|Element <mets:mets> kontroly přítomnosti atributů a jejich hodnot]]

:10.1 [[#RefHeadingToc143232978758429|Kontrola atributu xsi:schemaLocation]]

:10.2 [[#RefHeadingToc143252978758429|Kontrola atributu xmlns:nsesss]]

:10.3 [[#RefHeadingToc143272978758429|Kontrola atributu xmlns:mets]]

:10.4 [[#RefHeadingToc143292978758429|Kontrola atributu xmlns:xsi]]

:10.5 [[#RefHeadingToc186892978758429|Kontrola atributu xmlns:tns]]