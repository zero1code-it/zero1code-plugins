# Regole per gli agenti: repo `zero1code-plugins`

1. Un plugin è codice eseguibile con i permessi dell'app. Ogni nuovo plugin o modifica passa da una revisione di sicurezza (subagente Opus) prima di entrare nell'indice.
2. Server MCP e dipendenze di terzi solo con versioni esatte fissate, mai `latest`. Licenza verificata: nessuna AGPL nei plugin distribuiti senza l'ok di Marco.
3. Le credenziali dell'utente restano solo sul suo PC (gestore credenziali di Windows). Mai nel repo, nell'indice o passando per il gateway.
4. Ogni plugin ha `locale/it.json` con titolo e descrizione in italiano, e una sua scheda nella guida zero1code-guida (repo zero1code-skills).
5. Connettori verso servizi esterni: le scritture rischiose (invio, cancellazione, merge) richiedono sempre la conferma esplicita dell'utente.
6. L'indice è generato, mai modificato a mano.
7. Commit e push solo su richiesta esplicita.
