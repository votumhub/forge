# forge

Você descreve o projeto num `forge.yaml`. O forge leva o repositório a dev e a produção com
`docker compose`, num host que é seu, e anota cada release para poder voltar atrás.

É uma CLI em Python, de código aberto (MIT). A ideia veio dos Databricks Asset Bundles
(projeto descrito em arquivo, publicado por alvo), sem a plataforma: aqui o alvo é um host com
Docker, e o forge opera qualquer serviço que tenha um arquivo compose.

## O problema, em duas cenas

**Antes.** O deploy mora num script que só funciona na máquina de quem o escreveu. O `.env` de
produção circula por aí. Qualquer branch sobe em produção, e o rollback consiste em tentar
lembrar qual imagem estava no ar ontem.

**Depois.**

```
uv run forge validate --strict   # confere o contrato; não muda nada
uv run forge deploy -t dev       # sobe em dev, espera o /health, registra a release
uv run forge rollback -t dev     # volta para a release boa anterior
```

Produção só sai de commit limpo, de uma tag `v*`, com um `--yes` que uma pessoa assina. Se o
deploy de produção falha depois de começar a subir, o forge volta sozinho para a release
anterior. Segredo entra como `secret://NOME`, e o `validate` reprova quem escreve senha no
YAML. O código do projeto só lê variáveis de ambiente; o resto é com o forge.

## Para quem serve

| Serve | Não serve |
|---|---|
| Projeto que roda em `docker compose` num host que você controla | Kubernetes, ECS, Cloud Run e outras plataformas gerenciadas |
| Serviço HTTP, pipeline de dados com Prefect, automação curta | Orquestrar vários hosts de uma vez (um alvo é um host) |
| Quem quer dev e prd do mesmo manifesto, prd só por tag git | Deploy sem Docker: o forge não instala unit systemd nem processo solto |
| Agentes de IA que operam o repositório sozinhos: saída em texto ou JSON, código de saída estável, erro em uma linha com o próximo passo | Projeto que guarda credencial no repositório: o `validate` recusa literal com cara de segredo |

O esqueleto que o `init` gera é Python. O deploy não liga para a linguagem: basta o compose.

## Pré-requisitos

