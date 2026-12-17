# MediNova Security Assessment – Living Document

Ett enda dokument som byggs på under hela kursen och blir vår Final Submission. Revidera, skapa inte nya konkurrerande dokument.

Logg: [Assumptions, Evidence & Unknowns](assumptions-evidence-unknowns.md)

## 1. Organisationsöversikt
Ansvarsfördelningen mellan säkerhetsroller vid tre typsituationer (misstänkt inloggning, fråga från tillsynsmyndighet, leverantör utan återställningstester) finns i [Role & Responsibility Matrix](../team/role-matrix.md). MediNovas faktiska rollfördelning är ännu inte känd, se U-003.

### Verksamhet och tjänster
MediNova är en svensk specialistvårdgivare med cirka 60 anställda och liten egen säkerhetskapacitet. De gör allt från diagnostik och provtagning till remisser, och finns i fyra regioner (E-006, U-010). Verksamheten växer och hanterar känslig patientinformation. Enligt klienten säger IT-leverantören att systemen är säkra, men vi vet inte vad den bedömningen bygger på (E-004, U-005). Ledningen vill veta om säkerheten räcker i dag (E-004).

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
- 1177 och Försäkringskassan (E-006)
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
- **Obehörig åtkomst:** klienten har berättat att personer som inte borde ha tillgång har sett patientuppgifter (E-008). Det kan redan vara ett brott mot patientdatalagen och visar att behörigheter och loggkontroll behöver ses över (A-009, U-012).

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

Vi har valt två flöden som är viktiga för MediNova: DF-1, där en patient läser sitt provsvar, och DF-2, där vårdpersonal läser och skriver i journalen. Hela modellen med tabeller och redigerbar källa finns i [System Context](../diagrams/system-context/system-context-medinova.md).

### Systemkomponenter
| Komponent | Typ | Status |
|---|---|---|
| Patient, vårdpersonal | Aktörer | E-002 |
| IT-leverantör | Extern aktör | E-001 |
| Patientportal | Process / komponent | E-002 |
| Journalsystem | Process / komponent | E-002 |
| Patientdata (journaler + provsvar) | Datalager, känslig | A-002. Enligt MediNova card ligger journalerna i molnet, men vilken leverantör och var är okänt (U-002) |
| Inloggning patient | Extern tjänst | U-009 |
| Inloggning personal | Process / komponent | A-001 |
| Diagnostikutrustning | Process / komponent | E-007. Hur provsvaren kommer in i journalen är inte bekräftat (A-008) |

### Dataflöden
- **DF-1: Patienten läser sitt provsvar.** Patienten går in i portalen, loggar in (autentisering) och portalen hämtar svaret från journalsystemet. Journalsystemet ska kolla att patienten bara får se sitt eget svar (auktorisering). Vi valde flödet för att provsvar är känslig data (A04) och flödet går från internet hela vägen in till journalen.
- **DF-2: Vårdpersonal läser och skriver i journalen.** Personalen loggar in och jobbar i journalsystemet som läser och sparar i patientdata. Vi valde det för att journalen är MediNovas viktigaste tillgång (A01), klienten har sagt att obehöriga har sett patientuppgifter (E-008), och patientdatalagen kräver att personal bara ser det de behöver och att loggarna granskas (4 kap. 2 §).

### Trust boundaries
- **Internet → MediNova:** patienten kommer utifrån, så allt som skickas in, till exempel patient-ID, måste kontrolleras.
- **MediNova ↔ extern inloggningstjänst:** MediNova litar på att någon annan har kollat vem patienten är (U-009).
- **IT-leverantör → MediNova:** leverantören sköter driften och kan ha adminbehörighet. Vi vet inte vem som kontrollerar deras konton, inställningar och loggar (U-001, U-004, A-003).
- **Mellan olika roller i vården:** här ändras förtroendet fast det inte finns någon nätverksgräns. Personal ska bara se det de behöver (A-009).

### Externa beroenden
- **IT-leverantören:** sköter hela miljön, så både DF-1 och DF-2 är beroende av den (E-001, U-005).
- **Molntjänsten för journalerna:** MediNova card säger att journalerna ligger i molnet. Vilken leverantör vet vi inte (U-002).
- **Inloggning för patienter:** fungerar den inte kan patienter inte se sina provsvar (U-009).
- **Inloggning för personal:** utan den kommer personalen inte åt journalen (A-001).
- **Diagnostikutrustningen:** det är där provsvaren kommer ifrån. Hur de kommer in i journalen är inte bekräftat (A-008).
- Microsoft 365, 1177, Försäkringskassan, betalningar och AI-verktyg lägger vi in i nästa version av diagrammet (E-005, E-006, U-010).

### Diagram
![MediNova system context](../diagrams/system-context/medinova-system-context.png)

Heldragen linje betyder att vi har modellerat flödet. Vi vet att systemen finns (E-002), men inte hur de faktiskt pratar med varandra. Prickad linje betyder att vi inte ens vet om flödet finns eller hur det går till. En prickad kant runt en zon visar en trust boundary.

## 3. Hotanalys

