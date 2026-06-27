Seguendo i principi SOLID, il progetto permette l'aggiunta di funzionalità con modifiche molto limitate al codice già esistente. Ad esempio, è possibile introdurre:

1. Classi di navicelle:
È semplice tramite le classi ShipStats e ResourceStat creare classi di navicelle, perchè basta modificare le statistiche e le risorse iniziali e il resto del codice rimane invariato.

2. Nuove risorse e statistiche:
Essendo basati sull'enumerazione, è sufficiente aggiungere un valore all'enum, inizializzare il valore nella nave e la gestione della nuova aggiunta sarà automatica.

3. Nuovi PickUp:
Allo stesso modo, è sufficiente creare un nuovo DropType nell'enum apposito, definire l'effetto del nuovo oggetto e tutto il resto della logica rimane invariato.

4. Nuove entità:
Basandosi su GameObject, è facile introdurre qualsiasi nuova entità come npcs, nemici e altri.

5. Persistenza di nuovi dati:
È sufficiente aggiungere i campi in SaveData e serializzarli/deserializzarli in SaveManager.
