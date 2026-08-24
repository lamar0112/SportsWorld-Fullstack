# Sports World — DS3103 Webutvikling-eksamen

Fullstack webapplikasjon laget som gruppeeksamen i emnet **DS3103 Webutvikling** ved Høyskolen Kristiania, høsten 2025. Gruppe 46.

En administrasjonsløsning for en idrettsagentur: registrere og redigere utøvere og arenaer, laste opp bilder, og holde oversikt over økonomi (lån/finansiering) knyttet til utøverne, med et eget dashboard.

## Funksjonalitet

- **Utøvere:** registrere nye utøvere, redigere eksisterende, og en egen admin-oversikt over alle utøvere.
- **Arenaer:** registrere og redigere arenaer/venues, med egen visningsside.
- **Dashboard:** samlet oversikt over data i systemet.
- **Bildeopplasting:** laste opp bilder knyttet til utøvere/arenaer via eget API-endepunkt.
- **Finans:** modellering av lån/finansiering (`LoanRequest`, `Finance`) knyttet til utøvere.

## Teknologier

**Frontend (`Football/football`):**
- React 19 + TypeScript, bygget med Vite
- React Router for navigasjon mellom sider
- Tailwind CSS for styling
- Axios mot backend-API-et

**Backend (`FootballAPI`):**
- ASP.NET Core Web API (C#)
- Entity Framework-basert datalag (`Context`, `Models`, `Interfaces`) mot en SQLite-database
- Egne controllere for utøvere, arenaer, finans og bildeopplasting

## Hva jeg lærte

- Bygge en fullstack-løsning der frontend (React/TS) og backend (.NET Web API) er separate prosjekter som snakker sammen via REST.
- Strukturere et .NET API med interfaces og en egen context-klasse for å holde datalaget ryddig og testbart.
- Håndtere skjema for registrering/redigering av data (utøvere, arenaer) med validering på begge sider.
- Bildeopplasting fra frontend til et dedikert API-endepunkt.

## Kjøre prosjektet lokalt

**Backend:**
```bash
cd FootballAPI
dotnet restore
dotnet run
```

**Frontend:**
```bash
cd Football/football
npm install
npm run dev
```

## Kontekst

Eksamensbesvarelsen ble levert i gruppe. Denne repoen inneholder min kopi av gruppens felles kode.
