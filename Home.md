# Portal CBHPM (Argus Fatura)

Portal de apoio a faturamento em saúde (CBHPM, SUS, TISS, glosas, validações) — em expansão para apoio a outros profissionais de saúde (farmácia, enfermagem, nutrição clínica).

Esta wiki reúne o processo de trabalho do projeto: como e quando as coisas são liberadas, e o que um novo colaborador precisa saber antes de mexer no código.

## Páginas

- [Como Contribuir](Como-Contribuir) — setup local, testes, convenção de branch/commit, deploy
- [Cadência de Releases](Cadência-de-Releases) — quando um pedido vira código em produção
- [Validadores do Portal](Validadores) — os 4 validadores de arquivo do portal, fonte do layout de cada um e o que já foi (ou não) testado contra arquivo real
- [Glossário TISS/CBHPM](Glossário-TISS-CBHPM) — siglas e termos do domínio (CBHPM, TISS, SIGTAP, glosa, CIHA, DMED...)
- [Roadmap de melhorias](../blob/main/ROADMAP_MELHORIAS.md) — lista viva de candidatos, priorização e calendário planejado (arquivo no repositório, não na wiki)

## Visão geral rápida

- **Deploy**: automático — todo merge em `main` sobe pro Render (Auto-Deploy "On Commit"). Não existe passo manual de deploy.
- **Testes**: CI roda testes de integração contra um banco Supabase real via `DATABASE_URL` (ver `.github/workflows/test.yml`).
- **Ritmo**: releases semanais, às sextas-feiras — ver [Cadência de Releases](Cadência-de-Releases) para as regras completas.

> Contribuindo pela primeira vez? Comece pela página [Como Contribuir](Como-Contribuir) para o setup, depois [Cadência de Releases](Cadência-de-Releases) para entender como um pedido nasce como candidato no roadmap, ganha prioridade, e chega em produção.
