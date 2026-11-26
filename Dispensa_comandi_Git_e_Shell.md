# Git e Shell -- Dispensa dei comandi per gli esercizi

Questa dispensa raccoglie i comandi Git e Shell utilizzati o richiesti
negli esercizi del laboratorio. I comandi sono raggruppati per
argomento. I percorsi e i nomi dei file riprendono l'esempio della
**focacceria**.

> **Convenzione:** i comandi che contengono `<...>` sono modelli:
> sostituisci il testo tra parentesi angolari con il valore reale. Non
> digitare le parentesi angolari.

------------------------------------------------------------------------

# 1. Comandi fondamentali della shell

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `pwd`                               Mostra il percorso della cartella
                                      in cui ti trovi. Utile per
                                      controllare in quale repository
                                      stai lavorando.

  `ls`                                Elenca file e cartelle della
                                      directory corrente.

  `ls -a`                             Elenca anche i file nascosti, per
                                      esempio `.git` e `.gitignore`.

  `ls .git`                           Mostra il contenuto della cartella
                                      interna `.git` del repository.

  `cd nome_cartella`                  Entra nella cartella indicata.

  `cd ..`                             Torna alla cartella superiore.

  `cd ~`                              Torna alla cartella home
                                      dell'utente.

  `mkdir nome`                        Crea una nuova cartella.

  `cat file.txt`                      Mostra il contenuto di un file.

  `printf 'testo\\n' > file.txt`      Crea il file, o sovrascrive quello
                                      esistente, inserendo il testo.
                                      `\\n` indica una nuova riga.

  `printf 'testo\\n' >> file.txt`     Aggiunge il testo alla fine del
                                      file senza cancellarne il contenuto
                                      precedente.

  `echo 'testo' > file.txt`           Scrive il testo nel file,
                                      sovrascrivendone il contenuto
                                      precedente.

  `echo 'testo' >> file.txt`          Aggiunge il testo alla fine del
                                      file.

  `rm file.txt`                       Elimina un file dal disco. Non è un
                                      comando Git e non equivale a
                                      registrare una cancellazione nel
                                      repository.

  `rm -r cartella`                    Elimina una cartella e il suo
                                      contenuto. Usare con attenzione.

  `clear`                             Pulisce la schermata del terminale.

  `sort`                              Ordina le righe ricevute in input.

  `uniq -c`                           Conta le righe uguali consecutive;
                                      normalmente si usa dopo `sort`.

  `sha1sum`                           Calcola l'hash SHA-1 dei dati
                                      ricevuti in input. Nell'esercizio
                                      serve a ricalcolare l'hash di un
                                      oggetto Git.
  -----------------------------------------------------------------------

## Creare e modificare file

``` bash
printf 'Focaccia classica\\nFocaccia al formaggio\\n' > menu.txt
```

Crea `menu.txt` con due righe.

``` bash
printf 'Focaccia con le cipolle\\n' >> menu.txt
```

Aggiunge una riga in fondo a `menu.txt`.

``` bash
mkdir bin
printf 'binario' > bin/focacceria.exe
```

Crea la cartella `bin` e un file al suo interno.

------------------------------------------------------------------------

# 2. Configurazione di Git

  --------------------------------------------------------------------------------
  Comando                                      Cosa fa
  -------------------------------------------- -----------------------------------
  `git config --global user.name "Nome"`       Imposta il nome dell'autore per
                                               tutti i repository dell'utente.

  `git config --global user.email "email"`     Imposta l'email globale.

  `git config user.name "Nome"`                Imposta il nome solo per il
                                               repository corrente.

  `git config user.email "email"`              Imposta l'email solo per il
                                               repository corrente.

  `git config user.email`                      Mostra il valore effettivo della
                                               configurazione `user.email`.

  `git config --list`                          Mostra le configurazioni Git
                                               attive.

  `git config --list --show-origin`            Mostra le configurazioni e il file
                                               da cui provengono.

  `git config --unset user.email`              Rimuove la configurazione locale
                                               `user.email` dal repository
                                               corrente.

  `git config --global --unset user.email`     Rimuove la configurazione globale
                                               `user.email`.

  `git config --global rerere.enabled false`   Disabilita globalmente il
                                               riutilizzo automatico delle
                                               risoluzioni dei conflitti.
  --------------------------------------------------------------------------------

**Priorità delle configurazioni:** in generale, una configurazione
locale del repository prevale su quella globale. Se rimuovi quella
locale, Git può tornare a utilizzare il valore globale.

