# SOC – Säkerhetsanalytiker, skiftarbete (Orange Cyberdefense)

**Källa:** Orange Cyberdefense, CyberSOC, Stockholm (Kungsholmen), https://jobs.orangecyberdefense.com/jobs/7168079-sakerhetsanalytiker-skiftarbete (hämtad 2026-12-08)
**Roll som undersöks:** SOC-analytiker
**Ansvarig:** Rrezart

## Markeringar i annonsen

**Responsibilities (vad man gör)**
- Hantera inkommande larm i SIEM-verktyg (Splunk och Sentinel)
- Analysera och stoppa attacker i EDR- och XDR-verktyg
- Själv bedöma och vidta åtgärder
- Dokumentera händelseförloppet vid incidenter
- Informera och ge råd till kunden
- Jaga hot och bygga eller ändra detektioner
- Sätta upp infrastruktur i nya kundmiljöer och felsöka SIEM-verktyg åt kunder

**Skills (vad man behöver kunna)**
- Eftergymnasial utbildning eller erfarenhet inom IT-säkerhet, IT-forensik eller nätverkssäkerhet
- Bra på att kommunicera och lösa problem
- Nyfiken, självständig och tar initiativ
- Svenska och engelska
- Svenskt medborgarskap för säkerhetsprövning, och treskift

**Recurring terms (återkommande begrepp)**
- Larm, SIEM, EDR/XDR, detektion, incident, kund

## HR to Human

| Annonsen säger | Mänsklig översättning | Evidens (vad visar att rollen gör detta?) |
|---|---|---|
| "Jaga hot proaktivt" | Man ska inte bara vänta på att ett larm går, utan själv leta efter tecken på intrång. | Annonsen listar också "Bygg eller modifiera detektioner", alltså att man förbättrar det som larmar. |
| "Utvärdera och vidta självständigt potentiella åtgärder" | Man måste själv kunna avgöra vad som är farligt och agera, även på natten när ingen chef är där. | Rollen är treskift, och man ska själv "analysera och mitigera attacker". |

## Oväntat ansvar
- Jag trodde att rollen bara handlade om att titta på larm. Men man ska också sätta upp teknik hos nya kunder och hjälpa dem att felsöka SIEM-verktyget. Det är alltså både analys och kundsupport.

## Vad rollen faktiskt gör (med egna ord)

En SOC-analytiker upptäcker och utreder hot med hjälp av loggar, avgör vad som är på riktigt och ser till att rätt person får veta och kan agera. Rollens kärnfråga är: vad händer just nu, och vilken evidens finns? SOC bestämmer inte om stora åtgärder, till exempel att stänga en tjänst. Det beslutet tar ledningen.

Jag valde rollen eftersom den ligger närmast det jag vill jobba med. I kurs 2 byggde jag detektioner i Wazuh för brandväggens nekade trafik, triagerade larm enligt en playbook och höll isär observation och slutsats i triageloggen.

**Koppling till MediNova:** Min fråga till klienten är vilka loggar de samlar in och vem som tittar på larmen, de själva eller IT-leverantören. Utan loggar kan en SOC inte se något. Frågan hänger ihop med U-003 och U-004 i A/E/U-loggen.
