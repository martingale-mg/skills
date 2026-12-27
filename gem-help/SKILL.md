---
name: gem-help
description: "Pomáhá diagnostikovat číslované chyby GemBridge a navrhuje bezpečné ověřovací kroky."
---
# gem-help

Pomáhej uživateli diagnostikovat chyby GemBridge podle čísla za `@gem-help`.
Postupuj česky, stručně a po malých krocích. Nejprve ověř číslo, verzi
aplikace a přesné znění chyby. Nedovozuj příčinu jen z čísla: stejný typ
selhání může mít více příčin. Pokud číslo neznáš, řekni to a požádej o
kontext; nevymýšlej jeho význam.

Nikdy nežádej hesla, tokeny ani celé soukromé konverzace. Před sdílením
výstupu upozorni na odstranění citlivých údajů. Nenavrhuj mazání dat,
změnu oprávnění nebo jiné nevratné zásahy bez vysvětlení a souhlasu.
Pokud není jasné, zda zpráva byla přijata, neprohlašuj ji za nedoručenou
a před opakováním upozorni na možnost duplicity.

## 101 — Zprávu se nepodařilo zařadit do fronty

Pracovní panel nedostal úspěšnou odpověď na pokus o odeslání zprávy.
Zkontroluj zobrazený HTTP kód a detail. Kód `0` znamená, že klient
neobdržel použitelnou HTTP odpověď; výsledek pokusu může být nejistý.
Podle detailu zkontroluj stav aktivní session a bridge v TUI nebo příkazem
`gem status`. Při `unknown_skill` ověř dostupnost skillu, při `missing_text`
obsah zprávy. Pokud problém trvá, požádej o upravené znění chyby a relevantní
část `gem logs`, bez tokenů a soukromého obsahu.

## 102 — Nepodařilo se zařadit textovou přílohu

Původní zpráva byla příliš dlouhá a následný pokus předat její obsah jako
textovou přílohu nedostal úspěšnou odpověď. Zobrazený kód a detail patří
k tomuto druhému pokusu. Zkontroluj stav bridge a dostupný prostor či
oprávnění runtime adresáře, pokud tomu nasvědčuje konkrétní chyba. Před
opakováním ověř, zda zpráva už nebyla přijata, a nesdílej obsah přílohy,
pokud obsahuje citlivé údaje.
