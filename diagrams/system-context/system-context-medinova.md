# MediNova – System Context och dataflöden

Arbetskopia, uppdateras löpande · utgår från v1 2026-12-10 (originalet: `system-context-medinova-v1-original.md`) · Underlag: Living Document, A/E/U-logg (main), Kursguide avsnitt 2, klientbriefing 7/12 och 9/12.
Modellen är vår egen tolkning och inget arkitekturfacit. Det som inte är bekräftat är märkt A (assumption) eller U (unknown). ID:n med * är förslag som ännu inte finns i loggen, se sista avsnittet.

## Kritiska services och valda dataflöden

| Kritisk service (Living Document) | Valt dataflöde | Varför det är verksamhetskritiskt |
|---|---|---|
| Provsvar till patient och personal | **DF-1: Patient läser sitt provsvar i portalen** | Provsvar är känslig patientdata (A04: C = H). Flödet går från internet in till journalen, så här kan fel person se fel provsvar. |
| Journalåtkomst för vårdpersonal | **DF-2: Vårdpersonal läser och skriver i journalen** | Utan journal ingen säker vård (A01: H/H/H). Patientdatalagen kräver behörighet efter behov och logggranskning (4 kap. 2 §). |

## Diagram

En samlad modell med båda dataflödena, förenklad så att en annan grupp kan följa den utan förklaring. **DF-1 är blått**, **DF-2 är orange**, och siffrorna ①–④ visar ordningen. (A) och (U) visar var vi gissar eller inte vet. Exakta A/E/U-ID:n står i tabellerna under diagrammet. Exporterad bild: `medinova-system-context.png` (med förklaringsruta under diagrammet). Källfilen är Mermaid-koden nedan och går att redigera direkt i repot.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Arial","fontSize":"16px","lineColor":"#5F5E5A","edgeLabelBackground":"#FFFFFF","clusterBkg":"#FFFFFF"},"themeCSS":".cluster rect{rx:16px;ry:16px;} .node rect{rx:12px;ry:12px;} .cluster-label span, .cluster-label div{font-weight:bold;letter-spacing:0.5px;}","flowchart":{"curve":"basis","nodeSpacing":55,"rankSpacing":90,"padding":20}} }%%
flowchart LR
  subgraph EXT["Internet · EXTERNAL"]
    P["👤 Patient"]
  end
  subgraph IDP["Extern inloggningstjänst"]
    ID("Inloggning patient<br/>(U)")
  end
  subgraph INT["MediNova · INTERNAL"]
    PORT("Patientportal")
    PERS["👤 Vårdpersonal"]
    DIA("Diagnostik")
    JS("Journalsystem<br/>(U) behörighet + loggar")
    DB[("🔒 Patientdata<br/>journaler + provsvar<br/>(U) var lagras den?")]
  end
  subgraph SUP["IT-leverantör · SUPPLIER"]
    IAM("Inloggning personal<br/>(A)")
    ITL["🏢 IT-leverantör"]
  end
  P <-->|"DF-1 ① vill se provsvar"| PORT
  ID <-.->|"DF-1 ② loggar in"| PORT
  PORT <-->|"DF-1 ③ hämtar provsvar"| JS
  JS <-->|"④ läser / sparar"| DB
  PERS <-->|"DF-2 ② läser / skriver"| JS
  IAM <-.->|"DF-2 ① loggar in"| PERS
  DIA -.->|"provsvar (A)"| JS
  ITL -.->|"drift + adminåtkomst (U)"| JS
  ITL -.-> IAM

  classDef actor fill:#FAF9F5,stroke:#888780,stroke-width:1.5px,color:#2C2C2A
  classDef proc fill:#FFFFFF,stroke:#7F77DD,stroke-width:1.5px,color:#26215C
  classDef store fill:#FDF2F2,stroke:#E24B4A,stroke-width:2px,color:#501313
  classDef extsvc fill:#FFFFFF,stroke:#1D9E75,stroke-width:1.5px,color:#04342C
  class P,PERS,ITL actor
  class PORT,JS,DIA,IAM proc
  class DB store
  class ID extsvc

  style EXT fill:#FAFAF8,stroke:#B4B2A9,stroke-width:2px,stroke-dasharray:8 5,color:#2C2C2A
  style IDP fill:#F2FAF6,stroke:#5DCAA5,stroke-width:2px,stroke-dasharray:8 5,color:#04342C
  style INT fill:#F7F6FE,stroke:#AFA9EC,stroke-width:2px,stroke-dasharray:8 5,color:#26215C
  style SUP fill:#FEF8EE,stroke:#EF9F27,stroke-width:2px,stroke-dasharray:8 5,color:#412402

  linkStyle 0,1,2 stroke:#378ADD,stroke-width:3px
  linkStyle 4,5 stroke:#E8803A,stroke-width:3px
  linkStyle 3 stroke:#5F5E5A,stroke-width:2.5px
  linkStyle 6,7,8 stroke:#B4B2A9,stroke-width:1.5px
