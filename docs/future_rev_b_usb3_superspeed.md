# Rev B (futura) — Upgrade a USB 3.0 SuperSpeed 5 Gbps

Questo documento **conserva** tutto il lavoro tecnico sul SuperSpeed per quando vorrai
fare la seconda revisione. La Rev A (attuale) è USB 2.0; questa Rev B aggiunge i 5 Gbps.

## Cosa cambia rispetto alla Rev A (USB 2.0)

- **Connettori:** il lato USB-A **non può più essere un paddle-card** (la spina USB-A 3.0
  ha geometria a due livelli con contatti a molla, non riproducibile su un bordo PCB piatto
  — vedi spiegazione sotto). Serve tornare al connettore discreto **Würth 692112030100**.
  Il lato USB-C passa da 16 pin (USB 2.0) al **24 pin full-featured Würth 632723300011**.
- **PCB:** da 2 layer a **4 layer** con stackup controllato in impedenza.
- **Routing:** coppie SuperSpeed a **90 Ω differenziali**, length-matching intra-coppia
  < 0,1 mm, ground reference continuo su L2, stub minimi.

## Perché il paddle USB-A 3.0 non funziona (per riferimento)

Lo standard USB 3.0 Type-A ha una geometria **two-tier**: i 4 contatti USB 2.0 davanti
sul piano superiore, i 5 contatti SuperSpeed **arretrati e su un gradino a quota diversa**,
realizzati come **contatti a molla che sporgono** sul lato spina (la presa nel PC li tiene
incassati di 0,28 mm per non cortocircuitarli con una spina USB 2.0). Un bordo di PCB
piatto non può riprodurre né il gradino né le molle → SuperSpeed impossibile su paddle.
Fonti: USB.org CabConn 3.0 Compliance Document; USB 3.0 (Wikipedia).

## Tabella di collegamento SuperSpeed (verificata) — per la Rev B

Connettori Rev B: **J1** = Würth 692112030100 (USB-A 3.0 plug) — **J2** = Würth
632723300011 (USB-C receptacle 24 pin).

### ⚠️ Le coppie SuperSpeed si INCROCIANO (TX host ↔ RX device). D+/D- restano dritti.

| Net | J1 (USB-A plug) pin | J2 (USB-C receptacle) pin | Note |
|---|---|---|---|
| VBUS | 1 | A4, A9, B4, B9 | Unire tutti i VBUS |
| GND | 4 + 7 (GND_DRAIN) | A1, A12, B1, B12 + Shell | Massa comune + schermi |
| D+ | 3 | A6 (Dp1) e B6 (Dp2) uniti | Nessun incrocio |
| D- | 2 | A7 (Dn1) e B7 (Dn2) uniti | Nessun incrocio |
| SSTX+ (host TX) | 9 (StdA_SSTX+) | A11 (SSRXp2) e B11 (SSRXp1) uniti | **Incrociato** TX→RX |
| SSTX- (host TX) | 8 (StdA_SSTX-) | A10 (SSRXn2) e B10 (SSRXn1) uniti | Incrociato, stub minimo |
| SSRX+ (host RX) | 6 (StdA_SSRX+) | A2 (SSTXp1) e B2 (SSTXp2) uniti | **Incrociato** RX←TX |
| SSRX- (host RX) | 5 (StdA_SSRX-) | A3 (SSTXn1) e B3 (SSTXn2) uniti | Incrociato, stub minimo |
| CC1 | — | A5 (CC) | Pull-up R1 = 56 kΩ → VBUS |
| CC2 | — | B5 ("VCONN" nel datasheet = CC2) | Pull-up R2 = 56 kΩ → VBUS |
| SBU1/SBU2 | — | A8 / B8 | Non connessi |

Le due lane SS del connettore C si uniscono sulla singola coppia del lato A (reversibilità),
tenendo lo stub il più corto possibile. Il resto (CC, Rp 56 kΩ) è identico alla Rev A.
