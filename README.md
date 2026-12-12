# Daniele Mapbox Navigator

Navigatore Android personale basato su Mapbox Navigation SDK. Usa la posizione reale del telefono e offre un'esperienza turn-by-turn completa in italiano.

## Funzioni incluse (v0.3.0 — in verifica)

- GPS reale con map matching sulla strada.
- Barra di ricerca Mapbox con suggerimenti per indirizzi, luoghi e punti di interesse.
- Selezione diretta del risultato e calcolo immediato del percorso.
- Selezione della destinazione con pressione prolungata sulla mappa.
- Edifici 3D, visuale inclinata e pulsante rapido per passare tra mappa 2D e 3D.
- Indicatore grafico della destinazione sulla mappa.
- Interfaccia personalizzata con barra flottante, pannello risultati e comandi compatti.
- Percorso automobilistico con traffico e ricalcolo automatico fuori rotta.
- Linea del percorso aggiornata durante la guida e freccia della prossima manovra.
- Istruzioni grafiche e vocali in italiano.
- Tempo di arrivo, tempo residuo e distanza residua.
- Comandi per ricentrare la mappa, vedere l'intero percorso, silenziare la voce e terminare la navigazione.
- Stile Mapbox Navigation automatico chiaro/scuro in base al tema del telefono.
- Supporto Android 6.0+ (`minSdk 23`) e dispositivi Android con pagine di memoria da 16 KB.
- Workflow GitHub Actions manuale per produrre un APK di debug scaricabile.

## Novità v0.3.0

- Layer Mapbox Traffic attivabile: verde (scorrevole), giallo (moderato), arancio (intenso), rosso (grave), viola (chiusura segnalata). Una strada senza colore non implica assenza di traffico.
- La copertura e la frequenza dei dati dipendono da Mapbox e dalla connessione; il layer non è un servizio di emergenza.
- Modalità 3D con inquadratura adattiva delle manovre; la modalità 2D conserva la visuale dall'alto anche durante il tracking.
- Indicatore GPS con stima dell'accuratezza orizzontale, avviso di segnale debole o assente e controllo dell'età del fix prima di calcolare un percorso.
- Vincolo della direzione iniziale applicato soltanto quando il dispositivo si muove e il fix è sufficientemente accurato.
- Le risposte di routing superate da una richiesta successiva non avviano una navigazione indesiderata.
- La parte già percorsa della rotta viene aggiornata con la posizione dell'indicatore.

### Verifica prima dell'uso su strada

1. Eseguire lint, unit test e assembleDebug con il workflow APK.
2. Su un dispositivo reale, verificare permessi negati, GPS approssimativo, perdita e recupero del segnale, ricerca di più destinazioni in rapida successione e annullamento della ricerca.
3. Verificare che i pulsanti 2D/3D, traffico, panoramica e ricentramento funzionino con orientamento verticale e orizzontale.
4. Verificare layer e colori in una zona coperta dal servizio Mapbox, nonché l'aggiornamento della linea già percorsa.
5. Con un passeggero o in un ambiente controllato, verificare ricalcolo, manovre vocali e recupero da perdita di rete. Non usare l'app come unico riferimento fino alla validazione.

## Requisiti

- Android Studio Quail 4 (2026.1.4) o compatibile.
- JDK 17.
- Account Mapbox.
- Un token Mapbox pubblico (`pk...`).
- Un token Mapbox segreto (`sk...`) con ambito **Downloads:Read**.

La configurazione usa Mapbox Navigation SDK `3.30.0`, Mapbox Search SDK `2.30.0`, Android Gradle Plugin `9.4.0`, Gradle `9.6.0`, `compileSdk 37` e `targetSdk 36`.

## Configurazione locale

Non inserire mai i token nei file versionati del repository.

Nel file globale `~/.gradle/gradle.properties` aggiungi:

```properties
MAPBOX_DOWNLOADS_TOKEN=<TOKEN_SEGRETO_MAPBOX>
MAPBOX_PUBLIC_TOKEN=<TOKEN_PUBBLICO_MAPBOX>
```

Poi apri il progetto in Android Studio, sincronizza Gradle e avvia l'app su un telefono Android reale. Per la navigazione servono posizione precisa, connessione dati e notifiche.

## Generare l'APK su GitHub

Nel repository apri **Settings → Secrets and variables → Actions** e crea questi due repository secrets:

| Nome | Valore |
|---|---|
| `MAPBOX_DOWNLOADS_TOKEN` | Token segreto Mapbox con `Downloads:Read` |
| `MAPBOX_PUBLIC_TOKEN` | Token pubblico Mapbox che inizia con `pk.` |

Apri quindi **Actions → Build Android APK → Run workflow**. A build terminata, scarica l'artifact **Daniele-Navigator-debug**.

## Uso

1. Concedi posizione precisa e notifiche.
2. Attendi il messaggio che conferma il GPS pronto.
3. Cerca un indirizzo o un luogo e selezionalo dai suggerimenti. In alternativa, tieni premuto sulla mappa.
4. Attendi il calcolo del percorso e inizia a guidare.
5. Usa il pulsante `2D/3D` per cambiare prospettiva e il pulsante rosso per terminare la navigazione.

> Sicurezza: non interagire con il telefono durante la guida. Imposta la destinazione prima di partire e rispetta sempre la segnaletica stradale.

## Privacy e costi

La posizione e le richieste di percorso vengono elaborate dai servizi Mapbox necessari al funzionamento del navigatore. Il progetto non contiene un backend proprio e non salva una cronologia personale dei viaggi. Consulta [PRIVACY.md](PRIVACY.md).

Mapbox applica le condizioni e le soglie del piano associato all'account. Verifica sempre la [pagina prezzi ufficiale Mapbox](https://www.mapbox.com/pricing/) prima di un uso esteso.

## Roadmap

- Preferiti Casa e Lavoro.
- Percorsi alternativi.
- Limiti di velocità e avvisi.
- Punti di riferimento 3D avanzati.
- Android Auto.
- Cache predittiva e mappe offline.
- Interfaccia personalizzata in stile infotainment automobilistico.

## Documentazione

- [Installazione Navigation SDK](https://docs.mapbox.com/android/navigation/guides/install/)
- [Documentazione Navigation SDK Android](https://docs.mapbox.com/android/navigation/)

## Licenza

Codice distribuito con licenza MIT. Mapbox e i relativi SDK restano soggetti alle rispettive condizioni di utilizzo.
