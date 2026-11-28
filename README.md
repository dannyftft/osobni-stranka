# Osobní stránka

## Media rules

| Pravidlo | Co se mění | Proč |
| - | - | - |
| @media (min-width: ...)` | Přepíná navigaci do řádku a upravuje mřížku projektů na větších obrazovkách | Stránka funguje na mobilu i širokém displeji bez vodorovného posuvníku |
| @media (prefers-color-scheme: dark) | Mění proměnné na tmavé barvy | Respektuje systémové tmavé schéma uživatele|
| @media (prefers-contrast: more) | Zvyšuje kontrast čitelnost prvků | Zlepšuje přehlednost u uživatelů kteří potřebují vyšší kontrast |
| @media (prefers-reduced-motion: reduce) | Vypíná přechody a animace | Chrání uživatele kteří jsou citliví na pohyb na obrazovce |
| @media (prefers-reduced-transparency: reduce) | Ruší rozostření a používá plné barvy | Zvyšuje čitelnost textu kde by průhlednost zhoršila kontrast |
| @media (forced-colors: active) | Používá systémové barvy a výrazný fokus | Zachovává ovladatelnost i čitelnost v režimu vynucených barev |
| @media (prefers-color-scheme: dark) and (prefers-contrast: more) | Spojuje tmavé pozadí s maximálním kontrastem | Zajišťuje vysoký kontrast když je zapnutý tmavý režim |