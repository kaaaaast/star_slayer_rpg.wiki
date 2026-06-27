## Architettura del Progetto:

L'architettura del progetto è basata sul **pattern MVC** (model, view, controller) visto a lezione, che separa le entità del gioco, la loro visualizzazione e il loro controllo e aggiornamento durante la sessione di gioco. Questo permette una chiara distinzione delle responsabilità e favorisce l'estendibilità del codice.

## Organizzazione delle classi:

### 1. controller Package: classi che controllano lo stato del gioco:
- **GameInitializer**: gestisce l'inizializzazione di una partita e ne gestisce il ciclo di vita. Come scritto nel JavaDoc, attualmente questa classe accentra un po' troppe responsabilità su di essa, infatti si occupa di generare/caricare il mondo, creare le viste e le scene, avviare il gameloop, gestire i vari menu/schermate e salvataggio/caricamento della partita. Per mancanza di tempo non è stato ancora fatto tutto l'opportuno refactoring, ad eccezione del _GameViewCreator_ (classe che genera tutte le views necessarie) che si trova nel package _views_.
- **GameLoop**: estende _AnimationTimer_, si occupa di aggiornare le viste degli oggetti e l'interfaccia. La classe gestisce esclusivamente il rapporto fra modello e visualizzazione, perchè la logica è delegata al _GameManager_.
- **InputManager**: gestisce gli input ricevuti dal giocatore.
- **SceneManager**: gestisce la logica delle scene e il passaggio fra i vari menù del gioco.
- **ShipGenerator**: gestisce la creazione della navicella del giocatore, impostando i valori iniziali delle risorse e delle statistiche. Attualmente contiene anche quali sono i valori di default, ma come descritto nel JavaDoc in futuro tutto dovrebbe essere spostato su classi / JSON di config appositi.
- **WorldGenerator**: si occupa di generare il mondo, ovvero i sistemi di stelle e pianeti che popolano il mondo di gioco e relativo seed. Come per _ShipGenerator_, attualmente nella classe sono anche contenuti alcuni valori di default per la generazione. _NOTA: nonostante il gioco sia pensato per essere Open World, ad oggi non esiste una logica di rendering per chunk e quindi per fornire una demo del gioco eseguibile WorldGenerator si occupa di creare solo un piccolo numero finito di sistemi in una piccola porzione di mappa._

- Nel subpackage **FXML**, sono contenuti i controller che gestiscono il cambio delle scene tramite _SceneManager_ in base al pulsante premuto.

### 2. gamelogic Package: classi che gestiscono la logica del gioco:
- **Camera**: rappresenta la camera del gioco
- **CollisionSystem**: gestisce le collisioni del gioco, come quelle fra il giocatore e i pianeti / oggetti raccoglibili, oppure fra i proiettili e gli oggetti del mondo. La sua responsabilità è solo questa: infatti, il calcolo dei danni o la scelta del bersaglio è delegata alle classi apposite.
- **DropSystem**: gestisce i drop dei materiali.
- **GameManager**: gestisce gli eventi del gioco attuale, coordinando la logica del gioco (come aggiornamento delle posizioni degli oggetti e controllo delle collisioni). Anche qui la responsabilità è ben separata, perchè tutti i compiti sono poi delegati alle classi apposite (es. collisioni tramite _CollisionSystem_)
- **UpgradeManager**: gestisce gli upgrade della navicella.

### 3. model Package: classi che gestiscono gli oggetti del gioco:
**3.1 - Sub-Package _entities_:**
- **GameObject**: racchiude i parametri e i comportamenti generici condivisi da tutti gli oggetti del mondo di gioco.
- **Asteroid, Planet, Star**: rappresentano corpi celesti che popolano il mondo. Come scritto nel JavaDoc, l'orbita è attualmente conservata nella classe _Planet_ poichè è l'unico oggetto orbitante. In futuro, è opportuno spostare l'orbita in una classe apposita.
- **Ship**: rappresenta la navicella del giocatore. Offre diversi metodi ma tutti sono relativi strettamente alla gestione della navicella, mantenendo la responsabilità unica.
- **Projectile**: rappresenta un proiettile. La responsabilità è ben definita perchè in questa classe non viene dichiarato come viene scelto il target, o il comportamento a seguito delle eventuali collisioni, ma solo e semplicemente le proprietà del proiettile e il suo movimento verso il target, che viene scelto tramite le apposite classi.
- **Inventory**: inventario del giocatore.

**3.2 - Sub-Package _pickups_:**
- **PickUp**: racchiude i parametri generici condivisi da tutti gli oggetti raccoglibili del mondo di gioco.
- **MedKit, Fuel**: rappresentano oggetti consumabili dal giocatore per ripristinare le relative risorse della navicella..
- **ResourceDrop**: rappresenta un minerale che viene droppato alla distruzione di un corpo celeste.
- **DropType, Tier**: enum che servono rispettivamente per elencare i tipi di minerali disponibili e le rarità che un certo oggetto raccoglibile può avere.

