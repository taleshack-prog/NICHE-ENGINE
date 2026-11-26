# Railway: configuração no painel

Desde 01/12/2026 a Railway não lê mais `railway.json` / `railway.toml` (Config as Code).
A configuração de deploy deste repositório vive nas **Settings de cada serviço no painel da Railway**.
Este arquivo só registra os valores, para não se perderem junto com o arquivo removido.
Se mudar algo no painel, atualize esta tabela.

| Serviço | Builder | Dockerfile Path | Start Command | Healthcheck (timeout) | Restart |
|---|---|---|---|---|---|
| serviço | Dockerfile | `servico/Dockerfile` | vazio (CMD: `uvicorn servico.app:api ... --port ${PORT:-8000}`) | `/saude` (120 s) | On Failure, 3 tentativas |

Atenção: sem o Dockerfile Path no painel a Railway procura `Dockerfile` na raiz, que não existe.
