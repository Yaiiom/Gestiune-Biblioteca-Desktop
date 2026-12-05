# Cazuri de utilizare — „Gestionarea unei biblioteci”

![Diagrama Use Case](../diagrams/use-case-biblioteca.png)

## 1. Actori
| Actor | Tip | Descriere |
|---|---|---|
| **Bibliotecar** | principal | lucrează zilnic cu aplicația: catalog, împrumuturi, cititori, rapoarte |
| **Administrator** | principal | moștenește toate cazurile Bibliotecarului + gestionează conturile de utilizator |
| **Cititor** | secundar | persoana care împrumută / returnează cartea; nu folosește direct aplicația |

## 2. Lista cazurilor de utilizare
| Cod | Caz de utilizare | Actori | Ecran din prototip |
|---|---|---|---|
| UC1 | Autentificare în sistem | Bibliotecar, Administrator | — |
| UC2 | Căutare și filtrare cărți | Bibliotecar | Ecranul 1 |
| UC3 | Înregistrare carte nouă | Bibliotecar | Ecranul 2 |
| UC4 | Editare / ștergere carte | Bibliotecar | Ecranul 1 („Editează”) |
| UC5 | Înregistrare împrumut | Bibliotecar, Cititor | Ecranul 3 |
| UC6 | Înregistrare retur | Bibliotecar, Cititor | Ecranul 3 |
| UC7 | Gestionare cititori | Bibliotecar | — |
| UC8 | Generare rapoarte | Bibliotecar | — |
| UC9 | Verificare cititor («include» din UC5) | — | Ecranul 3 |
| UC10 | Calcul penalitate («extend» pentru UC6) | — | Ecranul 3 |
| UC11 | Gestionare utilizatori | Administrator | — |

## 3. Scenariile principale

### UC2 — Căutare și filtrare cărți
- **Precondiție:** utilizatorul este autentificat.
- **Flux principal:**
  1. Bibliotecarul deschide „Catalog cărți”.
  2. Introduce un text în câmpul de căutare (titlu, autor sau ISBN).
  3. Opțional, alege filtre: Gen, Disponibilitate, An apariție.
  4. Sistemul afișează lista filtrată, cu statusul fiecărei cărți.
- **Flux alternativ:** nu există rezultate → se afișează mesajul „Nicio carte găsită”; butonul „Resetează” șterge filtrele.

### UC3 — Înregistrare carte nouă
- **Precondiție:** utilizatorul este autentificat.
- **Flux principal:**
  1. Bibliotecarul apasă „+ Carte nouă” → se deschide fereastra modală.
  2. Completează Titlu, Autor, ISBN, Gen, Număr exemplare (obligatorii) și celelalte câmpuri.
  3. Apasă „Salvează”.
  4. Sistemul validează datele, salvează cartea și exemplarele, închide fereastra și actualizează catalogul.
- **Fluxuri alternative:**
  - câmpuri obligatorii goale / ISBN invalid → câmpurile sunt evidențiate cu roșu, salvarea este blocată;
  - ISBN existent deja → sistemul propune adăugarea de exemplare la cartea existentă;
  - „Anulează” / „✕” → fereastra se închide fără salvare.
- **Postcondiție:** cartea apare în catalog cu statusul „Disponibilă”.

### UC5 — Înregistrare împrumut
- **Precondiție:** cititorul este înregistrat; există cel puțin un exemplar disponibil.
- **Flux principal:**
  1. Bibliotecarul deschide „Împrumut / Retur”, tabul „Împrumut”.
  2. Caută cititorul după numărul cardului sau nume.
  3. Sistemul **verifică cititorul** (UC9): cont activ, fără restanțe, mai puțin de 5 cărți împrumutate.
  4. Bibliotecarul caută cartea după cod / ISBN; sistemul selectează un exemplar disponibil.
  5. Sistemul propune data împrumutului (azi) și termenul de restituire (+14 zile).
  6. Bibliotecarul apasă „Înregistrează”.
  7. Sistemul salvează împrumutul și marchează exemplarul ca indisponibil.
- **Fluxuri alternative:** cititor cu restanțe sau limită atinsă → împrumutul este refuzat cu mesaj explicativ; niciun exemplar disponibil → se afișează „Indisponibilă”.

### UC6 — Înregistrare retur
- **Flux principal:**
  1. Bibliotecarul selectează cititorul; sistemul afișează împrumuturile active.
  2. Apasă „Returnează” la cartea adusă.
  3. Sistemul înregistrează data returului și marchează exemplarul ca disponibil.
- **Extensie (UC10 — Calcul penalitate):** dacă data returului depășește termenul, sistemul calculează penalitatea (1 leu × zile de întârziere) și o afișează înainte de confirmare.

### UC11 — Gestionare utilizatori
- **Actor:** Administrator.
- **Flux principal:** adăugarea, dezactivarea și schimbarea rolului conturilor de bibliotecar.
