# MediNova Security Assessment – Living Document

Ett enda dokument som byggs på under hela kursen och blir vår Final Submission. Revidera, skapa inte nya konkurrerande dokument.

Logg: [Assumptions, Evidence & Unknowns](assumptions-evidence-unknowns.md)

## 1. Organisationsöversikt
Ansvarsfördelningen mellan säkerhetsroller vid tre typsituationer (misstänkt inloggning, fråga från tillsynsmyndighet, leverantör utan återställningstester) finns i [Role & Responsibility Matrix](../team/role-matrix.md). MediNovas faktiska rollfördelning är ännu inte känd, se U-003.

### Verksamhet och tjänster
MediNova är en svensk specialistvårdgivare med cirka 60 anställda och liten egen säkerhetskapacitet. De gör allt från diagnostik och provtagning till remisser, och finns i fyra regioner (E-008, U-010). Verksamheten växer och hanterar känslig patientinformation. Enligt klienten säger IT-leverantören att systemen är säkra, men vi vet inte vad den bedömningen bygger på (E-004, U-005). Ledningen vill veta om säkerheten räcker i dag (E-004).

**Kritiska tjänster**
- Vård och diagnostik
- Journalåtkomst för vårdpersonal
- Bokning och patientkontakt via patientportalen
- Provsvar till patient och personal
- Intern kommunikation (Microsoft 365)
- Betalningar

### Målgrupper och intressenter
| Intressent | Roll / intresse |
|---|---|
| Patienter | Får vård, använder portalen; deras data skyddas |
| Klinisk personal | Behöver journalåtkomst för säker vård |
| Ledning | Ansvarar för verksamheten och säkerhetsbeslut; vill veta om skyddet räcker (E-004) |
| IT-leverantör | Sköter outsourcad IT-drift och uppger att systemen är säkra (E-001, E-004) |
| Betaltjänstleverantör | Hanterar betalningar |
| Leverantör av diagnostikutrustning | Möjlig extern part (okänt) |
| GenAI-leverantörer (stora AI-tjänster) | Okontrollerad extern part som personal använder; ingen känd styrning (E-005) |
| Tillsynsmyndigheter | Granskar vård och dataskydd, till exempel IVO och IMY |
| Region | Eventuell avtalspart (okänt, se U-006) |

**Beroenden**
- Outsourcad IT-drift (E-001)
- Microsoft 365
- Betaltjänster
- Uppkopplad diagnostikutrustning
- 1177 och Försäkringskassan (E-008)
- Publika GenAI-verktyg som personalen använt i cirka tre år, utan känd policy eller avtal. Det är ett inofficiellt beroende (E-005, U-008).

### Ansvar
Se [Role & Responsibility Matrix](../team/role-matrix.md). MediNovas faktiska rollfördelning är ännu inte känd, se U-003.

**Ansvar mellan MediNova och IT-leverantören (klientintervju 7/12)**

Vi frågade klienten vad IT-leverantören sköter och vad MediNova sköter själva. Vi frågade också vem som har tillgång till systemen och patientinformationen. Klienten kunde inte svara på det, och visste inte heller hur IT-leverantörens åtkomst till MediNova ser ut (E-003).

Det betyder inte att ingen på MediNova vet. Men det kan vara ett tecken på att ansvaret är oklart (A-003). Om ingen vet vem som har tillgång, är det också svårt att veta vem som ska agera om något händer.

Därför kan vi inte rita gränsen mot IT-leverantören säkert i diagrammet än. Frågorna ligger kvar som U-001, U-003 och U-004. Nästa steg är att fråga MediNovas IT-ansvarige och IT-leverantören, och be att få se avtalet.

### Kritiska konsekvenser
- **Röjande:** patientuppgifter kan spridas, vilket kan bryta mot patientdatalagen, som skapar förlorat förtroende. Det finns också en risk att personalen delar patientuppgifter till externa AI (A-005)
- **Felaktig information:** fel uppgifter i journalen eller provsvar kan leda till fel vård. AI-genererad text kan också skapa problem om den inte kontrolleras ordentligt
- **Otillgänglighet:** Om systemet är nere eller inte fungerar kan vård och bokningar stoppas som kan leda till att tidsgränser i vårdgarantin missas (U-006)

### Asset inventory
| ID | Asset | Varför värdefull? | Ägare / intressent | C / I / A | Konsekvens | Unknowns |
|---|---|---|---|---|---|---|
| A01 | Patientjournaler | Viktiga för att kunna ge säker vård | Verksamhetschef / klinisk personal | H / H / H | Röjande bryter mot PDL; fel uppgift ger fel vård; utan åtkomst stannar vården | Var lagras de? (U-002) Förs de in i AI-verktyg? (U-008) |
| A02 | Identiteter och behörigheter | Bestämmer vem som får åtkomst till systemen | IT-leverantör / MediNova | H / H / H | Kapat konto ger åtkomst till journaler; fel behörighet bryter mot PDL | Vem beslutar? (U-003) Vad bygger "systemen är säkra" på? (U-005) |
| A03 | Bokning och patientkontakt (via portalen) | Gör det möjligt för patienter att kontakta och boka vård | Ledning / patienter | M / M / H | Patienter får inte tid, risk att missa vårdgarantin | Gäller vårdgarantin? (U-006) |
| A04 | Provsvar och diagnostiska resultat | Används för att ställa diagnoser och välja behandling | Klinisk personal | H / H / M | Fel provsvar ger fel diagnos | Hur flödar de? |
| A05 | Betalningsuppgifter | Behövs för att hantera betalningar och intäkter | Ledning | H / H / M | Ekonomisk skada, förtroende | – |
| A06 | Intern kommunikation (M365) | Används för kontakt och samordning inom verksamheten | Ledning / IT-leverantör | M / M / M | Störd samordning; mejl kan innehålla patientdata | – |

**Topp 3: A01, A02, A03** prioriterat efter verksamhetskonsekvens
- **A01** Utan journaler går det inte att ge säker vård. Alla tre CIA-dimensioner är kritiska och patientdatalagen ställer särskilda krav på behörighet och loggning. Okontrollerad GenAI-användning är en ny väg för röjande
- **A02** Identiteter är nyckeln till alla andra tillgångar. Komprometteras de faller skyddet för A01.
- **A03** Driven av tillgänglighet. Om patienter inte kan boka eller nå vården stannar verksamheten.

## 2. Systemöversikt

### Systemkomponenter

### Dataflöden

### Trust boundaries

### Externa beroenden

### Diagram
<!-- Länka exporterad PNG från /diagrams här -->

## 3. Hotanalys

## 4. Riskregister

Riskregistret förs i Excel: [risk-register-v1.xlsx](../risk/risk-register-v1.xlsx)

### Sammanfattning av de högst prioriterade riskerna

## 5. Incidentutredning

## 6. Incidenthantering och containment

## 7. Återställningsplan

## 8. Leverantörsbedömning

## 9. Post-incident review

## 10. Regulatorisk bedömning

## 11. Förbättringsplan

## 12. Management summary
