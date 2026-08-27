> [!NOTE]
> Die visuelle Hauptfassung ist `index.html`. Diese Markdown-Fassung ist das schnelle Register für Suche, Notizen und Wiederholung.

# DIE BEGRIFFSAKTE

## Laravel + Applied AI Engineering · Hausaufgabe · 27.08.2026

| Feld | Inhalt |
| --- | --- |
| Dauer | 45–60 Minuten |
| Format | Lesen, zuordnen, abgrenzen, eine eigene `README.md` schreiben |
| Kern | Der heute gebaute `DecisionRun`-Weg |
| Ausblick | Queue, Worker, Redis, Idempotency, Observability und benachbarte AI-Paradigmen |
| Ergebnis | `begriffsakte/README.md` mit zwölf Begriffen, drei Kontrasten, einer Systemskizze und einem Receipt |

Heute habt ihr keinen isolierten AI-Call gebaut. Ihr habt eine Strecke gebaut:

```mermaid
flowchart LR
    A[POST Request] --> B[Laravel Route]
    B --> C[Controller + Validation]
    C --> D[(SQLite · DecisionRun)]
    C --> E[AI Gateway]
    E --> F[Raw Model Output]
    F --> G[Output Gate]
    G -->|accepted| H[Reviewer]
    G -->|invalid| I[quarantine]
    H --> J[approved / rejected]
    E -->|exception| K[failed]
    D --> L[GET same Run ID]
    I --> D
    J --> D
    K --> D
```

Das Modell liefert Material. Die Anwendung besitzt den Workflow-Zustand. SQLite bewahrt den Run. POST und GET liefern zwei verschiedene Beweise über dieselbe Ressource.

## Leseroute

| Tiefe | Zeit | Denkbewegung | Ergebnis |
| --- | ---: | --- | --- |
| 01 · Benennen | 10 Min | Zwölf „Heute“-Begriffe auswählen | Eigene Ein-Satz-Erklärungen |
| 02 · Zuordnen | 15 Min | Route, Controller, Model, Datenbank, AI-Grenze oder Beweis als Owner bestimmen | Verantwortungsregister |
| 03 · Abgrenzen | 15 Min | Drei Kontrastpaare mit „während“ formulieren | Interviewfähige Unterschiede |
| 04 · Übertragen | 15–20 Min | Einen asynchronen Ausbau und eine Beweisgrenze beschreiben | `begriffsakte/README.md` |

Die Tiefen sind ein gemeinsamer Weg. Sie sind keine Einteilung der Gruppe.

---

# 1. HTTP UND LARAVEL

| Begriff | English | Präzise Kurzdefinition | Kontrollfrage |
| --- | --- | --- | --- |
| Endpoint | endpoint | Adressierbare Kombination aus HTTP-Methode und URI. | Welche Route nimmt den Request an? |
| HTTP-Methode | HTTP method | Verb des Requests, etwa GET zum Lesen oder POST zum Anlegen und Auslösen. | Welche Absicht drückt der Client aus? |
| Route | route | Registrierte Zuordnung von Methode und URI zu ausführbarem Verhalten. | Ist die Route nur geschrieben oder auch geladen? |
| Named Route | named route | Stabiler Name, aus dem Laravel URLs erzeugen kann. | Welcher Name beschreibt die Aktion? |
| Route-Parameter | route parameter | Dynamischer Abschnitt der URI, hier die Identität eines `DecisionRun`. | Welcher Pfadteil adressiert die Ressource? |
| Route Model Binding | route model binding | Laravel löst einen Route-Parameter zu einem Eloquent-Model auf. | Wer übersetzt die URL-ID in ein Objekt? |
| Controller | controller | HTTP-naher Owner für Validierung, Orchestrierung und Response. | Welche Klasse besitzt den Request-Ablauf? |
| Request | request | Eingehende HTTP-Nachricht mit Methode, URI, Headern, Cookies und Payload. | Welcher Kontext kommt hinein? |
| Response | response | Ausgehende HTTP-Nachricht mit Statuscode, Headern und optionalem Body. | Welche kontrollierte Aussage erhält der Client? |
| Statuscode | status code | Dreistellige HTTP-Klassifikation des Austauschs. | Welche Ergebnisart soll der Client unterscheiden? |
| Middleware | middleware | Schicht vor oder nach dem Zielverhalten für Querschnittsregeln. | Welche Regel liegt vor dem Controller? |
| Session | session | Zustand, der mehrere Requests desselben Browsers verbindet. | Wie erkennt Laravel zusammengehörige Requests? |
| CSRF | cross-site request forgery protection | Abgleich von Session und Token für zustandsändernde Browser-Requests. | Wer darf im Namen dieser Session schreiben? |
| Request Validation | input validation | Prüfung des Eingabevertrags, bevor Facharbeit beginnt. | Welche Felder und Werte akzeptiert der Eingang? |
| JSON-Payload | JSON payload | Strukturierte Daten im Body einer Request oder Response. | Welche Felder bilden den HTTP-Vertrag? |
| Dependency Injection | dependency injection | Abhängigkeiten kommen von außen in eine Methode oder Klasse. | Wer liefert Gateway, Gate und Reviewer? |
| Service Container | service container | Laravels Werkzeug zum Auflösen typisierter Abhängigkeiten. | Welche Instanz erfüllt den verlangten Typ? |
| Orchestration | orchestration | Geordnete Koordination mehrerer Owner zu einem vollständigen Ablauf. | Wer entscheidet Reihenfolge, Abbruch und Response? |

