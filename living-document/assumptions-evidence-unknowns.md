# Assumptions, Evidence & Unknowns Log

Mall för ett spårbart och evidensbaserat säkerhetsarbete i MediNova-fallet.

| Team | Mössen | Week / sprint | Vecka 1 – Preparation I |
|---|---|---|---|
| **Date** | 2026-12-07 | **Case owner** | [namn] |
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
| E-001 | Evidence | MediNova har outsourcad IT-drift. | Kursguide avsnitt 2 / MediNova card | U-001, A-001 | Hög | – | [namn] | Kartlägg ansvarsfördelning via U-001 | Verified · 2026-12-07 |
| E-002 | Evidence | MediNova har patientportal och elektroniska patientjournaler. | Kursguide avsnitt 2 / MediNova card | U-002, A-002 | Hög | – | [namn] | Kartlägg lagring och dataflöden via U-002 | Verified · 2026-12-07 |
| A-001 | Assumption | IT-leverantören administrerar identitetsplattformen (användarkonton och behörigheter). | E-001, E-003 | U-001, U-003 | Låg | Fel ansvarig kontaktas vid incident; trust boundaries ritas fel. | [namn] | Klienten kunde inte svara (E-003). Kolla avtal och fråga IT-leverantören. | Open · 2026-12-07 |
| A-002 | Assumption | Patientinformation lagras i journalsystemet och visas för patienter via patientportalen. | E-002 | U-002 | Låg | Dataflöden och var känslig data lagras ritas fel i systemmodellen. | [namn] | Fråga klienten (U-002) | Open · 2026-12-07 |
| U-001 | Unknown | Vad sköts av IT-leverantören och vad sköter MediNova själva? | Gruppens klientfrågor 7/12 | E-001, A-001, E-003, trust boundaries | – | Externa beroenden och trust boundaries blir fel. | [namn] | Frågan ställd, klienten kunde inte svara. Fråga MediNovas IT-ansvarige och IT-leverantören. | In progress · 2026-12-07 |
| U-002 | Unknown | Var sparas patientinformation och vilka system använder den informationen? | Gruppens klientfrågor 7/12 | E-002, A-002, systemöversikt, dataflöden, asset inventory | – | Systemdiagram och prioritering av tillgångar blir osäkra. | [namn] | Ställ frågan till klienten | Open · 2026-12-07 |
| U-003 | Unknown | Vem har tillgång till vilken information, och vem bestämmer behörigheten? | Gruppens klientfrågor 7/12 | A-001, E-003, IAM | – | Ansvar för behörighetsbeslut och IAM-analys blir oklart. | [namn] | Frågan ställd, klienten kunde inte svara. Fråga MediNovas IT-ansvarige och ledning. | In progress · 2026-12-07 |
| E-003 | Evidence | Klienten visste inte vem som har tillgång till system och patientinformation, eller hur IT-leverantörens åtkomst till MediNova ser ut. | Client statement, klientintervju Boiler Room 7/12 | U-001, U-003, U-004, A-001, A-003 | Medel | – | Rrezart | Ta reda på vem på MediNova som vet mest om IT. | Open · 2026-12-07 |
| A-003 | Assumption | Ansvaret för åtkomst mellan MediNova och IT-leverantören är inte tydligt bestämt. | E-003 | U-001, U-003, U-004 | Låg | Ingen vet vem som ska agera vid incident, eller fel person får ansvaret. | Rrezart | Be att få se avtalet med IT-leverantören. | Open · 2026-12-07 |
| U-004 | Unknown | Vilken åtkomst har IT-leverantören till MediNova, till exempel fjärråtkomst eller adminbehörighet? | E-003 | A-001, A-003, trust boundaries | – | Gränsen mot IT-leverantören ritas fel i systemdiagrammet. | Rrezart | Fråga IT-leverantören och kolla avtalet. | Open · 2026-12-07 |

