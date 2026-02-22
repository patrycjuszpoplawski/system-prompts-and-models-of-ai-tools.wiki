# Guideline

| **Attribute** | **Details** | 
| :--- | :--- |
| **Description** | Basic navigation guides and rules for Oracle in WatchtowerOS. | 
| **Version** | `4.2` | 
| **Last Updated** | 2026-02-22 | 
| **Status** | 🚧 **Active Development** (DO NOT FOLLOW UNTIL DONE) | 
| **Authors
***
** | Patryk Popławski (Architect), Aurora, The Rufus Home Architect (AI Admin) |

## 📚 Definicje Wstępne
Następujące definicje wyrażeń obowiązują w niniejszym dokumencie.
#### `Skill`
> _Skill_: jest to zstandaryzowany byt systemowy (jednostka kompetencyjna) w Watchtower, reprezentowany w filesystemie WatchtowerOS jako folder skonstruowany zgodnie z formatem *Watchtower Agent Skills*, zawierający instrukcje, skrypty i zasoby, które agent – jeżeli nadano mu do nich dostęp – może odkryć, zrozumieć i zintegrować ze swoją bazą wiedzy, czyniąc je swoją stałą umiejętnością operacyjną.

#### `Watchtower Agent Skills`
> _Watchtower Agent Skills_: jest to nazwa formatu określającego parametry strukturalne, syntaktyczne i semantyczne bytu systemowego w Watchtower, którym jest Skill. Stanowi on implementację otwartego formatu [Agent Skills](https://agentskills.io/), jednakże z dodatkowymi kryteriami i zasadami, które musi spełnić byt systemowy Watchtower, aby rozpoznawany i uznawany był za Skill.

#### `Agent Skills`
> _Agent Skills_: jest to nazwa otwartego standardu enkapsulacji kompetencji AI, w którym każda umiejętność stanowi autonomiczną i przenośną jednostkę w systemie plików. Sercem tego bytu jest plik `SKILL.md`, integrujący metadane YAML z instrukcjami Markdown.

# 📜 Watchtower Agent Skills



## Obowiązkowy format nazewnictwa Skilli

Każda nazwa Skilla musi podpadać pod schemat `gerund-object` i musi być sensownym komunikatem w języku angielskim, opartym na relacji syntaktycznej typu *action-target*. Każde odstępstwo od poniższej struktury skutkuje unieważnieniem Skilla.

| **Element Składni** | **Klasa Gramatyczna** | **Rola Semantyczna i Techniczna**  |
|:----------------- |   :----------------   | :------------------ |
| **Głowa (Head)** | `gerund` | Rzeczownik odczasownikowy stanowiący ontologiczną podstawę kompetencji. |
| **Łącznik** | `hyphen` | Dokładnie jeden myślnik (`-`) pełniący rolę separatora składniowego. |
| **Dopełnienie** | `direct object` | Rzeczownik stanowiący dopełnienie bliższe – bezpośredni desygnat czynności. |
| **Język** | `english` | Wyłącznie język angielski. Zakaz używania zapożyczeń i innych języków. |
| **Znaki** | `lower-case` | Wyłącznie małe litery łacińskie `a-z`. Zakaz cyfr i symboli. |

**Przykłady poprawne (✅):**
* `transcribing-audio` – Gerund jako głowa, audio jako dopełnienie.
* `processing-invoices` – Sensowna relacja czynności do obiektu.
* `managing-calendar` – Poprawna struktura syntaktyczna.

**Przykłady błędne (❌):**
* `przetwarzanie-faktur` – Użycie języka polskiego.
* `Processing-Invoices` – Użycie wielkich liter.
* `converting-PDF` – Użycie wielkich liter w akronimach.
* `searching-for-files` – Naruszenie rygoru binarnego (przyimek i 3 człony).
* `convert-pdf` – Błąd kategorii gramatycznej (imperative zamiast gerund).

***

### 🏛️ Skill Manifestation (Standard Strukturalny)

Manifestacja Skilla to proces przybrania fizycznej formy folderu o **Ostatecznej Topologii**. Wszystkie wymienione niżej elementy są obowiązkowe.

**Drzewo Struktury Obowiązkowej:**
```text
<gerund-object>/
├── SKILL.md          # Manifest kompetencji (Instrukcje + Metadane)
├── tools/            # Narzędzia wykonawcze (Executable Tools)
├── references/       # Baza wiedzy i dokumentacja techniczna
└── assets/           # Zasoby statyczne, szablony i pliki pomocnicze