## Die Statuscodes aus dem heutigen Beweisweg

| Code | Beobachtung im aktuellen Weg | Beweist | Beweist noch nicht |
| ---: | --- | --- | --- |
| `419` | POST ohne passende CSRF-Session wird abgewiesen. | Die Web-Sicherheitsgrenze greift. | Dass die Feldvalidierung ausgeführt wurde. |
| `422` | Ungültiger `incident` passiert CSRF, scheitert aber an Validation. | Der Eingabevertrag greift. | Dass Provider oder Datenbank korrekt arbeiten. |
| `201` | Ein Run wird erzeugt und als JSON zurückgegeben. | Die Ressource besitzt eine ID und einen gespeicherten Zustand. | Dass die Empfehlung objektiv richtig ist. |
| `502` | Providerfehler wird als `failed` gespeichert und kontrolliert beantwortet. | Die Anwendung besitzt den technischen Fehlerzustand. | Dass der Provider grundsätzlich nicht funktioniert. |
| `200` | GET liest den Run über dieselbe ID. | Adressierbarkeit und erneutes Lesen. | Fachliche Qualität des AI-Resultats. |
| `202` | Ausblick: Arbeit ist angenommen, aber noch nicht abgeschlossen. | Annahme zur späteren Verarbeitung. | Ein fertiges Resultat. |

---

# 2. DATEN UND ZUSTAND

| Begriff | English | Präzise Kurzdefinition | Nicht verwechseln mit |
| --- | --- | --- | --- |
| Eloquent Model | Eloquent model | PHP-Objekt für Datensatz, Identität und zugehöriges Verhalten. | Request-Payload |
| Migration | database migration | Versionierter Code für reproduzierbare Schemaänderungen. | aktuelle Datenbankzeilen |
| Mass Assignment | mass assignment | Gemeinsames Setzen mehrerer Attribute aus einem Array. | Feldvalidierung |
| Fillable | fillable attributes | Explizite Liste für Mass Assignment freigegebener Felder. | erlaubte Feldwerte |
| Cast | attribute cast | Übersetzung zwischen Datenbankwert und PHP-Datentyp. | Schema- oder Inhaltsprüfung |
| SQLite | SQLite | Eingebettete relationale Datenbank und aktueller dauerhafter Run-Owner. | Redis oder Cache |
| Persistenz | persistence | Zustand überlebt einen einzelnen Request oder Prozess. | lokale Variable |
| Source of Truth | source of truth | Vereinbarte autoritative Quelle des fachlichen Zustands. | beschleunigende Kopie |
| `refresh()` | model refresh | Lädt die aktuellen Modelwerte erneut aus der Datenbank. | Browser-Refresh |
| Workflow State | workflow state | Benannte Phase mit Bedeutung für nächste Handlungen. | reines UI-Label |
| Terminal State | terminal state | Zustand ohne weiteren normalen Übergang im aktuellen Ablauf. | ausschließlich Erfolg |
| State Machine | state machine | Modell definierter Zustände und erlaubter Übergänge. | freie Statuszeichenkette |
| Transaction | database transaction | Gruppe von Datenbankoperationen wird gemeinsam bestätigt oder zurückgerollt. | Session |
| Race Condition | race condition | Ergebnis hängt ungewollt von konkurrierender Reihenfolge ab. | jeder zeitliche Fehler |

