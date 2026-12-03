# Regole per gli agenti: repo `zero1code-plugins`

1. Solo plugin e server MCP **ufficiali dei vendor**, così come li pubblicano: niente wrapper, modifiche, filtri o pacchetti nostri, anche piccoli (decisione di Marco del 3/12/2026). Noi selezioniamo e pubblichiamo e basta.
2. Prima di pubblicarne uno: revisione di sicurezza (subagente Opus) del server del vendor e della sua licenza (nessuna AGPL senza l'ok di Marco).
3. Ogni plugin pubblicato ha una scheda nella guida (skill `zero1code-guida`, repo `zero1code-skills`, `## Plugin`) che dice in chiaro: cosa fa, come si collega, che le scritture **non** chiedono conferma (l'app non ha un controllo sugli strumenti MCP) e che token e credenziali restano in chiaro sul PC (`.credentials.yaml` dell'harness). Mai credenziali nel repo o sul gateway.
4. L'indice della scheda «Scopri» accetta solo pacchetti plugin dell'harness (npm o git): ci entra solo un plugin del genere pubblicato dal vendor stesso. Un server MCP ufficiale senza pacchetto si pubblica solo come scheda nella guida, con i passi per aggiungerlo da Impostazioni.
5. Commit e push solo su richiesta esplicita.
