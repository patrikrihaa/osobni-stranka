# Zpráva o přístupnosti

Zpráva o přístupnosti osobní stránky. U každého nálezu je hash commitu, který ho opravil.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| axe-core (porušení WCAG 2.2 A a AA) | 0 | 0 |
| WAVE (Errors a Contrast Errors) | DOPLNIT | DOPLNIT |
| Test klávesnicí | Fokus byl po skip linku na main bez viditelného rámečku | Tab prochází skip link, navigaci a e-mail, rámeček je vždy vidět |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Barva odkazů měla kontrast jen 2,9:1 a 3,7:1 místo 4,5:1 | Ruční výpočet kontrastu při zkoušce konfliktu barev | `7f6c116` | 1.4.3 |
| Alty obrázků projektů byly příliš obecné (Vzhled webu) a neříkaly, co je na snímku | Ruční kontrola alternativních textů | `HASH_ALT` | 1.1.1 |
| Po skip linku měl main `outline: none` bez náhrady, takže nebylo vidět, kde je fokus | Test klávesnicí a kontrola CSS | `HASH_FOCUS` | 2.4.7 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí a světlý text, kontrast textu nejméně 8,4:1, posuvníky se přizpůsobí. | Ano |
| prefers-contrast: more | Černý text na bílém, silnější okraje, podtržené odkazy, bez pozadí z obrázků nebo přechodů. | Ano |
| prefers-reduced-motion: reduce | Animace karet, přechody a plynulé rolování jsou vypnuté. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plnou barvu a rozostření pozadí je pryč. | Ano |
| forced-colors: active | Barvy ze systému (LinkText, CanvasText, Highlight), okraje karet i fokus jsou vidět. | Ano |
| prefers-contrast: more a prefers-color-scheme: dark zároveň | Bílý text na černém pozadí s výraznými okraji, kontrast 21:1. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

Stav je u každého kritéria jedno ze tří slov: Splněno (v posledním sloupci je, kde a jak),
Nevztahuje se (v posledním sloupci je, proč) nebo Nesplněno. Nesplněné kritérium není žádné.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny čtyři obrázky mají výstižný alt popisující, co je na nich. Dekorativní obrázek na stránce není. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádné živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video. |
| 1.3.1 | Info and Relationships | A | Splněno | Struktura je v HTML: header, nav, main, section, article, address, footer, nadpisy h1 až h3 a tabulka s caption a th scope. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí ve zdrojovém kódu odpovídá pořadí na obrazovce, mřížka CSS jen mění počet sloupců. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Texty neodkazují na tvar, polohu ani barvu prvků. |
| 1.3.4 | Orientation | AA | Splněno | Stránka nezamyká orientaci a funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádné formulářové pole. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené, takže se nepoznávají jen podle barvy. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text má kontrast 10,8:1 až 7,0:1 ve světlém a nejméně 8,4:1 v tmavém schématu, axe-core nenašel chybu v žádném z nich. |
| 1.4.4 | Resize Text | AA | Splněno | Písmo i mezery jsou v rem. Při přiblížení na 200 % se nic neztrácí. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text stránky je text. Obrázky jsou snímky obrazovky projektů, jejich text je jen ukázka. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 px i při přiblížení na 400 % není vodorovný posuvník. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet a tlačítek mají kontrast alespoň 4,0:1 a rámeček fokusu 7:1. |
| 1.4.12 | Text Spacing | AA | Splněno | Po přepsání line-height na 1,5, letter-spacing na 0,12em a word-spacing na 0,16em nic nezmizí ani se nepřekrývá. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce není žádný obsah zobrazený při najetí nebo zaostření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jdou ovládat klávesami Tab a Enter. Jiné ovládací prvky na stránce nejsou. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus lze vždy opustit, Tab stránkou prochází dokola a nikde neuvízne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá žádné jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediný pohyb je 0,6 s dlouhé zobrazení karet, které se při omezení animací vypíná. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce nic neblikává. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link na začátku stránky vede na main a přesouvá do něj fokus. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má titulek Patrik Říha – osobní stránka. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá vizuálnímu: skip link, navigace, e-mail. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy mají srozumitelný text i mimo kontext (O mně, Projekty, Dovednosti, Kontakt, e-mailová adresa). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Stránka je jediná, navigace vede jen po kotvách uvnitř ní. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky popisují obsah sekcí. |
| 2.4.7 | Focus Visible | AA | Splněno | Každý prvek se zaostřením má outline 0,1875rem přes :focus-visible. Žádné outline: none bez náhrady. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá pevně ukotvený prvek, takže fokus nic nezakrývá. Skip link se zobrazí nad obsahem. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nepoužívá žádná gesta, jen běžné kliknutí. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy jsou nativní, akce se spouští až po uvolnění tlačítka. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů je totožný s jejich názvem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka se neovládá pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádné přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají min-height 2,75rem. E-mail je odkaz uvnitř textu, na který se výjimka vztahuje. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Element html má lang="cs". |
| 3.1.2 | Language of Parts | AA | Splněno | Text je celý česky, jen názvy technologií a projektů (Java Swing) jsou vlastní názvy. |
| 3.2.1 | On Focus | A | Splněno | Zaostření žádného prvku nespouští změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné vstupy. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Stránka má jedinou navigaci, která je vždy na stejném místě. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky mají stejné pojmenování, stránka je jediná. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka je jediná a nemá mechanismus nápovědy. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce nejsou žádné formuláře. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné formuláře. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce nejsou žádné formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Na stránce nejsou žádné formuláře ani právní nebo finanční data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nevyžaduje opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používám jen nativní prvky (odkazy). Navigace má aria-label a sekce aria-labelledby. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se nic nemění samo, žádné stavové zprávy nejsou. |