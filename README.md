# Forenzička analiza Windows dnevnika događaja (EVTX)

Projekat iz predmeta **Digitalna forenzika** (master studije, Elektronski fakultet u Nišu), školska 2026/27.

**Student:** Nikola Tasić, br. indeksa 2375

## O projektu

Alat za forenzičku analizu Windows dnevnika događaja (Security, System, PowerShell/Operational) u EVTX formatu. Pored analize samih događaja, alat proverava da li je dnevnik menjan i pokušava da oporavi zapise koji su iz njega uklonjeni.

## Planirane funkcionalnosti

### 1. Očuvanje integriteta dokaza
- Rad isključivo nad kopijama, u režimu čitanja
- SHA-256 heš svake učitane datoteke

### 2. Sopstveni parser EVTX formata
- Parsiranje zaglavlja datoteke, chunk-ova i zaglavlja zapisa
- Provera CRC32 kontrolnih suma zaglavlja i sadržaja chunk-ova
- Poređenje broja zapisa i opsega EventRecordID sa vrednostima iz zaglavlja
- Detekcija ručno izmenjenih ili skraćenih dnevnika
- Validacija parsera poređenjem sa bibliotekom `python-evtx`

### 3. Oporavak obrisanih zapisa (carving)
- Pretraga po potpisu zapisa u neiskorišćenom prostoru chunk-ova i u sirovim podacima
- Izdvajanje rednog broja i vremena nastanka oporavljenih zapisa

### 4. Rekonstrukcija korisničkih sesija
- Povezivanje događaja preko identifikatora prijave (Logon ID)
- Za svaku sesiju: korisnik, izvorna adresa, tip prijave, trajanje i pokrenuti procesi

### 5. Detekcija sumnjivih aktivnosti

| Aktivnost | Događaji |
|---|---|
| Brute force napad | niz 4625, pa 4624 |
| Udaljena RDP prijava | 4624 (tip prijave 10) |
| Kreiranje naloga / dodavanje u administratore | 4720, 4732 |
| Instaliranje servisa | 7045 |
| Kreiranje zakazanog zadatka | 4698 |
| Sumnjive PowerShell komande | 4104 |
| Brisanje dnevnika | 1102, 104 |

Svaki nalaz dobija nivo ozbiljnosti i obrazloženje.

### 6. Prikaz i izveštaji
- Jedinstvena vremenska linija sa filtriranjem po periodu, događaju, korisniku i IP adresi
- Statistika prijava po korisnicima i satima u danu
- Izvoz izveštaja u HTML i CSV formatu

## Tehnologije
- Python 3
- `python-evtx` (samo za dekodovanje BinXML sadržaja zapisa)
- `pandas`, `Plotly`
- `Streamlit` (korisnički interfejs)

## Test podaci
- [EVTX-ATTACK-SAMPLES](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES), javni skup dnevnika sa zabeleženim napadima
- Sopstveni test scenario na virtuelnoj mašini (brute force, kreiranje naloga, brisanje dnevnika) i ručno izmenjena kopija dnevnika

## Planirana struktura repozitorijuma
```
├── src/          # izvorni kod alata
├── samples/      # test EVTX datoteke
├── docs/         # dokumentacija i prezentacija
└── README.md
```

## Status
Projekat je u fazi prijave teme.
