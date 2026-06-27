# FUNZIONALITÀ

## STATO ATTUALE DEL GIOCO:

Attualmente, il gioco prevede le seguenti funzionalità e meccaniche:
- **Generazione Procedurale**: ad ogni partita, il mondo viene generato proceduralmente con un proprio seed unico, posizionando casualmente stelle e pianeti orbitanti attorno ad esse.

- **Movimento della navicella**: la navicella segue automaticamente il puntatore del mouse muovendosi a una velocità proporzionale alla distanza tra esso e la navicella (entro un limite massimo e in base alla statistica di velocità corrente).

- **Combattimento**: su comando del giocatore, la navicella spara dei proiettili che acquisiscono automaticamente il bersaglio più vicino e, dopo sufficiente danno, lo distruggono. In caso di collisione fra navicella e pianeta, il giocatore subisce danni e successivamente entra in un breve stato di invulnerabilità.

- **Sistema di collisioni**: per ogni coppia di oggetti, il gioco può controllarne la collisione e gestire le opportune conseguenze, come raccolta di risorse o applicazione del danno.

- **Risorse**: alla distruzione di un pianeta segue il drop di materiali, con rarità e quantità casuali. Se il giocatore si avvicina sufficientemente, li raccoglie e li aggiunge al proprio inventario. Se il giocatore possiede una sufficiente quantità di un certo materiale, una certa statistica viene migliorata. Ad esempio, con sufficiente ferro si aumenta la velocità della nave.

- **Gestione Risorse e Statistiche**: il gioco possiede un sistema di gestione delle risorse e delle statistiche della navicella. La vita viene persa, il carburante viene consumato durante il movimento, le statistiche possono e devono essere migliorate.

- **Interfaccia Grafica**: HUD con salute e carburante costantemente aggiornati, menù e schermate disponibili.


## FUNZIONALITÀ FUTURE PREVISTE (alcune di queste sono già parzialmente implementate, alcune solo pensate per il futuro):

- Asteroidi che vagano per lo spazio e rilasciano materiali alla distruzione.
- MedKit e taniche di carburante sparse per il mondo che permettono di recuperare le risorse mancanti.
- Risorsa dell'energia che stabilisce se il giocatore può sparare o meno.
- Stelle distruttibili che con la propria gravità attirano il giocatore e applicano ingenti danni in caso di collisione.
- Classi di default per la navicella del giocatore con statistiche e risorse di base, come "Tank", "Stealth", "Fighter" o altri.
- Sistema di accesso all'inventario e crafting di moduli ed equipaggiamenti aggiuntivi per la nave.
- Generazione di intere galassie con diversi sistemi che sono soggetti a condizioni ambientali speciali (come alte temperature, veleno o altri) alle quali il giocatore deve rispondere con opportuni moduli e equipaggiamenti. Ogni galassia ha un difficile Boss da sconfiggere che ricompensa adeguatamente il giocatore.
- Navicelle nemiche che vagano per lo spazio e tentano di sconfiggere il giocatore.