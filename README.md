# zero1code-plugins

Repository dei plugin zero1code e del catalogo «Consigliati zero1code», mostrato nella scheda Discover dell'app zero1code.

## Struttura prevista

- `plugins/<nome>/`: un plugin per cartella. Ogni plugin è un bundle npm cordis e contiene `package.json`, `cordis.patch.yml`, `locale/it.json` e `locale/en.json`, un'icona e `docs/DETAIL.md`.
- `index/`: catalogo generato automaticamente. Non modificarlo a mano.
- `scripts/`: strumenti di supporto (generazione dell'indice, verifiche).

## Nota importante

Il catalogo punta a commit fissati (pinned) di questo repository. Ogni modifica a un plugin passa quindi da revisione prima di essere referenziata dal catalogo.

## Stato

In costruzione, nessun plugin pubblicato.

## Licenza

MIT, vedi `LICENSE`. I server MCP di terze parti usati dai plugin mantengono la loro licenza, indicata nella scheda di ogni plugin.
