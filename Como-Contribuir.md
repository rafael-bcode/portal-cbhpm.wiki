# Como Contribuir

Passo a passo para rodar o portal localmente e enviar uma alteração.

## Pré-requisitos

- **Node.js 22** (versão usada no CI, `.github/workflows/test.yml`)
- Acesso a um banco **Postgres** (o projeto roda em produção sobre **Supabase**) — precisa de uma `DATABASE_URL` válida, mesmo para rodar localmente ou testar. Peça a connection string a quem já tem acesso ao projeto.

## Setup local

```
git clone https://github.com/rafael-bcode/portal-cbhpm.git
cd portal-cbhpm
npm install
```

Crie um arquivo `.env` na raiz (já está no `.gitignore`, nunca é commitado):

```
DATABASE_URL=postgres://usuario:senha@host:porta/banco
PORT=3000
```

- `PORT` é opcional (padrão `3000`).
- `SIGTAP_UPDATE_SENHA` só é necessária se for mexer no endpoint de atualização da tabela SIGTAP.

Rodar o servidor:

```
node server.js
```

## Testes e lint

```
npm test    # node --test — roda contra a DATABASE_URL real, não é mockado
npm run lint
```

O CI (`Testes`, no GitHub Actions) roda os dois em toda PR para `main`. Se o CI falhar só numa PR do Dependabot com erro de conexão de banco, é provável que seja o problema já conhecido de secret — ver nota abaixo.

## Convenção de branch e commit

Branches seguem `prefixo/descrição-curta`:

- `fix/` — correção de bug ou texto
- `docs/` — roadmap, documentação, FAQ
- `chore/` — manutenção (dependências, CI)
- `infra/` — infraestrutura/config
- `release/DD-MM` — pacote de release de uma sexta específica

Commits em português, começando com verbo (`Corrige`, `Adiciona`, `Registra`...), mensagem curta explicando o quê. PRs são mergeadas via squash e referenciadas pelo número (`#NN`) no log de `main`.

## Onde vivem as decisões de escopo e prioridade

Todo pedido de melhoria ou feature nova é registrado em [`ROADMAP_MELHORIAS.md`](../blob/main/ROADMAP_MELHORIAS.md), com prioridade (Alta/Média/Baixa) e classificação (ajuste x feature nova). A cadência de quando cada tipo libera está documentada em [Cadência de Releases](Cadência-de-Releases). Correção de bug e de texto não entra nessa fila — sobe assim que identificada.

## Deploy

Não existe passo manual: todo merge em `main` sobe automaticamente para produção (Render, Auto-Deploy "On Commit").

## Dados sensíveis — nunca commitar

- Arquivos-fonte de importação (`.xlsx`, `.pdf`, `.csv`, `.docx`, `.zip`) — são insumos únicos para popular o banco, já ignorados pelo `.gitignore`.
- `amostras-reais-faturamento/` — contém dado real de paciente (nome, CNS, CPF, nascimento, endereço) usado só para mapear layout de arquivo. Pasta dedicada, nunca commitar nem espalhar arquivo desse tipo fora dela.
