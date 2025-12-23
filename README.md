# Portfolio IoT & Embedded

Prosta witryna portfolio zbudowana w Hugo do prezentacji projektów IoT i Embedded.

## Funkcje

- Ciemny motyw z możliwością przełączania na jasny
- Responsywny design (mobile & desktop)
- Prosty i elegancki wygląd
- Sekcja projektów z tagami
- Strona kontaktowa

## Wymagania

- Hugo (wersja 0.80.0 lub nowsza)

## Instalacja Hugo

### Linux/macOS
```bash
wget https://github.com/gohugoio/hugo/releases/download/v0.121.0/hugo_extended_0.121.0_Linux-64bit.tar.gz
tar -xzf hugo_extended_0.121.0_Linux-64bit.tar.gz
sudo mv hugo /usr/local/bin/
```

### Windows
Pobierz z: https://github.com/gohugoio/hugo/releases

## Uruchamianie

### Tryb developerski
```bash
hugo server -D
```

Strona będzie dostępna pod adresem: http://localhost:1313

### Build produkcyjny
```bash
hugo
```

Pliki wygenerują się w katalogu `public/`

## Dodawanie projektów

### Metoda 1: Automatycznie (z Hugo)
```bash
hugo new projects/nazwa-projektu.md
```

### Metoda 2: Ręcznie
Utwórz plik w `content/projects/nazwa-projektu.md` z nagłówkiem:

```markdown
---
title: "Tytuł Projektu"
date: 2025-01-01
tags: ["IoT", "Embedded", "Arduino"]
---

Treść projektu...
```

## Struktura katalogów

```
.
├── config.toml              # Konfiguracja strony
├── content/                 # Treść strony
│   ├── projects/           # Projekty
│   └── contact.md          # Kontakt
├── themes/
│   └── portfolio-dark/     # Motyw
│       ├── layouts/        # Szablony HTML
│       └── static/         # CSS i JS
└── archetypes/             # Szablony dla nowych treści
```

## Konfiguracja

Edytuj `config.toml` aby zmienić:
- Tytuł strony
- URL bazowy
- Informacje o autorze
- Menu nawigacji

## Personalizacja

### Kolory
Edytuj zmienne CSS w `themes/portfolio-dark/static/css/style.css`:
- `--bg-primary`: Tło główne
- `--accent`: Kolor akcentujący
- `--text-primary`: Kolor tekstu

### Treść
- **Strona główna**: `content/_index.md`
- **Projekty**: `content/projects/`
- **Kontakt**: `content/contact.md`
