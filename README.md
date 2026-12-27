# micro-invasion-legal

Public legal documents of the game Micro Invasion (`com.etcho.micro_invasion`), published with GitHub Pages at https://etcho.github.io/micro-invasion-legal/. Same structure as `mimica-legal`.

| Page | Source |
|---|---|
| https://etcho.github.io/micro-invasion-legal/privacy-policy/ | `privacy-policy/index.md` (English, prevails) |
| https://etcho.github.io/micro-invasion-legal/pt-BR/privacy-policy/ | `pt-BR/privacy-policy/index.md` |

The game opens these addresses from `POLITICA` and `POLITICA_PT` in `scripts/interface/inicio.gd` (link on the home screen): Portuguese opens pt-BR, every other language opens English. The Play Console uses the English address.

## Changing the policy

1. Edit the English page: update **Version** and **Effective date** and add a line to **Version history**.
2. Update the translation in the same commit, so a language never shows an outdated text as current.
3. If the game starts processing something new (ads, purchases, analytics, crash reports, an account, cloud saves, a permission), the policy and the Play Console "Data safety" form change before or together with the release that does it.