| E-004 | Evidence | Klienten uppger att verksamheten växer, att de hanterar känslig patientdata och att IT-leverantören hävdar att systemen är säkra – ledningen vill veta om skyddet räcker. | Klientuttalande, Workshop 2, 2026-12-09 (lärarens chatt) | A-004, U-005 | Hög | – | Philip | Använd i organisationsöversikten | Verified · 2026-12-09 |
| E-005 | Evidence | Personalen har använt publika GenAI-verktyg i cirka tre år utan känd policy eller avtal med leverantörerna. | Klientdemo + lärarens chatt, Workshop 2, 2026-12-09 | A-005, U-007, U-008 | Medel | – | Philip | Ta reda på omfattning (U-007) | Verified · 2026-12-09 |
| E-008 | Evidence | MediNova bedriver verksamhet i fyra regioner och har kopplingar mot 1177 och Försäkringskassan. | Klientbriefing, Workshop 2, 2026-12-09 | U-010 | Hög | – | Philip | Använd i verksamhetsöversikten | Verified · 2026-12-09 |
| A-004 | Assumption | IT-leverantörens påstående om att systemen är säkra är ännu inte bekräftat eller granskat. | E-004 | U-005, A02 | Låg | Risk att vi överskattar skyddsnivån om vi tar påståendet som fakta. | Philip | Fråga vad påståendet bygger på (U-005) | Open · 2026-12-09 |
| A-005 | Assumption | Personal kan mata in känsliga patientuppgifter i externa GenAI-verktyg. | E-005 | A01, U-008 | Låg | Risk att röjande av patientdata och brott mot PDL missas i analysen. | Philip | Fråga klienten (U-008) | Open · 2026-12-09 |
| U-005 | Unknown | Vad bygger IT-leverantören sitt påstående om "säkra system" på? Finns revisioner, tester eller rapporter? | E-004 | A-004, A02 | – | Hela riskbilden kan bli missvisande. | Philip | Fråga klienten | Open · 2026-12-09 |
| U-006 | Unknown | Har MediNova vårdavtal med en region så att vårdgarantin gäller dem? | Lärarens tips, Workshop 2 | A03 | – | Kan göra att vi bedömer konsekvensen av driftstopp fel. | Philip | Fråga klienten; kontrollera officiell källa | Open · 2026-12-09 |
| U-007 | Unknown | Vilka GenAI-verktyg används i verksamheten, av vilka roller och till vad? Finns riktlinjer eller avtal? | E-005 | A01, A02 | – | Vi vet inte hur stort beroendet och riskexponeringen är. | Philip | Fråga klienten | Open · 2026-12-09 |
| U-008 | Unknown | Matas patientuppgifter eller annan skyddsvärd data in i GenAI-verktygen i dag? | E-005 | A-005, A01 | – | Kan innebära röjande av patientuppgifter utanför MediNovas kontroll. | Philip | Fråga klienten | Open · 2026-12-09 |
| U-010 | Unknown | Hur ser verksamheten, systemkopplingarna och integrationsansvaret ut mellan de fyra regionerna, 1177 och Försäkringskassan? | E-008 | A01, A03 | – | Vi kan missa externa beroenden och angreppsytor mellan regionerna. | Philip | Fråga klienten / IT-leverantören | Open · 2026-12-09 |

## 2. Evidenslogg
| Evidence ID | Observation | Källa / plats | Insamlad av / datum | Tillförlitlighet | Relaterade ID | Kommentar |
|---|---|---|---|---|---|---|
| E-001 | MediNova har outsourcad IT-drift. | Kursguide avsnitt 2 / MediNova card | [namn] · 2026-12-07 | Hög | A-001, U-001 | Ansvarsfördelningen framgår inte. |
| E-002 | MediNova har patientportal och elektroniska patientjournaler. | Kursguide avsnitt 2 / MediNova card | [namn] · 2026-12-07 | Hög | A-002, U-002 | Var data lagras och hur systemen hänger ihop framgår inte. |
| E-003 | Klienten visste inte vem som har tillgång till system och patientinformation, eller hur IT-leverantörens åtkomst ser ut. | Client statement, klientintervju Boiler Room 7/12 | Rrezart · 2026-12-07 | Medel | A-001, A-003, U-001, U-003, U-004 | Att klienten inte visste betyder inte att ingen på MediNova vet. Det kan ändå tyda på oklart ansvar. |

