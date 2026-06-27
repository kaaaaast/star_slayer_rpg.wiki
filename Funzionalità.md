# FUNZIONALITÀ

## STATO ATTUALE DEL GIOCO 

Attualmente, il gioco prevede le seguenti funzionalità e meccaniche:
- **Generazione Procedurale**: ad ogni partita, il mondo viene generato proceduralmente con un proprio seed unico, posizionando casualmente stelle e pianeti orbitanti attorno ad esse.

- **Movimento della navicella**: la navicella segue automaticamente il puntatore del mouse e ruota verso di esso, adottando la velocità in base alla distanza che c'è fra loro (con un certo limite e in base alla statistica di velocità corrente).

- **Combattimento**: su comando del giocatore, la navicella spara dei proiettili che acquisiscono automaticamente il bersaglio più vicino e, dopo sufficiente danno, lo distruggono. In caso di collisione fra navicella e pianeta, il giocatore subisce danni e successivamente entra in un breve stato di invulnerabilità.

- **Sistema di collisioni**: per ogni coppia di oggetti, il gioco può controllarne la collisione e gestire le opportune conseguenze, come raccoglimento di risorse o applicazione del danno.

- **Risorse**: alla distruzione di un pianeta segue il drop di materiali, con rarità e quantità casuali. Se il giocatore si avvicina sufficientemente, li raccoglie e li aggiunge al proprio inventario. Se il giocatore possiede una sufficiente quantità di un certo materiale, una certa statistica viene migliorata. Ad esempio, con sufficiente ferro si aumenta la velocità della nave.

- **Gestione Risorse e Statistiche**: il gioco possiede un sistema di gestione delle risorse e delle statistiche della navicella. La vita viene persa, il carburante viene consumato durante il movimento, le statistiche possono e devono essere migliorate.

- **Interfaccia Grafica**: HUD con salute e carburante aggiornati, menù e schermate disponibili.