## Zustandssemantik

| Zustand | Bedeutung | Terminal | Folgerung |
| --- | --- | --- | --- |
| `processing` | Run existiert, Verarbeitung ist offen. | Nein | Weiterarbeiten oder später erneut lesen. |
| `approved` | Anwendungsreview hat angenommen. | Ja | Resultat darstellen; keine automatische Wahrheitsbehauptung. |
| `rejected` | Anwendungsreview hat abgelehnt. | Ja | Begründung darstellen; menschliche Entscheidung ermöglichen. |
| `quarantine` | Output hat Gate oder Policy nicht passiert. | Ja | Isolieren und Ursache untersuchen. |
| `failed` | Technische Abhängigkeit konnte den Lauf nicht abschließen. | Ja | Sichere Meldung und Run-ID erhalten. |

---

# 3. DIE AI-GRENZE

| Begriff | English | Präzise Kurzdefinition | Owner-Frage |
| --- | --- | --- | --- |
| Provider | AI provider | Externer Dienst, der das Modell ausführt. | Welche Abhängigkeit liegt außerhalb der Anwendung? |
| Gateway | gateway / adapter | Kapselt den Transport zum Provider. | Welche Klasse spricht HTTP zum Provider? |
| Prompt | prompt | Anweisung und Kontext für eine konkrete Generierung. | Welche Aufgabe und Grenzen erhält das Modell? |
| Raw Model Output | raw model output | Unverarbeitete Antwort an der Providergrenze. | Was kam tatsächlich vom Modell? |
| Structured Output | structured output | Ausgabe folgt einer vorgesehenen Datenstruktur. | Welche Felder erwartet die Anwendung? |
| Schema | schema | Formale Beschreibung erlaubter Felder, Typen und Strukturen. | Welche Form darf das Objekt besitzen? |
| Output Gate | output gate | Anwendungseigene Prüfstufe vor weiterer Verarbeitung. | Welche Kriterien liegen zwischen Provider und Workflow? |
| Quarantine | quarantine | Isolierter Zustand für Output außerhalb von Vertrag oder Policy. | Wo landet nicht automatisch zulässige Ausgabe? |
| Reviewer | reviewer | Zweite Bewertungsgrenze nach dem ersten Gate. | Wer bewertet den akzeptierten Vorschlag? |
| Application-Owned Decision | application-owned decision | Die Anwendung übersetzt geprüfte Resultate in eigene Zustände. | Wer besitzt `approved` oder `rejected`? |
| Guardrail | guardrail | Technische oder organisatorische Begrenzung riskanter Eingaben, Ausgaben oder Handlungen. | Welche Handlung wird an welcher Grenze begrenzt? |
| Evaluation | evaluation / eval | Systematische Prüfung gegen definierte Fälle und Kriterien. | Welche Qualität wird mit welchem Datensatz gemessen? |
| Human-in-the-Loop | human in the loop | Mensch erhält an einer definierten Grenze Entscheidungskompetenz. | Welche Konsequenz braucht Freigabe? |
| Prompt Injection | prompt injection | Eingabe versucht Modellanweisungen oder Toolverhalten umzulenken. | Welche untrusted Daten erreichen den Kontext? |
| Improper Output Handling | improper output handling | Modelloutput fließt ohne passende Prüfung oder Autorisierung weiter. | Was geschieht nach der Generierung? |
| Token | token | Verarbeitungseinheit von Modellinput und -output. | Woraus berechnen sich Kontext und Ausgabe? |
| Context Window | context window | Begrenzte Tokenmenge, die ein Modell pro Aufruf berücksichtigen kann. | Welche Informationen konkurrieren um Platz? |
| Temperature | temperature | Sampling-Parameter für Variation zwischen wahrscheinlichen Fortsetzungen. | Wie viel Variation ist fachlich zulässig? |
| Hallucination | hallucination | Plausible, aber unzureichend gestützte oder falsche Behauptung. | Welche Aussage braucht externe Evidenz? |
| Grounding | grounding | Generierung wird an bereitgestellte Daten oder Quellen gebunden. | Auf welche Evidenz darf die Antwort zurückgreifen? |
| Provenance | provenance | Nachvollziehbare Herkunft von Daten, Kontext und Entscheidung. | Woher stammt die Information? |

