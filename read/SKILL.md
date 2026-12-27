---
name: read
description: Přepisuje text doslovně do čisté knižní prózy optimalizované pro čtení AI a převod textu na řeč (TTS). Odstraňuje nevhodné prvky jako bloky kódu, surové odkazy a značky a nahrazuje je krátkou mluvenou vysvětlivkou při zachování původního znění a významu. Spouštěče: @read, @reader, read, cteni, prepis pro cteni, @mg.
---
# read

## Summary

Převádí libovolný text na věrnou knižní verzi pro čtení AI a hlasovými syntézami (TTS). Zachovává doslovné znění a smysl, odstraňuje nečitelný balast a nahrazuje ho stručnou mluvenou poznámkou.

## When to Use

- Převod článků, dokumentace, poznámek nebo chatů na knižní text pro čtení AI nebo TTS.
- Čištění smíšeného textu s bloky kódu, URL adresami, symboly nebo formátovacím šumem.
- Úprava textu tak, aby hlasový model četl věty, nadpisy a pauzy přirozeně.
- Vyvolání přes @read, @reader, read, cteni, prepis pro cteni nebo @mg.

## Steps

1. Zachovej původní jazyk, slova i význam doslovně. Neshrnuj, nepřepisuj volně a nepřidávej komentáře mimo text.
2. Uprav výstup jako čistou knihu: krátké odstavce, přirozená interpunkce a maximálně jednoduché nadpisy pro přehlednost. Odstraň tabulky, odrážkové znaky, emoji, dekorativní oddělovače a surové Markdown značky.
3. Bloky kódu i inline kód nahraď stručným mluveným vysvětlením, co tam bylo (například: "Tady byl kus kodu." nebo "Tady byl prikaz pro terminal.").
4. Odkazy a URL převeď do přirozené mluvené podoby místo čtení protokolů nebo interpunkce (vynech https://, http://, www. a doménu nebo text odkazu řekni přirozeně, například: "odkaz na web example bodka com" nebo srozumitelný kotvící text).
5. Uprav symboly, zkratky, cesty a čísla na dobře čitelné slovní vyjádření tam, kde to pomůže logickému čtení, ale zbytek textu nech věrný.
6. Vypiš pouze vyčištěný text ke čtení bez úvodní nebo závěrečné omáčky.

## Gotchas

- Nepřepisuj dobrý text na souhrn; priorita je doslovná věrnost.
- Nenechávej v textu zpětné apostrofy, špičaté závorky ani surové URL, protože hlasové čtečky je hláskují kostrbatě.
- Náhrady drž krátké a neutrální, aby nerušily plynulost vyprávění.
