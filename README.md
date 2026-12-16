# Fliessband – Materialerkennung und Sortierung

SPS-Projekt in **TIA Portal V18** für ein Fließband. Die Anlage erkennt Werkstücke aus Aluminium, rotem und schwarzem Kunststoff, misst die Bandgeschwindigkeit, zählt die Teile und wirft das gewählte Material aus.

Das Projekt wurde im Labor an der realen Hardware getestet und hat gut funktioniert. Danach habe ich ein HMI für die Bedienung entwickelt.

![HMI](docs/hmi_grundbild.png)

## Hardware

![Netzsicht](docs/netzsicht.png)

- Steuerung: S7-1500, CPU 1511-1 PN
- HMI: KTP1200 Basic PN

## Programm

Programmiert in SCL:

| Baustein | Aufgabe |
|---|---|
| FB4 MaterialErkennung | Erkennt das Material und zählt die Teile |
| FB5 Zeitmessung | Misst die Bandgeschwindigkeit |
| FB6 Auswerfer | Wirft das gewählte Material aus |
| FB7 Band_Steuerung | Band Ein/Aus, Fahrtrichtung, Zähler-Reset |

![SCL-Code](docs/tia_scl_materialerkennung.png)

Der Code liegt im Ordner [`src/`](src/).

## Projekt öffnen

[`projekt/Fliessband.zap18`](projekt/Fliessband.zap18) herunterladen und in TIA Portal V18 über *Projekt → Dearchivieren* öffnen.
