---
name: gem-telegram
description: Pomůže vytvořit Telegram bot přes BotFather, bezpečně propojit Gembridge a ovládat sessions, příkazy a automatizace z Telegramu.
---
# gem-telegram

## Účel

Nastaví Telegram Bridge tak, aby Telegram ovládal pouze schválený chat a doručoval příkazy do místního Gembridge Hubu.

## Nastavení

1. Token z BotFatheru nikdy nevkládat do příkazového řádku ani do konverzace s AI.
2. Otevřít `@BotFather` a vytvořit nového botu:
   - `/newbot`
   - zadat unikátní uživatelské jméno končící na `bot`
   - uložit výstupní HTTP API token
3. Získat vlastní číselné `Chat ID` přes `@userinfobot`, existující Telegram klient/desktop nebo jiný ověřený bot.
4. Doporučený způsob nastavení je přes TUI. Hodnoty se ukládají do uživatelských
   dat, nikoli do kořene projektu:

   - Linux: `~/.local/share/gembridge/.env`
   - Windows: `%LOCALAPPDATA%\gembridge\.env`

   Spusť Hub a TUI:

```bash
gem hub start
gem tui
```

   V menu otevři `Telegram Bridge` (klávesa `6`), zadej token přes `t`, Chat ID
   přes `i` a spusť bridge klávesou `s`. Nevkládej token do příkazového řádku,
   chatu s AI ani do souboru v projektu.

5. Při ručním nastavení vytvoř `.env` právě v uživatelském umístění výše:

```dotenv
TELEGRAM_BOT_TOKEN=123456789:replace-with-real-token
TELEGRAM_CHAT_ID=123456789
GEM_HUB_PORT=8770
```

   Na Linuxu omez oprávnění:

```bash
chmod 600 "$HOME/.local/share/gembridge/.env"
```

6. Alternativně spusť bridge přímo; proces čte stejné uživatelské `.env`:

```bash
python3 telegram_bridge.py
```

## Telegram příkazy

- `/start` nebo `/help` — nápověda a ovládací panel
- `/state` — stav aktivní session
- `/last` — poslední bash blok
- `/b` — spustit poslední blok
- `/v` — poslat výstup zpět do AI
- `/i` — inicializovat session skillem `gem-init`
- `/sessions` — vypsat sessions
- `/loops` — vypsat automatizace
- `/new <zadání>` — vytvořit skrytou Chrome session
- `/use <session-id|current>` — přepnout aktivní session
- `/close <session-id>` — zavřít session
- `/run <příkaz>` — spustit příkaz v aktivní session
- `/cancel` — zrušit běžící úlohu
- obyčejná textová zpráva — poslat text do Gemini/Claude aktuální session

## Bezpečnost

- Telegram Bridge přijímá zprávy pouze z přesně nastaveného `TELEGRAM_CHAT_ID`.
- Token a lokální Hub token nesdílejte ani nevkládejte do konverzace AI.
- Bridge běží lokálně na `127.0.0.1`; Telegram komunikuje jen s tímto můstkem.
- Příkazy z Telegramu mají stejná oprávnění jako uživatel Gembridge; `/run` spouští shell příkaz a aplikace není sandbox.
- Po změně Chat ID nebo tokenu zastav a znovu spusť Telegram Bridge, aby načetl nové hodnoty.
- Bot obsluhuje pouze přesně nakonfigurované Chat ID. Do skupin ho nepřidávej, pokud vědomě nechceš zpřístupnit ovládání jejím členům.

## Kontrola

```bash
gem hub status
gem ctl status --json
python3 - <<'PY'
from pathlib import Path
p = Path.home() / '.local' / 'share' / 'gembridge' / '.env'
print('env_exists=', p.exists())
print('env_mode=', oct(p.stat().st_mode & 0o777) if p.exists() else '-')
PY
```

Ve Windows je `.env` v `%LOCALAPPDATA%\gembridge\.env`. Log Telegram Bridge se
zapisuje do uživatelského `.run/telegram.log`; PID je v `.run/telegram.pid`.