------------------------------------------------------------------------

# 3. Creare un repository e controllarne lo stato

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `git init`                          Inizializza un repository Git nella
                                      cartella corrente.

  `git init -b main`                  Inizializza un repository
                                      impostando `main` come branch
                                      iniziale.

  `git status`                        Mostra lo stato del repository in
                                      forma dettagliata.

  `git status --short`                Mostra lo stato in forma compatta,
                                      usando due caratteri per indicare
                                      le modifiche.

  `git branch`                        Elenca i branch locali.

  `git branch -v`                     Elenca i branch locali mostrando
                                      anche il commit a cui puntano.

  `git branch -vv`                    Mostra anche le informazioni sugli
                                      upstream dei branch.
  -----------------------------------------------------------------------

## Interpretare `git status --short`

I due caratteri rappresentano lo stato del file:

-   Primo carattere: situazione nell'**index/staging area**.
-   Secondo carattere: situazione nel **working tree**.

  -----------------------------------------------------------------------
  Simbolo                             Significato
  ----------------------------------- -----------------------------------
  `??`                                File non tracciato da Git.

  `A`                                 File aggiunto all'index.

  `M`                                 File modificato nel working tree,
                                      ma non aggiunto all'index.

  `M`                                 Modifica aggiunta all'index.

  `MM`                                File modificato nell'index e poi
                                      modificato nuovamente nel working
                                      tree.

  `D`                                 File eliminato e cancellazione
                                      aggiunta all'index.

  `D`                                 File eliminato nel working tree, ma
                                      cancellazione non ancora aggiunta
                                      all'index.
  -----------------------------------------------------------------------

Esempio: `MM menu.txt` significa che una versione modificata del file è
già nell'index, ma il file sul disco è stato modificato ancora.

------------------------------------------------------------------------

# 4. Index, commit e cronologia

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `git add file.txt`                  Aggiunge all'index le modifiche del
                                      file indicato.

  `git add .`                         Aggiunge all'index le modifiche
                                      nella directory corrente e nelle
                                      sue sottodirectory.

  `git add -A`                        Aggiunge all'index tutte le
                                      modifiche, comprese aggiunte ed
                                      eliminazioni, nel repository.

  `git commit -m "Messaggio"`         Crea un commit usando il contenuto
                                      dell'index.

  `git log`                           Mostra la cronologia dei commit.

  `git log --oneline`                 Mostra un commit per riga, con hash
                                      abbreviato e messaggio.

  `git log --oneline -1`              Mostra soltanto l'ultimo commit.

  `git log --stat -n 2`               Mostra gli ultimi due commit e le
                                      statistiche dei file modificati.

  `git log --oneline -- file.txt`     Mostra i commit che hanno
                                      modificato il file indicato.

  `git show`                          Mostra i dettagli del commit
                                      corrente, comprese le modifiche.

  `git show <hash>`                   Mostra i dettagli del commit
                                      indicato.

  `git show --stat HEAD`              Mostra i file modificati e le
                                      statistiche dell'ultimo commit.

  `git show HEAD:file.txt`            Mostra il contenuto del file così
                                      come è salvato nel commit indicato
                                      da `HEAD`.

  `git diff`                          Mostra le differenze tra working
                                      tree e index: modifiche non ancora
                                      aggiunte con `git add`.

  `git diff --staged`                 Mostra le differenze tra index e
                                      ultimo commit: modifiche già
                                      aggiunte ma non ancora committate.

  `git diff HEAD`                     Mostra le differenze tra working
                                      tree e ultimo commit.
  -----------------------------------------------------------------------

## Flusso tipico

``` bash
git status
git add menu.txt
git status --short
git commit -m "Aggiungi il menu"
git log --oneline
```

**Ricorda:** `git commit` registra ciò che è nell'index, non
automaticamente tutto quello che è stato modificato sul disco.

## Modifiche staged e unstaged nello stesso file

``` bash
git add menu.txt
```

Mette nell'index la versione del file presente in quel momento.

Se modifichi ancora `menu.txt` senza ripetere `git add`, avrai: - una
versione staged, pronta per il commit; - una modifica unstaged, presente
solo nel working tree.

Per osservarle:

``` bash
git status --short
git diff --staged
git diff
```

------------------------------------------------------------------------

