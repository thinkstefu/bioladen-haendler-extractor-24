# bioladen*/Weiling Händler-Extractor — v3.8.0

**Fixes**
- **50 km** wird **erzwingend** gesetzt **und verifiziert** (Select, Hidden-Input + Events).
- **Alle Typen an**: Bioläden **+** Marktstände **+** Lieferservice.
- **Parsing**: korrekte Spalten `name, strasse, plz, ort, telefon, email, webseite, quelle_plz, kategorie`.
  - Ort wird sauber aus dem Text extrahiert (ohne "Telefon", "Sa. von", etc.).
  - Straße wird von Namen getrennt, wenn beides in einer Zeile steht.
  - Modal-Parsing bevorzugt, Card-Fallback nur ergänzend.
- **Merge-Logik** überschreibt **nicht** mit leeren/null Werten.
- Leichtere Scrolling-Strategie → schneller.
