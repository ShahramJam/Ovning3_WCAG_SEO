# Övning 3: Det digitala parkeringsgaraget (SmartParking AB)

Detta projekt är en uppgift i frontend-utveckling med fokus på **semantisk HTML5**, **sökmotoroptimering (SEO)** samt **tillgänglighet (WCAG & ARIA)**. Uppdraget gick ut på att städa upp och modernisera startkoden för *SmartParking AB:s* digitala live-karta så att sidan fungerar för alla användare, inklusive skärmläsare och tangentbordsnavigering.

## Filer i projektet

* **`övning3.html`** – Originalfilen ("fulkoden") med ostrukturerad HTML (`<div>`-soppa), saknade metadata, felaktig rubrikhierarki och bristande tillgänglighet.
* **`övning3Fixat.html`** – Den färdigstädade och tillgänglighetsanpassade versionen som uppfyller samtliga krav och når full pott i Lighthouse.
* **`övning3.css`** – Stilmall uppdaterad med godkänd färgkontrast, större klickytor och tydlig fokusindikering.

---

## Genomförda förbättringar

### 1. Semantisk HTML5 (`övning3Fixat.html`)
* Bytte ut anonyma `<div>`-element mot semantiska landmärken: `<header>`, `<nav>`, `<main>`, `<section>` och `<footer>`.
* Rensade bort onödig metadata/XML-kod från `<head>` och lade till `lang="sv"` på `<html>`-taggen.

### 2. Sökmotoroptimering (SEO)
* Lade till en unik och beskrivande `<title>` med nyckelordet *"Parkeringsgarage"* tidigt i titeln.
* Lade till `<meta name="description">` på cirka 150 tecken som sammanfattar sidans syfte.
* Korrigerade rubrikhierarkin till en logisk struktur från `<h1>` till `<h2>` utan att hoppa över rubriknivåer.

### 3. Tillgänglighet & Interaktivitet (WCAG & ARIA)
* **Tangentbordsnavigering:** Ersatte `<div>`-elementen för parkeringsrutorna med `<button type="button">` så att varje ruta går att nå naturligt med `Tab`-tangenten utan JavaScript.
* **ARIA-labels & ikoner:** Lade till beskrivande `aria-label` på varje parkeringsruta (t.ex. *"Parkeringsruta 1: Upptagen"*, *"Parkeringsruta 3: Ledig"*) och dolde bil-emojin för skärmläsare med `aria-hidden="true"`.
* **Visuell kontrast & fokus (`övning3.css`):**
  * Justerade textfärgen i informationspanelen (`.info-sidebar`) till ljus text (`#f8fafc`) mot mörk bakgrund för godkänd kontrast.
  * Ökade klickytan och avståndet mellan menylänkarna (`.menu-links a`).
  * Lade till en tydlig kontrasterande ram med `:focus-visible` för tangentbordsanvändare.

---

## Resultat: Lighthouse Audit (Desktop)

| Kategori | Före (`övning3.html`) | Efter (`övning3Fixat.html`) |
| :--- | :---: | :---: |
| **Performance** | 100 | **100** |
| **Accessibility** | 67 | **100** |
| **SEO** | 80 | **100** |

### Före (`övning3.html`)
![Lighthouse-resultat före åtgärder med 100 i Performance, 67 i Accessibility och 80 i SEO](./images/lighthouse-fore.jpg)

### Efter (`övning3Fixat.html`)
![Lighthouse-resultat efter åtgärder med 100 i Performance, 100 i Accessibility och 100 i SEO](./images/lighthouse-efter.jpg)
