Questo è il wiki del FabLab di Alessandria. E' nostro intento raccogliere qua tutta la documentazione per utilizzare il fablab. E' un wiki quindi può essere aggiornato da ogni volenteroso/a. Per iniziare vai all'indice: 

se vuoi saperne di più su cosa è un FabLab clicca [qua](https://www.lab121.org/fablab-alessandria/)

- [Indice](Indice)

# Collabora #

Per iniziare a collaborare ci si deve iscrivere a [GitHub](https://github.com/login) ed inviare il proprio `username` in una mail a
info@lab121.it chiedendo di poter essere aggiunto al wiki del fablab.

Per chi sa usare `Git` si può clonare il codice e lavorare localmente per gli altri si possono editare le pagine direttamente da web. Il wiki è scritto in un linguaggio chiamato MarkDown, molto semplice e standard. GitHub ha una documentazione specifica [qua](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## Inserimento immagini ##

E' possibile inserire immagini da web oppure con Git, in ogni caso va fatto andando nella cartella `code` -> `img` e selezionando
`upload file` per caricare l'immagine in GitHub:

![](https://github.com/lab121/fablab-docs/blob/main/img/caricaImmagine.png)

Una volta che l'immagine è caricata si può copiare il suo link (es. `https://github.com/lab121/fablab-docs/blob/main/img/caricaImmagine.png` che per convenzione chiamerò `link_immagine`) e andando nella pagina del wiki dove si vuole inserire usare
questo formato:

`![](link_immagine)`

nel caso in cui si voglia ridimensionare l'immagine la cosa si complica, la linea da aggiungere è:

```<p align="center"><img src="link_immagine" width="<dimensione>"></p>```

dove per `<dimensione>` si intende la larghezza in pixel, ad esempio `500` è un buon compromesso per una immagine centrata

## Inserire dei file 3D o altri formati pesanti ##

In questo caso ci si appoggia a Google Drive, prima di tutto si deve richiedere al *Lab121* di essere aggiungi al GDrive condiviso. Poi si caricano i file nella cartella prescelta e si linka la cartella nel wiki, ad esempio per puntare ai file del progetto *Scacchi* in stampanti 3D si è usato:

```[nomedellink](https://drive.google.com/drive/folders/123456abcdef?usp=sharing)```

dove `123456abcdef` è la stringa generata da google scegliendo la condivisione con link. Si aprirà quindi la pagina di GDrive (è Necessario essere loggati in Google) come mostrato qua:

<p align="center"><img src="https://github.com/lab121/fablab-docs/blob/main/img/gdriveDir.png" width="800"></p>


## Suggerimenti ##

Un trucchetto valido è aprire con il pulsante `Edit` le pagine esistenti e prendere spunto