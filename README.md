# bomlo-bigquery-terraform

Terraform-scripts for å opprette BigQuery-ressurser for Team SAS

## Hva repoet setter opp

Ressursene ligger i `dev/` og `prod/`, med felles moduler i `modules/`. GitHub Actions kjører `terraform plan` og
`terraform apply` for begge miljøene ved push til main.

- **Datastreams** som kopierer databaser fra Postgres til BigQuery: spaghet, spre-styringsinfo og dataproduktet
  førstegangsbehandling (bare spre-styringsinfo i dev). Med dem følger nettverk, en proxy-VM, hemmeligheter og
  varsler til Slack når en stream sender svært få hendelser eller får hendelser den ikke støtter.
- **BigQuery-koblinger** til Postgres-databasene til blant andre Spesialist, Spare, Spedisjon og spaghet, så vi kan
  spørre direkte mot dem fra BigQuery. En planlagt spørring henter data fra spaghet til BigQuery.
- **Views for Team Sak** med saksbehandlingsstatistikk, basert på dataene fra spre-styringsinfo.
- **Et datasett koblet til sikkerloggene** i GCP-logging, så de kan søkes i fra BigQuery.
- **Bøtter** for Terraform-state og dbt-state, og en workload identity-pool som lar
  [sp-dbt](https://github.com/navikt/sp-dbt) kjøre mot BigQuery fra GitHub Actions.

## Hvordan kjøre Terraform lokalt

Denne oppskriften gjelder når state-bøtten allerede finnes, slik den gjør i dev og prod.
Du trenger [mise](https://mise.jdx.dev/getting-started.html), gcloud og tilgang til GCP-prosjektet,
state-bøtten og hemmelighetene Terraform leser.

Kjør fra roten av repoet. `mise install` installerer Terraform-versjonen i `mise.toml`, som også brukes i CI:

```sh
mise trust
mise install
gcloud auth application-default login
cd dev # Bruk prod for produksjon
mise exec -- terraform init -lockfile=readonly
mise exec -- terraform plan -out=tfplan
```

`plan` viser foreslåtte endringer uten å endre ressursene. For å se bare avvik mellom state og
ressursene i GCP kan du i stedet kjøre `mise exec -- terraform plan -refresh-only`.
Ingen av kommandoene oppretter state-bøtten.

Vanlige endringer går gjennom pull request og GitHub Actions. Hvis du må gjøre en godkjent endring lokalt,
kan du bruke planen du nettopp har gjennomgått:

```sh
mise exec -- terraform apply tfplan
```

Planfiler og state kan inneholde hemmeligheter. Ikke legg dem i Git eller del dem.

## Hvordan sette opp repo med Terraform første gang

Dette gjelder bare et nytt miljø uten state-bøtte eller eksisterende Terraform-state.
Ikke bruk oppskriften for dev eller prod som allerede er satt opp.

Opprett state-bøtten med lokal state først, og flytt deretter state til GCS.
GitHub Actions kan ikke gjøre førstegangsoppsettet, siden workflowen bruker GCS-backenden fra starten.

1. Opprett service account i GCP med permissions:

   - BigQuery Data Owner
   - Editor
   - Secret Manager Secret Accessor

   I dette repoet er det opprettet en bruker med navn `terraform` i `tbd-dev` og `tbd-prod` med disse tilgangene.

2. Opprett key for service account for hhv [dev](https://console.cloud.google.com/iam-admin/serviceaccounts?project=tbd-dev-7ff9) og [prod](https://console.cloud.google.com/iam-admin/serviceaccounts?project=tbd-prod-eacd)

   - Velg "Manage keys" fra actions for terraform-kontoen
   - Velg "Add keys" -> "Create new key" -> "Key type=JSON" -> "Create"
   - Key lagres til fil lokalt
   - Flytt filene til hjemmeområde og endre rettigheter slik: chmod go-rwx ~/tbd-terraform-\*.key

3. Legg nøkkelen i en [GitHub secret](https://github.com/navikt/sp-bigquery-terraform/settings/secrets/actions).
   Workflowen bruker `GCP_SECRET_DEV` og `GCP_SECRET_PROD`.

4. Installer Terraform med mise og logg inn med gcloud som beskrevet under
   [Hvordan kjøre Terraform lokalt](#hvordan-kjøre-terraform-lokalt), men vent med `terraform init`.
   Velg mappen for det nye miljøet.

5. Fjern midlertidig `backend "gcs"`-blokken fra miljøets `main.tf`.
   Initialiser med lokal state og lag en plan som bare oppretter state-bøtten:

   ```sh
   mise exec -- terraform init -lockfile=readonly
   mise exec -- terraform plan -target=module.google_storage_bucket -out=tfplan
   ```

   Gjennomgå planen før du kjører `mise exec -- terraform apply tfplan`.
   `-target` brukes bare for dette førstegangsoppsettet, ikke for vanlige endringer.

6. Sett tilbake GCS-backenden med navnet på den nye bøtten, og flytt lokal state til GCS:

   ```sh
   mise exec -- terraform init -migrate-state
   ```

   Bekreft kopieringen når Terraform spør. Behold lokal state til flyttingen er fullført.

7. Lag en ny plan uten `-target`, gjennomgå den og opprett resten av ressursene:

   ```sh
   mise exec -- terraform plan -out=tfplan
   mise exec -- terraform apply tfplan
   ```

8. Gjenta oppsettet for eventuelle andre nye miljøer. Først når state ligger i GCS,
   kan GitHub Actions overta kjøringen. Ikke commit den midlertidige fjerningen av backenden.

## Hvordan sette opp en datastream i GCP med terraform

Legg merke til bruken av denne svært interessante emojien👇

🥇: betyr at dette steget kan gjenbrukes for flere datastreams og er allerede på plass for `tbd-dev` og `tbd-prod`. Dvs. er du en bømlis så kan du mest sannynlig hoppe over dette steget!

### Forutsetninger

Databasen man ønsker å streame til Bigquery må være klargjort. Dette innebærer:

1. Enable logical decoding, se [her](https://github.com/navikt/helse-dataprodukter/blob/5041c1cfd9fb85fb48ea0de2e3ac3882b4e3d0b6/arbeidsgiveropplysninger/deploy/nais.yml#L37)
2. Lag en databasebruker, se [her](https://github.com/navikt/helse-dataprodukter/blob/5041c1cfd9fb85fb48ea0de2e3ac3882b4e3d0b6/arbeidsgiveropplysninger/deploy/nais.yml#L35)
3. Gi den nye brukeren og den generelle databasebrukeren riktige tilganger, se [migrering V3](https://github.com/navikt/helse-dataprodukter/blob/main/forstegangsbehandling/src/main/resources/db/migration/V3__datastream_grants.sql)
   - NB: burde gjøres i en commit etter punktet over for å unngå race condition
4. Opprett publication og replication slots, se [migrering V4](https://github.com/navikt/helse-dataprodukter/blob/main/forstegangsbehandling/src/main/resources/db/migration/V4__datastream_publication.sql)
   og [V5](https://github.com/navikt/helse-dataprodukter/blob/main/forstegangsbehandling/src/main/resources/db/migration/V5__datastream_replication.sql)

Hvis du får problemer med å kjøre testene så trengs det muligens noen endringer i testconfigen. Prøv å legge til
`"-c", "wal_level=logical"` i PostgreSQLContaineren, se [her](https://github.com/navikt/helse-dataprodukter/blob/3e4245321e3ba5bf8e221b7e7ee8581d864c9d27/arbeidsgiveropplysninger/src/test/kotlin/arbeidsgiveropplysninger/TestDatabase.kt#L18)

### Steg for å sette opp datastream

1. 🥇 Lag en VPC (Virtual Private Cloud) (f.eks. `tbd_datastream_private_vpc`)
2. 🥇 Lag en IP-range (f.eks. `tbd_datastream_vpc_ip_range`)
3. Gi databasen en private IP manuelt i GCP. NB. databasen får nedetid i dette steget 😱 (f.eks. `dataprodukt-arbeidsgiveropplysninger`)

   1. Gå til databasen i GCP
   2. Trykk _Edit_
   3. Trykk på _Connections_
   4. Huk av for _Private IP_
   5. Velg VPC-en du lagde i punkt 1.
   6. Trykk _Set up connection_ (kun første gang per prosjekt)
   7. Trykk _Enable API_ (kun første gang per prosjekt)
   8. Velg IP-range du lagde i punkt 2. (kun første gang per prosjekt)
   9. Trykk på _Create Connection_
   10. Trykk på _Save_

4. 🥇 Lag datastream private connection med vpc peering med subnet (f.eks. `tbd_datastream_private_connection`)
5. Oppsett av firewallregler og reverse proxy, gjør en av følgende punkter:

   - Hvis du har satt opp dette fra før må du legge til:
     1. Den nye databasen som proxy instance, se [her](https://github.com/navikt/bomlo-bigquery-terraform/commit/08af6cda5adfc8ee07e0d13c7a61bcfa7cdcea0f) (se bort fra det ekstra mellomrommet som snek seg inn (og ble fjernet i neste commit))
     2. Ny firewall-regel som tillater connections fra databaseporten, se [her](https://github.com/navikt/bomlo-bigquery-terraform/blob/1349486438d25d890ef5a6a2a8603e1511db5377/prod/datastream-vpc.tf#L41)
   - 🥇 Hvis du ikke har satt opp firewall regler eller laget reverse proxy må dette gjøres slik som [her](https://github.com/navikt/bomlo-bigquery-terraform/commit/08f5d25cd1956cd686874247b51608031c979f85)

   Etter å ha gjort dette må du resette proxyen, se [Stuck](#stuck)

6. Lag en secret i Secret Manager manuelt i GCP for brukeren du opprettet i [Forutsetninger](#Forutsetninger):

   1. Hent ut brukerens passord og brukernavn fra secrets i kubernetes, dette opprettet nais automatisk da brukeren ble opprettet i `nais.yml`:

   ```
   brew install jq
   kubectl -n tbd get secret <navnet på secret> -o json | jq ".data | map_values(@base64d)"
   ```

   💡 Usikker på hva secreten din heter? Du kan liste opp secrets ved å kjøre kommandoen under og begynne å lete 🔎 Ofte starter secreten med `google`, har appnavnet i seg og slutter med en hash.

   ```
   kubectl -n tbd get secrets | grep <app-navn>
   ```

   2. Gå til Secret Manager i GCP, opprett secret, skriv følgende json:

   ```
   {
        "username": "<brukernavn fra secret>",
        "password": "<passord fra secret>"
   }
   ```

   3. Lagre

7. Opprett to connection profiles, se [commit](https://github.com/navikt/bomlo-bigquery-terraform/commit/6af1542dce45ac541a670e1f07bcd3a25e98f13d):
   1. mellom database og datastream (endringene i `datastream-dataprodukt-arbeidsgiveropplysninger.tf` og `secrets.tf` i commiten)
   2. 🥇 mellom datastream og bigquery (endringene i `datastream-vpc.tf` i commiten)
8. Lag datastream (f.eks. `arbeidsgiveropplysninger_datastream`)

### Nullstille/wipe data

Dersom man i sjeldne tilfeller ønsker å nullstille og starte synkronisering av data på nytt er det erfaringsmessig\* best å slette datastream og opprette den på nytt.
Fremgangsmåten blir da:

1. Slett datastream (fra GCP-console)
2. Slett tilhørende tabeller i BigQuery (fra GCP-console)
3. Truncate tabeller i Postgres
4. Kjør terraform-bygget på nytt slik at datastream gjenopprettes

\* Backfill i kombinasjon med truncate på kildetabellene har vist seg å være litt tricky. Det kan virke som at datastreamen holder på tidligere data som har blitt truncated.

### Stuck

- Når du legger til nye proxy instances så er det behov for å resette VM-en (den finner du på GCP: Compute Engine ➡️ VM instances ➡️ trykk på din VM ➡️ trykk på reset)

## Henvendelser

Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

Interne henvendelser kan sendes via Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).
