# liot-firmware
Pacchetti firmware OTA firmati per LIOT

## PRDYELE0048 0.0.7

- Ripristina il numero di LED RGBW dalla scena fissa salvata prima di ricreare il frame al boot.
- Corregge il sesto LED spento dopo togli/ridare alimentazione quando la scena contiene sei RGBW.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.6

- Corregge il ripristino del colore RGBW fisso dopo un power-cycle: il frame LED viene reinviato dopo l'abilitazione dell'uscita a 24 V.
- Il motore e i LED ripartono quindi con l'ultimo stato luminoso selezionato.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.5

- Corregge la persistenza della scena colore fisso: l’ultimo colore RGBW viene ripristinato dopo il riavvio del controller.
- Se una scena salvata non e’ leggibile, il controller torna all’arcobaleno anziche’ restare spento.
- Manifest OTA: `PRDYELE0048/latest.json`.
