# MediNova Security Assessment – Living Document

Ett enda dokument som byggs på under hela kursen och blir vår Final Submission. Revidera, skapa inte nya konkurrerande dokument.

Logg: [Assumptions, Evidence & Unknowns](assumptions-evidence-unknowns.md)

## 1. Organisationsöversikt
Ansvarsfördelningen mellan säkerhetsroller vid tre typsituationer (misstänkt inloggning, fråga från tillsynsmyndighet, leverantör utan återställningstester) finns i [Role & Responsibility Matrix](../team/role-matrix.md). MediNovas faktiska rollfördelning är ännu inte känd, se U-003.

### Verksamhet och tjänster

### Målgrupper och intressenter

### Ansvar

**Ansvar mellan MediNova och IT-leverantören (klientintervju 7/12)**

VI frågade klienten vad IT-leverantören sköter och vad MediNova sköter själva. VIfrågade också vem som har tillgång till systemen och patientinformationen. Klienten kunde inte svara på det, och visste inte heller hur IT-leverantörens åtkomst till MediNova ser ut (E-003).

Det betyder inte att ingen på MediNova vet. Men det kan vara ett tecken på att ansvaret är oklart (A-003). Om ingen vet vem som har tillgång, är det också svårt att veta vem som ska agera om något händer.

Därför kan vi inte rita gränsen mot IT-leverantören säkert i diagrammet än. Frågorna ligger kvar som U-001, U-003 och U-004. Nästa steg är att fråga MediNovas IT-ansvarige och IT-leverantören, och be att få se avtalet.

### Ansvar
Se [Role & Responsibility Matrix](../team/role-matrix.md). MediNovas faktiska rollfördelning är ännu inte känd, se U-003.

### Kritiska konsekvenser
- **Röjande:** patientuppgifter kan spridas, vilken kan bryta mot patientdatalagen, som skapar förlorat förtroende. Det finns också en risk att personalen delar patient uppgifter till externa AI (A-005)
- **Felaktig information:** fel uppgifter i journalen eller provsvar kan leda till fel vård. AI genererad text kan också skapa probelm om dem inte kontrolleras ordentligt
- **Otillgänglighet:** Om systemet är nere eller inte fungerar kan vård och bokningar stoppas som kan leda till att tidsgränser i vårdgarantin missas (U-006)

### Asset inventory
| ID | Asset | Varför värdefull? | Ägare / intressent | C / I / A | Konsekvens | Unknowns |
|---|---|---|---|---|---|---|
| A01 | Patientjournaler | Viktiga för att kunna ge säker vård | Verksamhetschef / klinisk personal | H / H / H | Röjande bryter mot PDL; fel uppgift ger fel vård; utan åtkomst stannar vården | Var lagras de? (U-002) Förs de in i AI-verktyg? (U-008) |
| A02 | Identiteter och behörigheter | Bestämmer vem som får åtkomst till systemen | IT-leverantör / MediNova | H / H / H | Kapat konto ger åtkomst till journaler; fel behörighet bryter mot PDL | Vem beslutar? (U-003) Vad bygger "systemen är säkra" på? (U-005) |
| A03 | Bokning och patientkontakt (via portalen) | Gör det möjligt för patienter att kontakta och boka vård | Ledning / patienter | M / M / H | Patienter får inte tid, risk att missa vårdgarantin | Gäller vårdgarantin? (U-006) |
| A04 | Provsvar och diagnostiska resultat | Används för att ställa diagnoser och välja behandling | Klinisk personal | H / H / M | Fel provsvar ger fel diagnos | Hur flödar de? |
| A05 | Betalningsuppgifter | Intäkter | Behövs för att hantera betalningar och intäkter | H / H / M | Ekonomisk skada, förtroende | – |
| A06 | Intern kommunikation (M365) | Används för kontakt och samordning inom verksamhete | Ledning / IT-leverantör | M / M / M | Störd samordning; mejl kan innehålla patientdata | – |

**Topp 3: A01, A02, A03** prioriterat efter verksamhetskonsekvens
- **A01** Utan journaler går det inte att ge säker vård. Alla tre CIA dimensioner är kritiska och patientdatalagen ställer särskilda krav på behörighet och loggning. Okontrollerad GenAI användning är en ny väg för röjande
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