# 5. Rimuovere modifiche dall'index o dal working tree

  ----------------------------------------------------------------------------------------------
  Comando                                                    Cosa fa
  ---------------------------------------------------------- -----------------------------------
  `git restore --staged file.txt`                            Toglie le modifiche del file
                                                             dall'index, mantenendole nel
                                                             working tree. Non elimina le
                                                             modifiche dal disco.

  `git restore file.txt`                                     Ripristina il file nel working tree
                                                             usando la versione presente
                                                             nell'index. Le modifiche non staged
                                                             vengono perse.

  `git restore --source=HEAD --staged --worktree file.txt`   Ripristina sia index sia working
                                                             tree alla versione dell'ultimo
                                                             commit. Usare con attenzione.
  ----------------------------------------------------------------------------------------------

**Caso tipico dell'esercizio:** dopo `git add .`, vuoi togliere
`README.md` dall'index ma conservare la modifica sul disco:

``` bash
git restore --staged README.md
```

Poi puoi creare commit separati:

``` bash
git add prezzi.txt
git commit -m "Aggiungi i prezzi mancanti"

git add README.md
git commit -m "Aggiungi giorni di apertura"
```

------------------------------------------------------------------------

# 6. Modificare l'ultimo commit: amend

  -------------------------------------------------------------------------------
  Comando                                     Cosa fa
  ------------------------------------------- -----------------------------------
  `git commit --amend -m "Nuovo messaggio"`   Sostituisce l'ultimo commit con uno
                                              nuovo, modificandone il messaggio.

  `git commit --amend --no-edit`              Sostituisce l'ultimo commit
                                              includendo il contenuto attualmente
                                              nell'index, ma mantiene il
                                              messaggio precedente.
  -------------------------------------------------------------------------------

Esempio: hai dimenticato di includere `orari.txt` nell'ultimo commit.

``` bash
git add orari.txt
git commit --amend --no-edit
```

**Attenzione:** `--amend` crea un commit con un nuovo hash. Evitalo sui
commit già condivisi con altri, perché riscrive la cronologia e può
creare problemi a chi ha già scaricato il vecchio commit.

------------------------------------------------------------------------

# 7. Ignorare file: `.gitignore`

  -----------------------------------------------------------------------
  Comando / contenuto                 Cosa fa
  ----------------------------------- -----------------------------------
  `touch .gitignore`                  Crea un file `.gitignore` vuoto, se
                                      non esiste.

  `bin/`                              Regola da inserire in `.gitignore`:
                                      ignora la cartella `bin` e il suo
                                      contenuto.

  `*.log`                             Regola da inserire in `.gitignore`:
                                      ignora i file con estensione
                                      `.log`.

  `orari.txt`                         Regola da inserire in `.gitignore`:
                                      ignora i file chiamati `orari.txt`
                                      secondo il percorso della regola.
  -----------------------------------------------------------------------

Esempio di `.gitignore`:

``` gitignore
bin/
*.log
```

**Importante:** `.gitignore` impedisce normalmente di aggiungere per
errore file non ancora tracciati. Non smette di tracciare un file che è
già stato aggiunto a Git in passato. Per questo `orari.txt`, già
tracciato, continua a risultare modificato anche dopo averlo inserito in
`.gitignore`.

------------------------------------------------------------------------

# 8. Branch

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `git branch`                        Elenca i branch locali.

  `git branch nome`                   Crea un branch senza spostarsi su
                                      di esso.

  `git switch nome`                   Si sposta sul branch indicato.

  `git switch -c nome`                Crea un branch e si sposta su di
                                      esso con un solo comando.

  `git branch -d nome`                Elimina un branch locale già
                                      integrato.

  `git branch -D nome`                Forza l'eliminazione di un branch
                                      locale, anche se non risulta
                                      integrato.

  `git branch -v`                     Mostra branch e relativo ultimo
                                      commit.

  `git branch -vv`                    Mostra anche gli upstream.
  -----------------------------------------------------------------------

Esempio:

``` bash
git switch -c feature/forno-a-legna
```

Crea il branch `feature/forno-a-legna` e ci si sposta.

``` bash
git switch main
```

Torna sul branch `main`.

``` bash
git branch -d feature/forno-a-legna
```

Elimina il branch dopo che il suo lavoro è stato integrato.

------------------------------------------------------------------------

