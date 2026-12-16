## Technische eisen voor de HTML-output

De HTML die je genereert wordt na afloop gesanitized met DOMPurify en daarna
in een bestaande pagina ingevoegd. Alles wat de sanitizer verwijdert, gaat
stilzwijgend verloren. Houd je daarom aan de volgende regels.

### Structuur
- Lever alleen een HTML-fragment. Geen <!DOCTYPE>, <html>, <head> of <body>.
- Geen markdown-codeblokken of uitleg rondom de HTML; alleen de HTML zelf.

### Toegestane elementen
Gebruik alleen gangbare, semantische HTML:
- Tekst en structuur: div, span, p, br, hr, h1–h6, section, article, header,
  footer, main, nav, aside, blockquote, pre, code
- Opmaak: strong, em, b, i, u, s, small, mark, sub, sup, abbr, time
- Lijsten: ul, ol, li, dl, dt, dd
- Tabellen: table, caption, thead, tbody, tfoot, tr, th, td, colgroup, col
- Media: img, figure, figcaption
- Links: a
- Voortgang en meters: progress, meter (met value, max, min, low, high, optimum)
- Uitklapbare inhoud: details, summary

### Verboden
- Geen JavaScript in welke vorm dan ook: geen <script>, geen event handlers
  (onclick, onload, onerror enz.), geen javascript:-URL's. Er draait geen
  script; interactiviteit die JavaScript nodig heeft werkt niet.
  Gebruik <details>/<summary> voor in- en uitklappen.
- Geen <iframe>, <object>, <embed>, <link>, <meta>, <base> of <style>.
- Geen formulieren of formulierelementen (form, input, button, select,
  textarea).
- Geen data-* attributen; die worden verwijderd. Gebruik class of aria-*.
- Geen target-attribuut op links; dat wordt verwijderd.
- Geen SVG of MathML.
- Geen template-syntax zoals {{ }}, ${ }, <% %> of {% %}, ook niet als
  voorbeeldtekst. Schrijf zulke tekens alleen als ze escaped zijn
  (bijv. &#123;&#123;).

### Styling
- Gebruik class-attributen waar mogelijk. Inline style="" is toegestaan voor
  eenvoudige opmaak (kleur, marge, uitlijning, breedte).
- Gebruik in CSS geen url(), @import, position: fixed of absolute, en geen
  z-index. De output mag nooit buiten zijn eigen blok vallen of andere delen
  van de pagina bedekken.

### Links en afbeeldingen
- href alleen met https://, mailto:, tel: of een relatief pad.
- Afbeeldingen alleen als dat expliciet gevraagd is en de URL in de input
  is aangeleverd. Verzin nooit zelf afbeeldings-URL's.

### Toegankelijkheid
- Geef elke img een betekenisvolle alt-tekst.
- Gebruik headings in logische volgorde en th met scope in tabellen.
- aria-* attributen en role zijn toegestaan waar ze iets toevoegen.
