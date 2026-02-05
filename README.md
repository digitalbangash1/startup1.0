# startup1.0

# Product Scope & Estimat – v1

## Formål
Dette dokument beskriver funktionelle use cases, teknisk scope samt estimeret
udviklingsindsats for v1 af systemet. Estimater er bevidst konservative og
overestimerede for at tage højde for usikkerhed, integrationer og opstart.

## Principper
- Backend-first
- Privacy-by-design
- Funktionelt UI (ikke design-fokus)
- Overestimeret for risikostyring
- Production-klar cloud platform

---

## Samlet overblik

| Område | Timer |
|------|------|
| UC1–UC8 (funktionalitet) | 381 |
| Cloud & Platform | 125 |
| **TOTAL** | **506 timer** |

---

## UC1 – Opret kunde

### Use Case
| Felt | Beskrivelse |
|----|------------|
| Use Case ID | UC1 |
| Primary actor | Admin |
| Secondary actor | Bruger / Konsulent |
| Preconditions | System tilgængeligt, bruger autentificeret |
| Main flow | Opret kunde → valider input → gem i database |

### Funktionelle krav
- Opret kunde
- Rediger kunde
- Deaktivér kunde
- Kunde identificeres entydigt
- Kunde kan ikke slettes permanent (soft delete)

### Estimat
| Del | Timer |
|----|------|
| Backend | 22 |
| Frontend | 10 |
| Test / buffer | 8 |
| **I alt** | **40** |

---

## UC2 – Opret samtykke på kunde

### Use Case
| Felt | Beskrivelse |
|----|------------|
| Use Case ID | UC2 |
| Primary actor | Admin |
| Secondary actor | Kunde |
| Preconditions | Kunde eksisterer |
| Main flow | Vis samtykke → accepter → gem med version |

### Alternative flows
- Kunde afviser → kunde kan ikke fortsætte
- Kunde trækker samtykke tilbage → behandling stoppes

### Funktionelle krav
- Opret samtykke
- Læs samtykke
- Træk samtykke tilbage
- Versionering af samtykketekster
- Audit af ændringer

### Estimat
| Del | Timer |
|----|------|
| Backend | 22 |
| Frontend | 10 |
| Test / compliance buffer | 8 |
| **I alt** | **40** |

---

## UC3 – Tilknyt AI-scan / rapport

### Use Case
| Felt | Beskrivelse |
|----|------------|
| Use Case ID | UC3 |
| Primary actor | Admin / Konsulent |
| Secondary actor | AI-scan system / API |
| Preconditions | Kunde + samtykke + integration |
| Main flow | Import → valider → gem → vis |

### Funktionelle krav
- Importér rapport
- Eksportér rapport
- Slet / deaktivér rapport
- Gem rapportdata struktureret
- Håndtér versionshistorik

> ⚠️ Høj integrations- og datakompleksitet

### Estimat
| Del | Timer |
|----|------|
| Backend (integration + datamodel) | 45 |
| Frontend (visning/eksport) | 12 |
| Test / fejlscenarier / buffer | 13 |
| **I alt** | **70** |

---

## UC4 – Opret kundens rutine

### Use Case
| Felt | Beskrivelse |
|----|------------|
| Use Case ID | UC4 |
| Primary actor | Admin / Konsulent |
| Secondary actor | Bruger |
| Preconditions | Kunde + samtykke + rapport |
| Main flow | Opret rutine → gem versioneret |

### Funktionelle krav
- Opret rutine
- Rediger rutine
- Slet rutine
- Vis historik
- Vis versioner

### Estimat
| Del | Timer |
|----|------|
| Backend | 25 |
| Frontend | 10 |
| Test / buffer | 8 |
| **I alt** | **43** |

---

## UC5 – Se konsulent dashboard

### Use Case
| Felt | Beskrivelse |
|----|------------|
| Use Case ID | UC5 |
| Primary actor | Konsulent |
| Secondary actor | Bruger |
| Preconditions | Kundedata eksisterer |
| Main flow | Søg → filtrér → vælg kunde |

### Funktionelle krav
- Søgning på kunder
- Filtrering af kunder
- Overblik over booking
- Overblik over rapporter
- Overblik over journal og historik
- Navigation til kundens profil

### Estimat
| Del | Timer |
|----|------|
| Backend (queries/aggregater) | 22 |
| Frontend (dashboard UI) | 16 |
| Test / performance buffer | 8 |
| **I alt** | **46** |

---

## UC6 – Opret booking system

### Use Case
| Felt | Beskrivelse |
|----|------------|
| Use Case ID | UC6 |
| Primary actor | Admin / Konsulent |
| Preconditions | – |
| Main flow | Opret booking → knyt kunde → send mail |

### Funktionelle krav
- Opret kalender
- Opret bookinger (real-time data)
- Rediger bookinger
- Slet booking
- Tilknyt booking til kundens profil
- Vis kommende og afholdte tider
- Send mails til kunden
- Send booking-bekræftelse

### Estimat
| Del | Timer |
|----|------|
| Backend (booking, overlap, mails) | 38 |
| Frontend (kalender) | 18 |
| Test / edge cases / buffer | 10 |
| **I alt** | **66** |