# 9. Merge e conflitti

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `git merge nome-branch`             Integra nel branch corrente il
                                      lavoro del branch indicato.

  `git merge --no-edit nome-branch`   Esegue il merge accettando il
                                      messaggio proposto da Git senza
                                      aprire l'editor.

  `git merge --abort`                 Annulla un merge in corso, quando
                                      possibile, riportando il repository
                                      alla situazione precedente al
                                      merge.

  `git log --graph --oneline --all`   Mostra la cronologia di tutti i
                                      branch con un grafo compatto.

  `git log --merges --oneline`        Mostra soltanto i merge commit.
  -----------------------------------------------------------------------

## Fast-forward

Un fast-forward avviene quando il branch corrente è antenato del branch
da integrare. Git può semplicemente spostare in avanti il riferimento
del branch: non serve creare un nuovo merge commit.

``` bash
git switch main
git merge feature/forno-a-legna
```

## Merge a tre vie

Se entrambi i branch hanno avanzato la propria storia, Git confronta il
loro antenato comune e può creare un merge commit con due genitori.

``` bash
git switch main
git merge --no-edit feature/bevande
```

## Conflitti

Quando due branch modificano in modo incompatibile la stessa parte di un
file, Git può fermare il merge e chiedere di risolvere il conflitto.

Nel file possono comparire marcatori simili a questi:

``` text
<<<<<<< HEAD
contenuto del branch corrente
=======
contenuto del branch che si sta integrando
>>>>>>> nome-branch
```

Per completare il merge:

``` bash
# 1. Modifica il file e rimuovi i marcatori di conflitto
git status
git add README.md
git commit
```

In alternativa, dopo aver risolto e aggiunto i file,
`git merge --continue` può proseguire il merge.

Per rinunciare al merge:

``` bash
git merge --abort
```

**Attenzione:** `git add` segnala a Git che hai risolto il conflitto nel
file, ma non controlla che il testo scelto sia semanticamente corretto.
Devi verificare tu il contenuto.

------------------------------------------------------------------------

# 10. Reset: soft, mixed e hard

`git reset` sposta il riferimento del branch a un commit precedente. Le
opzioni determinano cosa succede all'index e al working tree.

  -----------------------------------------------------------------------
  Comando                             Effetto
  ----------------------------------- -----------------------------------
  `git reset --soft HEAD~1`           Sposta indietro `HEAD` di un
                                      commit. Mantiene le modifiche
                                      nell'index e nel working tree.

  `git reset --mixed HEAD~1`          Sposta indietro `HEAD` e aggiorna
                                      l'index. Le modifiche restano nel
                                      working tree ma non sono staged. È
                                      la modalità predefinita.

  `git reset HEAD~1`                  Equivale a
                                      `git reset --mixed HEAD~1`.

  `git reset --hard HEAD~1`           Sposta indietro `HEAD`, aggiorna
                                      l'index e il working tree. Le
                                      modifiche non conservate possono
                                      andare perse.
  -----------------------------------------------------------------------

### Schema da ricordare

  Modalità    Nell'ultimo commit?   Nell'index?   Nel working tree?
  ----------- --------------------- ------------- -------------------
  `--soft`    No                    Sì            Sì
  `--mixed`   No                    No            Sì
  `--hard`    No                    No            No

Nello schema, "Sì" significa che la modifica rimane presente in quella
posizione dopo il reset.

Altri riferimenti utili:

  -----------------------------------------------------------------------
  Espressione                         Significato
  ----------------------------------- -----------------------------------
  `HEAD`                              Commit attualmente indicato dal
                                      branch corrente.

  `HEAD~1`                            Primo antenato di `HEAD`, cioè il
                                      commit precedente nella linea
                                      principale.

  `HEAD~2`                            Due antenati indietro.

  `HEAD^1`                            Primo genitore del commit.

  `HEAD^2`                            Secondo genitore, presente nei
                                      merge commit.
  -----------------------------------------------------------------------

**Attenzione:** `reset --hard` può eliminare modifiche non salvate in
commit. Prima di usarlo controlla sempre `git status`.

------------------------------------------------------------------------

# 11. Revert

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `git revert <hash>`                 Crea un nuovo commit che annulla le
                                      modifiche introdotte dal commit
                                      indicato.

  `git revert --no-edit <hash>`       Come sopra, ma accetta il messaggio
                                      predefinito senza aprire l'editor.

  `git revert -m 1 <hash-merge>`      Annulla un merge commit mantenendo
                                      come linea principale il primo
                                      genitore.
  -----------------------------------------------------------------------

**Differenza tra reset e revert:** - `reset` sposta il riferimento del
branch e può riscrivere la storia locale. - `revert` aggiunge un nuovo
commit che annulla un cambiamento precedente, lasciando intatta la
cronologia già pubblicata.