## Benachbarte AI-Paradigmen zum Wiedererkennen

| Begriff | Was es ist | Was es nicht automatisch ist |
| --- | --- | --- |
| Embedding | Numerische Vektorrepräsentation von Inhalt. | Der ursprüngliche Text oder eine Datenbank. |
| Vector | Geordnete Liste von Zahlen im Embedding-Raum. | Direkt lesbares Wissen. |
| Similarity Search | Suche nach nahen Vektoren anhand eines Distanzmaßes. | Garantie fachlicher Relevanz. |
| RAG | Gefundene Informationen werden vor der Generierung in den Kontext gegeben. | Fine-Tuning; RAG braucht auch nicht zwingend eine Vektordatenbank. |
| Tool Calling | Modell liefert strukturierte Argumente für eine mögliche Werkzeugaktion. | Automatische Autorisierung der realen Aktion. |
| Agent | Modell kann in einer Schleife nächste Schritte oder Tools auswählen. | Ein einzelner Prompt oder deterministischer Workflow. |

Diese sechs Begriffe sind fachlicher Ausblick. Sie sind nicht Teil des heute implementierten `DecisionRun`-Wegs.

---

# 4. PRODUCTION-AUSBLICK

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Laravel
    participant Q as Queue
    participant W as Worker
    participant D as SQLite

    C->>L: POST /decision-runs
    L->>D: Run = processing
    L->>Q: Job dispatchen
    L-->>C: 202 + Run-ID
    W->>Q: Job reservieren
    W->>D: terminalen Zustand speichern
    C->>L: GET /decision-runs/{id}
    L->>D: aktuellen Run lesen
    L-->>C: 200 + Zustand