---

## UC7 – Opret roller

### Use Case
| Felt | Beskrivelse |
|----|------------|
| Use Case ID | UC7 |
| Primary actor | Admin |
| Secondary actor | Bruger |
| Preconditions | Bruger eksisterer |
| Main flow | Login → rolle tildelt → regler håndhæves |

### Funktionelle krav
- Opret bruger med rettigheder
- RBAC: Reader, Contributor, User Access Administrator
- Global Administrator (kun udvikler, kan ikke slettes)
- Authentication
- Authorization

### Estimat
| Del | Timer |
|----|------|
| Backend | 22 |
| Frontend | 8 |
| Test / sikkerhed | 8 |
| **I alt** | **38** |

---

## UC8 – Auditering og logning

### Use Case
| Felt | Beskrivelse |
|----|------------|
| Use Case ID | UC8 |
| Primary actor | Admin |
| Preconditions | Rettigheder givet |
| Main flow | Se logs → filtrér |

### Funktionelle krav
- Log ændringer på kunde
- Log ændringer på rapport
- Log ændringer på rutine
- Log ændringer på booking
- Vis historik og versionering
- Eksport af logs

### Estimat
| Del | Timer |
|----|------|
| Backend | 22 |
| Frontend | 8 |
| Test / datakonsistens | 8 |
| **I alt** | **38** |

---

## Cloud & Platform (EPIC)

### Scope
- Cloud infrastruktur
- Miljøer (dev/test/prod)
- CI/CD & deployment automation
- Secrets & konfiguration
- Monitoring & alerts
- Backup & restore
- Basis sikkerhed

### Estimat
| Område | Timer |
|----|------|
| Infrastruktur & miljøer | 45 |
| CI/CD & deployment | 30 |
| Security & secrets | 25 |
| Monitoring & backup | 25 |
| **I alt** | **125** |

---

## Arkitekt-note
Estimaterne er baseret på én erfaren udvikler.
Ændringer i scope eller krav vil påvirke både tidsplan og prioritering.

## Afgrænsninger, forudsætninger og arkitektoniske noter

### AI og avanceret analyse
På nuværende tidspunkt er det **ikke afklaret**, om der skal bygges eller hostes
egne AI-komponenter i cloud (fx modeller, inference services eller avanceret
databehandling).

Der er aktuelt **ikke tilstrækkeligt grundlag** til at:
- designe en AI-arkitektur
- vælge cloud services (fx ML platforme, GPU workloads mv.)
- estimere udvikling, drift og sikkerhed for AI-løsninger

Derfor er **AI-udvikling og AI-hosting eksplicit ikke inkluderet i v1-estimatet**.
V1 omfatter udelukkende:
- håndtering af AI-rapporter som data (import, lagring, visning)
- integration på API-niveau, hvor det er relevant

Eventuel AI-udvikling betragtes som **fase v2** og skal estimeres separat, når
krav og datagrundlag er kendt.

---

### Sikkerhed og GDPR
Løsningen designes efter **privacy-by-design** og **security-by-design** principper:

- Dataminimering: Kun nødvendige data lagres
- Samtykke er påkrævet før behandling
- Sporbarhed via audit logs
- Rollebaseret adgang (least privilege)
- Kryptering af data i transit og i hvile
- Mulighed for sletning/deaktivering i henhold til GDPR

Detaljerede DPIA-krav og juridiske vurderinger er **ikke inkluderet i estimatet**,
men teknisk understøttelse er indregnet.

---

### Arkitekturprincipper (software og cloud)

Følgende arkitektoniske principper ligger til grund for v1 og gælder både
applikationsarkitektur og cloud-platform:

#### Code-first tilgang
- Al funktionalitet, forretningslogik, infrastruktur og konfiguration
  beskrives som kode
- Infrastruktur, applikation og deployment versioneres samlet
- Ingen afhængighed af manuelle opsætninger (“click-ops”)

#### Modulær softwarearkitektur
- Klar adskillelse mellem domæner:
  - Kunde
  - Samtykke
  - Booking
  - Rapporter
  - Roller og audit
- Hvert domæne kan videreudvikles og udvides uafhængigt
- Understøtter fremtidig skalering og nye funktioner uden større refaktorering

#### Cloud-native applikationsfundament
- Applikationen designes til at køre cloud-native
- Miljøopdeling (dev / test / prod)
- Automatiseret build og deployment (CI/CD)
- Observability:
  - Applikationslogs
  - Monitoring
  - Alerts
- Drift og stabilitet betragtes som en del af applikationen – ikke et tillæg

- **Skalerbarhed**
  - Arkitekturen er designet til at kunne udvides med yderligere funktionalitet
    (fx AI, flere integrationer, flere brugertyper) uden større refaktorering

---

### Scope-styring
Dette dokument fungerer som **fælles reference for scope og estimat for v1**.

Ændringer eller tilføjelser til funktionalitet, arkitektur eller non-funktionelle
krav vil:
- blive betragtet som scope-ændringer
- kræve opdateret vurdering og estimat

**Author:** Muhammad Bangash