Per annullare un merge commit bisogna indicare quale genitore
considerare come linea principale. Nell'esercizio viene usato `-m 1`.

------------------------------------------------------------------------

# 12. Rebase

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `git rebase main`                   Riapplica i commit del branch
                                      corrente sopra la punta di `main`.

  `git rebase demo/main`              Riapplica i commit del branch
                                      corrente sopra `demo/main`.

  `git rebase --continue`             Continua il rebase dopo aver
                                      risolto i conflitti e aggiunto i
                                      file all'index.

  `git rebase --abort`                Annulla il rebase in corso e torna
                                      alla situazione precedente, quando
                                      possibile.

  `git rebase --skip`                 Salta il commit corrente durante il
                                      rebase. Usare solo se si vuole
                                      davvero escluderne le modifiche.

  `git rebase -i HEAD~3`              Avvia un rebase interattivo sugli
                                      ultimi tre commit.
  -----------------------------------------------------------------------

## Rebase con conflitto

Sequenza tipica:

``` bash
git switch demo/feature
git rebase demo/main

# Risolvi manualmente i conflitti nei file
git add README.md
git rebase --continue
```

Se vuoi rinunciare:

``` bash
git rebase --abort
```

## Rebase interattivo: riunire commit

``` bash
git rebase -i HEAD~3
```

Nell'editor: - `pick`: mantiene il commit. - `reword`: mantiene il
commit ma permette di cambiare il messaggio. - `fixup`: unisce le
modifiche al commit precedente, scartando il messaggio del commit
unito. - `squash`: unisce le modifiche al commit precedente e permette
di combinare i messaggi.

**Attenzione:** il rebase riscrive gli hash dei commit riapplicati. È
preferibile usarlo su branch privati/non condivisi, perché gli altri
potrebbero avere ancora la vecchia cronologia.

------------------------------------------------------------------------

# 13. Cherry-pick

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `git cherry-pick <hash>`            Applica sul branch corrente le
                                      modifiche introdotte dal commit
                                      indicato, creando un nuovo commit.

  `git cherry-pick --continue`        Continua un cherry-pick dopo la
                                      risoluzione di eventuali conflitti.

  `git cherry-pick --abort`           Annulla il cherry-pick in corso.
  -----------------------------------------------------------------------

Esempio:

``` bash
git switch main
git cherry-pick <hash-correzione>
```

Serve a portare su `main` un singolo cambiamento presente in un altro
branch, senza integrare necessariamente tutto il branch.

**Nota:** il nuovo commit creato da `cherry-pick` normalmente ha un hash
diverso dal commit originale, anche se introduce modifiche equivalenti.

------------------------------------------------------------------------

# 14. Repository remoti, remote e clone

  ------------------------------------------------------------------------------
  Comando                                    Cosa fa
  ------------------------------------------ -----------------------------------
  `git init --bare -b main centrale.git`     Crea un repository bare con branch
                                             iniziale `main`.

  `git clone <percorso-o-url> alice`         Clona un repository nella cartella
                                             `alice`.

  `git remote -v`                            Mostra i remote configurati e i
                                             rispettivi indirizzi per fetch e
                                             push.

  `git remote add origin <percorso-o-url>`   Aggiunge un remote chiamato
                                             `origin`.

  `git remote`                               Elenca i nomi dei remote
                                             configurati.

  `git fetch origin`                         Scarica dal remote gli
                                             aggiornamenti e aggiorna i
                                             riferimenti remote-tracking, senza
                                             integrare automaticamente i
                                             cambiamenti nel branch locale.

  `git push origin main`                     Pubblica il branch locale `main`
                                             sul remote `origin`.

  `git push -u origin main`                  Pubblica `main` e imposta
                                             l'upstream, così i successivi
                                             push/pull possono usare la
                                             configurazione salvata.

  `git pull`                                 Scarica e integra gli aggiornamenti
                                             del remote configurato per il
                                             branch corrente.

  `git branch -r`                            Elenca i remote-tracking branch,
                                             per esempio `origin/main`.

  `git branch -a`                            Elenca branch locali e
                                             remote-tracking.
  ------------------------------------------------------------------------------

## Repository normale e repository bare

-   Repository normale: contiene i file di lavoro e la cartella `.git`.
-   Repository bare: contiene direttamente i dati Git, senza una normale
    working tree. È adatto a fare da repository centrale.

