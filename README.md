# Prozess-Mappe: Rückgabe im Online-Shop

**Fall:** Rückgabe in einem kleinen Online-Shop für Küchenzubehör. Gesprochen haben wir mit der Kundin (G1), dem Kundenservice (G2), dem Lager (G3) und der Inhaberin (G4).

**Der Fall in fünf Sätzen**

Kundinnen melden ihre Rückgabe über ein Formular im Online-Shop an. Im Kundenservice wird zuerst aussortiert, ob etwas kaputt angekommen ist – das geht als Reklamation direkt an die Inhaberin. Bei normalen Rückgaben prüft der Service die 30-Tage-Frist und verschickt das Etikett, während abgelaufene Fristen erst von der Inhaberin auf Kulanz geprüft werden müssen. Kommt das Paket im Lager an, wird die Ware kontrolliert und eingebucht, damit der Service das Geld erstatten kann. In der Praxis hakt es vor allem bei falschen Bestellnummern, unbenutzten Etiketten und der unklaren Regel, ob die 30 Tage ab Bestellung oder ab Lieferung zählen.

---

## 1 · Zwei Ebenen

| Prozess-Ebene: Was passiert | Workflow-Ebene: Wer macht was wie |
| --- | --- |
| 1. **Start:** Rückgabe wird angemeldet | 1. **Trigger:** Kundin füllt das Rückgabe-Formular aus (Bestellnummer, Artikel, Grund) und schickt es ab. Die Rückgabe landet dann in der Liste im Shopsystem. _(Familie: jemand stößt an – passiert sofort beim Absenden)_ |
| 2. Grund prüfen: Reklamation oder normale Rückgabe? | 2. Kundenservice liest den Grund `← Übergabe` |
| 3. Frist prüfen, wenn abgelaufen: Kulanz | 3. Steht da „kaputt angekommen", geht der Fall als Reklamation an die Inhaberin `← Übergabe` |
| 4. Rücksendeetikett ausstellen | 4. Sonst sucht der Service die Bestellung raus und schaut aufs Lieferdatum |
| 5. Ware kommt zurück und wird geprüft | 5. Mehr als 30 Tage her → Service fragt die Inhaberin `← Übergabe` |
| 6. **Ende:** Geld zurück oder Ablehnung mit Begründung | 6. Inhaberin liest den Grund, schaut, ob die Kundin öfter bestellt, und entscheidet über Kulanz |
| | 7. Wenn nein: Inhaberin schreibt dem Service kurz, warum `← Übergabe` |
| | 8. Service gibt die Ablehnung an die Kundin weiter `← Übergabe` |
| | 9. Frist ok oder Kulanz ja: Service erstellt beim Paketdienst das Etikett und schickt es der Kundin per Mail `← Übergabe` |
| | 10. Kundin klebt das Etikett drauf und bringt das Paket zur Post `← Übergabe` |
| | 11. Lager packt aus, prüft, räumt ein und bucht im Shopsystem „eingegangen" `← Übergabe` |
| | 12. Service klickt auf „Erstatten" und schreibt der Kundin `← Übergabe` |

| Prozess-Ebene | Workflow-Ebene | Differenz |
| --- | --- | --- |
| 6 Schritte | 12 Schritte | 6 Schritte |

---

## 2 · Was die Tabelle nicht zeigt

