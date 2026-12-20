# liot-firmware
Pacchetti firmware OTA firmati per LIOT

## PRDYELE0048 0.0.15

- Il driver invia soltanto i byte RGBW dei pixel effettivamente configurati.
- Elimina gli zeri oltre fine catena che cancellavano il frame, provocando il doppio tocco, colori alterati e il sesto LED spento.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.14

- Il colore fisso viene ora salvato come frame statico RGBW completo in NVS.
- Al riavvio tutti i pixel, incluso il sesto, ricevono gli stessi valori RGBW selezionati senza ricalcoli o scenari temporizzati.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.13

- La palette colori fissi sospende la playlist memorizzata, impedendo che sovrascriva e spenga il colore appena scelto.
- La selezione di un successivo scenario dinamico riabilita normalmente la playlist.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.12

- La palette colori fissi scrive immediatamente l'RGBW su ogni pixel configurato, senza transizioni o frame intermedi spenti.
- Corregge i LED che restavano al frame precedente/spento dopo la selezione di un colore.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.11

- Un retry OTA Wi-Fi annulla correttamente l'upload precedente prima di riaprire la partizione firmware.
- Evita l'errore HTTP 500 causato da una sessione `Update` rimasta aperta dopo una perdita di rete.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.10

- La scelta dalla palette colori fissi accende immediatamente la lampada e applica il frame RGBW selezionato.
- Corregge il caso in cui un precedente stato OFF impediva alla nuova palette di illuminare i LED.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.9

- La palette dei colori fissi usa ora uno scenario standard RGBW, con i quattro valori salvati in NVS.
- Al riavvio tutti i LED e la cromaticità RGBW tornano identici alla selezione effettuata.
- Le vecchie palette fisse in SPIFFS vengono migrate automaticamente alla nuova memoria NVS.
- Manifest OTA: `PRDYELE0048/latest.json`.

## PRDYELE0048 0.0.8

- Corregge l'applicazione dell'offset gruppo alle scene RGBW locali persistenti.
- Ripristina il sesto LED e la cromaticità esatta del colore fisso dopo il riavvio.
- Manifest OTA: `PRDYELE0048/latest.json`.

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
