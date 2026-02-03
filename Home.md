# Vítejte na wiki stránce Validátoru SIP Národního archivu

Verze 44.6 - pravidla dle NSESSS 2017 (SIP 3, zveřejněno v čá Věstníku MV 57/2017 )

Aktuální verze 04_02_09 - pravidla dle NSESSS 2024 (SIP 4, zveřejněno v čá Věstníku MV [85/2024](https://mv.gov.cz/clanek/vestnik-ministerstva-vnitra-vestnik-ministerstva-vnitra.aspx)

[Pravidla validace dle NSESSS 2024 (SIP 4) - verze 4.3.26.0108](https://github.com/NACR-CZ/Validator_SIP/blob/main/Validace_SIPv04_3_26_0108.pdf)




## Upozornění

Pro připomínkování validátoru jsou k dispozici [Issues](https://github.com/NACR-CZ/Validator_SIP/issues). K nahlášení akutních problémů validátoru nebo Národního archivního portálu slouží helpdesk [helpnda(at)nacr.cz](mailto:helpnda@nacr.cz)

Aktuální informace k Národnímu archivnímu portálu jsou dostupné z [NArP](https://portal.nacr.cz/cro/kategorie/informace-a-oznameni/)



### <span id="anchor"></span>Změny ve validátoru NA

<table>
<tbody>
<tr class="odd">
<td>45</td>
<td></td>
<td>Výchozí podoba nové verze určené pro validaci SIP podle NSeSSS verze
4</td>
</tr>
<tr class="odd">
<td>‍04_02_02</td>
<td>15. 9. 2023</td>
<td><p>Změna označování verze</p>
<p>Upraveny kontroly do Kontrola zda potomci elementu&lt;mets:mets&gt;,
kromě elementu &lt;nssess:jineudaje&gt; neobsahují atribut xmlns
včetně.</p></td>
</tr>
<tr class="even">
<td>‍04_02_03</td>
<td>22. 9. 2023</td>
<td>Přijaty starší změny. Doplněny nové úpravy do kapitoly 19.x
včetně</td>
</tr>
<tr class="even">
<td>‍04_02_09</td>
<td>15. 12. 2023</td>
<td>Dokončeny obsahové kontroly</td>
</tr>
<tr class="even">
<td>‍04_02_09</td>
<td>11. 04. 2025</td>
<td>Použití v produkci (validátor SIP, Národní archivní portál)</td>
</tr>
<tr class="even">
<td>‍04.2.250711 test</td>
<td>22. 08. 2025</td>
<td><p>Použití v testovací instanci validátoru - https://validatorsip.nacr.cz/test/)</p>
<p>Úpravy: </p>
<p>1. ošetřena interní chyba -1 při chybějícím schemalocation</p>
<p>2. ošetřeno chybné vyhodnocování neevidovaného dokumentu</p>

Provedené úpravy nemají dopad na pravidla validace.
</td>
</tr>

<tr class="even">
<td>‍04.2.251113</td>
<td>20. 11. 2025</td>
<td>
<p>Úpravy: </p>
<p>1. ošetřena interní chyba -1 při chybějícím schemalocation</p>
<p>2. ošetřeno chybné vyhodnocování neevidovaného dokumentu</p>
<p>3. odstraněno během provozu na testovací instanci - chybné hlášení nevyplnění ukládací jednotky (kód 471130)</p>

Provedené úpravy nemají dopad na pravidla validace.
</td>
</tr>

<tr class="even">
<td>‍04.3.26.0108</td>
<td>2. 2. 2026</td>
<td>
<p>Změna v pravidlech</p>
<p>V kontrolách 21 a 28.3. V souladu s NSESSS se u dílu typového spisu navíc počítá s možností zanoření součásti do součásti </p>
<p>Úpravy:</p>
<p>1. ošetřeno chybné vyhodnocování výstupních datových formátů při práci s kontejnerovými formáty</p>
<p>2. ošetřeno chybné vyhodnocování výstupních datových formátů u komponent bez přípony</p>
<p>3. ošetřeno chybné vyhodnocování uvedeného MIMETYPE (příp. neuvádění MIMETYPE v případech, kdy neexistuje).</p>
</td>
</tr>


</tbody>
</table>