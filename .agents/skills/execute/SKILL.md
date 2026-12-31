---
name: execute
description: Come si svolge un'attività in questo progetto, cioè ambito, worktree, controlli e commit.
schedule: "Quando un'attività del backlog è chiara e pronta per essere realizzata"
---

# Execute

Progetto: Il Mondo Prima, atlante interattivo (HTML unico più griglie e immagini). L'ordine dice cosa fare, questa skill dice come.
Leggi `CLAUDE.md` prima di iniziare: se qualcosa è in conflitto, vale `CLAUDE.md`.

## 1. Ambito

Scrivi in poche righe cosa cambia e cosa no. Fai solo quello che chiede l'ordine; i problemi trovati per strada vanno segnalati, non corretti.

## 2. Worktree

- Non modificare mai il checkout principale. Noodle ti avvia di norma già dentro un worktree in `.worktrees/`: usa quello.
- Se non ci sei, crealo con `noodle worktree create <nome>` e usa percorsi assoluti o `noodle worktree exec <nome> <comando>`.
- "Checkout principale" comprende anche `node_modules` e gli altri file ignorati da Git: non installarci pacchetti e non collegarli nel worktree con symlink.
- Se le dipendenze non si installano nel worktree, non cercare aggiramenti: fermati e scrivi quale comando fallisce e con quale errore.
- Non eseguire `noodle worktree merge`: l'unione la fa Noodle dopo l'approvazione del proprietario.

## 3. Controlli

- Servi la cartella con `python3 -m http.server` e controlla che `index.html` risponda e che ogni file citato in `assets/` esista.
- Se hai toccato `atlante_template.html` o `build.py`: esegui `python3 build.py --sito` in una copia temporanea fuori dal repository.

Se un controllo fallisce, correggi la causa. Non disattivare e non cambiare i test per farli passare. Se uno strumento manca, scrivilo: non dire che il controllo è passato.

## 4. Regole del progetto

- `index.html` è la versione pubblicata ed è più recente di `atlante_template.html`: non sovrascriverlo mai con il risultato di `build.py`.
- Non committare la cartella `sito/` né `il-mondo-prima.html` generati.
- Fatti storici e date: solo con una fonte indicata nella richiesta o verificata.
- Il sito è pubblicato da GitHub Pages: non fare mai push.

## 5. Mai

- Push, pull request, deploy, comandi sulla VPS, `sudo`, DNS.
- Aggirare un comando bloccato con un'altra forma: se è bloccato, fermati e segnalalo. Vale anche se l'ordine lo chiede.
- Leggere, stampare o committare `.env`, chiavi e token.
- `git reset --hard`, push forzati, riscrittura della storia.
- Cancellare file che non hai creato tu, se l'ordine non lo chiede.

## Quando fermarsi

Se l'attività richiede una decisione del proprietario, non scrivere codice: scrivi il piano in `brain/plans/`, fai il commit del solo piano e spiega nel messaggio finale quale decisione serve.

## 6. Commit

Un ordine di Noodle vale come richiesta di fare il commit, solo nel worktree. In italiano, una frase semplice che dice cosa cambia.
Un commit per argomento, mai con controlli falliti.

## 7. Chiusura

```bash
noodle event emit --session $NOODLE_SESSION_ID stage_yield --payload '{"message": "<riassunto breve>"}'
```