## Aggiornare un clone dopo `fetch`

``` bash
git fetch origin
git log --oneline main..origin/main
git merge --ff-only origin/main
```

-   `fetch` scarica gli aggiornamenti.
-   `main..origin/main` mostra i commit raggiungibili da `origin/main`
    ma non da `main`.
-   `merge --ff-only` integra solo se è possibile avanzare con
    fast-forward.

## Pubblicare un branch nuovo

``` bash
git push -u origin feature/dolci
```

Pubblica il branch e configura il suo upstream.

## Push rifiutato

Se il remote contiene commit che il repository locale non ha ancora
integrato, il push può essere rifiutato perché non sarebbe un
aggiornamento fast-forward.

Un possibile flusso con rebase:

``` bash
git fetch origin
git rebase origin/main
git push
```

Un possibile flusso con merge:

``` bash
git fetch origin
git merge --no-rebase origin/main
git push
```

Se durante rebase o merge si verificano conflitti, risolvili prima di
proseguire.

## Branch remoto senza branch locale

Dopo:

``` bash
git fetch origin
git branch -r
```

puoi creare un branch locale che segue quello remoto con:

``` bash
git switch --track origin/feature/dolci
```

In versioni/configurazioni che lo consentono, `git switch feature/dolci`
può anche creare automaticamente il branch locale tracciando il branch
remoto omonimo.

------------------------------------------------------------------------

# 15. Tag

  -----------------------------------------------------------------------------
  Comando                                   Cosa fa
  ----------------------------------------- -----------------------------------
  `git tag`                                 Elenca i tag locali.

  `git tag v1.0 <hash>`                     Crea un tag lightweight sul commit
                                            indicato.

  `git tag -a v2.0 -m "Messaggio"`          Crea un tag annotato sul commit
                                            corrente.

  `git tag -a v2.0 <hash> -m "Messaggio"`   Crea un tag annotato sul commit
                                            indicato.

  `git show v2.0`                           Mostra le informazioni del tag e
                                            del commit associato.

  `git cat-file -t v1.0`                    Mostra il tipo di oggetto a cui
                                            punta il tag.

  `git push origin v2.0`                    Pubblica sul remote soltanto il tag
                                            indicato.

  `git push origin --tags`                  Pubblica tutti i tag locali non
                                            ancora presenti sul remote.
  -----------------------------------------------------------------------------

**Differenza:** - Lightweight: è un riferimento diretto a un commit. -
Annotated: è un oggetto Git autonomo, che contiene informazioni come
autore, data e messaggio.

Un normale `git push` di un branch non va considerato un modo per
pubblicare automaticamente tutti i tag locali.

------------------------------------------------------------------------

# 16. Blame e ricerca nella cronologia

  ------------------------------------------------------------------------
  Comando                              Cosa fa
  ------------------------------------ -----------------------------------
  `git blame menu.txt`                 Mostra, per ogni riga del file, il
                                       commit e l'autore associati
                                       all'ultima modifica di quella riga.

  `git blame -L 2,3 orari.txt`         Mostra il blame soltanto per le
                                       righe dalla 2 alla 3.

  `git log --author="Bob"`             Mostra i commit attribuiti
                                       all'autore indicato.

  `git log --merges --oneline`         Elenca i merge commit.

  `git log -S"Sardenaira" --oneline`   Cerca i commit che hanno cambiato
                                       il numero di occorrenze della
                                       stringa indicata.

  `git diff --stat v1.0 v2.0`          Mostra le statistiche delle
                                       differenze tra i due riferimenti.

  `git log --oneline v1.0..v2.0`       Mostra i commit raggiungibili da
                                       `v2.0` ma non da `v1.0`.

  `git log --format=%an`               Stampa soltanto il nome dell'autore
                                       per ogni commit.
  ------------------------------------------------------------------------

## Contare i commit per autore

``` bash
git log --format=%an | sort | uniq -c
```

-   `git log --format=%an`: stampa i nomi degli autori.
-   `sort`: mette in ordine le righe uguali una accanto all'altra.
-   `uniq -c`: conta quante volte compare ciascun nome.

## Altri comandi utili per confrontare la storia

``` bash
git log --graph --oneline main demo/main -n 8
```

Mostra un grafo compatto degli ultimi otto commit raggiungibili dai
riferimenti indicati.

``` bash
git diff main demo/main
```

Mostra le differenze nel contenuto tra i due riferimenti.

------------------------------------------------------------------------

