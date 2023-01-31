## Iniziare ##

Per accendere la laser Cut sono necessari questi passagi:

- [Iniziare](#iniziare)
- [Accensione sistema di raffreddamento](#accensione-sistema-di-raffreddamento)
- [Accensione/Caricamento compressore](#accensionecaricamento-compressore)
- [Accensione Ventole di areazione](#accensione-ventole-di-areazione)
  - [Accensione Lasercut](#accensione-lasercut)
- [Importare un progetto](#importare-un-progetto)
- [Software Lasercut 5.3](#software-lasercut-53)

## Accensione sistema di raffreddamento ##

Posizionato dietro la lasercut a destra: `CW-5000`

<p align="center"><img src="https://github.com/lab121/fablab-docs/blob/main/img/lasercut/lasercur_raffreddamento.png"></p>

## Accensione/Caricamento compressore ##

Premere il pulsante rosso di accensione e aspettare che il compressore finisca di caricarsi. Si consiglia di chiudere con le dita i due fori posti in basso, sotto le valvole deumidificanti (TODO: aggiungere foto) del compressore di modo che la valvola possa chiudere. Basta tenerceli per 1 minuti circa. Anche se il manometro nella lasercut segna 0 non preoccuparsi, questo manometro funziona solo quando il laser è in funzione. 

Compressore

<p align="center"><img src="https://github.com/lab121/fablab-docs/blob/main/img/lasercut/compressore.png"></p>

Manometro LaserCut

<p align="center"><img src="https://github.com/lab121/fablab-docs/blob/main/img/lasercut/manometro.png"></p>

## Accensione Ventole di areazione ##

Sono due pulsanti posti a muro a destra della lasercut, facili da riconoscere

### Accensione Lasercut ###

E' sufficiente girare la chiave di accensione verso destra

<p align="center"><img src="https://github.com/lab121/fablab-docs/blob/main/img/lasercut/accensione.png"></p>


## Importare un progetto ##

Il software della LaseCut può Importare vari formati vettoriali, per lo più noi usiamo il formati `.dxf` (Autocad R12 funziona, R14 ha qualche problema) che si può creare con un software di grafica vettoriale tipo: `Adobe, Illustrator`, `Affinity Design` (Windows/Mac), `InkScape` (Linux/Win). Inoltre può aprire i file di tipo `.ecp` che sono il formato specifico del software [lasercut5.3](#software-lasercut-53)

1. Una volta che il file è pronto si può copiare su di una chiavetta o Google Drive Condiviso e caricare nel [PC-LASER](strumenti#pc-laser). 
2. Aprire il programma cliccando l'icona `Lasercur5.3` 
3. File -> Import -> Seleziona il file -> Open
4. Modifica parametri e/o layer, tipo di incisione
5. Pulsante `Download Current` per caricare il progetto nella lasercut 
6. Premi `Dell All` per eliminare gli altri progetti dalla lasercut
7. Premi ora `Download Current`

Prima di stampare è importante regolare bene la lasercut:

<p align="center"><img src="https://github.com/lab121/fablab-docs/blob/main/img/lasercut/display.png"></p>

1. Posizionare bene il materiale e tenerlo fermo (con dei pesi o del nastro) solo nel caso in cui sia del materiale leggero, questo perché all'interno della lasercut il compressore fa muovere l'aria per rimuovere i fumi.
2. Muovere il laser usando le freccette per posizionarlo nel punto di partenza dell'incisione
3. Premere il punsante `Test` e vedere che il riquadro di incisione non fuoriesca dal materiale
4. Quando si è pronti premere `Start` (In ogni momento si può premere `Pause`)

## Software Lasercut 5.3 ##

<p align="center"><img src="https://github.com/lab121/fablab-docs/blob/main/img/lasercut/software.png"></p>

Questo è il software specifico della lasercut, in grado di interfacciarsi con essa e anche di eseguire comandi.
Nella visualizzazione del disegno, il `punto blu` indica il punto dove inizierà il laser ad incidere/tagliare

Questi elencati sono alcuni dei comandi solitamente utilizzati prima di mandare in incisione un progetto. Per quanto riguarda la calibrazione del laser ci sono delle tabelle appese al muro dietro alla postazione PC.

| Parametro  | Descrizione |
| ------------- | ------------- |
| Run Box  | Stessa cosa che pigiare `Test` nella lasercut |
| Download  | carica progetto nella lasercut |
| Tools -> Unite lines | Usato per unire le linee di contorno spezzate |
| Laser -> Simulate | simula l'azione del laser, per poterlo vedere bene si consiglia di diminuire la velocità |

Funzioni da sapere

| Funzione  | Descrizione |
| --------- | ------------- |
| Sequenza | è l'ordine con cui vengono eseguiti i `layer` elencati in altro a destra, ordine va dall'alto al basso (top-down) |
| Engrave  | incisione fatta dal laser |
| Scan Gap | distanza tra le incisioni dell' `engrave` (es: 0.1 .Se il valore è troppo grande si vedranno delle righe separate nell' engrave) | 