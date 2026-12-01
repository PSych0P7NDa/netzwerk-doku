# Netzwerk-Topologie

Stand: 2026-12-01

## Überblick

- Internet: 250 Mbit/s (Anbieter: KNÖV-NetT)
- Router: Fritzbox 7530 AX
- Fernzugriff: Tailscale

## Diagramm

```mermaid
flowchart TD
    Internet((Internet)) --> FB[Fritzbox 7530 AX]
    FB -->|LAN 1| SW1[Switch 1]
    FB -->|LAN 2| SW2[Switch 2, 2,5G]
    SW1 --> PVE[Mini-PC Proxmox]
    SW1 --> PI[Raspberry Pi 5]
    SW2 --> SW3[Switch 3, 2,5G]
    SW2 --> TV1[TV]
    SW2 --> LAP[Laptop]
    SW2 --> AP[Access Point]
    SW3 --> GPC[Gaming-PC]
    SW3 --> PS[PlayStation]
    SW3 --> TV2[TV]
    PVE --- VM1[Nextcloud]
    PVE --- VM2[Jellyfin]
    PVE --- VM3[Home Assistant]
    PVE --- VM4[Immich]
    PI --- S1[WireGuard]
    PI --- S2[AdGuard Home]
```

## Hinweise

- Kaskade Fritzbox → Switch 2 → Switch 3 ist bewusst, Switch 2 überbrückt den Raum
- Freie LAN-Ports an der Fritzbox: 4 (Stand oben)

## Subnetze

| Netz | Bereich | Zweck |
|---|---|---|
| Heimnetz | 192.168.178.0/24 | Alle Geräte |
