# Arhitectura modulară a aplicației BiblioDesk

## 1. Principiul de bază
Aplicația folosește o **arhitectură pe 3 straturi** (three-layer architecture). Fiecare strat are o singură responsabilitate și comunică doar cu stratul aflat imediat sub el:

```
UI (prezentare)  ──▶  BLL (logica aplicației)  ──▶  DAL (acces la date)  ──▶  Baza de date
```

Avantaje:
- interfața grafică poate fi schimbată (de ex. WinForms → WPF) fără a modifica logica;
- regulile bibliotecii sunt într-un singur loc și pot fi testate separat;
- baza de date poate fi înlocuită (SQLite → SQL Server) modificând doar stratul DAL.

## 2. Straturile

### 2.1 Strat de prezentare (UI)
| Modul | Ecran din prototip | Rol |
|---|---|---|
| `FormCatalog` | Ecranul 1 | afișează tabelul cărților, căutarea, filtrele, paginarea |
| `FormCarteNoua` | Ecranul 2 (modal) | preia datele unei cărți noi și le transmite către `CarteService` |
| `FormImprumutRetur` | Ecranul 3 | selectează cititorul și exemplarul, afișează împrumuturile active |

UI **nu** conține interogări SQL și **nu** decide dacă un împrumut este permis — doar apelează serviciile și afișează rezultatul.

### 2.2 Strat de logică a aplicației (BLL)
| Modul | Responsabilități |
|---|---|
| `CarteService` | adăugare / editare / ștergere carte, căutare și filtrare, calcul disponibilitate |
| `ImprumutService` | înregistrare împrumut și retur, calcul termen (14 zile), calcul penalitate (1 leu/zi) |
| `CititorService` | evidența cititorilor, verificarea restanțelor și a limitei de 5 cărți |
| `Validator` | verificarea câmpurilor obligatorii, format ISBN, an valid, număr de exemplare > 0 |

### 2.3 Strat de acces la date (DAL)
| Modul | Tabele folosite |
|---|---|
| `CarteRepository` | `Carti`, `Exemplare` |
| `ImprumutRepository` | `Imprumuturi`, `Exemplare` |
| `CititorRepository` | `Cititori` |

### 2.4 Modele (entități)
Clase simple, fără logică, folosite de toate straturile pentru transportul datelor:

| Entitate | Câmpuri principale |
|---|---|
| `Carte` | Id, Titlu, Autor, ISBN, Editura, AnAparitie, Gen, Limba, Descriere |
| `Exemplar` | Id, CarteId, CodInventar, Locatie, EsteDisponibil |
| `Cititor` | Id, NrCard, Nume, Prenume, Grupa, Telefon, EsteActiv |
| `Imprumut` | Id, ExemplarId, CititorId, DataImprumut, DataScadenta, DataRetur, Penalitate |
| `Utilizator` | Id, Login, ParolaHash, Rol (Bibliotecar / Administrator) |

## 3. Exemplu de flux: înregistrarea unui împrumut
1. **UI** — bibliotecarul apasă „Înregistrează” în `FormImprumutRetur`.
2. **UI → BLL** — se apelează `ImprumutService.Inregistreaza(cititorId, exemplarId)`.
3. **BLL** — `CititorService` verifică: cititor activ, fără restanțe, sub 5 cărți; exemplarul este disponibil.
4. **BLL → DAL** — `ImprumutRepository.Adauga(imprumut)` și marcarea exemplarului ca indisponibil.
5. **DAL → DB** — se execută `INSERT` / `UPDATE` în SQLite.
6. **UI** — se afișează mesajul de confirmare și lista actualizată a împrumuturilor active.

## 4. Structura propusă a soluției (C#)
```
BiblioDesk.sln
├── BiblioDesk.UI/        → formulare (FormCatalog, FormCarteNoua, FormImprumutRetur)
├── BiblioDesk.BLL/       → servicii și validări
├── BiblioDesk.DAL/       → repository-uri, conexiune SQLite
└── BiblioDesk.Models/    → entități (Carte, Exemplar, Cititor, Imprumut, Utilizator)
```
Referințe între proiecte: `UI → BLL → DAL`, iar `Models` este referit de toate trei.

Diagrama: [`../diagrams/arhitectura-modulara.png`](../diagrams/arhitectura-modulara.png)
