# <span id="anchor-1"></span><span id="anchor-2"></span>Kontrola, zda je posuzovaný SIP adresář nebo ZIP

Kontroluje se, zda má posuzovaný SIP podobu adresáře nebo je zabalen
metodou ZIP.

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
<td>4</td>
</tr>
<tr class="odd">
<td>Posuzovaný SIP je ZIP</td>
<td>v pořádku</td>
<td></td>
<td></td>
<td><a href="#anchor-3">7</a></td>
</tr>
<tr class="even">
<td>Posuzovaný SIP má jinou podobu</td>
<td>chyba</td>
<td>400110</td>
<td>Předložený SIP nemá podobu adresáře nebo ZIP balíku.</td>
<td><a href="#anchor-4">75</a></td>
</tr>
</tbody>
</table>