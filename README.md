# MTA PR Review Skill

Skill para revisão de pull requests com foco em correção funcional e na
capacidade dos testes de detectar regressões reais.

**Qual comportamento errado este teste consegue detectar?** Essa pergunta
orienta a revisão. Quantidade de testes, cobertura alta e CI verde não
substituem verificar a regra, o cenário e a asserção que protege o comportamento.

## O que verifica

- Requisitos e resultados esperados definidos independentemente da implementação.
- Testes que executam o código real e observam os efeitos relevantes.
- Mocks que escondem justamente a regra que o teste pretende verificar.
- Expectativas calculadas pelo mesmo algoritmo que pode estar errado.
- Permissões, persistência, integração, falhas e retentativas quando afetadas.
- Contraprovas pequenas e isoladas para verificar se um teste detecta uma
  alteração propositalmente errada, quando houver uma dúvida importante.

A avaliação aplica o mesmo rigor a testes escritos pelo agente e pelo time.
Mocks e testes unitários são válidos: a revisão explicita o que cada teste
protege e quais fronteiras permanecem sem verificação.

## Instalação no Codex

Clone o repositório na pasta de skills. O comando abaixo usa a localização
padrão; se você configurou `CODEX_HOME`, use a pasta `skills` desse diretório.

```bash
git clone https://github.com/MTASolutions/mta-pr-review-skill.git \
  ~/.codex/skills/mta-pr-review-skill
```

Se o destino já existir, confira a instalação existente antes de substituí-la.

## Uso

```text
Use $mta-pr-review-skill para revisar este PR: <link>
```

```text
Use $mta-pr-review-skill para avaliar se os testes deste PR
detectam falhas reais de permissão e retentativa.
```

```text
Use $mta-pr-review-skill para criar o teste de regressão deste bug.
Demonstre que falha pelo defeito e passa com a correção, quando viável.
```

Sua seleção automática está habilitada (`allow_implicit_invocation: true`).
Pedidos como "analisa este PR" ou "revise os testes deste PR" podem selecionar
a skill pela descrição, sem precisar mencionar `$mta-pr-review-skill`.
As instruções locais e o escopo autorizado continuam valendo. Uma revisão
gera um relatório; alterações, comentários no GitHub, commits e merges
dependem do que o usuário solicitou.

## Como interpretar o resultado

O relatório distingue defeito funcional confirmado, lacuna de proteção e
sugestão. Evidências executadas são separadas de inspeção estática e de
verificações que não puderam ser realizadas.

Um teste que passa com uma implementação errada pode demonstrar uma lacuna;
isso não prova que o sistema apresenta esse bug hoje. Detectar uma mutação
também não comprova correção completa. Testes e outras validações são
executados sequencialmente e limitados aos fluxos relevantes.

## Estrutura

- [Pipeline de entrega com quatro sessões](docs/ai-pipeline.md) — papéis, arquivos de handoff e critérios para liberação técnica.
- [SKILL.md](SKILL.md): instruções da revisão.
- [references/test-quality.md](references/test-quality.md): critérios,
  exemplos e procedimento de contraprova.
- [agents/openai.yaml](agents/openai.yaml): nome e sugestão de uso no Codex.

## Referência conceitual

O [Ponytail](https://github.com/DietrichGebert/ponytail) foi uma referência
conceitual para revisar o fluxo além do diff e exigir cenários concretos.
Esta skill tem instruções próprias, com foco na qualidade dos testes.

## Licença

[MIT](LICENSE).
