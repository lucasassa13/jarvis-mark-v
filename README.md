# J.A.R.V.I.S. MARK V — integrazioni progressive (build 2)

## Cosa è stato aggiunto in questa build
- Centro integrazioni nell'interfaccia.
- Meteo funzionante tramite Open-Meteo: ricerca città e condizioni correnti. Per uso non commerciale non richiede una chiave API; attribuzione mostrata nell'app. Consultare i termini ufficiali per altri usi.
- Istruzioni per creare un Comando Rapido iOS che avvia la PWA tramite Siri. Il collegamento Siri non viene installato automaticamente.
- Pannelli di configurazione e documentazione per Gmail, Google Calendar, Spotify e Home Assistant. Questi servizi restano NON COLLEGATI finché non viene completata la rispettiva autenticazione e configurazione.
- Cache PWA aggiornata.

## Pubblicazione / aggiornamento GitHub Pages
1. Estrarre lo ZIP.
2. Aprire il repository `jarvis-mark-v` su GitHub.
3. Selezionare Add file → Upload files.
4. Caricare tutti i file di questa cartella nella radice, sovrascrivendo quelli con lo stesso nome.
5. Premere Commit changes.
6. Attendere la pubblicazione GitHub Pages.
7. Su iPhone, chiudere e riaprire la PWA. Se mostra ancora la vecchia versione, rimuoverla dalla schermata Home e aggiungerla nuovamente da Safari.

## Meteo
La scheda Meteo usa l'API di geocodifica e previsioni Open-Meteo. Inserire una città e premere CONSULTA; J.A.R.V.I.S. chiede conferma prima della richiesta online. I dati meteo richiedono connessione Internet. Fonte: https://open-meteo.com/ — uso gratuito non commerciale, soggetto a condizioni e attribuzione CC BY 4.0.

## Siri su iPhone
La PWA non può registrare da sola un comando Siri né eseguire azioni in background. Per creare il collegamento: 
1. Aprire Comandi Rapidi su iPhone e creare un nuovo comando.
2. Aggiungere l'azione “Apri URL”.
3. Inserire l'URL pubblico GitHub Pages, per esempio `https://TUO-USERNAME.github.io/jarvis-mark-v/`.
4. Rinominare il comando `Apri J.A.R.V.I.S.`.
5. Usare “Ehi Siri, Apri J.A.R.V.I.S.”.

## Gmail e Google Calendar — ancora da configurare
Richiedono un progetto Google Cloud, l'abilitazione delle API pertinenti, un OAuth Client ID configurato per l'origine GitHub Pages e schermata di consenso. Gmail e Calendar devono chiedere solo gli scope minimi necessari. Questa build NON legge né modifica email o eventi. Non inserire password o client secret nei file pubblici. La configurazione OAuth completa richiede una fase dedicata, test e revisione dei permessi.
- Gmail: https://developers.google.com/workspace/gmail/api
- Calendar: https://developers.google.com/workspace/calendar/api
- OAuth: https://developers.google.com/identity/protocols/oauth2/

## Spotify — ancora da configurare
Richiede una app Spotify Developer e OAuth Authorization Code with PKCE. Questa build non si autentica e non controlla la riproduzione. Non inserire Client Secret in un'app browser o su GitHub. Alcune funzioni possono dipendere dal piano/account e dalle regole correnti di Spotify. https://developer.spotify.com/documentation/web-api

## Smart Home — ancora da configurare
Richiede Home Assistant configurato e un'integrazione autenticata. Non incollare token Home Assistant in file pubblici o chat. https://www.home-assistant.io/

## Sicurezza e limiti
- GitHub Pages è hosting statico: non è un backend segreto e non può custodire credenziali private.
- I servizi Google/Spotify/Home Assistant NON sono collegati in questa build. I pulsanti aprono documentazione ufficiale.
- La PWA non ha accesso completo alle app, notifiche, impostazioni o processi in background di iOS.
- La memoria locale precedente resta nel browser e non è cifrata né sincronizzata: non salvare dati sensibili.
- Le operazioni locali e le richieste online supportate chiedono conferma.
