# Pipeline de entrega com agentes da MTA Solutions

Quatro sessões do Codex CLI acompanham a mesma entrega. Review examina o código e a proteção oferecida pelos testes. QA verifica o comportamento em execução. O Orquestrador reúne essas evidências e encaminha o trabalho pendente. Debug/Fix corrige a causa do defeito e devolve um caso verificável.

![Fluxo do PR pelo Review e pelo QA até a correção, o reteste e a liberação técnica](ai-pipeline.svg)

[Abrir o diagrama em SVG](ai-pipeline.svg)

## Contratos entre sessões

Os nomes de arquivo do diagrama e da tabela são relativos a `.ai-handoff/pr-<numero>-<autor>/`, por exemplo `.ai-handoff/pr-142-joao/`. Sem PR, use `.ai-handoff/<branch>-<autor>/`. Todas as sessões usam a mesma raiz de workspace. `escopo.md` identifica o repositório, PR, título, branch e autor. Se PRs de repositórios distintos tiverem o mesmo número e autor, a segunda pasta recebe o sufixo `--<org>-<repo>`. Use uma conversa por papel a cada três ou quatro PRs. Registre os IDs por lote em `.ai-handoff/sessoes.md`. PRs complementares permanecem ligados por referência e SHAs, cada qual com seu ledger e seus relatórios.

| Sessão | O que lê | O que entrega | Atuação no produto |
| --- | --- | --- | --- |
| `$mta-pr-review-skill` | Diff, requisitos, contratos e critérios de qualidade dos testes | `review.md` com IDs `REV-*`, versão, achados e evidências | Inspeciona código e executa validações focadas |
| `$functional-qa` | Critérios de aceite, versão em execução e eventual `retest.md` | `qa.md` com cenários, IDs `BUG-*`, resultado e ambiente | Exercita a aplicação e observa seus efeitos |
| `$pr-orchestrator` | Relatórios, instrução vigente e histórico da entrega | `ledger.md` e, conforme a etapa, `fix-plan.md` ou `retest.md` | Consolida evidências e define o próximo passo |
| `$debug-fix` | Plano vigente ou achados de QA e Review, instruções do projeto | `fix.md` com causa, alteração, versão e passos para reteste | Altera o código e os testes afetados |

## Como conduzir uma entrega

A MTA também distribui a [skill de QA funcional](https://github.com/MTASolutions/mta-functional-qa-skill). No Locavibe, as quatro instalações locais já contêm as instruções de troca de arquivos descritas acima.

1. **Preparar o workspace.** Disponibilize as quatro skills nas respectivas sessões. Este repositório distribui a de Review. Configure no `AGENTS.md` a raiz compartilhada e inclua `/.ai-handoff/` no `.gitignore` dessa raiz. A primeira sessão cria a pasta da entrega quando precisa gravar seu relatório.
2. **Abrir Review e QA.** Informe a ambas o mesmo PR, a pasta exata e os critérios de aceite. Elas podem inspecionar material de forma independente. Coordene lint, typecheck, build e testes entre todas as sessões e repositórios, executando uma validação por vez.
3. **Consolidar.** Na sessão de Orquestração, peça, por exemplo, `Use $pr-orchestrator para consolidar o PR #142 de joao na pasta .ai-handoff/pr-142-joao/`. O ledger registra os SHAs por componente, a rodada, os achados, as evidências e o próximo responsável. Quando Review e QA descrevem o mesmo defeito, mantenha seus dois IDs em um único item se a relação estiver demonstrada.
4. **Corrigir e retestar.** P0 (fluxo crítico, integridade ou entrega bloqueada) e P1 (correção necessária antes do merge) entram no plano do Debug/Fix. P2 permanece no backlog. Após receber `fix.md`, o Orquestrador emite o reteste. QA repete a reprodução na versão corrigida e verifica o fluxo vizinho afetado. Lacunas estáticas ou de proteção de testes voltam também ao Review.
5. **Fechar a rodada.** Acione o Orquestrador após o retorno. Ele atualiza o ledger e mantém apenas uma instrução vigente. Duas correções distintas do mesmo item, cada uma seguida de reteste reprovado, levam a `ESCALADO_HUMANO`. Reler o mesmo relatório preserva a contagem. Um ambiente indisponível deixa o cenário bloqueado.

## Quando o PR está pronto para merge

O parecer **PRONTO PARA MERGE** exige Review e QA conclusivos para o escopo essencial nos SHAs da entrega. Todos os P0 e P1 devem estar fechados, inclusive os escalados. Cada correção precisa de verificação na versão correspondente, com os testes relevantes e as demais validações aplicáveis aprovadas. O registro identifica cenários exercitados, limitações e itens P2 remanescentes.

No fluxo coordenado do Locavibe, o Orquestrador avisa a sessão de vídeos após a liberação técnica e registra o envio ou impedimento. Merge e deploy têm autorização e status próprios.

## Como retomar uma conversa

No Locavibe, cada conversa mantém um resumo em `api/.codex/docs/`, seguindo o modelo usado em `api/.claude/docs/`. Consulte `indice-conversas.md` pelo tema ou ID. O resumo preserva objetivo, decisões, evidências e pendências ao longo da conversa. Para saber qual sessão deve agir agora numa entrega específica, consulte o `ledger.md` daquele PR.

Antes de `/new`, releia o resumo da conversa e o índice, abra os arquivos entregues pela sua etapa e confira PR, autor, versão, resultado e evidências. Registre o próximo responsável e envie o caminho absoluto do handoff. Dentro do lote, abra a pasta do próximo PR e confira seu escopo e SHA. Ao iniciar outra conversa no mesmo terminal, envie o nome do papel. A sessão se registra e a Orquestração distribui os destinos e os handoffs pendentes.
