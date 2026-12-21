# Assumptions, Evidence & Unknowns Log

Mall för ett spårbart och evidensbaserat säkerhetsarbete i MediNova-fallet.

| Team | Mössen | Week / sprint | Vecka 1 – Preparation I |
|---|---|---|---|
| **Date** | 2026-12-07 | **Case owner** | [Philip] |
| **Review status** | Draft | **Reviewed by** | |

## Arbetsprincip
- **Evidence:** något som kan granskas: klientunderlag, diagram, logg, intervjuanteckning, skärmbild, systemdokumentation eller annan namngiven källa.
- **Assumption:** en tillfällig tolkning som behövs för att arbetet ska kunna gå vidare, men som ännu inte är verifierad.
- **Unknown:** en informationslucka som kan påverka analysen, riskbedömningen eller beslutet och därför behöver hanteras öppet.

**Grundregler**
- Skriv en post när ett antagande eller en informationslucka kan påverka ett senare resultat.
- Ange källan så precist att en annan person kan hitta och granska den.
- Blanda inte observation och tolkning. Dokumentera dem separat.
- Ange säkerhetsgrad och förklara vad som skulle kunna ändra bedömningen.
- Koppla poster till relevanta tillgångar, dataflöden, risker, beslut eller åtgärder med ID.
- Stäng inte en post genom att radera den. Uppdatera status och dokumentera vad som verifierade eller avfärdade den.

> **Viktig gräns:** Evidence stödjer en tolkning, men innebär inte automatiskt att teamet har tillräckligt underlag eller mandat för ett beslut eller en åtgärd.

## 1. Masterlogg
Teamets gemensamma index. Prioritera poster med hög möjlig påverkan och låg säkerhetsgrad.

