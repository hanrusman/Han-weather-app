# Han-weather-app

Weerdashboard voor Nederland: vijf weermodellen naast elkaar, regenradar,
KNMI-waarschuwingen en Stookwijzer. Opbouw, omgevingsvariabelen en
ontwikkelcommando's staan in `CLAUDE.md`.

## Automatische updates

Dependabot houdt de afhankelijkheden bij; kleine updates mergen vanzelf als de
CI groen is. Wat op `main` staat, wordt 's nachts opnieuw gebouwd en uitgerold.

**Wat er vanzelf gebeurt**

- Elke maandagochtend versie-updates (`.github/dependabot.yml`), pas 5 dagen na
  een release (14 bij een major). Patch en minor zitten per map in één PR.
- Beveiligingsupdates komen meteen, zonder wachttijd.
- PR's met alleen patch- en minor-updates in `backend/` en `frontend/` krijgen
  auto-merge (`.github/workflows/dependabot-automerge.yml`) en mergen zodra de
  drie CI-checks groen zijn. Ook `0.x`-versies tellen zo: `0.115` naar `0.116`
  is minor.

**Wat voor jou blijft**: major-updates, het Dockerfile (Node-versie), GitHub
Actions en de root (Playwright, de e2e-tests draait de CI niet).

**Wat de CI dekt** (`.github/workflows/ci.yml`): voor backend en frontend
typecheck, unit-tests en build; en het Docker-image bouwen, starten en
`/api/config` en de hoofdroute opvragen. Niet gedekt: de e2e-tests, echte
aanroepen naar Open-Meteo, KNMI en Stookwijzer, en het klikken door de UI.

**Pauzeren**

Geen nieuwe auto-merges meer:

```bash
gh workflow disable dependabot-automerge.yml
```

Wat al klaarstaat om te mergen ook intrekken:

```bash
gh pr list --repo hanrusman/Han-weather-app --author "app/dependabot" --json number --jq '.[].number' | xargs -I{} gh pr merge {} --repo hanrusman/Han-weather-app --disable-auto
```

Weer aanzetten met `gh workflow enable dependabot-automerge.yml`. Een PR die
intussen openstond pak je op met een commentaar `@dependabot rebase`.

Eén PR tegenhouden: `gh pr merge <nr> --disable-auto`, of commentaar
`@dependabot ignore this major version` (of `minor`, `dependency`). Geen nieuwe
versie-PR's meer: zet bij een ecosysteem `open-pull-requests-limit: 0` in
`dependabot.yml`.

**Instellingen op GitHub**: de workflow weigert te mergen zolang de drie checks
(`Backend (typecheck + tests + build)`, `Frontend (typecheck + tests + build)`,
`Docker (bouwen + starten)`) niet verplicht zijn in de branch protection van
`main`. Het moet klassieke branch protection zijn (geen ruleset), want die leest
hij uit. Wijzig je de naam van een CI-job, pas dan ook de protection en de
workflow aan.
