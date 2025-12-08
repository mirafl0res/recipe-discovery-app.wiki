## Principer
1. Var och en äger en tydlig, avgränsad domän.  
2. Minimera samtidiga ändringar i samma filer.  
3. Sätt en enkel gemensam struktur direkt (mappar, filnamn, routing).  
4. Feature-branches + PR för allt.

---

## Rekommenderad uppdelning

### Philip: Sökflöde + resultat
**1. Sökfunktion (MVP)**
- Inputfält med stöd för flera ingredienser.
- Grundläggande filter (kan vara statiska först).
- Mockad API-funktion för sökning.
- State-hantering kring sökningen.

**2. Resultatvy ("cards")**
- Grid-lista av recept.
- Receptkort med bild, titel, tid, knapp för detaljer.
- Routing till receptsida.

**3. Routing-skelett**
- Sätt upp rutter: `/`, `/recipe/:id`, `/profile`.
- Skapa tomma sidor så Jennifer kan fylla dem.

**Output efter helgen:**
Sök → resultatkort → klick → landa på tom receptsida (fungerande flöde).

---

### Jennifer: Receptdetaljer + spara-funktioner + profil
**1. Receptsida**
- Visa titel, bild, beskrivning, ingredienser.
- Steg-för-steg med checkboxar.
- “Spara som favorit”-knapp.

**2. Favoriter (mockad först)**
- Skapa global store (Zustand/Context).
- Lägg till/ta bort favorit-ID:n.
- Favoriter ska kunna nås från flera ställen.

**3. Profilesida**
- Visa favoritlistan.
- Visa sparade filter (mock).
- Enkel inställningsvy.

**Output efter helgen:**
Receptsida som går att läsa och interagera med + favoritfunktion + profilvy.

---

## Fil- och mappstruktur
src/
components/
SearchBar/
RecipeCard/
pages/
SearchPage/
RecipePage/
ProfilePage/
store/
favorites.ts  ← Jennifer
api/
mockData.ts
App.tsx
router.tsx

---

## Checklista

### Philip
- [ ] Skapa global struktur + routing.
- [ ] Sökfält (multi-input).
- [ ] Mockad search-funktion.
- [ ] Resultatkort + grid.
- [ ] Navigering till receptsida.

### Jennifer
- [ ] Receptsida (level 1 layout).
- [ ] Läsa data från mockad API.
- [ ] Steg-för-steg-lista m. checkboxar.
- [ ] Favorites-store + `useFavorites()`.
- [ ] Profil: visa favoritlistan.

---

## Merge-strategi
1. En feature-branch per person.  
2. Små PR:er.  
3. ~~Mergas av den andra personen~~. Efter godkänd PR mergar man sin egen kod.
4. Undvik samtidiga ändringar i samma filer.