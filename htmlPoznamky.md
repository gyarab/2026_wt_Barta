# Poznámky HTML

## 9.10.2026
- mimo značku **`<html>`** -> chyba
  - prohlížeč se však vždy snaží zobrazit
- nikdy se nepoužívá tabulátor -> 4 mezery
- **`<!DOCTYPE html>`** - *HTML 5*

### Značky:
- **`<head>`** - ikonka a název na záložce (headline)
- **`<meta charset="utf-8">`** - bez něj by mohly některé browsery vyhodit české znaky špatně
- **`<body>`** - hlavní obsah
- **`<p>`** - odstavec (paragraph)
- **`<h1>`** - nadpis 1. úrovně (headline)
- **`<a>`** - kotva (anchor) - odkaz

## 16.10.2026
- *html:5* - zkratka, která vygeneruje základní strukturu ve VS Code
- **`<strong>`** - text silně
- **Bootstrap** - z CDN
  - *CSS* do **`<head>`**
  - *JS* před konec **`</body>`**
  - https://getbootstrap.com/docs/6.0/getting-started/install/
- HTML elementy:
  - Řádkový (inline) - ten, který je v toku textu
    - **`<Span>`** - nevizuální (neviditelné - nemají vizuální reprezentaci)
  - Blokový (block) - dává pod sebe
    - **`<Div>`** - nevizuální
- **`<Div>`** - třída
---
- **`<ul>`** - odrážkový seznam
  - **`<li>`** - jednotlivé položky

## 23.10.2026
- **`<img>`** - obrázek
  - odkaz *src=""*
  - alternativní text (pokud nelze načíst) *alt=""* - musí tam být
  - Bootstrap - *class="img-fluid"* - obrázek se přizpůsobuje webu
---
- **`<div class="container-fluid bg-primary text-center p-5">`** - umístí do modrého boxu s odsazením

##  6.11.2026
- **`<ol>`** - číslovaný seznam

## 13.11.2026
- **`<main>`** **`<aside>`** **`<article>`** - stejné, jako **`<div>`**, ale sémantické (popisné)
  - používat se nemusí
---
- **`<div class="row">`** - snaží se nacpat vše do řádku (obaluje   všechny prvky)
  - Jednotlivé prvky mají **`<div class="col-X>`** - určuje počet zabraných míst ze řádku (12 míst je celý řádek)
  - Jednodušeji: **`<div class="row row-cols-X>`** - počet sloupců na řádek (obaluje všechny prvky)

## 20.11.2026
- **`<div class="order-X">`** - stanovuje pořadí
- **`<div class="sticky-top>`** - objekt se nalepí na vrch a je vždy při ruce

## 27.11.2026
```html
<form>
  <input type="">
```
- může být: text, number, hidden, date, ...
```html
  <select>
    <option>
```

## 4.12.2026

**Základní struktura:**
```html
<html>
  <head>

    <link ...>
  </head>
  <body>

    <script ...>
  </body>
</html>
```
## 11.12.2026

- **`async function()`** - probíhá na pozadí, paralelně k hlavnímu kódu