| Ferramenta | Para quê |
|---|---|
| [uv](https://docs.astral.sh/uv/) | instala o forge e roda os verbos (`uv run forge ...`) |
| Python 3.12 ou 3.13 | o forge exige `>=3.12,<3.14`; o uv baixa se faltar |
| Docker com o plugin compose (`docker compose`) | `plan`, `deploy`, `rollback`, `destroy`, `restore` |
| git | a release sai do commit ou da tag; produção exige git |

No Windows, com o cache do uv ou o projeto numa pasta funda, a instalação pelo git pode falhar
com `Filename too long`: o forge tem arquivos com perto de 100 caracteres de caminho. Rode
`git config --global core.longpaths true` uma vez e instale de novo.

## Do repositório vazio ao primeiro deploy

### 1. Gere o esqueleto

```
mkdir meu-servico && cd meu-servico
git init -b develop
git remote add origin https://github.com/minha-org/meu-servico.git
uvx --from "git+https://github.com/votumhub/forge@v3.0.3" forge init --no-input
```

O `uvx` roda o `init` sem instalar nada antes. O `remote` é opcional e serve para uma coisa:
dali o `init` tira o registro de imagens de produção (`ghcr.io/minha-org`). Sem ele, fica o
registro de exemplo `ghcr.io/example`, e o `validate --strict` vai reclamar com razão (veja
[Seis cascas de banana](#seis-cascas-de-banana)).

O `init` imprime cada arquivo criado e nunca sobrescreve um que já existe:

```
bundle meu-servico (app) em /caminho/meu-servico
  criado     .github/workflows/forge.yml
  criado     FORGE.md
  criado     docs/debito-tecnico.md
  criado     .dockerignore
  criado     .github/workflows/imagem.yml
  criado     compose.yaml
  criado     Dockerfile
  criado     forge.yaml
  criado     pyproject.toml
  criado     resources/app.service.yaml
  criado     src/meu_servico/__init__.py
  criado     src/meu_servico/app.py
  criado     tests/test_app.py
  criado     .gitignore
próximo passo: leia FORGE.md e rode `uv run forge validate`
```

### 2. Instale o forge no projeto e confira o contrato

```
uv sync --group forge
uv run forge validate --strict
```

```
alvos: dev, prd
0 reprovando, 0 aviso(s), 0 exceção(ões)
```

O `uv sync` criou um `uv.lock`. Faça commit dele: sem o lock no git, o CI o recria, a árvore
fica suja e o deploy de produção recusa.

### 3. Suba em dev

```
uv run forge deploy -t dev
curl http://127.0.0.1:8000/health
```

O deploy constrói a imagem, escreve o ambiente do alvo em `.forge/env/dev.env`, roda
`docker compose up`, espera `GET /health` responder e registra a release. Ele imprime uma linha
por passo e termina em `release <id> ok`. O serviço do molde responde `{"status": "ok"}`.

A porta fica só no loopback (`APP_BIND: 127.0.0.1` no `forge.yaml`). Para abrir para fora, o
caminho é uma route com proxy, não `0.0.0.0`.

### 4. Desfaça, se quiser

```
uv run forge destroy -t dev
```

Derruba o que subiu e remove as imagens que o forge construiu. O `destroy` só existe em alvo
`development` e não apaga volume sem `--data`.

## Como o forge pensa

Um repositório com `forge.yaml` é um **bundle**: o manifesto mais as peças que ele inclui. Este
é o `forge.yaml` que o `init` acabou de gerar, com comentários:

```yaml
forge: 2                      # versão do formato

bundle:
  name: meu-servico

include:
  - resources/*.yaml          # as peças, uma por arquivo

variables:                    # valores que configuram o próprio manifesto
  registry:
    description: registry de onde prd puxa a imagem
    default: ghcr.io/minha-org

env:                          # o que o seu programa lê como variável de ambiente
  APP_PORT: "8000"
  APP_BIND: "127.0.0.1"

targets:                      # onde o bundle sobe
  dev:
    mode: development
    default: true
    secrets:
      provider: dotenv        # segredos de dev num arquivo fora do git
      path: .forge/secrets/dev.env
  prd:
    mode: production
    git:
      tag: "v*"               # produção só sai de tag
    secrets:
      provider: env           # segredos de prd do ambiente de quem roda (o CI)

artifacts:                    # a imagem: construída em dev, puxada do registro em prd
  app:
    env: APP_IMAGE
    build:
      dockerfile: Dockerfile
      context: .
    pull: ${var.registry}/meu-servico:${bundle.release}
```

O que o alvo declara vale por cima da parte comum: mapas se somam, escalares e listas do alvo
substituem inteiros.

### Quatro tipos de peça

Cada peça mora em `resources/<nome>.<tipo>.yaml`.

| Peça | O que faz no deploy |
|---|---|
| `service` | sobe os seus arquivos compose e espera o health (uma URL, serviços `healthy` ou um comando) |
| `job` | vira deployment do Prefect (agenda, evento ou manual), ou roda como passo do próprio deploy, antes ou depois de subir os serviços |
| `storage` | garante um bucket, volume ou banco com um comando idempotente; com backup declarado, `forge restore` traz o dado de volta |
| `route` | escreve a configuração do proxy (Caddy ou nginx) e o recarrega; pública, ou privada com lista de CIDRs |

### Dois modos de alvo

| | development | production |
|---|---|---|
| imagem | constrói, se houver `build` | só puxa do registro |
| git | livre; árvore suja vira release `-dirty` | commit limpo, ref que casa `targets.<alvo>.git` |
| confirmação | nenhuma | `--yes` em deploy, run, rollback, restore e env |
| agenda e evento dos jobs | desligados | ligados |
| falha depois de subir | erro, com o comando do rollback | volta sozinho à release anterior |
| `destroy` | permitido | recusado |

Produção também recusa artifact sem `pull` e imagem do registro de exemplo do molde. Tudo isso é
conferido antes de mexer em qualquer coisa.

### Toda subida vira uma release

O id da release é a tag exata no HEAD, ou o sha curto do commit (com `-dirty` em development
quando há mudança não commitada). O forge anota cada tentativa em `.forge/state/<alvo>.json`, e
só release `ok` vira a atual. O `rollback` sobe de novo a release boa anterior, com as mesmas
imagens, sem build nem pull.

Se o deploy de produção falha depois de começar a subir, o forge roda esse mesmo rollback e
termina em erro, dizendo para qual release voltou. Se o state está ilegível ou não consegue
gravar o desfecho, ele não volta e diz onde o serviço ficou. A volta leva junto o código que um
serviço monta do disco (como `./src:/app/src`): o checkout vai ao commit da release anterior, e
o forge recusa se houver mudança não commitada. Os detalhes estão em
[docs/referencia.md](docs/referencia.md).

Uma trava por alvo impede dois deploys ao mesmo tempo no mesmo lugar.

### Segredo nunca no YAML

Valor sensível entra no `forge.yaml` como referência, `secret://NOME`, e o provider do alvo
resolve na hora: `env` (o ambiente de quem roda, o caso do CI), `dotenv` (um arquivo fora do
git) ou `exec` (um comando seu que devolve JSON, o que cobre qualquer cofre). Segredo que falta
é erro, nunca valor vazio. O resultado vai para o envelope do alvo, `.forge/env/<alvo>.env`,
com permissão 0600 e fora do git, e é dele que o compose lê.

Esqueça uma senha no `env` e o `validate` avisa:

```
alvos: dev, prd
  ERRO  POL002 targets.dev.env.DB_PASSWORD: literal com cara de segredo; use secret://NOME
  ERRO  POL002 targets.prd.env.DB_PASSWORD: literal com cara de segredo; use secret://NOME
2 reprovando, 0 aviso(s), 0 exceção(ões)
```

### Moldes e receitas

O `init` tem três moldes (arquétipos):

| Molde | O que gera |
|---|---|
| `app` (padrão) | um serviço HTTP com imagem própria, `/health`, um teste que passa e o workflow que publica a imagem a cada tag `v*` |
| `pipeline` | servidor e worker do Prefect como serviços, um job agendado e passos puros testáveis |
| `automation` | um job curto num Prefect que já existe |

Receitas acrescentam uma peça pronta ao bundle: `forge init --recipe postgres`, por exemplo.
A 3.0.3 traz 49, de Airflow a webhook; `forge recipes` lista todas, com o que cada uma pede. Só
cinco são marcadas `provada`, porque já rodaram contra o serviço real (`dbt-core`, `duckdb`,
`mssql`, `postgres`, `prefect`). As outras são um bom ponto de partida, não uma garantia.

## O CI que vem junto

O `init` gera `.github/workflows/forge.yml`. Uma versão percorre este caminho:

| Quando | O que roda |
|---|---|
| pull request | `forge validate --strict`, em `FORGE_CI_RUNNER` ou, sem ela, em `ubuntu-latest` |
| push na branch de dev (`develop`) | `forge deploy -t dev --yes` |
| push de tag `v*` | `forge plan -t prd`, só para mostrar o que mudaria; no molde `app`, o `imagem.yml` publica a imagem (amd64 e arm64) |
| Run workflow (dispatch) sobre a tag | `forge deploy -t prd --yes`, no environment `production` do GitHub |

Os deploys rodam em `FORGE_RUNNER`, o rótulo de um runner self-hosted numa máquina que alcança
o host do deploy. Sem essa variável, nenhum deploy roda (numa máquina do GitHub ele não teria
onde entregar) e o run só escreve "Deploy pulado" no resumo. As duas variáveis ficam em
Settings > Secrets and variables > Actions > Variables. O workflow tem
`permissions: contents: read` e actions fixadas por SHA.

Repositório público com runner próprio pede um cuidado com PR de fork: leia
[SECURITY.md](SECURITY.md) antes de registrar o runner.

## O que o forge não faz

- Não fala com Kubernetes, ECS, Cloud Run nem outra plataforma gerenciada.
- Não orquestra vários hosts: um alvo é um host. Host remoto por ssh está no
  [ROADMAP](ROADMAP.md), não no código.
- Não sobe nada sem Docker.
- Não escreve nem mescla o seu compose depois do `init`: o arquivo é seu.
- Não guarda segredo: só resolve a referência na hora, pelo provider do alvo.
- Não apaga bucket nem banco: `destroy --data` remove só volumes, e só em development.
- Não garante as receitas que não são `provada`.

O [ROADMAP.md](ROADMAP.md) diz o que ficou de fora de propósito e onde cada item encaixaria.

## Seis cascas de banana

As que mais pegam gente no primeiro dia. A lista completa, com dezesseis, está em
[docs/para-agentes.md](docs/para-agentes.md#armadilhas-reais).

1. **Registro de exemplo.** Sem remoto `origin` no GitHub, o `init` grava `ghcr.io/example`.
   O `validate` passa, o `validate --strict` acusa POL015 e o deploy de produção recusa. Para
   trocar o registro, mude `variables.registry` no `forge.yaml` e `REGISTRO` e `IMAGEM` em
   `.github/workflows/imagem.yml`. Se o host passa de `ghcr.io` para outro (ou o contrário),
   troque também o passo de login do mesmo arquivo: `ghcr.io` usa `github.actor` e
   `secrets.GITHUB_TOKEN`, qualquer outro host usa `secrets.REGISTRY_USER` e
   `secrets.REGISTRY_TOKEN`.
2. **`uv sync` sem `--group forge` tira o forge do `.venv`.** O grupo não é padrão. Rode
   `uv sync --group forge` de novo; `uv run` sozinho não remove nada.
3. **O `uv.lock` fora do git suja a árvore no CI**, e produção não sai de árvore suja.
   Versione o lock.
4. **CI verde não quer dizer deploy feito.** Sem `FORGE_RUNNER`, o workflow passa e escreve
   "Deploy pulado".
5. **O arquivo de segredo de dev não nasce pronto.** O molde aponta para
   `.forge/secrets/dev.env`, mas não o cria. No primeiro `secret://NOME`, o forge pede o
   arquivo: uma linha `NOME=valor` por segredo.
6. **`forge env -- <cmd>` não mascara a saída do comando.** O deploy mascara segredo no que
   imprime; o seu comando imprime o que quiser.

## Instalar num projeto que já existe

O forge é uma dependência do projeto, num grupo próprio do `pyproject.toml`. É esta a linha que
o `init` grava:

```toml
[dependency-groups]
forge = ["forge @ git+https://github.com/votumhub/forge@v3.0.3"]
```

```
uv sync --group forge
uv run forge init --no-input
```

O `init` tira o nome do bundle do `[project].name` do `pyproject.toml` que já existe. Num
repositório que já tem `forge.yaml`, `forge init --recipe <nome>` só acrescenta os arquivos da
receita.

## Para agentes de IA

O forge foi escrito para ser operado também por agentes. Todo erro esperado sai em uma linha no
stderr, começa com `erro:`, diz a causa e o próximo passo, e termina com código 2:

```
erro: não há forge.yaml em /caminho/vazio: rode `forge init` nesta pasta para criar um, ou aponte a pasta do bundle com `forge --root <pasta> <verbo>`
```

O contrato sai da própria CLI, sem ler código: `forge schema` (JSON Schema do `forge.yaml` e
de cada tipo de peça), `forge recipes -o json`, `forge summary -o json` e
`forge validate --strict`. O guia [docs/para-agentes.md](docs/para-agentes.md) diz a ordem
segura dos comandos, o que muda o alvo e o que só uma pessoa decide. Resumo: o `--yes` de
produção é a assinatura de uma pessoa, não um atalho para destravar comando.

## Documentação

| Arquivo | Para quem e quando |
|---|---|
| [docs/para-agentes.md](docs/para-agentes.md) | agente de IA ou pessoa que vai operar o forge: ordem segura, o que muda o alvo, como ler erro |
| [docs/referencia.md](docs/referencia.md) | contrato completo: `forge.yaml`, recursos, verbos, regras do `validate`, CI gerado, códigos de saída |
| `FORGE.md` (gerado no seu repositório) | a página de uma folha que o `init` deixa no projeto |
| [llms.txt](llms.txt) | índice curto para LLMs |
| [CHANGELOG.md](CHANGELOG.md) | o que mudou da 2.2.4 para a 3.0.3 |
| [SECURITY.md](SECURITY.md) | como relatar vulnerabilidade e os cuidados de operação |
| [ROADMAP.md](ROADMAP.md) | o que fica de fora de propósito e onde encaixaria |
| [docs/pesquisa-dab.md](docs/pesquisa-dab.md) | o modelo em que o forge se inspirou (Databricks Asset Bundles) e onde ele diverge |

## Contribuir

Defeito e ideia vão para as [issues](https://github.com/votumhub/forge/issues). Vulnerabilidade
não: relate em particular, como diz o [SECURITY.md](SECURITY.md). A branch padrão é `develop`.
Antes de abrir um PR, rode o mesmo que o CI do repositório:

```
uv lock --check
uv sync --frozen
uvx ruff@0.15.0 format --check forge tests
uvx ruff@0.15.0 check forge tests
uv run --frozen pytest -q
```

## Licença

MIT. Copyright (c) 2026 VOTUM. Veja [LICENSE](LICENSE).