# 17. Oggetti interni di Git e cartella `.git`

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `cat .git/HEAD`                     Mostra il riferimento attualmente
                                      indicato da `HEAD`.

  `cat .git/refs/heads/main`          Mostra l'hash del commit a cui
                                      punta il branch locale `main`, se
                                      il riferimento è memorizzato in
                                      quel percorso.

  `git cat-file -t <hash>`            Mostra il tipo dell'oggetto Git:
                                      `commit`, `tree`, `blob` o `tag`.

  `git cat-file -p <hash>`            Mostra il contenuto dell'oggetto in
                                      forma leggibile.

  `git cat-file -s <hash>`            Mostra la dimensione in byte
                                      dell'oggetto.

  `git count-objects`                 Mostra statistiche sugli oggetti
                                      Git presenti nel repository.

  `git log -1 --format=%H`            Stampa l'hash completo dell'ultimo
                                      commit.
  -----------------------------------------------------------------------

## Come seguire gli oggetti da HEAD

``` bash
cat .git/HEAD
git log -1 --format=%H
git cat-file -t <hash-commit>
git cat-file -p <hash-commit>
```

Un commit contiene riferimenti a: - un `tree`, che rappresenta la
struttura dei file e delle cartelle; - uno o più `parent`, cioè i commit
genitori (un merge normalmente ne ha due); - autore, committer, date e
messaggio.

Il `tree` elenca file e sottocartelle. I file sono rappresentati da
oggetti `blob`, che contengono i dati.

## Ricalcolare l'hash di un commit (ricetta dell'esercizio)

``` bash
id=$(git log -1 --format=%H)

{
  printf 'commit %s\\0' "$(git cat-file -s $id)"
  git cat-file -p $id
} | sha1sum
```

-   `id=$(...)` salva l'hash completo dell'ultimo commit nella variabile
    `id`.
-   `git cat-file -s $id` recupera la dimensione del contenuto
    dell'oggetto.
-   `printf` prepara l'intestazione dell'oggetto Git, compreso il byte
    nullo `\\0`.
-   `git cat-file -p $id` stampa il contenuto del commit.
-   `sha1sum` calcola l'hash SHA-1 del flusso ottenuto.

------------------------------------------------------------------------

# 18. Stash

  ------------------------------------------------------------------------
  Comando                              Cosa fa
  ------------------------------------ -----------------------------------
  `git stash`                          Mette da parte temporaneamente le
                                       modifiche tracciate del working
                                       tree e dell'index.

  `git stash push -m "Messaggio"`      Crea uno stash con un messaggio
                                       descrittivo.

  `git stash push -u -m "Messaggio"`   Include anche i file non tracciati.

  `git stash list`                     Elenca gli stash salvati.

  `git stash show -p`                  Mostra le modifiche contenute nello
                                       stash più recente.

  `git stash apply`                    Riapplica lo stash più recente
                                       senza eliminarlo dalla lista.

  `git stash pop`                      Riapplica lo stash più recente e,
                                       se l'operazione riesce, lo rimuove
                                       dalla lista.

  `git stash drop`                     Elimina lo stash più recente dalla
                                       lista.
  ------------------------------------------------------------------------

Esempio dell'esercizio:

``` bash
git stash push -u -m "Nuove focacce in lavorazione"
git stash list

git switch main
git merge --ff-only origin/main

git switch feature/dolci
git stash pop
```

L'opzione `-u` è necessaria per includere anche `idee.txt`, che non è
ancora tracciato da Git.

------------------------------------------------------------------------

# 19. Reflog

  -----------------------------------------------------------------------
  Comando                             Cosa fa
  ----------------------------------- -----------------------------------
  `git reflog`                        Mostra gli aggiornamenti recenti
                                      dei riferimenti locali, come
                                      spostamenti di `HEAD` e reset.

  `git reflog show prova-reset`       Mostra il reflog del branch
                                      indicato.

  `git branch recuperato <hash>`      Crea un nuovo branch che punta al
                                      commit indicato.
  -----------------------------------------------------------------------

Esempio per recuperare un commit dopo un reset:

``` bash
git reflog show prova-reset
git branch recuperato <hash-del-commit>
git switch recuperato
```

Il reflog può aiutare a ritrovare commit non più raggiungibili dai
branch correnti, finché i relativi oggetti sono ancora disponibili.

**Limite:** il reflog è locale. Non viene normalmente trasferito con
clone o push e non può recuperare modifiche mai registrate in un commit.

