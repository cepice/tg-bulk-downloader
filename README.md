# Telegram Media Downloader + Bulk (WebK)

Jeden userscript pro Telegram WebK (https://web.telegram.org/k/), který umí:

- stáhnout videa, fotky, GIFy a hlasovky i z chatů a skupin, kde správce zakázal ukládání,
- hromadně projet celou skupinu nebo fórum (všechna témata),
- stáhnout jen příspěvky, které si sám zaškrtneš.

## Instalace

1. Nainstaluj si správce userscriptů: [Tampermonkey](https://www.tampermonkey.net/) (nebo Violentmonkey).
2. Otevři `tg-bulk-downloader.user.js` a nainstaluj ho (v Tampermonkey: Dashboard → + → vlož obsah → Uložit).
3. Otevři https://web.telegram.org/k/ a přihlas se. Vlevo dole se objeví panel „Hromadné stahování“.

Proč správce userscriptů? Prohlížeč sám uživatelské skripty nespouští – Tampermonkey je jen prostředí, které je spouští. Nic dalšího instalovat netřeba.

## Poznámka

Obchází to omezení, které nastavil správce skupiny. Stahuj jen obsah, na který máš právo, s vědomím pravidel skupiny. Riziko pro účet je malé (skript běží v tvém prohlížeči, nepřihlašuje se jako bot), ale není nulové.

## Licence

GPL-3.0. Media downloader část je od Nestora Qina: https://github.com/Neet-Nestor/Telegram-Media-Downloader
