# Phonetic Transliterator (TR ⇄ Greek)

A zero-dependency desktop application that performs rule-based bidirectional phonetic transliteration between the Turkish and Greek alphabets.

## Features

- **Bidirectional & Real-Time Conversion:** Converts text instantaneously between Turkish and Greek (`tr_to_el` and `el_to_tr`) on keyboard input (`<KeyRelease>`).
- **Contextual Phonetic Rules:**
  - Priority mapping for compound consonant and vowel clusters (`nd` → `νντ`, `nt` → `νθ`, `b` → `μπ`, `d` → `ντ`, `c` → `τζ`, `ç` → `τσ`, `u` → `ου`).
  - Diphthong and semivowel differentiation (`va` → `υα`, `ev/ef` → `ευ`, `av/af` → `αυ`, vowel-adjacent `ι` ↔ `y`).
  - Contextual resolution of `γ` into `g` or `ğ` based on surrounding vowels.
  - Automatic conversion of word-final standard sigma (`σ`) to final sigma (`ς`).
- **Direction Swap & Clipboard Integration:** Reverses the active transliteration direction with one click—transferring the current output into the input field—and copies the result to the system clipboard.
- **Dark Mode Interface:** High-contrast, resizable `tkinter` desktop window.

## Requirements

- Python 3.x
- Python Standard Library (`re`, `tkinter` — no external package installation required)

> **Note:** On some Linux distributions, `tkinter` is distributed as a separate system package (`sudo apt install python3-tk`). It is included by default in standard Windows and macOS Python installations.

## Installation & Running

1. Clone the repository to your local machine or save the source file (`phonetic.py`):

```bash
git clone https://github.com/serkenk/phonetic-transliteration-tr-gr.git
```

2. Run the application:

```bash
python phonetic.py
```

## Usage

1. Verify the active transliteration direction on the top bar (**Türkçe → Grek Alfabesi** or **Grek Alfabesi → Türkçe**).
2. Type or paste text into the **GİRDİ** (Input) field; the transliterated output appears immediately in the **SONUÇ** (Output) field.
3. Click **⇄ Değiştir** (Swap) to reverse the direction and move the current output into the input field.
4. Click **Metni Kopyala** (Copy Text) to copy the generated text to your clipboard.

## Architecture

| Component                | Type     | Responsibility                                                                                                                               |
| :----------------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| `tr_to_greek(text: str)` | Function | Converts Turkish text into its phonetic Greek representation using regular expressions (`re.sub`) and character mapping tables.              |
| `greek_to_tr(text: str)` | Function | Reverses Greek compound sounds, contextual `γ`/`ι` rules, and single characters back into Turkish text.                                      |
| `TransliterationApp`     | Class    | Manages the `tkinter` UI components, keyboard/button event listeners (`on_text_change`, `swap_modes`, `copy_output`), and application state. |

## Phonetic Mapping Rules

| Turkish                    | Greek              | Processing Priority & Phonetic Logic                                                                                          |
| :------------------------- | :----------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| `nd` / `nt`                | `νντ` / `νθ`       | Processed before single characters to prevent collision with the `d` (`ντ`) mapping.                                          |
| `va` / `ev, ef` / `av, af` | `υα` / `ευ` / `αυ` | Prioritized under diphthong and phonetic similarity rules.                                                                    |
| `y`                        | `ι`                | Mapped to semivowel `ι` to avoid confusion with `g` (`γ`); restored to `y` during reverse conversion when adjacent to vowels. |
| `b` / `d`                  | `μπ` / `ντ`        | Voiced plosive equivalents in Modern Greek phonetics.                                                                         |
| `c` / `ç`                  | `τζ` / `τσ`        | Affricate sound mappings.                                                                                                     |
| `g` / `ğ`                  | `γ`                | Resolved as `g` before front/rounded vowels (`υ, ε, ι, ω`) and as `ğ` between `α`/`η` during reverse conversion.              |
| `u` / `ü`                  | `ου` / `υ`         | Rounded vowel distinction.                                                                                                    |
| `s` / `ş`                  | `σ` / `ς`          | Word-final standard `σ` is automatically converted to final sigma (`ς`).                                                      |
| `ı` / `i`                  | `η` / `ι`          | Unrounded close vowel distinction.                                                                                            |
| `o` / `ö`                  | `ο` / `ω`          | Mid vowel distinction.                                                                                                        |

## Limitations

- Conversion rules are based on phonetic approximation in Modern Greek pronunciation and do not generate historical Ancient Greek orthography or diacritics (tonos/spiritus).
- In round-trip conversions (`TR → Greek → TR`), Turkish characters mapped to the same Greek letter (such as `j` and `z` → `ζ`, or `v` and `va` contexts) may resolve differently depending on surrounding context.
