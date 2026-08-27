# Glossário TISS / CBHPM

Termos e siglas do domínio de faturamento médico usados no portal e no roadmap. Definições curtas, focadas no que importa para quem mexe no código — não substituem a norma oficial.

## Tabelas e classificação de procedimentos

- **CBHPM** — Classificação Brasileira Hierarquizada de Procedimentos Médicos. Tabela de referência (AMB) usada para precificar procedimentos no convênio/particular: cada procedimento tem Porte, UCO (Unidade de Custo Operacional) e Porte Anestésico.
- **TUSS** — Terminologia Unificada da Saúde Suplementar (ANS). Padroniza os códigos usados nas guias TISS; o portal mantém um mapeamento CBHPM ↔ TUSS (tabela `mapeamento_amb_tuss`).
- **SIGTAP** — Sistema de Gerenciamento da Tabela de Procedimentos, Medicamentos e OPM do SUS (DATASUS). Tabela oficial de procedimentos do SUS, com regras de compatibilidade entre procedimento principal e secundário.
- **CID-10** — Classificação Internacional de Doenças, 10ª revisão. Usada para checar compatibilidade entre diagnóstico e procedimento (SIGTAP) e em campos de guia.
- **CBO** — Classificação Brasileira de Ocupações. Identifica a categoria profissional do executante.

## Padrão de troca de informação (convênio)

- **TISS** — Troca de Informação em Saúde Suplementar. Padrão da ANS (XML) para prestadores enviarem guias/faturas a operadoras de convênio.
- **Glosa** — recusa (total ou parcial) do pagamento de um item cobrado, pela operadora ou pelo SUS, geralmente por inconsistência de dado ou falta de compatibilidade entre códigos.
- **OPME** — Órteses, Próteses e Materiais Especiais. Categoria de item cobrado à parte do procedimento, com terminologia própria no TISS.
- **DAC** — Demonstrativo de Análise de Conta. Retorno da operadora informando o que foi pago/glosado de uma guia enviada.

## SUS

- **SIA/SUS** — Sistema de Informações Ambulatoriais do SUS. Recebe os registros de produção ambulatorial (BPA, APAC).
- **BPA** — Boletim de Produção Ambulatorial. Registro de produção ambulatorial simples do SUS.
- **APAC** — Autorização de Procedimento Ambulatorial de Alta Complexidade/Custo. Exige procedimento(s) secundário(s) compatível(is) com o principal no SIGTAP — sem compatibilidade cadastrada, o SIA bloqueia o registro.
- **AIH** — Autorização de Internação Hospitalar. Documento de registro de internação no SUS.
- **OCI** — Oferta de Cuidado Integrado. Regra do Programa Mais Acesso a Especialistas (PMAE) para registro de APAC, com financiamento FAEC e exigência de habilitação **38.01** no CNES.
- **CIHA** — Comunicação de Informação Hospitalar e Ambulatorial. Declaração obrigatória de produção hospitalar/ambulatorial ao SUS, inclusive para prestadores que atendem só convênio/particular.

## Cadastros e referência

- **CNES** — Cadastro Nacional de Estabelecimentos de Saúde. Identifica o estabelecimento; algumas regras (ex.: OCI) exigem habilitação específica nele.
- **CMED** — Câmara de Regulação do Mercado de Medicamentos (ANVISA). Publica os preços máximos de medicamentos.
- **ANS** — Agência Nacional de Saúde Suplementar. Regula as operadoras de convênio e publica o padrão TISS.

## Fiscal

- **DMED** — Declaração de Serviços Médicos e de Saúde (Receita Federal). Declaração anual obrigatória de valores recebidos de pessoa física para fins de Imposto de Renda; leiaute do arquivo é publicado anualmente pela Receita.

## Ver também

- [Cadência de Releases](Cadência-de-Releases) — como um candidato de validador/feature (ex.: os itens desta lista que ainda não existem no portal) chega em produção.
