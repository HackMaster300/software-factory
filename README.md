# Software Factory

![CI](https://github.com/HackMaster300/software-factory/actions/workflows/ci.yml/badge.svg)

Plataforma para arquitetos de software padronizarem **como** os projetos são criados. Em vez de configurar arquitetura, pacotes e estrutura à mão em cada projeto novo, define-se essas decisões uma vez (como **Template** ou **Blueprint** reutilizável) e geram-se projetos consistentes a partir delas, em 8 linguagens.

A IA tem um papel deliberadamente limitado: **valida, explica, recomenda e documenta** decisões de arquitetura, nunca as toma. Quem decide é sempre a pessoa que usa a ferramenta.

## Conceitos

| Conceito | O que é |
|---|---|
| Organization / Workspace | Agrupamento de equipas e projetos |
| Template | Conjunto reutilizável de decisões: linguagem, arquitetura, stack e perfis de segurança, base de dados, cache, logging e deployment |
| Blueprint | Um Template aplicado: módulos, pacotes e ficheiros a gerar |
| Project | O resultado gerado a partir de um Blueprint |
| Feature Manifest | Funcionalidade reutilizável, com dependências, conflitos, ficheiros e pacotes que gera, e impacto |
| Rule Set | Regras de arquitetura aplicadas pelo motor de validação |
| Tech Stack | Combinação de framework, linguagem e ferramentas |
| AI Provider / AI Agent | Acesso a um LLM e a "persona" para o usar |
| Decision Log | Registo de decisões de arquitetura, com justificação |

**Smart dependencies e live validation:** ativar uma funcionalidade pode recomendar outras (por exemplo, Docker, variáveis de ambiente, health checks, Docker Compose, secrets). A plataforma nunca bloqueia: desativar algo recomendado só dispara um aviso a explicar a consequência.

## Funcionalidades

- **Project Scaffolder:** assistente em vários passos (inclui conversa com IA) para configurar e gerar um projeto
- **Blueprints, Feature Manifests, Rule Engine, Tech Stacks:** criação, edição e duplicação
- **AI Prompts:** biblioteca de prompts, agentes, fornecedores e playground
- **Decision Logs** reativos a alterações em qualquer parte da aplicação
- **What-If Impact Analyzer:** simula o impacto de uma mudança antes de a aplicar
- **Plugins**, **Command Palette** e **AI Assistant Drawer** (painel de IA contextual)
- Remoção com botão **Desfazer** (toast)

### Linguagens e exportação

Scaffolding para **C#, TypeScript, Java, Go, Python, Rust, Kotlin e Dart**. No CI, os projetos gerados são compilados com o toolchain de cada linguagem (alguns testes ficam ignorados localmente quando o toolchain não está instalado). O caminho C# usa um template real do `dotnet new` (`dotnet-template/`). Os projetos exportam-se como **ZIP** ou gravam-se **diretamente em disco** (File System Access API do browser).

### IA com chave própria

Fornecedores: Google Gemini, OpenAI, Anthropic, DeepSeek, Azure OpenAI, Ollama e OpenRouter (e qualquer endpoint compatível com a API da OpenAI). Cada utilizador configura a sua chave; não há chave partilhada.

## Stack

- Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4
- Monaco Editor, React Flow, Recharts, JSZip
- SQLite (`node:sqlite`) nas rotas `app/api/**`; schemas para SQL Server 2022 e Postgres em `db/`
- Vitest, ESLint, GitHub Actions, Docker

## Arquitetura

- **Padrão repository:** os serviços (`services/*.ts`) acedem aos dados por interfaces em `services/repositories/`, nunca diretamente ao armazenamento.
- **Estado reativo:** hooks (`useStorage`, `useDecisionLogs`, ...) sobre `useSyncExternalStore`; qualquer escrita atualiza todos os ecrãs que dependem do dado.
- **Persistência por agregado:** por omissão, os agregados ficam em `localStorage` (a app funciona offline, sem backend). **Organizations e Workspaces** têm também o caminho completo para API REST (`/api/v1/organizations` e `/api/v1/workspaces`, com SQLite e `ON DELETE CASCADE`), ligado pela ponte `services/apiDataBridge.ts` e ativado com `NEXT_PUBLIC_DATA_SOURCE=api`. Os restantes agregados continuam só em `localStorage`; estender o padrão a eles é trabalho futuro.
- **SQL Server** (via `docker compose --profile mssql up`) serve para inspecionar o schema com o SSMS. A aplicação continua a usar SQLite; o driver `mssql` ainda não está ligado.

## Como correr

Requisitos: Node.js 22.

```bash
npm install
cp .env.example .env.local     # preencha GEMINI_API_KEY (ou configure um fornecedor na app)
npm run dev                    # http://localhost:3000
```

Outros comandos: `npm run build`, `npm run start`, `npm run lint`, `npm run test`.

Com Docker:

```bash
docker compose up                       # aplicação em http://localhost:3000, SQLite num volume
docker compose --profile mssql up       # junta o SQL Server 2022 (porta 1434 no host) com o schema aplicado
```

A password do `sa` do SQL Server vem de `MSSQL_SA_PASSWORD`; troque o valor por omissão se expuser a porta.

## Variáveis de ambiente

| Variável | Função |
|---|---|
| `GEMINI_API_KEY` | Chave Gemini usada no servidor (opcional; também se configura na app) |
| `NEXT_PUBLIC_DATA_SOURCE` | `api` liga Organizations e Workspaces à API; omissão = `localStorage` |
| `SQLITE_PATH` | Ficheiro SQLite (por omissão `./data/factory.db`) |
| `API_TOKEN` | Se definido, exige `Authorization: Bearer <token>` em todas as rotas `/api/*` (exceto `GET /api/v1/health`) |
| `SF_ENCRYPTION_KEY` | 32 bytes (64 hex ou base64) para cifrar as chaves de fornecedores em SQLite com AES-256-GCM; obrigatória em produção |
| `AI_PRIVATE_HOST_ALLOWLIST` | Hosts privados permitidos nas chamadas de IA (por exemplo `localhost,127.0.0.1` para o Ollama) |
| `AI_DEBUG_LOGS` / `NEXT_PUBLIC_AI_DEBUG_LOGS` | Logs detalhados de pedidos de IA (desligados por omissão) |

Para gerar a chave de cifra: `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"`. Guarde-a: perdê-la torna ilegíveis as chaves guardadas.

## Segurança

- `/api/ai/generate` recusa `baseUrl` que resolva para endereços privados, loopback, link-local ou de metadata cloud (proteção SSRF), salvo allowlist explícita.
- Nomes de ficheiro e pasta vindos do utilizador são sanitizados antes de entrarem no ZIP (Zip Slip, CWE-22).
- Chaves de IA no browser ficam em `localStorage` por omissão; desmarcar "Remember this key in this browser" guarda-as só na sessão.
- `NEXT_PUBLIC_API_TOKEN` fica visível para quem carregar a interface; use-o só em ambientes de confiança.
- Sem `API_TOKEN`, a API está aberta (uso local, de uma só pessoa).

## Testes e CI

```bash
npm run test     # Vitest
```

Cobrem serviços (regras, dependências, scaffolding por linguagem, repositórios), endpoints de API (CRUD e cascade, com SQLite isolado por teste), a ponte `localStorage` <-> API (fetch simulado) e componentes. O workflow [`ci.yml`](.github/workflows/ci.yml) corre lint, build (inclui type-check), testes e uma auditoria de dependências informativa, com .NET, JDK, Go, Rust, Kotlin e Dart instalados.

## Estrutura

```
app/            Páginas e rotas de API (app/api/**)
components/     Vistas (views/), UI partilhada, Command Palette, drawer de IA
services/       Serviços de domínio, repositórios e scaffolding (scaffold/)
lib/            Autenticação, SSRF, cifra, validação, cliente da API
db/             Schemas SQLite/Postgres e T-SQL (SQL Server)
dotnet-template/ Template `dotnet new` usado no scaffolding C#
pipelines/      Prompts e contexto de origem do projeto
```

## Estado

Em desenvolvimento. O plano de realinhamento está em [`PLAN.md`](PLAN.md) e o histórico de sessões em [`GOING_HOME_REPORT.md`](GOING_HOME_REPORT.md).

## Licença

MIT. Ver [LICENSE](LICENSE).