```

| Begriff | English | Rolle im Ausbau | Kritische Abgrenzung |
| --- | --- | --- | --- |
| `202 Accepted` | HTTP 202 Accepted | Request annehmen, Abschluss offenlassen. | Kein fertiges Resultat. |
| Job | queued job | Begrenzte Hintergrundarbeit. | Nicht Queue und nicht Worker. |
| Queue | queue | Ablage noch auszuführender Jobs. | Führt selbst nichts aus. |
| Worker | queue worker | Prozess, der Jobs entnimmt und ausführt. | Nicht der Webrequest. |
| Polling | polling | Client fragt Zustand in Intervallen erneut ab. | Kein Push. |
| Redis | Redis | Kann Queue, Cache, Lock, Streams oder Zähler tragen. | Nicht automatisch Source of Truth. |
| Cache | cache | Beschleunigende Kopie mit definierter Gültigkeit. | Keine automatische Persistenz. |
| Lock | lock | Exklusiver Zugriff für konkurrierende Prozesse. | Keine fachliche Autorisierung. |
| Rate Limiting | rate limiting | Quote pro Zeitfenster. | Nicht identisch mit Backpressure. |
| Retry | retry | Wiederholung vorübergehend fehlgeschlagener Arbeit. | Kann ohne Idempotency Duplikate erzeugen. |
| Backoff | backoff | Kontrollierte Wartezeit zwischen Retries. | Entscheidet nicht über fachliche Duplikate. |
| Idempotency | idempotency | Wiederholung erzeugt keinen zusätzlichen fachlichen Effekt. | Nicht zwingend identische Byte-Response. |
| At-Least-Once Delivery | at-least-once delivery | Job kann mehr als einmal geliefert werden. | Keine genau-einmalige Ausführung. |
| Eventual Consistency | eventual consistency | Leser können kurz unterschiedliche Zustände sehen und später konvergieren. | Kein Synonym für Datenverlust. |
| Backpressure | backpressure | Eingang wird bei ausgelasteter Verarbeitung gebremst. | Nicht bloß eine feste Quote. |
| Circuit Breaker | circuit breaker | Aufrufe an eine wiederholt fehlerhafte Abhängigkeit pausieren. | Kein einzelner Timeout. |

## SQLite und Redis im selben System

| Verantwortung | SQLite | Redis |
| --- | --- | --- |
| Dauerhafter fachlicher Run | geeignet und heute aktiv | nicht automatisch vorgesehen |
| Queue-Transport | möglich über den Laravel-Datenbanktreiber | möglicher späterer Treiber |
| Cache | möglich, aber nicht die typische Stärke des heutigen Designs | möglicher Owner für kurzlebige Kopien |
| Lock / Rate Limit | begrenzt möglich | häufige Koordinationsrolle |
| Wahrheitsquelle | heute: `decision_runs` | nur nach ausdrücklicher Architekturentscheidung |

---

# 5. BEWEIS UND BETRIEB

| Begriff | English | Präzise Kurzdefinition | Beweisfrage |
| --- | --- | --- | --- |
| Timeout | timeout | Begrenzte Wartezeit für eine Operation. | Wie lange darf der Provider blockieren? |
| Failure Ownership | failure ownership | Äußerer Fehler wird zu kontrolliertem Anwendungszustand. | Wer besitzt `failed`? |
| Safe Failure Message | safe failure message | Clientmeldung ohne vertrauliche Providerdetails. | Was braucht der Client, was bleibt intern? |
| Deterministic Fixture | deterministic fixture | Kontrollierte Antwort für reproduzierbare Orchestrierungsbeweise. | Was beweist der lokale Weg, was nicht der echte Provider? |
| Receipt | execution receipt | Gespeicherte Beobachtung einer ausgeführten Prüfung. | Welche Behauptung trägt genau diese Ausgabe? |
| Contract | contract | Vereinbarte Form und Semantik für Eingabe, Ausgabe oder Fehler. | Worauf dürfen Consumer bauen? |
| Same-ID Retrieval | same-ID retrieval | POST und GET adressieren denselben gespeicherten Run. | Ist die Ressource nach dem POST wieder lesbar? |
| Observability | observability | Interner Zustand lässt sich aus geeigneten Signalen untersuchen. | Welche Diagnose soll möglich sein? |
| Log | log | Datierter Ereigniseintrag mit Kontext. | Was geschah bei welcher Run-ID? |
| Metric | metric | Numerische Messreihe über Zeit. | Welche Tendenz soll sichtbar werden? |
| Trace | distributed trace | Verbundene Schritte eines Ablaufs über Grenzen hinweg. | Wo verbrachte der Run Zeit? |
| Correlation ID | correlation ID | Verbindet Signale desselben Ablaufs. | Wie finden wir alle Ereignisse zu einem Run? |

> **Leitsatz:** “Your job is to deliver code you have proven to work.” — Simon Willison, 18.12.2025

---

# 6. KONTRASTLABOR

| A | B | Der Satz, der sitzen soll |
| --- | --- | --- |
| Request Validation | Output Gate | Validation schützt den Eingang, während das Gate die unsichere AI-Ausgabe prüft. |
| Provider Output | Application Decision | Der Provider erzeugt Material, während die Anwendung den zulässigen Zustand besitzt. |
| Response | Persistierter Record | Die Response existiert für einen Austausch, während der Record spätere Requests überlebt. |
| `201 Created` | `202 Accepted` | `201` bestätigt eine erzeugte Ressource, während `202` die Verarbeitung offenlassen kann. |
| SQLite | Redis | SQLite trägt heute den dauerhaften Record, während Redis später Koordination tragen kann. |
| Queue | Worker | Die Queue hält Arbeit, während der Worker sie ausführt. |
| Retry | Idempotency | Retry wiederholt Arbeit, während Idempotency doppelte fachliche Effekte verhindert. |
| Timeout | Circuit Breaker | Timeout begrenzt einen Versuch, während der Circuit Breaker eine Versuchskette beeinflusst. |
| Log | Metric | Ein Log erzählt ein Ereignis, während eine Metric eine Reihe über Zeit bildet. |
| Token | Embedding | Ein Token ist Modellinput oder -output, während ein Embedding Inhalt als Vektor repräsentiert. |
| RAG | Fine-Tuning | RAG bringt Laufzeitkontext, während Fine-Tuning Modellgewichte verändert. |
| Workflow | Agent | Der Workflow folgt anwendungseigenen Übergängen, während ein Agent Schritte teilweise modellgesteuert wählt. |
| schema-valid | fachlich richtig | Das Schema prüft Form, während fachliche Richtigkeit Evidenz und Bewertung braucht. |

---

# 7. EURE TRANSFERAKTE

Legt neben eurem Projekt einen Ordner `begriffsakte` an. Darin entsteht eine Datei: `README.md`.

## Arbeitsumfang

- [ ] Zwölf Begriffe aus den „Heute“-Tabellen, jeweils mit eigener Erklärung
- [ ] Zu jedem Begriff ein konkreter Owner
- [ ] Zu jedem Begriff eine beobachtbare Stelle im System
- [ ] Drei Kontrastpaare mit „während“
- [ ] Eine als Entwurf markierte Skizze: `202 → Queue → Worker → SQLite → GET → UI`
- [ ] Ein Receipt mit den Zeilen „Beweist“ und „Beweist noch nicht“
- [ ] Ein Absatz zur Abschlussreflexion

## README-Vorlage

```markdown
# DecisionRun-Begriffsakte