```

**Legend**

| Symbol | Betyder |
|---|---|
| Grå ruta 👤 | Aktör (patient, vårdpersonal, IT-leverantör) |
| Vit ruta, lila kant | System eller process (portal, journalsystem, inloggning personal) |
| Vit ruta, grön kant | Extern tjänst (inloggning patient) |
| Röd cylinder 🔒 | Datalager med känslig patientdata |
| Blå pil | DF-1: Patient läser sitt provsvar |
| Orange pil | DF-2: Vårdpersonal läser och skriver i journalen |
| Svart pil | Steg ④, gemensamt för båda flödena |
| Tunn ljusgrå pil | Övriga flöden (leverantör, diagnostik) |
| Heldragen pil | Flöde vi har stöd för. Dubbelpil = begäran dit, svar tillbaka |
| Streckad pil | Flöde som bygger på antagande eller är okänt |
| Streckad ram | Trust boundary: EXTERNAL (grå), extern tjänst (grön), INTERNAL (lila), SUPPLIER (orange) |
| (A) / (U) | Antagande / okänt. ID:n finns i tabellerna nedan. * = förslag, finns inte i loggen än |

**Varför vissa linjer och kanter är prickade**

- **Prickad linje:** flödet bygger på ett antagande eller är okänt. Vi ritar det ändå, så att luckan syns och kan verifieras med kunden, i stället för att den döljs. Ett exempel är inloggningen för patienter (U-009): vi vet att portalen finns (E-002), men inte hur patienterna loggar in.
- **Heldragen linje:** ett flöde vi har modellerat. Vi har evidens för att systemen finns (E-002), men inte för hur de pratar med varandra. Kursunderlaget är en undervisningsmodell, inte evidens. Därför är även de heldragna flödena något vi behöver verifiera med kunden.
- **Prickad kant runt en zon:** det är en trust boundary och ingen fysisk vägg. Kanten visar var förtroendet ändras. Varje gång en linje korsar en sådan kant behöver något kontrolleras, till exempel vem användaren är, vad den får se och om det loggas. En trust boundary kan finnas även utan nätverksgräns, till exempel mellan olika kliniska roller.

## Systemkomponenter

| Komponent | Typ | Status |
|---|---|---|
| Patient | External entity | E-002 (portalen används av patienter) |
| Vårdpersonal | External entity / aktör | E-002 (elektroniska journaler) |
| IT-leverantör | External entity | E-001 |
| Patientportal | Process / komponent | E-002 |
| Journalsystem | Process / komponent | E-002 |
| Journaldatabas | Datalager | A-002, placering okänd U-002 |
| Identitetstjänst för patienter | Extern tjänst | U-009 |
| Identitetsplattform för personal | Process / komponent | A-001 |
| Diagnostikutrustning | Process / komponent | Living Document, beroenden ("uppkopplad diagnostikutrustning") |

## Dataflöden

### DF-1: Patient läser sitt provsvar

| Steg | Från ↔ Till | Information dit / tillbaka | Trust boundary som passeras | Status |
|---|---|---|---|---|
| ① | Patient ↔ Patientportal | Begäran om provsvar / provsvaret visas | External → Internal | E-002 |
| ② | Portal ↔ Inloggning patient | Inloggning / bekräftad identitet (token) | Internal ↔ extern tjänst | U-009 |
| ③ | Portal ↔ Journalsystem | Token + patient-ID / provsvar | Inom Internal | A-002 |
| ④ | Journalsystem ↔ Patientdata | Hämtar provsvar för patient-ID / provsvar (känsligt) | Inom Internal, placering okänd | A-002, U-002 |

- **Autentisering** (vem är du?) sker i inloggningstjänsten, steg ②.
- **Auktorisering** (får du se just detta?) måste ske i journalsystemet, steg ③–④: systemet ska kontrollera att patient-ID:t tillhör den inloggade patienten. Annars kan en patient se någon annans provsvar. Vi vet inte hur det fungerar i dag (U-011).

### DF-2: Vårdpersonal läser och skriver i journalen

| Steg | Från ↔ Till | Information | Trust boundary som passeras | Status |
|---|---|---|---|---|
| ① | Vårdpersonal ↔ Inloggning personal | Inloggning / bekräftad identitet | Internal → Supplier | A-001 |
| ② | Vårdpersonal ↔ Journalsystem | Läsning och anteckningar i journal | Inom Internal | E-002 |
| ④ | Journalsystem ↔ Patientdata | Journaluppgifter (känsligt) | Inom Internal, placering okänd | U-002 |

- Behörigheten ska begränsas till det personalen behöver, och vårdgivaren ska kontrollera åtkomsten genom logggranskning (patientdatalagen 4 kap. 2 §).
- Klienten har berättat att patientuppgifter setts av personer som inte borde ha tillgång (E-008*). Vi vet inte om behörigheterna är för breda (A-009*) eller om loggarna granskas (U-012*).

## Trust boundaries

| Boundary | Varför förtroendet ändras här | Vad systemet inte kan lita på / vem kontrollerar |
|---|---|---|
| External → Internal | Patienten kommer in från internet och egen enhet. | Allt patienten skickar, till exempel patient-ID, måste kontrolleras. |
| Internal ↔ extern identitetstjänst | Identiteten bekräftas av en part utanför MediNova. | MediNova litar på tokenet. Vilken tjänst det är vet vi inte (U-009). |
| Supplier → Internal | IT-leverantören driftar miljön och kan ha privilegierad åtkomst (E-001). | Vem kontrollerar identitet, konfiguration och loggar? Okänt (U-001, U-004, A-003). |
| Inom Internal (kliniska roller) | Olika roller ska se olika patientdata. | Trust ändras utan fysisk nätverksgräns: behörighet efter behov (A-009*). |

## Externa beroenden

| Beroende | Påverkar | Om det fallerar | Status |
|---|---|---|---|
| IT-leverantör (drift) | Hela miljön, DF-1 och DF-2 | Portal och journal kan stå still. Leverantören kan också vara en angreppsväg. | E-001, U-001, U-004, U-005 |
| Identitetstjänst för patienter | DF-1 | Patienter kan inte logga in och se provsvar | U-009 |
| Identitetsplattform för personal | DF-2 | Personal kommer inte åt journalen | A-001 |
| Diagnostikutrustning | Provsvarens ursprung | Provsvar saknas eller blir fel | A-008 |
| Ej ritat i denna version | Microsoft 365, 1177, Försäkringskassan, betaltjänst, GenAI-verktyg | Ritas i nästa version | E-005, E-006, U-010 |

## Förslag till nya A/E/U-poster (ägare: Philip beslutar)

ID:n är stämda av mot A/E/U-loggen. U-009, U-011 och A-008 finns redan i loggen och används som de är. E-008, A-009 och U-012 är nya och märkta med * tills de är inlagda.

| ID | Typ | Påstående / fråga | Källa eller grund | Koppling | Nästa steg |
|---|---|---|---|---|---|
| E-008 | Evidence | Klienten säger att patientuppgifter ibland har setts av personer som inte borde ha tillgång, och att patienter märkt det via portalen. | Client statement, klientbriefing 9/12 | DF-1, DF-2, A01, A-009, U-012 | Fråga hur det upptäcktes |
| A-009 | Assumption | Behörigheterna i journalsystemet är bredare än vad personalen behöver. | E-008, patientdatalagen 4 kap. 2 § | DF-2, A01, A02, U-003 | Be om behörighetslista |
| U-012 | Unknown | Loggas vem som öppnar vilken journal och vilket provsvar, och granskar någon loggarna? | E-008, patientdatalagen 4 kap. 2 § | DF-1, DF-2, A01 | Fråga MediNova och IT-leverantören |

## Silent peer test – det diagrammet ska kunna svara på

| Fråga | Svar i modellen |
|---|---|
| Var kommer patienten in? | Patientportalen, DF-1 steg ① (External → Internal) |
| Var autentiseras användaren? | Patient: extern identitetstjänst (U-009). Personal: identitetsplattformen (A-001) |
| Var finns patientdata? | Journaldatabasen, men var den fysiskt ligger är okänt (U-002) |
| Vilka externa beroenden finns? | IT-leverantör, identitetstjänster, diagnostikutrustning |
| Var förändras trust? | Vid de fyra boundaries i tabellen ovan |

## Exit: ett flöde, en boundary, en unknown

- **Flöde:** DF-1, patienten läser sitt provsvar.
- **Boundary:** External → Internal. Där slutar vi lita på det som skickas in, till exempel patient-ID.
- **Unknown:** U-002, var patientdatan faktiskt lagras. Nästa steg är att fråga IT-leverantören.
