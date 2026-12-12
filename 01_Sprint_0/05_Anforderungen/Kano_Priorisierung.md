# Kano-Priorisierung

## 1. Methodisches Vorgehen

Zur Einordnung der Anforderungen nach ihrem Einfluss auf die Nutzerzufriedenheit orientiere ich mich am Kano-Modell aus der Vorlesung Agile Vorgehensmodelle (Folie 43) sowie am Vorgehen zum Kano-Modell und Release-Mapping aus Iteration 0 (Folie 14).

- **Basis (B):** Wird erwartet; Fehlen führt zu Unzufriedenheit.
- **Leistung (L):** Je besser erfüllt, desto höher die Zufriedenheit.
- **Begeisterung (BG):** Wird nicht erwartet, begeistert aber bei Vorhandensein.
- **Indifferent (I):** Beeinflusst die Zufriedenheit nicht.

Die initiale Einordnung leite ich aus den Nutzerinterviews, dem Product Vision Board, den Personas und den Customer Journey Maps ab. Da ich keine gesonderte Kano-Befragung durchgeführt habe, handelt es sich um begründete Annahmen und nicht um empirisch bestätigte Kategorien.

## 2. Kano-Einordnung der Anforderungen

| Epic | Anforderung | Kategorie | Begründung |
|---|---|---|---|
| EP-01 | Lokale Auffindbarkeit und grundlegende Betriebsinformationen | B | Ohne Auffindbarkeit und erkennbare Anbieteridentität ist eine digitale Orientierung kaum möglich. |
| EP-01 | Authentische Betriebs- und Teamvorstellung mit Bildern | L | Aussagekräftige Einblicke können das Vertrauen in den Anbieter erhöhen. |
| EP-02 | Übersicht über Produkte und Dienstleistungen | B | Nutzer benötigen grundlegende Informationen darüber, was der Betrieb anbietet. |
| EP-02 | Verständliche Informationen zu Holzarten und Einsatzmöglichkeiten | L | Je verständlicher und hilfreicher die Informationen sind, desto leichter fällt die Auswahl. |
| EP-02 | Informationen zu Kostenfaktoren, Verfügbarkeit, Lieferung und Abholung | L | Mehr Transparenz unterstützt die Planung; verbindliche Live-Preise und Bestände sind nicht vorgesehen. |
| EP-03 | Authentische Referenzbilder | L | Aussagekräftige Beispiele erleichtern die Einschätzung von Qualität und Möglichkeiten. |
| EP-03 | Inspirationsgalerie nach Einsatzbereich mit Lösungsansätzen | BG | Eine über reine Referenzbilder hinausgehende projektbezogene Inspiration könnte zusätzlichen Nutzen schaffen. |
| EP-04 | Projektfinder mit geführter Orientierung nach Vorhaben und Einsatzort | BG | Eine interaktive Unterstützung bei individuellen Vorhaben könnte über die erwartete Informationsfunktion hinausgehen. |
| EP-04 | Hinweise zu passenden Materialien und Zubehör | L | Je vollständiger und geeigneter die Hinweise, desto geringer kann der eigenständige Rechercheaufwand sein. |
| EP-04 | Material- und Mengenhilfe oder Konfigurator (optional) | BG | Eine zusätzliche Planungshilfe könnte die Vorbereitung individueller Projekte erleichtern. |
| EP-04 | KI-gestützte Orientierung (optional) | BG | Individuell hilfreiche Empfehlungen könnten einen Zusatznutzen bieten; die KI-Technik allein ist kein Begeisterungsmerkmal. |
| EP-05 | Informationen zur Verarbeitung eigenen Rundholzes und zu Annahmebedingungen | B | Kunden mit Rundholz müssen zunächst erkennen können, ob ihr Holz angenommen und verarbeitet werden kann. |
| EP-05 | Informationen zu Ablauf, Zuschnitt, Bearbeitungsdauer und Transport | L | Konkretere Informationen können die organisatorische Planung erleichtern. |
| EP-06 | Kontaktdaten, Öffnungszeiten und Anfahrt | B | Nutzer erwarten grundlegende Möglichkeiten zur Kontaktaufnahme und zum Besuch des Betriebs. |
| EP-06 | Digitale Kontakt- und Anfragemöglichkeit | L | Eine unkomplizierte, zeitunabhängige Anfrage entspricht dem ermittelten Bedürfnis nach Flexibilität. |
| EP-06 | Vorhabenbezogener Anfrageeinstieg mit relevanten Angaben und Bildern | BG | Eine geführte Anfrage könnte die individuelle Beratung über eine gewöhnliche Kontaktmöglichkeit hinaus vorbereiten. |
| EP-07 | Funktionierende Navigation und mobile Nutzbarkeit | B | Die grundlegende Bedienbarkeit wird vorausgesetzt. |
| EP-07 | Konsistentes Design und verständliche Informationsdarstellung | L | Eine übersichtliche Darstellung kann die Orientierung und Bedienung verbessern. |

Indifferente Merkmale kann ich aus den bisherigen Interviews nicht eindeutig ableiten. Deshalb nehme ich keine künstlichen Zuordnungen vor.

## 3. Konsequenzen für die Inkrementplanung

- **Basismerkmale:** Das erste Inkrement soll einen durchgängigen grundlegenden Nutzerweg ermöglichen: den Betrieb kennenlernen, Leistungen einschließlich Rundholzverarbeitung verstehen und Kontakt aufnehmen können.
- **Leistungsmerkmale:** Ich ergänze diejenigen Informationen und Funktionen, die den Such- und Planungsaufwand besonders wirksam reduzieren können.
- **Begeisterungsmerkmale:** Den Projektfinder betrachte ich aufgrund der Bedürfnisse meiner primären Persona Alex als bevorzugtes Begeisterungsmerkmal. Ich strebe eine erste nutzbare Ausprägung möglichst früh an, um den Mehrwert überprüfen zu können. Die konkrete Zuordnung zu den beiden Inkrementen erfolgt bei der Inkrementplanung.

Die Kano-Kategorie allein bestimmt nicht die Umsetzungsreihenfolge. Ich berücksichtige zusätzlich den erwarteten Nutzernutzen, den Aufwand, technische Abhängigkeiten und Risiken sowie das Zeitbudget von 40 Stunden. Die Abstimmung der Priorisierung mit dem Auftraggeber steht noch aus.

Die Kano-Kategorien werden bei der Erstellung der User Stories in die Story Map übernommen. Das konkrete Release-Mapping erfolgt anschließend in der Inkrementplanung.

**Grundlagen:** Agile Vorgehensmodelle, Folie 43; AUME – Iteration 0 mit Seezeit, Folie 14; Kano et al. (1984), *Attractive Quality and Must-Be Quality*.
