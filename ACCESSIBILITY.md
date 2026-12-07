# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100/100 | 100/100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors, 0 Alerts | 0 Errors, 0 Contrast Errors, 0 Alerts |
| Test klávesnicí | Skip link funguje, fokus je vidět, Tab a Shift+Tab fungují bez problému. | Znovu ověřeno po opravách: skip link, viditelný fokus i pohyb mezi odkazy fungují. |
## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| U  obrázků bylo napsané „Screenshot“, když to doopravdy je ai slop fotka | Kontrola obrázků a HTML. `c19efde` – srozumitelné popisy ilustrací. | 1.1.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka se přepnula do tmavého režimu. | Ano |
| prefers-contrast: more | Změnily se barvy, zesílily rámečky a zmizel přechod v hlavičce. | Ano |
| prefers-reduced-motion: reduce | Vypnuly se animace, přechody a plynulé posouvání. | Ano |
| prefers-reduced-transparency: reduce | Karty mají neprůhledné pozadí. | Ano |
| forced-colors: active | Použijí se systémové barvy. Rámečky karet, navigace a tabulky i zvýraznění odkazu | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky mají alternativní texty. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje video. |
| 1.3.1 | Info and Relationships | A | Splněno | Stránka používá sémantické HTML a nadpisy. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Obsah má logické pořadí, které zůstává zachované při čtení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Navigace používá názvy sekcí. |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulář. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené a informace nejsou rozlišené pouze barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | WAVE nehlásí žádné chyby kontrastu textu ve světlém ani tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Při zvětšení stránky na 200 % zůstal všechen text dostupný a ovládání fungovalo. |
| 1.4.5 | Images of Text | AA | Splněno | Nápisy jsou ozdobnou součástí ilustrací. Názvy a popisy projektů jsou dostupné jako běžný text v HTML. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce okna 320 px je všechen obsah v pořádku bez překrývání posouvání stránky. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Zvýraznění fokusu má proti okolnímu pozadí kontrast vyšší než 3 : 1 ve světlém i tmavém režimu. |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvětšení rozestupů textu podle požadovaných hodnot se obsah nepřekrýval, neořízl a ovládání fungovalo. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Nezobrazují. Skip link se zobrazí jako samotný zaostřený prvek.

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy lze ovládat pomocí Tab, Shift+Tab a Enter. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení stránky klávesnicí nikde neuvíznu. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá vlastní klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Animace karet trvá 300 ms. Stránka nemá dlouhotrvající pohyb ani automaticky aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Odkaz „Přejít na obsah“ přesune fokus na hlavní obsah stránky. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má titulek „Tom Pavelek – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Fokus postupuje v pořadí HTML: skip link, navigace a kontaktní odkaz. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Kontaktní odkaz obsahuje e-mailovou adresu. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web tvoří jediná stránka, nejde o sadu více stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy pojmenovávají jednotlivé sekce a projekty. |
| 2.4.7 | Focus Visible | AA | Splněno | Při procházení klávesou Tab je vybraný odkaz viditelně zvýrazněný. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Při procházení klávesnicí zůstávají vybrané odkazy viditelné. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy používají běžné chování prohlížeče. |
| 2.5.3 | Label in Name | A | Splněno | Názvy odkazů odpovídají jejich textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka se neovládá pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce se nic neovládá přetahováním. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy navigace a skip link mají alespoň 24 × 24 CSS pixelů. E-mailový odkaz je součástí textu a vztahuje se na něj výjimka pro odkazy v řádku textu. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | V HTML je nastavený český jazyk pomocí lang="cs". |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Text je česky. |
| 3.2.1 | On Focus | A | Splněno | Zaostření odkazu samo nespustí navigaci ani neotevře nové okno. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá vstupní pole ani ovládání, které mění nastavení. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří jediná stránka. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | prvky se neopakují. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | kontaktní údaje se neopakují |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formuláře ani zadávání údajů. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá vstupní pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka nezpracovává uživatelské vstupy. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nedělá nic s údaji. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Uživatel na stránce nezadává žádné údaje. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Stránka nemá složité ovládací prvky. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje zprávy. |