| Frage | Antwort | Quelle |
| --- | --- | --- |
| Ergebnisarten | Vier: in der Frist erstattet, aus Kulanz erstattet, abgelehnt mit Begründung (Nein-Weg), Übergabe an die Reklamation (läuft separat) | G2, G4 |
| Freitext | Der Grund im Formular (liest der Service, bei Kulanz auch die Inhaberin), die Rückfrage bei falscher Bestellnummer, der Satz der Inhaberin bei Ablehnung, die Mails an die Kundin | G1, G2, G4 |
| System | Shopsystem (Formular, Liste, Bestellungen, Buchung, Button „Erstatten") und Paketdienst fürs Etikett, dazu Mail. Ob es eine API gibt und wir testen dürfen: unklar | G2, G3 |
| Beteiligte | Owner ist die Inhaberin (30-Tage-Regel, Kulanz). Receiver ist die Kundin. Supplier ist auch die Kundin (Formular, Paket), dazu Paketdienst (Etikett) und Lager (Buchung) | G2, G4 |
| Daten | Bestellnummer, Artikel, Grund · Liefer- und Bestelldatum · Etikett als PDF · Buchung „eingegangen" · Begründung bei Ablehnung. Woher die Zahlungsdaten kommen: unklar | G1–G4 |

**Fehlerpfade**

| Fehler | was fehlt oder geht schief | was passiert dann | aus Gespräch |
| --- | --- | --- | --- |
| Fehler 1 | Bestellnummer passt zu keiner Bestellung (ca. jede zehnte) | Service fragt bei der Kundin nach, die Rückgabe liegt, bis eine Antwort kommt, dann nochmal suchen. Wer nachhakt, wenn nichts kommt: unklar | G1, G2 |
| Fehler 2 | Etikett wird nie benutzt (ca. jedes zehnte) | Rückgabe bleibt offen. Der Service geht freitags die Liste durch und schließt solche Fälle „irgendwann" von Hand – feste Regel gibt es keine. Was das Schließen für die Kundin bedeutet (Info? endgültig abgelehnt?), ist unklar | G2 |
| Fehler 3 | Ware kommt benutzt oder beschädigt zurück („selten") | Lager legt sie zur Seite und sagt dem Service Bescheid. Was danach passiert, weiß das Lager nicht – unklar | G3 |

Eine Ablehnung bei der Kulanz ist kein Fehler, sondern ein normaler Nein-Weg.

---

## 3 · Eignungsurteil

**Basiszahlen**

| Rolle | Durchläufe / Monat | Minuten | Herkunft | automatisierbar % |
| --- | --- | --- | --- | --- |
| Service: Anmeldung bearbeiten | 80 | 5 | gesagt (G2), im Januar mehr | 80 % |
| Service: Rückfrage falsche Bestellnr. | 8 | 5 | jede zehnte von 80, gerechnet (G2) · Zeit gesagt (G2) | 50 % |
| Service: Erstatten + Mail | 65 | 2 | Menge vom Lager, 60–70 (G3) · Zeit gesagt (G2) | 100 % |
| Service: offene Rückgaben freitags | ca. 7 | ? | gerechnet (G2), Zeit nicht gefragt | unklar |
| Lager: Paket prüfen, einbuchen | 65 | 4 | gesagt (G3) | 0 % |
| Inhaberin: Kulanz | 10 | 2–3 (gerechnet mit 2,5) | geschätzt / gesagt (G4) | 0 % |

**Begründung der Schätzungen:**
Die Prozentwerte habe ich selbst geschätzt: Bei der Anmeldung (80 %) lässt sich der Abgleich der Bestellnummer und das Erstellen des Etiketts gut automatisieren, nur beim Freitext-Grund muss noch jemand drüberschauen. Bei den Rückfragen (50 %) geht die erste Mail automatisch raus, aber die Antwort der Kundin muss manuell zugeordnet werden.

Das Erstatten (100 %) hängt nur an der Buchung vom Lager, da muss keiner mehr entscheiden. Lager und Inhaberin bleiben bei 0 %, das ist Handarbeit bzw. eine Entscheidung.

Zum Abgleich der Mengen: 80 Anmeldungen, minus Reklamationen, Ablehnungen und nie benutzte Etiketten, da bleiben grob 63–68 Pakete. Das Lager sagt 60–70, passt also.

**Bau / Wartung:** 60 h einmalig, 20 h pro Jahr – Schätzung vom Freelancer (G4)

**Rechnung**

```
manuell      = 80×5 + 8×5 + 65×2 + 65×4 + 10×2,5 = 855 min/Monat  → 171 h/Jahr
einsparbar   = 80 % von 400 + 50 % von 40 + 130 = 470 min/Monat  →  ca. 94 h/Jahr
Jahr 1       = 94 − 60 − 20  = +14 h
ab Jahr 2    = 94 − 20       = +74 h/Jahr
Amortisation = 60 ÷ (74 ÷ 12) → ca. 10 Monate
```

Lager und Inhaberin sind in „manuell" drin, sparen aber nichts.
Kipp-Test: Klappt das Etikett nicht automatisch (keine Schnittstelle beim Paketdienst), wären es bei der Anmeldung eher 50 %. Dann bleiben ca. 70 h, im ersten Jahr −10 h, und es dauert rund 14 Monate, bis es sich rechnet.

**Die drei Regeln**

| Regel | Frage | bei diesem Fall |
| --- | --- | --- |
| 1. Aufwand | Rechnet sich der Bau? | Ja, aber knapp: +14 h im ersten Jahr, danach +74 h |
| 2. Reife | Läuft der Prozess oft und immer gleich? | Nur teilweise. Oft ja (80 im Monat), aber Service und Inhaberin rechnen die Frist unterschiedlich, und offene Rückgaben werden ohne Regel geschlossen |
| 3. Risiko | Ist der Ablauf vollständig bekannt? | Nein. Was mit beschädigter Ware passiert, weiß keiner genau, und ob es Schnittstellen gibt, ist offen |

**Was beim Menschen bleibt:** den Grund lesen, die Kulanz-Entscheidung samt Begründung, das Auspacken und Prüfen im Lager, Antworten auf Rückfragen zuordnen, beschädigte Ware, offene Rückgaben schließen (solange es keine Regel gibt), Eskalationen und die Wartung durch den Freelancer.

**Urteil:**
Eine Automatisierung rechnet sich hier nur, wenn die Inhaberin festlegt, ab wann die 30 Tage gelten, es eine klare Regel für nie benutzte Etiketten gibt und Shopsystem und Paketdienst über eine Schnittstelle ansprechbar sind. Rein rechnerisch sparen wir rund 94 Stunden im Jahr, davon gehen aber jedes Jahr 20 Stunden für die Wartung ab, im ersten Jahr bleibt also nur ein kleines Plus von 14 Stunden.

**Bus-Faktor:** Beim Service liegt es an einer Person: „die Rückgaben mache nur ich" – im Urlaub bleibt alles liegen, obwohl sie zu zweit sind. Bei der Kulanz genauso: „Kulanz entscheide nur ich." Wer im Lager einspringt, haben wir nicht gefragt.

---

## 4 · Diagramme

Die Diagramme sind in FigJam bearbeitbar: [Figma-Board „Onlineshop Rückgabe“](https://www.figma.com/board/pZhP6wrWvbzhNi7jQL3kzC/Onlineshop-R%C3%BCckgabe?node-id=0-1)

### Flussdiagramm

![Flussdiagramm](img/flussdiagramm.png)

### Swimlane mit System-Bahn

![Swimlane mit System-Bahn](img/swimlane.png)

### Entscheidungsbaum

![Entscheidungsbaum](img/entscheidungsbaum.png)

**Rollen und Bahnen**

- Mit Bahn: Kundin (G1), Shopsystem (System), Kundenservice (G2), Inhaberin (G4), Paketdienst (System, extern), Lager (G3)
- Ohne Bahn: die zweite Person im Service, der Freelancer, Zahlungsanbieter/Bank. Die Post steckt in der Bahn Paketdienst mit drin.

**Hinweise zu den Diagrammen**

- Mensch-Schritte sind mit 👤 markiert: Grund lesen, Kulanz entscheiden, Ablehnung begründen, Paket prüfen.
- Legende: durchgezogene Linie = normaler Weg (auch der Nein-Weg), rot gestrichelt = Fehlerpfad, gelbe Dokument-Form = Datenobjekt, Ellipse = Start/Ende, Raute = Entscheidung, rote Kreise in der Swimlane = Übergaben (1)–(12b).
- Die letzte Übergabe Service → Kundin gibt es zweimal, je nach Ausgang: 12a = Ablehnung per Mail, 12b = Erstattung und Mail. Ebenso hat (5) zwei Pfeile, Kulanz ja und Kulanz nein.
- Fehler 1 geht bei „Bestellung suchen" ab und läuft über Nachfragen und Warten wieder zurück.
- Fehler 2 geht bei „Paket zurückschicken" ab, dreht jeden Freitag eine Runde und endet bei „von Hand schließen". Wann und mit welchem Ergebnis geschlossen wird, ist ungeklärt (siehe offene Fragen).
- Fehler 3 geht bei „Paket prüfen" ab und endet offen (unklar).

**Die sieben Primitive**

| Primitiv | wo im Diagramm |
| --- | --- |
| Trigger | Flussdiagramm oben: „Rückgabe-Formular abgeschickt", in der Swimlane der erste Kasten bei der Kundin |
| Schritt | die normalen Kästen, z. B. „Bestellung suchen" oder „Geld erstatten" |
| Verzweigung | die drei Rauten im Flussdiagramm (Reklamation?, 30 Tage?, Kulanz?) und der Entscheidungsbaum |
| Schleife | Fehler 1 (zurück zu „Bestellung suchen") und Fehler 2 (jeden Freitag) |
| Datenobjekt | Rückgabe-Formular, Rücksendeetikett und Buchung „eingegangen" im Flussdiagramm |
| Mensch-Schritt | 👤 in allen drei Diagrammen |
| Fehlerpfad | Fehler 1–3, rot gestrichelt im Flussdiagramm |

**Die vier Hauptfragen**

| Methode | Hauptfrage | bei diesem Fall |
| --- | --- | --- |
| Swimlane | Wer macht was in welcher Reihenfolge? | beantwortet, Swimlane |
| BPMN | Was passiert im Geschäftsprozess? | offen – ich habe eigene Zeichen benutzt, kein BPMN |
| DMN | Wie entscheiden wir innerhalb des Prozesses? | beantwortet, Entscheidungsbaum und Tabelle in Abschnitt 5 |
| UML | Wie ist das System gebaut? | offen, gebaut ist ja noch nichts |

---

## 5 · Entscheidungen

- **Welche:** (1) Ist der Artikel kaputt angekommen? (2) Ist die Lieferung höchstens 30 Tage her? (3) Gibt die Inhaberin Kulanz? – jeweils ja/nein
- **Wer entscheidet:** (1) heute der Service, weil er Freitext liest → Mensch-Schritt. Mit einem Auswahlfeld im Formular könnte das ein If werden. (2) feste Regel → If. (3) die Inhaberin → Mensch-Schritt
- **Abhängig:** ja. (2) kommt nur, wenn (1) nein ist, und (3) nur, wenn (2) nein ist.

**Entscheidungstabelle**

| # | kaputt angekommen? | max. 30 Tage? | Kulanz? | Ergebnis |
| --- | --- | --- | --- | --- |
| 1 | ja | – | – | Übergabe an Reklamation |
| 2 | nein | ja | – | in der Frist erstattet |
| 3 | nein | nein | ja | aus Kulanz erstattet |
| 4 | nein | nein | nein | abgelehnt mit Begründung |

**Testfälle**

| Eingabe | erwartetes Ergebnis |
| --- | --- |
| Normalfall: „gefällt mir nicht", geliefert vor 10 Tagen | Etikett, nach Eingang erstattet |
| Reklamation: „Deckel kam gesprungen an" | geht an die Inhaberin, kein Etikett |
| Kulanz ja: geliefert vor 35 Tagen | Etikett, aus Kulanz erstattet |
| Nein-Weg: geliefert vor 90 Tagen, Inhaberin sagt nein | Ablehnung mit Begründung an die Kundin |
| Grenzwert: genau 30 Tage | noch in der Frist |
| Grenzwert: 31 Tage | geht an die Inhaberin |
| Bestellt vor 34 Tagen, geliefert vor 28 | unklar, hängt an der Frist-Regel |
| Fehler 1: Bestellnummer gibt es nicht | Rückfrage, Rückgabe wartet |
| Fehler 2: Etikett seit 6 Wochen nicht benutzt | bleibt offen, taucht freitags in der Liste auf |
| Fehler 3: benutzte Pfanne kommt zurück | Lager legt sie zur Seite, weiter unklar |

---

## 6 · Offene Fragen und Punkte

| Offene Frage | Wen fragen? |
| --- | --- |
| Widerspruch: Gelten die 30 Tage ab Lieferung (sagt der Service) oder ab Bestellung (sagt die Inhaberin)? | Inhaberin, Service |
| Was passiert eigentlich mit Ware, die benutzt oder beschädigt zurückkommt, und wie oft passiert das? | Service, Inhaberin |
| Nach welcher Zeit genau wird eine Rückgabe geschlossen, wenn kein Paket ankommt? | Inhaberin |
| Wer hakt bei der Kundin nach, wenn auf die Rückfrage zur falschen Bestellnummer keine Antwort kommt? | Service |
| Gibt es für das Shopsystem und den Paketdienst überhaupt eine API und eine Testumgebung für uns? | Freelancer |
| Wie läuft die Rückzahlung im Hintergrund ab und woher kommen die Kontodaten? | Service, Freelancer |
| Wie viel mehr ist im Januar wirklich los, und wie lange dauert das Aufräumen der Liste am Freitag? | Service |
| Darf die zweite Person im Service im Urlaub vertreten, und wer springt bei Inhaberin oder Lager ein? | Service, Inhaberin, Lager |
