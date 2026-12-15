# Level UP Server Chat

Chat per Windows con stanze protette da password, messaggi privati, file e messaggi vocali, cifrati sul PC di chi li invia. Funziona via Internet, senza dover configurare un server.

Il programma è **open source**: tutto il codice è in [`chat.py`](chat.py) e chiunque può leggerlo per controllare cosa fa. Nel programma, in *Impostazioni → Open source*, trovi il link a questa pagina e l'elenco delle librerie usate.

## Cosa fa

- **Stanze con password.** Entri scrivendo il nome della stanza e una password di almeno 8 caratteri. Chi conosce entrambi legge i messaggi, gli altri no.
- **Messaggi privati a due**, con reazioni, cifrati con una chiave che conoscono solo i due PC.
- **File** fino a 20 MB e **messaggi vocali** fino a 1 minuto.
- **Account e profili** con foto, banner e biografia, elenco dei membri e amicizie.
- **Notifiche di Windows** con più suoni a scelta, avvio con Windows e ritorno in primo piano se la finestra è ridotta a icona.
- **Temi e prestazioni:** più temi di colore, sfondo animato, modalità leggera per i PC meno potenti, schermo intero (F11).
- **Aggiornamenti dal programma:** controlla le versioni pubblicate qui su GitHub e mostra le novità.

## Installazione

1. Vai alla pagina delle [**Releases**](https://github.com/skanadev/levelup-chat/releases) e scarica `Level UP Server Chat.exe`.
2. Avvialo. Non serve installare altro: Python e le librerie sono già dentro il file.

Requisiti: Windows 10 o 11 con il componente *Microsoft Edge WebView2* (su Windows 11 c'è già, su Windows 10 si scarica gratis da Microsoft).

Windows SmartScreen può avvisare che il programma non è riconosciuto: succede con i programmi nuovi senza firma digitale. Visto che il codice è pubblico, puoi anche compilarlo da solo, come spiegato sotto.

## Come funziona e cosa è protetto

**Stanze.** Dal nome della stanza e dalla password, il tuo PC ricava con PBKDF2-SHA256 (300.000 iterazioni) due cose: il nome di un canale e una chiave di cifratura. I messaggi e i file vengono cifrati (Fernet, dalla libreria `cryptography`) **prima di lasciare il PC** e viaggiano su un server MQTT pubblico (HiveMQ, porta 8883 con TLS). Né il server né il nome della stanza in chiaro compaiono mai in rete.

**Messaggi privati.** Ogni utente ha una coppia di chiavi X25519. La chiave pubblica viene registrata nel database, mentre quella privata resta sul PC. Il segreto condiviso viene derivato con HKDF e lo conoscono solo i due interlocutori. Se la chiave di un contatto cambia, il programma chiede una conferma.

**Account.** Registrazione, accesso, profili, amicizie e presenza passano da un database [Supabase](https://supabase.com). La chiave presente nel codice è la chiave *pubblica* prevista per i client: la protezione dei dati è affidata alle regole del database, non al fatto che la chiave sia nascosta.

**Aggiornamenti.** Il programma scarica il nuovo `.exe` dalle Releases di questo repository e controlla l'impronta SHA-256 del file prima di sostituire quello in uso.

### Cosa vede il server

Indirizzo IP, orari e dimensione dei messaggi. **Non** vede il testo, i file né i vocali.

### Limiti da conoscere

- La sicurezza di una stanza dipende dalla sua password. Una password corta o prevedibile si può indovinare provando molte combinazioni su traffico intercettato: scegline una **lunga** e condividila solo in privato.
- Chi conosce nome e password di una stanza può leggerla e scriverci, come in ogni stanza condivisa.
- I messaggi cancellati dalla cronologia vengono eliminati solo da questo dispositivo.
- Il programma non è stato sottoposto a un audit di sicurezza indipendente. Se trovi un problema, vedi la sezione *Segnalazioni*.

## Eseguire o compilare dal sorgente

Serve Python 3.13 su Windows.

```bat
py -3.13 -m pip install "paho-mqtt>=2" cryptography pywebview winotify sounddevice psutil pyinstaller
py -3.13 chat.py
```

Per creare l'eseguibile basta fare doppio clic su `crea_exe.bat`, che esegue:

```bat
py -3.13 -m PyInstaller --onefile --windowed --noconfirm --icon levelup.ico --name "Level UP Server Chat" chat.py
```

Il file finale compare in `dist\Level UP Server Chat.exe`.

## Librerie open source usate

| Libreria | Licenza | A cosa serve |
|---|---|---|
| [paho-mqtt](https://github.com/eclipse/paho.mqtt.python) | EPL 2.0 / EDL 1.0 (BSD-3) | collegamento ai server MQTT |
| [cryptography](https://github.com/pyca/cryptography) | Apache 2.0 / BSD-3 | cifratura di messaggi e file |
| [pywebview](https://github.com/r0x0r/pywebview) | BSD-3 | finestra e interfaccia |
| [winotify](https://github.com/versa-syahptr/winotify) | MIT | notifiche di Windows |
| [sounddevice](https://github.com/spatialaudio/python-sounddevice) | MIT | registrazione dei vocali |
| [psutil](https://github.com/giampaolo/psutil) | BSD-3 | misura della memoria usata |
| [PyInstaller](https://github.com/pyinstaller/pyinstaller) | GPL 2.0 con eccezione | creazione dell'`.exe` |

Le licenze sono quelle dichiarate dai rispettivi progetti: il testo completo è nelle loro pagine.

## Segnalazioni

- **Problemi e idee:** apri una *Issue* in questo repository.
- **Problemi di sicurezza:** non pubblicarli in una Issue aperta. Scrivi in privato all'indirizzo email che trovi in *Impostazioni → Assistenza*.
- **Aiuto e novità:** [Discord](https://discord.gg/levelup-1412119541919776930) · [Guida ProMods](https://iowebweb.wixstudio.com/levelup/server) · [Linktree](https://linktr.ee/levelupserver)
