# Note di fabbricazione — Paddle-card USB-A 2.0 (J1)

Il lato USB-A è il **bordo del PCB** con 4 gold fingers che fanno da spina. Nessun
connettore da comprare, ma ci sono requisiti di fabbricazione specifici da rispettare,
altrimenti la spina si consuma o fa contatto male.

## Requisiti che io conosco con certezza

- **4 piazzole sul layer TOP** (solo lato superiore — la spina USB-A ha i contatti su un
  lato solo), ordine dei contatti: **1=VBUS, 2=D-, 3=D+, 4=GND**.
- **Finitura oro sui gold fingers:**
  - ENIG va bene per uso leggero/saltuario.
  - **Hard gold elettrodeposto (30-50 µin)** è preferibile per inserimenti ripetuti
    quotidiani (è la finitura per edge-connector). JLCPCB ha l'opzione "Gold fingers"
    (costo extra, ma è pensata esattamente per questo).
- **Smusso/bevel sul bordo d'inserimento** (~45°) così la spina entra bene nella porta.
  L'opzione gold-fingers dei fab include la beveling.
- **Keepout attorno ai gold fingers:** niente componenti, via o pad entro ~1 mm; il rame
  degli strati interni va arretrato (~3 mm) per non esporlo durante la smussatura.
- **Solder mask:** i gold fingers devono essere **esposti** (senza mask sopra).

## Punti da verificare tu prima di ordinare

- **Dimensioni esatte dei pad** (larghezza, passo, lunghezza) e larghezza del paddle:
  seguire il **disegno meccanico della spina USB-A 2.0**, oppure — più sicuro — partire
  da un **footprint paddle già collaudato** dalla community (cercare "USB Type A Plug"
  edge/paddle: usati in molti dongle Arduino/ESP) e confrontarlo col disegno.
- **Spessore del PCB:** la porta USB-A accetta bene una linguetta da **~2,0 mm**. Con il
  classico **1,6 mm** la spina entra ma resta **un po' lasca** (contatto meno saldo);
  molti progetti DIY usano 1,6 mm e funziona, eventualmente con un pezzetto di nastro come
  spessore. Se vuoi un fit più saldo, ordina il PCB a **2,0 mm** (JLCPCB lo offre) —
  verificando però che il footprint del connettore USB-C scelto tolleri 2,0 mm.

## Riassunto ordine PCB (bozza)

- 2 layer, spessore 1,6 mm (o 2,0 mm per fit più saldo)
- Opzione **Gold fingers** attiva (hard gold + bevel 45°)
- Finitura resto scheda: HASL o ENIG indifferente per USB 2.0
