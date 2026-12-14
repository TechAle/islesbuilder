---
name: Isles Builder
tagline: Calcolatore di danni con 450 test automatici
description: Strumento web in JavaScript puro che modella l'intera pipeline di danno di un gioco, 15 passaggi, con albero delle abilità e confronto tra build. 450 test automatici con Vitest e jsdom, nessun framework.
highlight: 15 step · 450 test · 77% copertura
stack:
  linguaggi: [JavaScript]
  devops: [GitHub Actions, Vitest]
types: [frontend, tool, game]
priority: 3
status: finished
start_date: 2026-10
end_date: 2026-11
---

Quindici passaggi di calcolo, 450 test e un'interfaccia che mostra perché una build fa più danno di un'altra.

## Contesto

In Isles, un gioco dove costruisci il tuo personaggio con armi, armature, accessori ed elisir, le combinazioni sono migliaia e le build si facevano a intuito. Il problema è che il danno finale dipende da una catena lunga: danno base, elemento, power, mastery, critici, burst, attacchi speciali, augment e difese del nemico. Sbagliare l'ordine dei fattori cambia il risultato.

Ho costruito un calcolatore che modella quella catena per intero e include l'albero delle abilità, così si confrontano due build con numeri veri invece che a sensazione.

## Il mio ruolo

Progetto personale, interamente mio: modello dei dati, pipeline di calcolo, interfaccia, condivisione delle build e test.

È il progetto dove ho imparato a mettere sotto test una logica complicata: i dati sono fortemente interdipendenti e la logica che li lega va prima scoperta, poi codificata. Qui è tutto tradotto in 450 casi automatici.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/islesbuilder/main/docs/screenshots/builder.jpg" alt="Calcolatore di danni ed equipaggiamento" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/islesbuilder/main/docs/screenshots/skill-tree.jpg" alt="Albero delle abilità" width="430"></td>
  </tr>
</table>

## Cosa fa

- **Equipaggiamento**: armi, armature, accessori ed elisir, con livelli di upgrade e augment; il catalogo copre 272 oggetti mappati su 294 disponibili nel gioco.
- **Calcolo del danno**: una pipeline di 15 passaggi che parte dal danno base e arriva al danno finale, passando per elementi, critici, burst, attacchi speciali e difese del nemico.
- **Albero delle abilità**: i nodi delle tre classi, arciere, mago e guerriero, con i loro effetti sul calcolo.
- **Simulatore di nemici**: si sceglie il mostro e si vede quanto danno arriva davvero, difese comprese.
- **Condivisione della build**: si condivide un link.
- **Database degli oggetti**: una seconda pagina con statistiche, filtri e dettagli di ogni oggetto.

## Architettura

JavaScript puro con moduli ES, nessun framework e nessun build step: il sito è statico e si apre direttamente dal repository. Il codice è diviso per responsabilità: `data/` contiene costanti, oggetti, mostri, elisir e alberi delle abilità; `modules/` contiene la logica di calcolo e i manager; `renderers/` costruisce il DOM; `store/` tiene lo stato osservabile e i selettori.

La pipeline del danno è una lista ordinata di passaggi: ognuno riceve il contesto e i risultati precedenti, calcola il proprio contributo e lo restituisce.

## Scelte tecniche

- **Pipeline a step invece di una funzione unica**: ogni passaggio si testa da solo, e aggiungere una meccanica significa aggiungere uno step, che non altera gli altri.
- **Logica separata dal DOM**: i manager non toccano l'interfaccia e i renderer non calcolano. È la scelta che rende possibile testare 450 casi senza aprire un browser.
- **Test con Vitest e jsdom**: 450 casi in 50 file, con una copertura di circa il 77% delle istruzioni e il 90% delle funzioni.
- **Condivisione senza backend**: la build diventa base64 di un JSON nell'hash dell'URL, quindi non serve un database né un account.
- **Dati versionati con override**: il catalogo viene dal gioco, ma quello che l'API non espone è corretto a mano in file dedicati, così il calcolo non dipende da un dato mancante.

## Stato e limiti

Il progetto è attivo, allineato alla versione 1.0.6 del gioco, con licenza MIT. Le pull request non sono accettate: è un progetto personale, mantenuto per una versione specifica.

I limiti: i dati dipendono dal gioco e una patch può cambiare formule o oggetti; senza backend non ci sono build salvate, solo link; e la copertura dei test non è totale, perché una parte dei renderer è verificata a mano.