| ID | Typ | Påstående / fråga | Källa eller grund | Koppling | Säkerhet | Påverkan om fel / obesvarad | Ägare | Nästa steg | Status / datum |
|---|---|---|---|---|---|---|---|---|---|
| E-001 | Evidence | MediNova har outsourcad IT-drift. | Kursguide avsnitt 2 / MediNova card | U-001, A-001 | Hög | – | [Philip] | Kartlägg ansvarsfördelning via U-001 | Verified · 2026-12-07 |
| E-002 | Evidence | MediNova har patientportal och elektroniska patientjournaler. | Kursguide avsnitt 2 / MediNova card | U-002, A-002 | Hög | – | [namn] | Kartlägg lagring och dataflöden via U-002 | Verified · 2026-12-07 |
| A-001 | Assumption | IT-leverantören administrerar identitetsplattformen (användarkonton och behörigheter). | E-001, E-003 | U-001, U-003 | Låg | Fel ansvarig kontaktas vid incident; trust boundaries ritas fel. | [namn] | Klienten kunde inte svara (E-003). Kolla avtal och fråga IT-leverantören. | Open · 2026-12-07 |
| A-002 | Assumption | Patientinformation lagras i journalsystemet och visas för patienter via patientportalen. | E-002 | U-002 | Låg | Dataflöden och var känslig data lagras ritas fel i systemmodellen. | [namn] | Fråga klienten (U-002) | Open · 2026-12-07 |
| U-001 | Unknown | Vad sköts av IT-leverantören och vad sköter MediNova själva? | Gruppens klientfrågor 7/12 | E-001, A-001, E-003, trust boundaries | – | Externa beroenden och trust boundaries blir fel. | [namn] | Frågan ställd, klienten kunde inte svara. Fråga MediNovas IT-ansvarige och IT-leverantören. | In progress · 2026-12-07 |
| U-002 | Unknown | Var sparas patientinformation och vilka system använder den informationen? | Gruppens klientfrågor 7/12 | E-002, A-002, systemöversikt, dataflöden, asset inventory | – | Systemdiagram och prioritering av tillgångar blir osäkra. | [namn] | Ställ frågan till klienten | Open · 2026-12-07 |
| U-003 | Unknown | Vem har tillgång till vilken information, och vem bestämmer behörigheten? | Gruppens klientfrågor 7/12 | A-001, E-003, IAM | – | Ansvar för behörighetsbeslut och IAM-analys blir oklart. | [namn] | Frågan ställd, klienten kunde inte svara. Fråga MediNovas IT-ansvarige och ledning. | In progress · 2026-12-07 |
| E-003 | Evidence | Klienten visste inte vem som har tillgång till system och patientinformation, eller hur IT-leverantörens åtkomst till MediNova ser ut. | Client statement, klientintervju Boiler Room 7/12 | U-001, U-003, U-004, A-001, A-003 | Medel | – | Rrezart | Ta reda på vem på MediNova som vet mest om IT. | Open · 2026-12-07 |
| A-003 | Assumption | Ansvaret för åtkomst mellan MediNova och IT-leverantören är inte tydligt bestämt. | E-003 | U-001, U-003, U-004 | Låg | Ingen vet vem som ska agera vid incident, eller fel person får ansvaret. | Rrezart | Be att få se avtalet med IT-leverantören. | Open · 2026-12-07 |
| U-004 | Unknown | Vilken åtkomst har IT-leverantören till MediNova, till exempel fjärråtkomst eller adminbehörighet? | E-003 | A-001, A-003, trust boundaries | – | Gränsen mot IT-leverantören ritas fel i systemdiagrammet. | Rrezart | Fråga IT-leverantören och kolla avtalet. | Open · 2026-12-07 |
| E-004 | Evidence | Klienten uppger att verksamheten växer, att de hanterar känslig patientdata och att IT-leverantören hävdar att systemen är säkra – ledningen vill veta om skyddet räcker. | Client statement, Workshop 2, 2026-12-09 (lärarens chatt) | A-004, U-005 | Hög | – | Philip | Använd i organisationsöversikten och fråga vad påståendet bygger på (U-005). | Verified · 2026-12-09 |
| E-005 | Evidence | Personalen har använt publika GenAI-verktyg i cirka tre år utan känd policy eller avtal med leverantörerna. | Client demo + lärarens chatt, Workshop 2, 2026-12-09 | A-005, U-007, U-008 | Medel | – | Philip | Ta reda på vilka verktyg som används och om patientdata matas in (U-007, U-008). | Verified · 2026-12-09 |
| E-006 | Evidence | MediNova bedriver verksamhet i fyra regioner och har kopplingar mot 1177 och Försäkringskassan. | Client briefing, Workshop 2, 2026-12-09 | U-010 | Hög | – | Philip | Använd i verksamhetsöversikten och kartlägg kopplingarna (U-010). | Verified · 2026-12-09 |
| A-004 | Assumption | IT-leverantörens påstående om att systemen är säkra är ännu inte bekräftat eller granskat. | E-004 | U-005, A02 | Låg | Risk att vi överskattar skyddsnivån om vi tar påståendet som fakta. | Philip | Fråga klienten och IT-leverantören vad påståendet bygger på (U-005). | Open · 2026-12-09 |
| A-005 | Assumption | Personal kan mata in känsliga patientuppgifter i externa GenAI-verktyg. | E-005 | A01, U-008 | Låg | Risk att röjande av patientdata och brott mot PDL missas i analysen. | Philip | Fråga klienten om hur verktygen används i vardagen (U-008). | Open · 2026-12-09 |
| U-005 | Unknown | Vad bygger IT-leverantören sitt påstående om "säkra system" på? Finns revisioner, tester eller rapporter? | E-004 | A-004, A02 | – | Hela riskbilden kan bli missvisande. | Philip | Fråga klienten och be att få se underlag. | Open · 2026-12-09 |
| U-006 | Unknown | Har MediNova vårdavtal med en region så att vårdgarantin gäller dem? | Lärarens tips, Workshop 2 | A03 | – | Kan göra att vi bedömer konsekvensen av driftstopp fel. | Philip | Fråga klienten och kontrollera avtalsform. | Open · 2026-12-09 |
| U-007 | Unknown | Vilka GenAI-verktyg används i verksamheten, av vilka roller och till vad? Finns riktlinjer eller avtal? | E-005 | A01, A02 | – | Vi vet inte hur stort beroendet och riskexponeringen är. | Philip | Fråga klienten om vilka verktyg som används. | Open · 2026-12-09 |
| U-008 | Unknown | Matas patientuppgifter eller annan skyddsvärd data in i GenAI-verktygen i dag? | E-005 | A-005, A01 | – | Kan innebära röjande av patientuppgifter utanför MediNovas kontroll. | Philip | Fråga klienten om rutiner vid AI-användning. | Open · 2026-12-09 |
| U-010 | Unknown | Hur ser verksamheten, systemkopplingarna och integrationsansvaret ut mellan de fyra regionerna, 1177 och Försäkringskassan? | E-006 | A01, A03 | – | Vi kan missa externa beroenden och angreppsytor mellan regionerna. | Philip | Fråga klienten och IT-leverantören om kopplingarna. | Open · 2026-12-09 |
| A-006 | Assumption | Patienten loggar in i patientportalen för att se provsvar, och flödet följer mönstret inloggning → identitetskontroll → hämtning från lagring. | Vanligt mönster för patientportaler; E-002 | Dataflödesdiagram patient-provsvar | Låg | Fel flöde ritas och fel hot analyseras i STRIDE. | Daniel | Fråga klienten (U-009, U-011) | Open · 2026-12-10 |
| A-007 | Assumption | IT-leverantören driftar patientportalen. | E-001 | Trust boundary i dataflödesdiagrammet, U-004 | Låg | Trust boundary dras fel. | Daniel | Fråga klienten och IT-leverantören (U-001, U-004) | Open · 2026-12-10 |
| U-009 | Unknown | Hur identifieras patienten i portalen, och sker inloggningen internt eller via extern tjänst? | Dataflödesdiagram patient-provsvar | A-006, A02 | – | Vi vet inte var identiteten kontrolleras eller vilken trust boundary som passeras. | Daniel | Fråga klienten | Open · 2026-12-10 |
| U-011 | Unknown | Hur säkerställs att en patient bara kan se sina egna provsvar? | Dataflödesdiagram patient-provsvar | A01, A-006 | – | Risk att patienter ser andras uppgifter (röjande). | Daniel | Fråga klienten | Open · 2026-12-10 |
| E-007 | Evidence | MediNova har uppkopplad diagnostikutrustning. | Kursguide avsnitt 2; Boiler Room 7/12 bild 9 (MediNova i korthet) | A-008 | Hög | – | Daniel | Kartlägg hur utrustningen är uppkopplad | Verified · 2026-12-10 |
| E-008 | Evidence | Klienten säger att patientuppgifter ibland har setts av personer som inte borde ha tillgång, och att patienter märkt det via portalen. | Client statement, klientbriefing 9/12 | DF-1, DF-2, A-001, A-009, U-012 | Hög | - | Philip | Fråga hur det upptäcktes | Open · 2026-12-15 |
| A-009 | Assumption | Behörigheterna i journalsystemet är bredare än vad personalen behöver. | E-008, patientdatalagen 4 kap. 2 § | DF-2, A-001, A-002, U-003 | Medel | Risk för obehörig åtkomst till patientjournaler och brott mot PDL 4 kap. 2 § (inre sekretess). | Philip | Be om behörighetslista | Open · 2026-12-15 |
| U-012 | Unknown | Loggas vem som öppnar vilken journal och vilket provsvar, och granskar någon loggarna? | E-008, patientdatalagen 4 kap. 2 § | DF-1, DF-2, A-001 | Hög | Utan spårbarhet och loggkontroll går obehörig åtkomst inte att upptäcka eller utreda enligt PDL. | Philip | Fråga MediNova och IT-leverantören | Open · 2026-12-15 |
| A-008 | Assumption | Provsvar som patienten ser kommer från MediNovas diagnostikutrustning och lagras tillsammans med patientinformationen. | E-007, A-002 | Dataflödesdiagram patient-provsvar | Låg | Fel källa till provsvar ritas; externa labb eller integrationer missas. | Daniel | Fråga klienten | Open · 2026-12-10 |
| U-013 | Unknown | Hur sker auktorisering och rollseparation (RBAC) i journalsystemet och patientportalen ned till databasnivå? | Modellgenomgång slide 6, E-008 | DF-1, DF-2, A-009, U-011 | Hög | Utan verifierad åtkomstkontroll på datanivå kan obehöriga läsa journaler eller provsvar. | Philip | Fråga MediNova och IT-leverantören | Open · 2026-12-15 |
| U-014 | Unknown | Hur ser datautbytet och integrationsansvaret ut mot externa system (1177, Försäkringskassan, M365, betaltjänst och diagnostik)? | Modellgenomgång slide 6, E-006, E-007 | U-010, A-008 | Medel | Externa kopplingar saknas i v1 av systemmodellen och kan innebära oupptäckta angreppsytor och dataflöden. | Philip | Kartlägg externa integrationer till v2 | Open · 2026-12-15 |
| A-010 | Assumption | Patientinloggningen kräver bara användarnamn och lösenord. | Lärarens exempelflöde (Data flows.pdf), U-009 | TH-001, DF-1 ② | Låg | Fel control föreslås om inloggningen redan har stark autentisering. | Alla | Fråga klienten hur patienter loggar in (U-009) | Open · 2026-12-16 |
| U-013 | Unknown | Vilket skydd mot överbelastning och vilka krav på tillgänglighet finns i dag, till exempel i avtalet med IT-leverantören? | TH-003 | U-005, A03 | – | Vi kan inte bedöma sannolikheten för TH-003. | Alla | Fråga klienten och be att få se avtalet | Open · 2026-12-16 |
| U-014 | Unknown | Finns det en reservrutin så att patienter kan nå MediNova när portalen inte fungerar? | TH-003 | A03, U-006 | – | Vi kan inte bedöma konsekvensen av TH-003. | Alla | Fråga klienten | Open · 2026-12-16 |
| E-009 | Evidence | Asset diagram från canvas är underlag för STRIDE analysen | Asset diagram, workshop 2026-12-16 | U-002, U-004, U-009, U-012, A-010 | Hög | – | Daniel | Används i threat records (#41) | Verified · 2026-12-16 |
| E-010 | Evidence | MediNova driver en specialistklinik med cirka 60 anställda och erbjuder digitala vårdtjänster till patienter i Sverige. | MediNova Fact Sheet.pdf | E-009 | Hög | – | Daniel | Diagram anger "Primary healthcare", vi utgår från Fact Sheet | Verified · 2026-12-17 |
| E-011 | Evidence | MediNova använder en central tjänst för identitets- och åtkomsthantering | MediNova Fact Sheet.pdf | U-009, E-009 | Hög | – | Daniel | Ta reda på om patienter loggar in via samma tjänst (U-009) | Verified · 2026-12-17 |
| E-012 | Evidence | MediNova använder Microsoft 365 och molntjänster, har ett litet eget ITteam och extern IT support. Vissa system sköts internt, andra av externa leverantörer. | MediNova Fact Sheet.pdf | U-001, U-002, E-001 | Hög | – | Daniel | Ta reda på vilka system som sköts av vem (U-001) | Verified · 2026-12-17 |
| E-013 | Evidence | Patienter kan betala vissa tjänster elektroniskt via en extern betalleverantör. | MediNova Fact Sheet.pdf | U-020, applicability | Hög | – | Daniel | Används i applicability map (PCI DSS) | Verified · 2026-12-17 |
| E-014 | Evidence | MediNova hanterar patientuppgifter, identitetsuppgifter, journaler och hälsoinformation, labb- och diagnostiska resultat, personaluppgifter, betalningsuppgifter samt användarkonton och autentiseringsdata. | MediNova Fact Sheet.pdf | Asset inventory, applicability | Hög | – | Daniel | Används i applicability map (GDPR) | Verified · 2026-12-17 |
| E-015 | Evidence | MediNovas tekniska arkitektur och dataflöden är inte fullständigt dokumenterade, och befintliga säkerhetspolicyer, certifieringar och riskhantering har inte granskats. | MediNova Fact Sheet.pdf | U-005, systemmodellen | Hög | – | Daniel | Stödjer att många flöden är antaganden | Verified · 2026-12-17 |





## 2. Evidenslogg

| Evidence ID | Observation | Källa / plats | Insamlad av / datum | Tillförlitlighet | Relaterade ID | Kommentar |
|---|---|---|---|---|---|---|
| E-001 | MediNova har outsourcad IT-drift. | Kursguide avsnitt 2 / MediNova card | [namn] · 2026-12-07 | Hög | A-001, U-001 | Ansvarsfördelningen framgår inte. |
| E-002 | MediNova har patientportal och elektroniska patientjournaler. | Kursguide avsnitt 2 / MediNova card | [namn] · 2026-12-07 | Hög | A-002, U-002 | Var data lagras och hur systemen hänger ihop framgår inte. |
| E-003 | Klienten visste inte vem som har tillgång till system och patientinformation, eller hur IT-leverantörens åtkomst ser ut. | Client statement, klientintervju Boiler Room 7/12 | Rrezart · 2026-12-07 | Medel | A-001, A-003, U-001, U-003, U-004 | Att klienten inte visste betyder inte att ingen på MediNova vet. Det kan ändå tyda på oklart ansvar. |
| E-004 | Klienten uppgav att verksamheten växer, att de hanterar känslig patientinformation och att IT-leverantören säger att systemen är säkra. | Client statement, Workshop 2 (lärarens chatt) 9/12 | Philip · 2026-12-09 | Hög | A-004, U-005 | Påståendet om säkra system kommer från leverantören och är inte verifierat. Ledningen vill veta om skyddet räcker. |
| E-005 | Personalen har använt publika GenAI-verktyg i cirka tre år utan känd policy eller avtal med leverantörerna. | Client demo + lärarens chatt, Workshop 2 9/12 | Philip · 2026-12-09 | Medel | A-005, U-007, U-008 | Ljudet under demon var otydligt, så uppgiften bygger delvis på lärarens sammanfattning. Utgör ett okontrollerat externt beroende. |
| E-006 | MediNova bedriver verksamhet i fyra regioner och har kopplingar mot 1177 och Försäkringskassan. | Client briefing, Workshop 2 9/12 | Philip · 2026-12-09 | Hög | U-010 | Exakt uppdelning av kliniker, system och ansvarsgränser mellan regionerna framgår inte ännu. |
| E-007 | MediNova har uppkopplad diagnostikutrustning. | Kursguide avsnitt 2; Boiler Room 7/12 bild 9 | Daniel · 2026-12-10 | Hög | A-008 | Hur den är uppkopplad och vart datan går framgår inte. |
| E-008 | Klienten säger att patientuppgifter ibland har setts av personer som inte borde ha tillgång, och att patienter märkt det via portalen. | Client statement, klientbriefing 9/12 | Philip · 2026-12-15 | Hög | DF-1, DF-2, A-001, A-009, U-012 | Fråga hur det upptäcktes. |
| E-009 | Evidence | Asset diagram från canvas är underlag för STRIDE analysen | Asset diagram, workshop 2026-12-16 | U-002, U-004, U-009, U-012, A-010 | Hög | – | Daniel | Används i threat records (#41) | Verified · 2026-12-16 |
| E-010 | Evidence | MediNova driver en specialistklinik med cirka 60 anställda och erbjuder digitala vårdtjänster till patienter i Sverige. | MediNova Fact Sheet.pdf | E-009 | Hög | – | Daniel | Diagram anger "Primary healthcare", vi utgår från Fact Sheet | Verified · 2026-12-17 |
| E-011 | Evidence | MediNova använder en central tjänst för identitets- och åtkomsthantering | MediNova Fact Sheet.pdf | U-009, E-009 | Hög | – | Daniel | Ta reda på om patienter loggar in via samma tjänst (U-009) | Verified · 2026-12-17 |
| E-012 | Evidence | MediNova använder Microsoft 365 och molntjänster, har ett litet eget ITteam och extern IT support. Vissa system sköts internt, andra av externa leverantörer. | MediNova Fact Sheet.pdf | U-001, U-002, E-001 | Hög | – | Daniel | Ta reda på vilka system som sköts av vem (U-001) | Verified · 2026-12-17 |
| E-013 | Evidence | Patienter kan betala vissa tjänster elektroniskt via en extern betalleverantör. | MediNova Fact Sheet.pdf | U-020, applicability | Hög | – | Daniel | Används i applicability map (PCI DSS) | Verified · 2026-12-17 |
| E-014 | Evidence | MediNova hanterar patientuppgifter, identitetsuppgifter, journaler och hälsoinformation, labb- och diagnostiska resultat, personaluppgifter, betalningsuppgifter samt användarkonton och autentiseringsdata. | MediNova Fact Sheet.pdf | Asset inventory, applicability | Hög | – | Daniel | Används i applicability map (GDPR) | Verified · 2026-12-17 |
| E-015 | Evidence | MediNovas tekniska arkitektur och dataflöden är inte fullständigt dokumenterade, och befintliga säkerhetspolicyer, certifieringar och riskhantering har inte granskats. | MediNova Fact Sheet.pdf | U-005, systemmodellen | Hög | – | Daniel | Stödjer att många flöden är antaganden | Verified · 2026-12-17 |


## 3. Antagandelogg
| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
|---|---|---|---|---|---|---|
| A-001 | IT-leverantören administrerar identitetsplattformen. | E-001, E-003 | Låg | Fel ansvarig kontaktas vid incident. | Klientfråga (U-001, U-003) och avtal/RACI. | [namn] · Open |
| A-002 | Patientinformation lagras i journalsystemet och visas för patienter via patientportalen. | E-002 | Låg | Dataflöden och lagring ritas fel. | Klientfråga (U-002). | [namn] · Open |
| A-003 | Ansvaret för åtkomst mellan MediNova och IT-leverantören är inte tydligt bestämt. | E-003 | Låg | Ingen vet vem som ska agera vid incident, eller fel person får ansvaret. | Avtal med IT-leverantören och fråga till MediNovas IT-ansvarige. | Rrezart · Open |
| A-004 | IT-leverantörens påstående om att systemen är säkra är ännu inte bekräftat eller granskat. | E-004 | Låg | Vi riskerar att överskatta skyddsnivån om vi utgår från att systemen är säkra utan underlag. | Klientfråga (U-005) samt granskning av avtal, revisioner och säkerhetsrapporter. | Philip · Open |
| A-005 | Personal kan mata in känsliga patientuppgifter i externa GenAI-verktyg. | E-005 | Låg | Röjande av patientdata och brott mot PDL missas i riskbedömningen. | Klientfråga (U-008) om hur verktygen används i vardagen. | Philip · Open |
| A-006 | Patienten loggar in i patientportalen för att se provsvar, via inloggning → identitetskontroll → hämtning från lagring. | E-002, vanligt mönster för patientportaler | Låg | Fel flöde ritas och fel hot analyseras. | Klientfråga (U-009, U-011). | Daniel · Open |
| A-007 | IT-leverantören driftar patientportalen. | E-001 | Låg | Trust boundary dras fel. | Klientfråga (U-001, U-004). | Daniel · Open |
| A-008 | Provsvar som patienten ser kommer från MediNovas diagnostikutrustning och lagras tillsammans med patientinformationen. | E-007, A-002 | Låg | Externa labb eller integrationer missas. | Klientfråga. | Daniel · Open |
| A-009 | Behörigheterna i journalsystemet är bredare än vad personalen behöver. | E-008, patientdatalagen 4 kap. 2 § | Medel | Risk för obehörig åtkomst och brott mot PDL 4 kap. 2 § om behörigheter inte begränsas till vad som krävs för arbetet. | Begränsade rollbaserade behörigheter (RBAC) och dokumenterad behörighetsstyrning hos MediNova/IT-leverantören. | Philip · 2026-12-15 |
| A-010 | Patientinloggningen kräver bara användarnamn och lösenord. | Lärarens exempelflöde (Data flows.pdf), U-009 | Låg | Fel control föreslås om inloggningen redan har stark autentisering. | Klientfråga (U-009). | Daniel · REJECTED |

## 4. Unknowns-logg
| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
|---|---|---|---|---|---|---|
| U-001 | Vad sköts av IT-leverantören och vad sköter MediNova själva? | Avgör trust boundaries, externa beroenden och senare leverantörsrisk. | Hög | MediNova ledning / IT-leverantör | 2026-12-14 | In progress: Delvis besvarad E-012 |
| U-002 | Var sparas patientinformation och vilka system använder den informationen? | Grunden för systemdiagram, dataflöden och var känslig data passerar trust boundaries. | Hög | MediNova IT-kontakt / IT-leverantör | 2026-12-14 | In progress |
| U-003 | Vem har tillgång till vilken information, och vem bestämmer behörigheten? | Påverkar IAM-analys, ansvarsfördelning och vem som fattar beslut vid incident. | Hög | MediNova ledning / IT-leverantör | 2026-12-14 | In progress: frågan ställd 7/12, klienten kunde inte svara (E-003) |
| U-004 | Vilken åtkomst har IT-leverantören till MediNova, till exempel fjärråtkomst eller adminbehörighet? | Behövs för att rita gränsen mot IT-leverantören och bedöma leverantörsrisk. | Hög | IT-leverantör / avtal | 2026-12-14 | In progress |
| U-005 | Vad bygger IT-leverantören sitt påstående om "säkra system" på? Finns revisioner, tester eller rapporter? | Hela riskbedömningen hänger på om leverantörens skydd faktiskt stämmer och är verifierat. | Hög | MediNova ledning / IT-leverantör | 2026-12-14 | Öppen (E-004) |
| U-006 | Har MediNova vårdavtal med en region så att vårdgarantin gäller dem? | Avgör hur allvarligt ett driftstopp är juridiskt och avtalsmässigt (relevans ≠ tillämplighet). | Medel | MediNova ledning | 2026-12-14 | Öppen |
| U-007 | Vilka GenAI-verktyg används i verksamheten, av vilka roller och till vad? Finns riktlinjer eller avtal? | Visar omfattningen av ett okontrollerat externt beroende och vilka leverantörer som berörs. | Hög | MediNova ledning / personal | 2026-12-14 | Öppen (E-005) |
| U-008 | Matas patientuppgifter eller annan skyddsvärd data in i GenAI-verktygen i dag? | Avgör om patientdata redan röjs utanför MediNovas kontroll och om PDL berörs. | Hög | MediNova ledning / personal | 2026-12-14 | Öppen (E-005) |
| U-009 | Hur identifieras patienten i portalen, och sker inloggningen internt eller via extern tjänst? | Avgör var identiteten kontrolleras och vilken trust boundary som passeras. | Hög | MediNova / IT-leverantör | 2026-12-14 | In progress | 
| U-010 | Hur ser verksamheten, systemkopplingarna och integrationsansvaret ut mellan de fyra regionerna, 1177 och Försäkringskassan? | Avgör gränsdragning, externa beroenden och skyddsbehov i nätverket mellan regionerna. | Medel | MediNova ledning / IT-leverantör | 2026-12-14 | 2026-12-14 | Öppen (E-006) |
| U-011 | Hur säkerställs att en patient bara kan se sina egna provsvar? | Autentisering ≠ auktorisering; avgör risken för röjande av andras provsvar. | Hög | MediNova / IT-leverantör | 2026-12-14 | Öppen |
| U-012 | Loggas vem som öppnar vilken journal och vilket provsvar, och granskar någon loggarna? | Utan åtkomstloggar och logguppföljning kan obehörig läsning inte spåras eller utredas enligt PDL 4 kap. 2 §. | Hög | MediNova / IT-leverantör | 2026-12-19 | In progress (E-008) |
| U-013 | Hur sker auktorisering och rollseparation (RBAC) i journalsystemet och patientportalen ned till databasnivå? | Utan verifierad åtkomstkontroll på datanivå kan obehöriga läsa journaler eller provsvar. | Hög | MediNova / IT-leverantör | 2026-12-19 | Öppen (E-008, A-009) |
| U-014 | Hur ser datautbytet och integrationsansvaret ut mot externa system (1177, Försäkringskassan, M365, betaltjänst och diagnostik)? | Externa kopplingar saknas i v1 av systemmodellen och kan innebära oupptäckta angreppsytor och dataflöden. | Medel | MediNova / IT-leverantör | 2026-12-19 | Öppen (U-010) |
| U-015 | Unknown | Vilket skydd mot överbelastning och vilka krav på tillgänglighet finns i dag, till exempel i avtalet med IT-leverantören? | TH-003 | U-005, A03 | – | Vi kan inte bedöma sannolikheten för TH-003. | Alla | Fråga klienten och be att få se avtalet | Open · 2026-12-16 |
| U-016 | Unknown | Finns det en reservrutin så att patienter kan nå MediNova när portalen inte fungerar? | TH-003 | A03, U-006 | – | Vi kan inte bedöma konsekvensen av TH-003. | Alla | Fråga klienten | Open · 2026-12-16 |

## 5. Veckovis review
- [ ] Vilka nya evidensposter har tillkommit och vilka tidigare slutsatser påverkas?
- [ ] Vilka antaganden har verifierats, avfärdats eller behöver revideras?
- [ ] Vilka unknowns blockerar analys eller beslut?
- [ ] Vilken post har högst kombination av påverkan och osäkerhet?
- [ ] Vilka risker, beslut eller åtgärder behöver uppdateras i det levande dokumentet?
- [ ] Kan en utomstående följa kedjan från källa till slutsats?

## Statusvärden
| Open | In progress | Verified | Rejected | Closed |
|---|---|---|---|---|
| Obehandlad | Aktiv kontroll | Bekräftad | Avfärdad | Hanterad och spårad |

**Säkerhetsgrad:** Hög = direkt och verifierbar källa. Medel = rimligt stöd men viss osäkerhet. Låg = indirekt stöd eller väsentliga luckor.