### Scope för STRIDE-analysen (beslutat 2026-12-14)

**Valt scope:** Patientens väg till sina provsvar, som är uppdelad i två flöden:
- **Flöde 1 – Patientinloggning:** Patient > patientportal > inloggning > bekräftad identitet > patientportal.
- **Flöde 2 – Visa provsvar:** Inloggad patient > patientportal > journalsystem (patienID) > patientdata > provsvar visas.

**Komponenter och trust boundaries som ingår**
- Patient (extern aktör),patientportal, inloggningstjänst, journalsystem och patientdata.
- Internet → MediNova, MediNova ↔ inloggningstjänst (U-009).

**Varför vi valde just detta scope**
- Flödet passerar flera trust boundaries och börjar på internet. Därför kan MediNova inte lita på all information som skickas in
- Provsvar innehåller känsliga patientuppgifter (A04) och journalerna är en av verksamhetens viktigaste tillgångar (A01)
- Kunden har berättat att obehöriga redan har kunnat se patientuppgifter (E-008). Därför är det extra viktigt att kontrollera att rätt patient får tillgång till sina provsvar.

**Utanför scope just nu**
- DF-2 (vårdpersonal i journalen) analyseras i nästa omgång om tid finns.
- IT-leverantörens adminåtkomst, Microsoft 365, 1177, Försäkringskassan och GenAI-verktyg ritas och analyseras i senare version (E-005, E-006, U-004, U-010).

**Unknowns som kan påverka scopet**
- U-009: om inloggningen sker externt tillkommer en extern part och en trust boundary.
- U-011: hur patient-ID binds till den inloggade identiteten.
- U-002: var patientdata faktiskt lagras (molnet enligt MediNova card, leverantör okänd).
- U-012: om åtkomst loggas och granskas.

### Prioriterade threats (STRIDE, 2026-12-16)

Analysen gjordes mot asset diagramen sok ligger i Canvas (E-009)

| ID | STRIDE | Scenario | Komponent |
|---|---|---|---|
| TH-001 | 
| TH-002 | 
| TH-003 | 

Fullständiga threat records och peer review: [threat-model/threat-records/](../threat-model/threat-records/README.md)

## 4. Riskregister

Riskregistret förs i Excel: [risk-register-v1.xlsx](../risk/risk-register-v1.xlsx)

### Sammanfattning av de högst prioriterade riskerna

Vi har bedömt tre risker från threat records TH-001–TH-003 med lärarens Risk Scoring Rubric (Likelihood × Impact, 1–5). Poängen är uppskattningar som bygger på det vi vet i dag. Motiveringen finns i [scoring-rationale](../risk/scoring-rationale/README.md).

| Risk ID | Risk | Likelihood | Impact | Poäng | Prioritet | Åtgärd | Owner |
|---|---|---|---|---|---|---|---|
| R-001 | Patienter kan se andras provsvar (TH-002) | 3 | 5 | 15 | High | Kontroll vid varje begäran att patient-ID:t tillhör den inloggade patienten, och loggning | MediNovas IT-ansvarige med IT-leverantören |
| R-003 | Patientportalen överbelastas (TH-003) | 3 | 3 | 9 | Moderate | Skydd mot överbelastning hos IT-leverantören och en reservrutin | MediNovas IT-ansvarige med IT-leverantören |
| R-002 | Någon loggar in som en patient med stulet lösenord (TH-001) | 2 | 3 | 6 | Moderate | Stark inloggning, till exempel e-legitimation eller tvåstegsverifiering | MediNovas IT-ansvarige med IT-leverantören |

Tabellen är sorterad efter poäng.

**Varför R-001 är högst prioriterad**
- Konsekvensen är allvarligast. Felet kan ge åtkomst till många patienters hälsodata, och MediNova kan behöva anmäla en personuppgiftsincident till IMY.
- Vi vet inte om kontrollen finns (U-011) eller om felet redan har utnyttjats. Klienten har berättat att obehöriga har sett patientuppgifter (E-008).
- Om loggar visar att felet har utnyttjats blir risken Critical.

**Varför R-003 ligger före R-002:** R-003 är ett vanligt angrepp som inte kräver någon inloggning. R-002 kräver att angriparen först får tag på en viss patients lösenord, och drabbar en patient åt gången. R-002 kan ändå bli högre om det visar sig att bara lösenord krävs (A-010).

**Riskägare:** vem som faktiskt äger systemen hos MediNova är okänt (U-001, U-003).

**Det som kan ändra bedömningen**
- Hur patienter loggar in i dag (U-009, A-010)
- Om journalsystemet kontrollerar behörighet per post (U-011, U-013) och om åtkomst loggas (U-012)
- Vilket skydd mot överbelastning och vilken reservrutin som finns (U-015, U-016)

Residual risk är preliminär och bedöms om när kontrollerna är införda och testade.

## 5. Incidentutredning

## 6. Incidenthantering och containment

## 7. Återställningsplan

## 8. Leverantörsbedömning

## 9. Post-incident review

## 10. Regulatorisk bedömning

## 11. Förbättringsplan

## 12. Management summary