## System in sechs Sätzen

1. Der HTTP-Eingang ...
2. Die Laravel-Route ...
3. Der Controller ...
4. SQLite ...
5. Die AI-Grenze ...
6. Der abrufbare Zustand ...

## Mein Register

| Begriff | Meine Erklärung | Owner | Beobachtbare Stelle |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

## Drei Kontraste

1. ... während ...
2. ... während ...
3. ... während ...

## Produktionsausblick: asynchroner Run

`202 → Queue → Worker → SQLite → GET → UI`

Dieser Abschnitt ist ein Entwurf, kein bereits implementierter Zustand.

## Ein Receipt und seine Grenze

**Behauptung:** ...
**Beobachtung:** ...
**Beweist:** ...
**Beweist noch nicht:** ...

## Reflexion

[Antwort auf die Abschlussfrage]
```

## Eine Reflexionsfrage

Welche Verantwortung würdest du morgen am ungernsten einem Sprachmodell überlassen, und welchen technischen Beweis würdest du vor einer Freigabe fordern?

---

# PRIMÄRQUELLEN

Geprüft am 27.08.2026.

| Quelle | Wofür |
| --- | --- |
| [Laravel 13 · Routing](https://laravel.com/framework/docs/13.x/routing) | Routes, HTTP-Methoden, `route:list`, Dependency Injection, Route Model Binding |
| [Laravel 13 · Validation](https://laravel.com/framework/docs/13.x/validation) | Eingabeverträge und JSON-Validation |
| [Laravel 13 · Eloquent](https://laravel.com/framework/docs/13.x/eloquent) | Models, Persistenz und Mass Assignment |
| [Laravel 13 · Queues](https://laravel.com/framework/docs/13.x/queues) | Jobs, Worker, Retries und fehlgeschlagene Jobs |
| [Redis · Data Types](https://redis.io/docs/latest/develop/data-types/) | Datenstrukturen, Cache, Streams und Koordination |
| [Redis · Distributed Locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) | Mutual Exclusion, Ablaufzeit und Lock-Grenzen |
| [RFC 9110 · 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted) | HTTP-Semantik für noch nicht abgeschlossene Verarbeitung |
| [JSON Schema · Overview](https://json-schema.org/overview/what-is-jsonschema) | Beschreibung und Prüfung von JSON-Strukturen |
| [OWASP GenAI · Improper Output Handling](https://genai.owasp.org/download/43299/?tmstv=1731900559) | Risiko unzureichend geprüfter Modellausgaben |
| [Simon Willison · Code proven to work](https://simonwillison.net/2025/Dec/18/code-proven-to-work/) | Ausführungsbeweise als Teil einer Lieferung |

*Hausaufgabe | Donnerstag, 27.08.2026 | PHP/Laravel Maschinenraum | Morphos GmbH*

