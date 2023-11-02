# Vítejte na wiki stránce Validátoru SIP NAČR!
## Pravidla pro validaci SIP, verze 56

1 Kontrola, zda je došlý soubor typu xml

Kontroluje se, zda je došlý soubor typu xml. Zároveň se kontroluje, zda přípona souboru odpovídá formátu.

výsledek                    stav     kód stavu    vypsané hlášení                                                 následující krok
Došlý soubor je typu xml.   chyba     300010      Struktura SIP neodpovídá NSeSSS v. 3, příloha 3, kapitola 11              3

Došlý soubor není typu xml. v pořádku                                                                                       2
Došlý soubor je typu xml, ale nemá správnou příponu.chyba 300010 Struktura SIP neodpovídá NSeSSS v. 3, příloha 3, kapitola 11 30
