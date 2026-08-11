# Projekt TechNest — osnova (Fabric / Data Factory / Power BI)

Cíl: naučit se prakticky pracovat s Fabricem, Data Factory prvky a Power BI Service,
procvičit datové modelování a DWH koncepty (full/incremental load, SCD1, SCD2,
bronze-silver-gold) na modelovém e-shopu s elektronikou.

---

## Business scénář

Fiktivní e-shop **TechNest** prodává elektroniku. Cílem DWH je odpovědět na otázky:
- Jak se vyvíjejí tržby v čase?
- Které kategorie/produkty táhnou byznys?
- Jak se mění zákaznická základna (věrnostní úroveň, lokalita)?
- Kteří zákazníci jsou nejhodnotnější?

---

## Zdroje dat

| Entita | Zdroj | Typ | SCD |
|---|---|---|---|
| `DimProduct` | Fake Store API (`fakestoreapi.com/products`) | Full load | SCD1 (přepis) |
| `DimCustomer` | Vlastní JSON soubory (GitHub) — plný snapshot při každém načtení | Full snapshot → porovnání s cílem | SCD2 (historie) |
| `FactOrders` | Vlastní JSON soubory (GitHub) — delta soubory | Incremental (watermark) | — (fakta se nemění) |

### Připravené soubory (staženo, nahraj na GitHub)
- `customers_v1.json` – 20 zákazníků, stav k 2025-01-05
- `customers_v2.json` – stejní zákazníci, 4 změny (tier/lokalita), stav k 2025-02-05
- `customers_v3.json` – + 3 noví zákazníci, další 3 změny, stav k 2025-03-05
- `orders_v1.json` – 40 objednávek, leden 2025 (delta)
- `orders_v2.json` – 35 objednávek, únor 2025 (delta)
- `orders_v3.json` – 30 objednávek, 1.–15. březen 2025 (delta)

**Princip:** zákazníci = pokaždé kompletní snapshot (aby šlo detekovat změny pro SCD2
porovnáním s cílovou tabulkou). Objednávky = pokaždé jen nové záznamy od posledního
načtení (typický incremental extract podle data).

---

## Fáze projektu

### Fáze 0 — Příprava prostředí
- [ ] Založit GitHub repo/Gist, nahrát 6 JSON souborů, ověřit raw URL
- [ ] Založit Fabric workspace (zkušební kapacita)
- [ ] Založit Lakehouse(y) pro bronze / silver / gold (nebo jeden Lakehouse se schématy — proberem)
- [ ] Ověřit připojení na Fake Store API a na GitHub raw URL z Fabricu

### Fáze 1 — Bronze (raw ingest)
- [ ] Copy Data activity: `DimProduct` z Fake Store API → bronze (full load)
- [ ] Python notebook (`requests`): stažení `customers_vX.json` → bronze
- [ ] Pipeline s **Lookup** (načtení watermarku z metadata tabulky) → **If Condition**
      (FULL vs INCREMENTAL) → **ForEach** (přes soubory/entity) — replika vzoru z ADF
- [ ] Uložení surových dat beze změny + load_timestamp, source_file

### Fáze 2 — Silver (čištění a transformace)
- [ ] Typování sloupců, ošetření duplicit a nullů
- [ ] `DimProduct`: SCD1 merge (upsert podle `product_id`)
- [ ] `DimCustomer`: SCD2 merge logika
      (`valid_from`, `valid_to`, `is_current`, surrogate key)
- [ ] `FactOrders`: append incrementálních záznamů + validace proti dimenzím (FK)

### Fáze 3 — Gold (star schema)
- [ ] `DimDate` (kalendářní dimenze)
- [ ] `DimCustomer` (SCD2, s surrogate key)
- [ ] `DimProduct` (SCD1, s surrogate key)
- [ ] `FactOrders` (navázaná na surrogate keys dimenzí, ne na business key)

### Fáze 4 — Power BI
- [ ] Připojení na gold vrstvu, datový model (hvězda), vztahy
- [ ] DAX míry: tržby, počet objednávek, AOV, meziměsíční růst
- [ ] Dashboard "Sales & Customer Overview":
      vývoj tržeb, tržby dle kategorie, vývoj loyalty_tier v čase, TOP 10
- [ ] Publikace do Power BI Service, nastavení refreshe

### Fáze 5 — Reflexe / rozšíření (volitelné)
- [ ] Přidat další incremental běh (nová verze dat) a ověřit, že pipeline funguje "naostro"
- [ ] Zkusit parametrizaci pipeline (název souboru/entity jako parametr)
- [ ] Row-level security nebo výkonové ladění modelu

---

## Poznámky k postupu
- Pracujeme krok po kroku, každý dílčí krok konzultujeme, než jdeme dál.
- Aktuální stav: **dokončena Fáze 0 (příprava dat)** — soubory vygenerované,
  čeká se na založení GitHub repa a Fabric workspace.