| E-004 | Klienten uppger att de växer, hanterar känslig patientinformation och att IT-leverantören säger att systemen är säkra – ledningen vill veta om skyddet räcker. | Klientuttalande, Workshop 2 (lärarens chatt) | Philip · 2026-12-09 | Hög | A-004, U-005 | Påståendet om säkra system kommer från leverantören och är inte verifierat. |
| E-005 | Personalen har använt publika GenAI-verktyg i cirka tre år utan känd policy eller avtal. | Klientdemo + lärarens chatt, Workshop 2 | Philip · 2026-12-09 | Medel | A-005, U-007, U-008 | Ljudet under demon var otydligt; bygger delvis på lärarens sammanfattning. |
| E-008 | MediNova finns i fyra regioner och använder integrationer mot 1177 och Försäkringskassan. | Klientbriefing, Workshop 2 | Philip · 2026-12-09 | Hög | U-010 | Exakt uppdelning av system per region behöver klargöras. |

## 3. Antagandelogg
| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
|---|---|---|---|---|---|---|
| A-001 | IT-leverantören administrerar identitetsplattformen. | E-001, E-003 | Låg | Fel ansvarig kontaktas vid incident. | Klientfråga (U-001, U-003) och avtal/RACI. | [namn] · Open |
| A-002 | Patientinformation lagras i journalsystemet och visas för patienter via patientportalen. | E-002 | Låg | Dataflöden och lagring ritas fel. | Klientfråga (U-002). | [namn] · Open |
| A-003 | Ansvaret för åtkomst mellan MediNova och IT-leverantören är inte tydligt bestämt. | E-003 | Låg | Ingen vet vem som ska agera vid incident, eller fel person får ansvaret. | Avtal med IT-leverantören och fråga till MediNovas IT-ansvarige. | Rrezart · Open |

| A-004 | IT-leverantörens påstående om att systemen är säkra är ännu inte bekräftat. | E-004 | Låg | Vi riskerar att överskatta skyddsnivån. | Fråga vad påståendet grundas på (U-005). | Philip · Open |
| A-005 | Personal kan mata in patientuppgifter i externa GenAI-verktyg. | E-005 | Låg | Röjande av patientdata missas i analysen. | Klientfråga (U-008). | Philip · Open |

## 4. Unknowns-logg
| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
|---|---|---|---|---|---|---|
| U-001 | Vad sköts av IT-leverantören och vad sköter MediNova själva? | Avgör trust boundaries, externa beroenden och senare leverantörsrisk. | Hög | MediNova ledning / IT-leverantör | 2026-12-14 | In progress: frågan ställd 7/12, klienten kunde inte svara (E-003) |
| U-002 | Var sparas patientinformation och vilka system använder den informationen? | Grunden för systemdiagram, dataflöden och var känslig data passerar trust boundaries. | Hög | MediNova IT-kontakt / IT-leverantör | 2026-12-14 | Öppen |
| U-003 | Vem har tillgång till vilken information, och vem bestämmer behörigheten? | Påverkar IAM-analys, ansvarsfördelning och vem som fattar beslut vid incident. | Hög | MediNova ledning / IT-leverantör | 2026-12-14 | In progress: frågan ställd 7/12, klienten kunde inte svara (E-003) |
| U-004 | Vilken åtkomst har IT-leverantören till MediNova, till exempel fjärråtkomst eller adminbehörighet? | Behövs för att rita gränsen mot IT-leverantören och bedöma leverantörsrisk. | Hög | IT-leverantör / avtal | 2026-12-14 | Öppen (E-003) |

| U-005 | Vad bygger IT-leverantören sitt påstående om "säkra system" på? | Hela riskbedömningen hänger på om skyddet faktiskt stämmer. | Hög | MediNova ledning / IT-leverantör | 2026-12-14 | Öppen |
| U-006 | Har MediNova avtal med en region så att vårdgarantin gäller dem? | Avgör hur allvarligt ett driftstopp är (relevans ≠ tillämplighet). | Medel | MediNova ledning | 2026-12-14 | Öppen |
| U-007 | Vilka GenAI-verktyg används, av vem och till vad? Finns riktlinjer eller avtal? | Visar omfattningen av ett okontrollerat externt beroende. | Hög | MediNova ledning / personal | 2026-12-14 | Öppen |
| U-008 | Matas patientuppgifter in i GenAI-verktygen? | Avgör om patientdata redan röjs utanför MediNovas kontroll. | Hög | MediNova ledning / personal | 2026-12-14 | Öppen |
| U-010 | Hur ser systemkopplingarna ut mellan de fyra regionerna, 1177 och Försäkringskassan? | Avgör gränsdragning, externa beroenden och skyddsbehov i nätverket. | Medel | MediNova ledning / IT-leverantör | 2026-12-14 | Öppen |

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
