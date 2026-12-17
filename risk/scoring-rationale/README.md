# Scoring rationale – Risk Register v1

Motivering till poängen i [risk-register-v1.xlsx](../risk-register-v1.xlsx). Skalan är lärarens Risk Scoring Rubric: Likelihood × Impact, 1–5 vardera. Poängen är uppskattningar, inte mätningar. De bygger på det vi vet om MediNova i dag och ska bedömas om när ny evidens eller nya kontroller kommer fram.

## Så har vi bedömt
- **Likelihood:** hur realistiskt scenariot är, med hänsyn till kända svagheter och befintliga kontroller. När kontrollerna är okända har vi inte antagit att de finns.
- **Impact:** konsekvensen för patienter, vården, informationen och MediNovas lagkrav.
- **Priority:** 1–4 Low, 5–9 Moderate, 10–16 High, 17–25 Critical.
- En låg poäng betyder inte att risken kan ignoreras, särskilt när patientsäkerhet eller lagkrav berörs.

## R-001: Patienter kan se andras provsvar (TH-002)
**Likelihood 3 × Impact 5 = 15, High**

- **Varför Likelihood 3 (Possible):** svagheten finns i lärarens scenario B och i vår modell (DF-1 ③), men vi vet inte om journalsystemet kontrollerar att posten tillhör patienten (U-011, U-013). Vi vet inte heller om den har utnyttjats. Det räcker med ett vanligt patientkonto, så det är realistiskt.
- **Varför Impact 5 (Severe):** felet kan ge åtkomst till många patienters hälsodata, inte bara en. Det kan bryta mot patientdatalagen och GDPR, och MediNova kan behöva anmäla en personuppgiftsincident till IMY.
- **Vad skulle ändra poängen:** om loggar visar att felet har utnyttjats, eller att det hänger ihop med E-008, blir Likelihood 4–5 och risken Critical (20–25). Om MediNova kan visa att kontrollen redan finns sjunker Likelihood.
- **Varför treatment Minska:** felet går att åtgärda tekniskt med en kontroll per begäran. Stark inloggning (MFA) hjälper inte, eftersom patienten redan är legitimt inloggad.

## R-002: Någon loggar in som en patient med stulet lösenord (TH-001)
**Likelihood 2 × Impact 3 = 6, Moderate**

- **Varför Likelihood 2 (Unlikely):** angriparen måste först få tag på en viss patients lösenord, till exempel genom nätfiske, och det måste göras för varje konto. Det är ett tydligt hinder. Vi vet inte hur patienter loggar in i dag (U-009), och att bara lösenord krävs är ett antagande från lärarens exempelflöde (A-010).
- **Varför Impact 3 (Moderate):** en patients provsvar röjs åt gången. Det är känsliga uppgifter, men exponeringen är begränsad till ett konto per angrepp.
- **Vad skulle ändra poängen:** om inloggningen bara kräver lösenord, eller om nätfiske mot patienter har förekommit, blir Likelihood 3–4. Om många konton kapas samtidigt blir Impact 4. Då kan risken bli High (12–16). Om patienter redan loggar in med e-legitimation sjunker Likelihood till 1.
- **Varför treatment Minska:** stark inloggning gör att ett stulet lösenord inte räcker. Larm vid ovanliga inloggningar gör att det upptäcks om det ändå händer.

## R-003: Patientportalen överbelastas (TH-003)
**Likelihood 3 × Impact 3 = 9, Moderate**

- **Varför Likelihood 3 (Possible):** överbelastningsattacker är vanliga och kräver ingen inloggning. Vi vet inte vilket skydd som finns (U-005, U-015).
- **Varför Impact 3 (Moderate):** bokningar och provsvar försenas och receptionen måste boka manuellt, men störningen är övergående, journalsystemet påverkas inte och ingen data läcker. Det motsvarar lärarens scenario A.
- **Vad skulle ändra poängen:** om störningen kan pågå i flera dagar, eller drabbar journalsystemet, kan patientsäkerheten påverkas och Impact höjas. Om det finns en reservrutin (U-016) minskar konsekvensen.
- **Varför treatment Minska:** skydd hos IT-leverantören minskar sannolikheten, och en reservrutin minskar konsekvensen.

## Varför R-003 ligger före R-002
R-003 har 9 och R-002 har 6. Ett överbelastningsangrepp kräver ingen inloggning och är vanligt, medan R-002 kräver att angriparen först får tag på en viss patients lösenord. R-002 kan ändå bli högre om det visar sig att bara lösenord krävs (A-010).

## Begränsningar
- Rubriken är en förenklad undervisningsmodell, inte en standard.
- Vi känner inte till MediNovas befintliga kontroller, så Likelihood kan vara för hög eller för låg.
- Residual risk i registret är preliminär och bedöms om efter att kontrollerna är införda och testade.
