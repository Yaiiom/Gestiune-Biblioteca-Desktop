# 📚 Gestiune-Biblioteca-Desktop

Aplicație desktop **„Gestionarea unei biblioteci”** (BiblioDesk), destinată evidenței fondului de carte și a împrumuturilor.
Repository-ul conține proiectarea interfeței grafice (prototip Figma), modelarea UML a cazurilor de utilizare și documentația tehnică a arhitecturii.

| | |
|---|---|
| **Disciplina** | Planificarea aplicațiilor desktop |
| **Profesor** | Nebunelea Diana |
| **Elev** | Uzun Dumitru, grupa P-2521 |
| **Instituția** | CEITI |
| **Prototip Figma** | 🔗 [Deschide prototipul interactiv](https://www.figma.com/proto/RroumYafrLMaBbYgBJD0vi/Gestionarea-unei-biblioteci-%E2%80%94-Uzun-Dumitru?node-id=1-2&starting-point-node-id=1%3A2) |

---

## Cuprins
1. [Descrierea proiectului](#1-descrierea-proiectului)
2. [Funcționalități](#2-funcționalități)
3. [Prototipul interfeței grafice](#3-prototipul-interfeței-grafice)
4. [Diagrama UML a cazurilor de utilizare](#4-diagrama-uml-a-cazurilor-de-utilizare)
5. [Arhitectura modulară](#5-arhitectura-modulară)
6. [Structura repository-ului](#6-structura-repository-ului)
7. [Tehnologii propuse](#7-tehnologii-propuse)
8. [Fluxul de lucru Git](#8-fluxul-de-lucru-git)

---

## 1. Descrierea proiectului
BiblioDesk este o aplicație desktop folosită de personalul bibliotecii pentru:
- ținerea evidenței cărților și a exemplarelor existente în fond;
- căutarea rapidă a cărților după titlu, autor, ISBN și filtrarea după gen, disponibilitate sau an;
- înregistrarea împrumuturilor și a returnărilor, cu urmărirea termenelor și a restanțelor.

## 2. Funcționalități
- 🔍 **Catalog cărți** — listă tabelară cu căutare, filtre și paginare;
- ➕ **Înregistrare carte nouă** — fereastră modală cu validarea câmpurilor obligatorii;
- 🔄 **Împrumut / Retur** — selectarea cititorului și a exemplarului, calculul termenului (14 zile) și afișarea împrumuturilor active;
- 👤 **Gestionare cititori** și 📊 **rapoarte** (restanțe, cele mai solicitate cărți);
- 🔐 **Autentificare** cu roluri: *Bibliotecar* și *Administrator*.

## 3. Prototipul interfeței grafice
Prototipul interactiv a fost realizat în **Figma** (modul *Prototype*) și conține 3 ecrane legate între ele:

| Ecran | Descriere |
|---|---|
| **1. Catalogul principal** | tabelul cărților, zona de căutare și filtrare, butoanele „+ Carte nouă” și „Împrumut / Retur” |
| **2. Înregistrare carte nouă** | fereastră modală peste catalog (Titlu, Autor, ISBN, Editura, An, Gen, Nr. exemplare, Locație) |
| **3. Împrumut / Retur** | formular în 3 pași (cititor → carte → perioadă) și lista împrumuturilor active ale cititorului |

**Navigarea în prototip:**
```
Catalog ──[+ Carte nouă]──────────▶ Modal carte nouă ──[Salvează / Anulează / ✕]──▶ Catalog
Catalog ──[Împrumut / Retur]──────▶ Împrumut / Retur ──[Înapoi la catalog]────────▶ Catalog
```

🔗 Link prototip: **https://www.figma.com/proto/RroumYafrLMaBbYgBJD0vi/Gestionarea-unei-biblioteci-%E2%80%94-Uzun-Dumitru?node-id=1-2&starting-point-node-id=1%3A2**
📄 Export: [`prototype/prototip-figma.pdf`](prototype/prototip-figma.pdf)

![Catalogul principal](prototype/01-catalog-carti.png)
![Înregistrare carte nouă](prototype/02-modal-carte-noua.png)
![Împrumut / Retur](prototype/03-imprumut-retur.png)

## 4. Diagrama UML a cazurilor de utilizare
![Diagrama Use Case](diagrams/use-case-biblioteca.png)

- **Actori:** Bibliotecar (principal), Administrator (moștenește cazurile Bibliotecarului), Cititor (actor secundar la împrumut/retur).
- **Relații:** *Înregistrare împrumut* «include» *Verificare cititor*; *Calcul penalitate* «extend» *Înregistrare retur* (doar la întârziere).

Descrierea detaliată a scenariilor: [`docs/cazuri-de-utilizare.md`](docs/cazuri-de-utilizare.md) · sursa PlantUML: [`diagrams/use-case-biblioteca.puml`](diagrams/use-case-biblioteca.puml)

## 5. Arhitectura modulară
Aplicația este organizată pe **3 straturi**, cu separarea clară a interfeței grafice de logica aplicației și de stratul de date:

```mermaid
flowchart TB
    subgraph UI["🖥️ Strat de prezentare (UI)"]
        A1[FormCatalog]
        A2[FormCarteNoua]
        A3[FormImprumutRetur]
    end
    subgraph BLL["⚙️ Strat de logică a aplicației (BLL)"]
        B1[CarteService]
        B2[ImprumutService]
        B3[CititorService]
        B4[Validator]
    end
    subgraph DAL["🗄️ Strat de acces la date (DAL)"]
        C1[CarteRepository]
        C2[ImprumutRepository]
        C3[CititorRepository]
    end
    DB[(Bază de date SQLite)]
    M[["📦 Modele: Carte, Exemplar, Cititor, Imprumut, Utilizator"]]

    UI --> BLL --> DAL --> DB
    M -.-> UI
    M -.-> BLL
    M -.-> DAL
```

![Arhitectura modulară](diagrams/arhitectura-modulara.png)

| Strat | Responsabilitate | Nu are voie să... |
|---|---|---|
| **UI** | afișează date, preia acțiunile utilizatorului | să conțină SQL sau reguli de business |
| **BLL** | validări, reguli (max. 5 cărți, termen 14 zile, penalități) | să cunoască controalele grafice |
| **DAL** | citire / scriere în baza de date | să ia decizii de business |

Detalii: [`docs/arhitectura.md`](docs/arhitectura.md)

## 6. Structura repository-ului
```
Gestiune-Biblioteca-Desktop/
├── README.md
├── .gitignore
├── docs/
│   ├── arhitectura.md              # descrierea arhitecturii modulare
│   └── cazuri-de-utilizare.md      # scenariile principale (Use Case)
├── diagrams/
│   ├── use-case-biblioteca.puml    # sursa PlantUML a diagramei
│   ├── use-case-biblioteca.png/.svg
│   └── arhitectura-modulara.png/.svg
└── prototype/
    ├── prototip-figma.pdf          # exportul prototipului din Figma
    ├── 01-catalog-carti.png
    ├── 02-modal-carte-noua.png
    ├── 03-imprumut-retur.png
    └── ecrane-figma/               # machetele SVG importate în Figma
```

## 7. Tehnologii propuse
- **Limbaj / platformă:** C# .NET (WPF sau Windows Forms)
- **Bază de date:** SQLite
- **Proiectare UI:** Figma
- **Modelare UML:** PlantUML
- **Control versiuni:** Git + GitHub

## 8. Fluxul de lucru Git
- `main` — ramura principală, stabilă;
- `feature/prototip-uml` — ramura în care au fost adăugate prototipul și diagramele UML, integrată în `main` prin **Pull Request**.

---
© 2026 Uzun Dumitru, P-2521 — CEITI
