# Osobní stránka

Osobní stránka Patrika Říhy, studenta oboru IT Programování na SPŠE Ječná. Představuje mě, moje projekty a dovednosti. Respektuje nastavení zařízení uživatele (šířka okna, tmavý režim, vyšší kontrast, omezený pohyb, omezená průhlednost, vynucené barvy) a splňuje WCAG 2.2 na úrovni AA.

## Nasazená stránka

https://patrikrihaa.github.io/osobni-stranka/

## Struktura

- `index.html` – obsah stránky
- `css/style.css` – styly
- `img/` – obrázky
- `ACCESSIBILITY.md` – zpráva o přístupnosti

## Media rules

| Pravidlo | Větev | Co se mění a proč |
| --- | --- | --- |
| `min-width` (zlomy 40em, 60em, 80em) | `feature/sirka` | Rozvržení se od telefonu po široký monitor přeskupuje (projekty ve 2 a 3 sloupcích, navigace pod sebou a vedle sebe), aby se nikde nemuselo posouvat do strany. |
| `prefers-color-scheme: dark` | `feature/tmavy-rezim` | Stránka má tmavé barevné schéma a přizpůsobí i posuvníky, protože část lidí má tmavý režim zapnutý v systému a méně je tak oslňuje. |
| `prefers-contrast: more` | `feature/vyssi-kontrast` | Text je černobílý s kontrastem nad 7:1, okraje jsou silnější a odkazy podtržené, aby byl obsah čitelný i lidem se zhoršeným zrakem. |
| `prefers-reduced-motion: reduce` | `feature/omezeny-pohyb` | Vypíná plynulé rolování, animaci karet a přechody při najetí na odkaz, protože pohyb může způsobovat nevolnost a rozptylovat. |
| `prefers-reduced-transparency: reduce` | `feature/pruhlednost` | Poloprůhledné pozadí karet a rozostření nahrazuje plnou barvou, aby text nesplýval s pozadím. |
| `forced-colors: active` | `feature/vynucene-barvy` | Při vynucených barvách (vysoký kontrast ve Windows) se používají systémové barvy a okraje karet, tlačítek i fokus zůstávají viditelné, protože stíny a pozadí systém odstraní. |
| `prefers-contrast: more` a `prefers-color-scheme: dark` zároveň | `feature/vyssi-kontrast` | Tmavý režim s vyšším kontrastem je bílý text na černém s výraznými okraji, aby se obě nastavení nepřebíjela a stránka zůstala čitelná. |

## Spuštění

Stačí otevřít `index.html` v prohlížeči. Nasazení na GitHub Pages zajišťuje workflow `.github/workflows/pages.yml`.