# UTILIZZO DELL'IA AI FINI DEL PROGETTO

Le modalità con cui l'IA è stata utilizzata sono già illustrate nel README del progetto. Più specificatamente, la parte in cui c'è stato più bisogno di aiuto è quella delle classi che fanno parte del controller, in particolare riuscire a rendere coese GameInitializer, SceneManager e GameLoop. 

Essendo argomenti nuovi per me, ho ricevuto supporto nella creazione dei file FXML e nella spiegazione di alcuni processi standard e best practices della programmazione (ad esempio classe GameLoop che estende AnimationTimer, standard di JavaFX), o ancora nella classe AudioManager come gestire le fonti audio tramite JavaFX.

Occasionalmente alcuni piccoli pezzi di codice sono stati suggeriti dell'intelligenza artificiale. Ad esempio, per calcolare la rotazione della navicella, viene usata la formula `rotation = (float) Math.toDegrees(Math.atan2(direction.y(), direction.x()));`, oppure per calcolare l'orbita dei pianeti viene usata la formula `angle += angularSpeed; Vector2 orbitOffset = new Vector2(orbitRadius * (float)Math.cos(angle), orbitRadius * (float)Math.sin(angle)); setPosition(parent.getPosition().add(orbitOffset));`

Anche il modo per loopare le tile dello sfondo (codice che si trova nella classe _BackgroundView_ nei metodi `update` e `updateTiles`) è stato suggerito dall'intelligenza artificiale.

Ad ogni modo, qualsiasi utilizzo dell'IA è sempre stato effettuato con criterio, come strumento di supporto e mai come sostituto del processo di apprendimento e sviluppo. Tutti gli aiuti ricevuti sono stati revisionati e compresi al meglio delle mie possibilità. Il resto del progetto è stato realizzato autonomamente.