**3.3 - Sub-Package _stats_:**
- **ResourceType, StatType**: enum che servono rispettivamente per elencare le risorse della navicella (vita, carburante...) e le statistiche della navicella (velocità, fire rate...).
- **ResourceStat**: gestisce una risorsa della nave. A differenza di _ShipStats_ _(vedi sotto)_, la classe rappresenta una generica risorsa con un massimo e un minimo e successivamente le risorse vengono implementate tramite una Mappa che associa una ResourceType a una ResourceStat.
- **ShipStats**:  gestisce le statistiche della nave. Visto che non c'è bisogno di un massimo e un minimo, ShipStats sfrutta direttamente una Mappa fra StatType e un valore in float.

### 4. persistence Package: classi che gestiscono la persistenza dei dati:
La persistenza dei dati è stata effettuata tramite JSON sfruttando la libreria GSON. Al fine del salvataggio della partita, vengono solo memorizzati i dati del giocatore, ovvero la posizione della navicella e le sue statistiche, risorse ed inventario. Il resto del mondo viene rigenerato a partire dal seed.
- **SaveData**: racchiude i dati da serializzare riportati sopra.
- **SaveManager**: gestisce i salvataggi del giocatore, permettendo di salvare i dati di una partita o di caricare una partita a partire dai dati salvati.

### 5. ui Package: classi che gestiscono le views degli oggetti, l'audio e l'interfaccia del giocatore:
- **Hud**: rappresenta l'interfaccia del giocatore, che attualmente fornisce barra della salute e del carburante.

**5.1 -  Sub-Package _views_:**
- **GameObjectView**: costituisce la base per qualsiasi view del gioco.
- **AnimatedSprite**: gestisce l'animazione degli sprite animati, come il motore, i proiettili e i cannoni della navicella.
- **AudioManager**: gestisce tutto il comparto audio del gioco, dalla musica agli effetti sonori.
- **GameViewCreator**: classe helper per GameInitializer, crea tutte le viste degli oggetti del gioco.

Tutte le altre classi del package _views_ servono per visualizzare gli oggetti e lo sfondo. L'unica che ha bisogno di essere menzionata è _ShipView_: essa non estende _GameObjectView_ perchè è composta da diversi sprites gruppati fra loro. Potrebbe essere opportuno in futuro creare una classe apposita per la gestione di gruppi di sprites in caso si ripresenti una situazione simile con altri oggetti. _NOTA: alcune di queste classi hanno del codice duplicato, che potrebbe essere racchiuso in GameObjectView e sfruttare i generics. Questa modifica non è stata ultimata per questioni di tempo._

### 6. utils Package: classi generiche di utilità.
Vector2 per una posizione nello spazio, l'interfaccia Destroyable che serve esclusivamente per indicare che un oggetto è distruttibile, GameUtils che offre dei metodi statici e ResourceUtils che attualmente serve per restituire immagini.

```text
rpg130681
                    │   StarSlayerMain.java
                    │   
                    ├───controller
                    │   │   GameInitializer.java
                    │   │   GameLoop.java
                    │   │   InputManager.java
                    │   │   SceneManager.java
                    │   │   ShipGenerator.java
                    │   │   WorldGenerator.java
                    │   │   
                    │   └───fxml
                    │           GameOverController.java
                    │           InfoController.java
                    │           MainMenuController.java
                    │           PauseMenuController.java
                    │
                    ├───gamelogic
                    │       Camera.java
                    │       CollisionSystem.java
                    │       DropSystem.java
                    │       GameManager.java
                    │       UpgradeManager.java
                    │
                    ├───model
                    │   ├───entities
                    │   │       Asteroid.java
                    │   │       GameObject.java
                    │   │       Inventory.java
                    │   │       Planet.java
                    │   │       Projectile.java
                    │   │       Ship.java
                    │   │       Star.java
                    │   │
                    │   ├───pickups
                    │   │       DropType.java
                    │   │       Fuel.java
                    │   │       MedKit.java
                    │   │       PickUp.java
                    │   │       ResourceDrop.java
                    │   │       Tier.java
                    │   │
                    │   └───stats
                    │           ResourceStat.java
                    │           ResourceType.java
                    │           ShipStats.java
                    │           StatType.java
                    │
                    ├───persistence
                    │       SaveData.java
                    │       SaveManager.java
                    │
                    ├───ui
                    │   │   Hud.java
                    │   │
                    │   └───views
                    │           AnimatedSprite.java
                    │           AsteroidView.java
                    │           AudioManager.java
                    │           BackgroundView.java
                    │           GameObjectView.java
                    │           GameViewCreator.java
                    │           PickUpView.java
                    │           PlanetView.java
                    │           ProjectileView.java
                    │           ShipView.java
                    │           StarView.java
                    │
                    └───utils
                            Destroyable.java
                            GameUtils.java
                            ResourceUtils.java
                            Vector2.java
```