------------------------------------------------------------------------

# 20. Riferimenti rapidi: sintassi e significato

  -----------------------------------------------------------------------
  Riferimento                         Significato
  ----------------------------------- -----------------------------------
  `HEAD`                              Commit corrente.

  `HEAD~1`                            Primo antenato di HEAD.

  `HEAD~3`                            Terzo antenato di HEAD.

  `HEAD^1`                            Primo genitore del commit.

  `HEAD^2`                            Secondo genitore di un merge
                                      commit.

  `origin/main`                       Remote-tracking branch che
                                      rappresenta l'ultimo `main`
                                      conosciuto del remote `origin`.

  `main..sviluppo`                    Commit raggiungibili da `sviluppo`
                                      ma non da `main`.

  `v1.0..v2.0`                        Commit raggiungibili da `v2.0` ma
                                      non da `v1.0`.

  `<hash>`                            Hash completo o abbreviato di un
                                      oggetto/commit Git.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 21. Sequenze da saper eseguire

## Creare un repository e fare il primo commit

``` bash
mkdir focacceria
cd focacceria
git init -b main

printf 'Focaccia classica\\nFocaccia al formaggio\\n' > menu.txt

git status
git add menu.txt
git commit -m "Aggiungi il menu"
git log --oneline
```

## Creare un branch e integrarlo

``` bash
git switch -c feature/esempio

# Modifica i file
git add .
git commit -m "Aggiungi una funzionalità"

git switch main
git merge feature/esempio
git branch -d feature/esempio
```

## Pubblicare un repository e clonarlo

``` bash
git init --bare -b main centrale.git

# Dal repository di lavoro:
git remote add origin ../centrale.git
git push -u origin main

# Da lab-git:
git clone centrale.git alice
git clone centrale.git bob
```

## Aggiornare il proprio lavoro prima del push

``` bash
git fetch origin
git log --oneline main..origin/main
git rebase origin/main
git push
```

Se il gruppo usa un merge anziché un rebase:

``` bash
git fetch origin
git merge --no-rebase origin/main
git push
```

## Controllare chi ha modificato un file

``` bash
git blame menu.txt
git blame -L 2,3 orari.txt
```

------------------------------------------------------------------------

# 22. Le differenze da non confondere

  -----------------------------------------------------------------------
  Coppia                              Differenza essenziale
  ----------------------------------- -----------------------------------
  `git add` / `git commit`            `add` prepara le modifiche
                                      nell'index; `commit` registra
                                      nell'archivio Git ciò che è
                                      nell'index.

  `git diff` / `git diff --staged`    Il primo confronta working tree e
                                      index; il secondo index e ultimo
                                      commit.

  `git restore --staged` /            Il primo toglie modifiche
  `git restore`                       dall'index; il secondo ripristina
                                      il working tree dalla versione
                                      nell'index.

  `git reset` / `git revert`          Il primo sposta il riferimento del
                                      branch; il secondo crea un commit
                                      che annulla un cambiamento.

  `git merge` / `git rebase`          Merge integra storie e può creare
                                      un commit con due genitori; rebase
                                      riapplica commit sopra un'altra
                                      base e riscrive gli hash.

  `git merge` / `git cherry-pick`     Merge integra un branch;
                                      cherry-pick applica uno o più
                                      commit specifici.

  `git fetch` / `git pull`            Fetch scarica aggiornamenti senza
                                      integrarli nel branch corrente;
                                      pull scarica e poi integra.

  `git push` / `git fetch`            Push pubblica i commit locali sul
                                      remote; fetch scarica gli
                                      aggiornamenti dal remote.

  `git branch` / `git switch`         Branch gestisce i riferimenti dei
                                      branch; switch cambia il branch
                                      corrente.

  Tag lightweight / annotated         Il primo è un riferimento diretto;
                                      il secondo è un oggetto Git con
                                      metadati e messaggio.

  Repository normale / bare           Il normale ha una working tree; il
                                      bare contiene i dati Git senza una
                                      working tree.

  `git stash apply` / `git stash pop` Apply riapplica senza rimuovere lo
                                      stash; pop prova a riapplicarlo e
                                      poi lo rimuove se riesce.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Consiglio per il laboratorio

Prima di eseguire un comando che cambia la cronologia o elimina
modifiche, controlla:

``` bash
pwd
git status
git branch --show-current
git log --oneline -5
```

Così verifichi la cartella corrente, lo stato dei file, il branch attivo
e gli ultimi commit.
