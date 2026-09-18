# Validadores do Portal

O portal tem 4 validadores de arquivo, todos **client-side** (o arquivo nunca sai do navegador) — o cruzamento com bases oficiais (SIGTAP, CID-10, CNES, Operadoras ANS) é feito via endpoints `/api/*/lote` do próprio portal, sem enviar o arquivo em si.

## Metodologia: arquivo real vale mais que documentação

Lição repetida em mais de um validador: um PDF de layout que parece oficial pode estar desatualizado ou ter erro de digitação, e só bater posição a posição contra um arquivo real gerado pelo sistema em produção (Totvs GSH, no caso) revela isso.

- **CIHA**: existiam 3 documentos de layout diferentes; os 2 primeiros (`Layout_Arquivos_CIHA.pdf`, `LayoutCIHA01_v1.0.4.2.docx`) pareciam corretos mas não batiam com arquivo real — só o terceiro (`Layout_CIHA01_2024-06.pdf`, achado no site oficial `ciha.saude.gov.br`) bateu campo a campo. Mesmo esse tinha uma inconsistência interna (campo `NU_CNPJ` declarado com 14 posições mas impresso como 13) — só descoberta testando o dígito verificador de 170 CNPJs reais contra as duas janelas possíveis.
- Ao adicionar ou revisar um validador, **sempre que possível** peça (ou já tenha) pelo menos um arquivo real gerado pelo sistema de produção do usuário antes de confiar cegamente num PDF/leiaute.

## Lista de validadores

| Validador | Fonte do layout | Cobertura de teste |
|---|---|---|
| XML TISS | XSD oficial completo (Componente de Comunicação, ANS) | Validação estrutural real via [xmllint-wasm](https://github.com/noppa/xmllint-wasm) — motor libxml2 de verdade, não regex |
| SUS (BPA/AIH/APAC) | Layouts internos DATASUS/SIA/SIHD | Testado com arquivos reais do usuário |
| CIHA | `Layout_CIHA01_2024-06.pdf` (oficial vigente, 38 campos/609 posições) | Cross-validado campo a campo contra 213 registros reais (2 arquivos) — 0 erros estruturais |
| DMED | **Sem PDF oficial em texto extraível** (ADE Cofis nº 27/2025 só existe como imagem escaneada do Diário Oficial) | Estrutural apenas: ordem/cardinalidade dos registros, CPF/CNPJ, CNES, ordenação crescente por CPF — testado contra 1 arquivo real (ramo prestador) + 4 variantes quebradas de propósito |

## Sinalização de risco de glosa estrutural (XML TISS, 18/09/2026)

Camada nova no Validador de XML TISS, separada da validação estrutural contra o
XSD oficial: cada achado é sinalizado como ⚠ **"possível risco de glosa"**,
nunca como erro certo — sempre existe caso legítimo de exceção. Escopo
deliberadamente restrito a **estrutura, compatibilidade e falta de informação**
derivável do próprio XML + bases que o portal já tem — nada de tabela
negociada/contrato prestador-operadora nem pertinência clínica (julgamento
médico). Só ANS/TISS por ora, SUS fica de fora desta rodada.

- **Consistência interna do próprio XML** (sem base externa nova): datas
  incoerentes (execução fora do período internado, autorização posterior à
  execução, alta anterior à admissão), duplicidade de item (mesmo código + data
  + via de acesso), diária além dos dias entre admissão e alta, mais de um
  profissional em grau "Cirurgião" no mesmo item, taxa de sala/centro cirúrgico
  sem procedimento cirúrgico na guia.
- **Grau de participação × natureza cirúrgica do procedimento**: novo endpoint
  `POST /api/natureza-procedimento/lote` classifica cada código TUSS lançado
  como cirúrgico/não-cirúrgico (via `mapeamento_amb_tuss` + `valores_procedimento`,
  regra `porte_anestesico preenchido/≠'0' OU numero_auxiliares > 0`, validada
  direto no banco de produção) e sinaliza item cirúrgico sem "Cirurgião"
  lançado, e vice-versa.

## Ressalva aberta: DMED, ramo operadora

O leiaute da Dmed tem dois ramos: **prestador** (`PSS → RPPSS → BRPPSS`) e **operadora** (`OPPAS → TOP → RTOP/DTOP → RDTOP`). Só o ramo prestador foi testado contra arquivo real até agora — o ramo operadora teve só a hierarquia conferida contra a documentação disponível, sem nenhum arquivo real pra confirmar campo a campo. Se surgir um arquivo real desse ramo, vale repetir a mesma auditoria "arquivo real vs. documentação" antes de confiar nele tanto quanto no ramo prestador.

Também não foi possível confirmar se o campo de valor do RPPSS está em reais ou centavos — o portal assume centavos (padrão comum em leiautes da Receita Federal, compatível com a magnitude dos valores reais da amostra), mas isso é inferência, não confirmação do leiaute oficial.

## Ver também

- [Glossário TISS/CBHPM](Glossário-TISS-CBHPM) — o que cada sigla (CIHA, DMED, BPA, AIH, APAC...) significa
- [Cadência de Releases](Cadência-de-Releases) — como um validador novo chega em produção
