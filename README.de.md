# Multi-Branch Network Lab (Cisco Packet Tracer)

[English](README.md) | [العربية](README.ar.md)

Ein Firmennetzwerk mit drei Standorten (eine Zentrale und zwei Filialen), aufgebaut und getestet in Cisco Packet Tracer.

![Netzwerktopologie](images/topology.png)

## Überblick

- **Standorte:** Zentrale (HQ), Filiale 1 (BR1) und Filiale 2 (BR2), verbunden in einer Sterntopologie
- **WAN:** dedizierte, geroutete Verbindungen zwischen der Zentrale und jeder Filiale
- **Routing:** OSPF, Area 0
- **Inter-VLAN-Routing in der Zentrale:** Router-on-a-Stick
- **Adressierungsrichtlinie:** `.1` bis `.20` sind statisch (Gateways, Server, Drucker, Management-PC). Ab `.21` werden die Adressen per DHCP vergeben.

## Zentrale (R-HQ)

| VLAN | Name | Netzwerk | Gateway | Geräte |
|------|------|----------|---------|--------|
| 10 | MGMT | 192.168.10.0/24 | 192.168.10.1 | PC-HQ-MGMT (192.168.10.10, statisch) |
| 20 | EMPL | 192.168.20.0/24 | 192.168.20.1 | PC-HQ-EMP01 (.21), PC-HQ-EMP02 (.22), aus dem DHCP-Pool `POOL-EMPL` |
| 30 | SRVs | 192.168.30.0/24 | 192.168.30.1 | SRV-HQ (192.168.30.10, statisch) |

- Switches: `SW-HQ-Core` und `SW-HQ-Access`, mit 802.1Q-Trunks auf Gig0/1 und Gig0/2
- Der Router `R-HQ` nutzt die Subinterfaces `Gig0/0.10`, `Gig0/0.20` und `Gig0/0.30` (Router-on-a-Stick)

## Filialen

| Standort | Router | LAN | Gateway | Hinweise |
|----------|--------|-----|---------|----------|
| Filiale 1 | R-BR1 | 192.168.40.0/24 | 192.168.40.1 | Drucker `.13` (statisch), übrige Geräte per DHCP von R-BR1 |
| Filiale 2 | R-BR2 | 192.168.50.0/24 | 192.168.50.1 | Drucker `.13` (statisch), übrige Geräte per DHCP von R-BR2 |

## WAN-Verbindungen

| Netzwerk | Seite der Zentrale | Seite der Filiale |
|----------|--------------------|-------------------|
| 10.0.12.0/30 | R-HQ Gig0/1 - 10.0.12.1 | R-BR1 Gig0/1 - 10.0.12.2 |
| 10.0.13.0/30 | R-HQ Gig0/2 - 10.0.13.1 | R-BR2 Gig0/1 - 10.0.13.2 |

Ein `/30`-Netzwerk hat genau zwei nutzbare Adressen. Deshalb passt es gut für eine Verbindung zwischen zwei Routern, ohne Adressen zu verschwenden.

## Routing (OSPF)

| Router | Router-ID |
|--------|-----------|
| R-HQ | 1.1.1.1 |
| R-BR1 | 2.2.2.2 |
| R-BR2 | 3.3.3.3 |

Alle Router befinden sich in Area 0. Die Filialen lernen die Netzwerke der Zentrale und der jeweils anderen Filiale automatisch über die Zentrale.

## Wie ich getestet habe

- Ping zwischen allen VLANs in der Zentrale (Inter-VLAN-Routing funktioniert)
- `show ip ospf neighbor` auf R-HQ: zwei Nachbarn im Zustand `FULL`
- `show ip route` auf den Filialroutern: OSPF-Routen (`O`) zu den anderen Standorten
- Ping von Laptop-BR1 (Filiale 1) zu einem Gerät in Filiale 2. Die Antwort hat `TTL=125`. Das zeigt, dass das Paket durch drei Router gelaufen ist (R-BR1, R-HQ, R-BR2).

Die Screenshots liegen im Ordner `images/`.

## Dateien in diesem Repository

- `network.pkt` - das Packet-Tracer-Projekt
- `configs/` - die Konfiguration jedes Geräts
- `images/` - Screenshots der Topologie und der Tests

## Was ich gelernt habe

Schrittweises Testen (`ping`, `show ip route`, `show ip ospf neighbor`) hilft, Fehler schnell zu finden. Zum Beispiel sah ein fehlgeschlagener Ping wie ein Netzwerkproblem aus, war aber nur ein Tippfehler in einer IP-Adresse.

## Nächster Schritt

ACLs hinzufügen, um das Management-VLAN (VLAN 10) vor den Netzwerken der Filialen zu schützen.

---

Dies ist ein Lernprojekt im Labor, kein produktives Netzwerk.
