---
name: mta-pr-review-skill
description: >-
  Revisar PRs e avaliar se os testes detectam regressões reais.
  Usar ao analisar ou reanalisar PRs, auditar testes ou criar/corrigir testes
  solicitados nesse contexto. Verifica regras de negócio, integração e a
  capacidade dos testes de falhar com comportamentos errados. Não transforma
  uma revisão em autorização para alterar código ou publicar comentários.
---

# MTA PR Review Skill

Priorize padrões existentes, correção funcional, segurança, manutenibilidade
e performance, nessa ordem. Julgue a proteção oferecida pelos testes, sem
atribuir intenção a seus autores. Aplique os mesmos critérios aos testes do
time, aos que você escreveu e aos adicionados durante a própria revisão.

## Fixar o objeto da revisão

- Leia as instruções locais. Identifique repositório, PR, branch base, SHA
  base/head e escopo solicitado; não confunda alterações locais com o PR.
  Use o merge-base para delimitar as alterações da branch quando aplicável.
- Consulte a descrição e os requisitos disponíveis. Pergunte somente se faltar
  uma decisão de negócio que impeça uma conclusão; continue as verificações
  independentes. O código e seus testes não provam sozinhos qual deveria ser a regra.
- Histórico de conversas e revisões anteriores oferece pistas, não conclusões.
  Revalide cada apontamento na versão atual e diferencie defeitos introduzidos,
  problemas preexistentes e correções já realizadas.
- Leia o diff e siga o fluxo afetado: entradas, chamadores, regras, persistência,
  efeitos externos e resposta ao usuário. Confira API/front, contratos,
  permissões e configuração de deploy quando a mudança alcançar essas fronteiras.
  Explore além do diff somente para esclarecer um impacto concreto.

## Auditar os testes como parte da revisão

Leia [references/test-quality.md](references/test-quality.md) antes de avaliar
ou escrever testes. Não conclua que uma mudança está protegida porque há
arquivos de teste, muitos casos, cobertura alta ou CI verde.

Para cada comportamento crítico alterado, estabeleça:

1. A regra esperada e sua fonte, independente da implementação em revisão.
2. Um cenário e seu resultado observável, incluindo efeitos proibidos.
3. Qual teste executa o código real responsável e qual asserção detecta a falha.
4. Uma implementação plausível e errada que deveria fazer esse teste falhar.

Avalie testes novos e existentes que alegam proteger o fluxo. Procure mocks
que removem a própria regra, expectativas copiadas do algoritmo e testes que
confirmam chamadas internas sem verificar o resultado necessário. Reconheça
testes unitários legítimos e registre exatamente quais fronteiras não cobrem.

Quando houver dúvida material sobre a proteção de uma regra crítica, tente
uma contraprova pequena em ambiente isolado, conforme a referência. Separe
evidência executada de análise estática; não afirme que um teste passou com
código errado sem ter executado essa comparação.

Se criar ou corrigir testes fizer parte do pedido, defina o resultado pela
regra antes de implementá-los. Em correções de bug, procure demonstrar que o
teste falha pelo defeito e passa com a correção. Nunca relaxe asserções, troque
o esperado ou acrescente mocks apenas para deixar a execução verde.

## Validar sem sobrecarregar a máquina

- Confira scripts, configurações e execuções já em andamento antes de validar.
  Nunca rode lint, typecheck, build ou testes simultaneamente, inclusive entre
  repositórios, terminais, agentes e sessões. Aguarde uma validação terminar
  antes da próxima; não use processos em background para contornar essa regra.
- Durante a implementação, faça somente checagens rápidas necessárias.
  Concentre a validação final após concluir as mudanças; execute apenas testes
  dos comportamentos alterados e fluxos diretamente afetados. Amplie por uma
  falha ou incerteza concreta, nunca por rotina.
- Use o runner e a configuração reais do projeto. Confira se os testes de
  integração usam uma seleção separada; executar só os unitários pode excluí-los.
  Use execução sequencial e limite os workers pelos parâmetros suportados.
- Não execute testes que atinjam serviços ou dados de produção. Use isolamento
  local e dependências externas simuladas. Testar cobrança não autoriza cobrar.
- Uma falha de ambiente, importação ou compilação não demonstra regressão de
  negócio. Informe o impedimento e o que ele deixou sem verificar.
- Confira o SHA do CI. Um resultado de um commit anterior não valida o atual.

## Entregar uma conclusão verificável

Responda em português. Abra com o resultado da revisão e o que o PR muda.
Liste achados relevantes por severidade, com arquivo/linha, cenário, resultado
errado, impacto e menor correção adequada aos padrões do projeto. Diferencie
defeito funcional confirmado, lacuna de proteção dos testes e sugestão.

Inclua uma avaliação curta dos testes dos comportamentos críticos. Use uma
tabela quando facilitar: regra/cenário, teste/asserção, proteção e lacuna.
Qualifique a evidência como executada, inspecionada ou não verificada. Se houver
contraprova, informe a alteração errada e se o teste a detectou.

Justifique bloqueadores pelo impacto e pela evidência. Uma lacuna crítica de
validação pode impedir recomendar merge, mas não é prova de bug em produção.
Ausência de teste em mudança trivial e preferências de estilo não são motivos
automáticos para bloquear. Não invente achados para preencher o relatório;
aceite revisões sem problemas e explicite limites relevantes.

Finalize com validações executadas e próximos passos concretos. Quantidade de
testes não substitui explicar o que foi protegido. Revisar não autoriza editar,
fazer commit, push, merge, deploy nem publicar comentários; preserve qualquer
autorização adicional que o usuário já tenha dado.

## Entregar à sessão de orquestração

### Conectar as sessões do lote

Cada lote usa uma conversa por papel (Review, QA, Fix e Orquestração) para até quatro PRs distintos. O usuário pode trocar após três. Conte cada `org/repo#PR` uma vez, incluindo PRs complementares. Retestes e novas rodadas usam a mesma entrada. Ao trocar de PR, releia o escopo, a fonte da regra, o head e os artefatos da pasta correspondente.

Na primeira mensagem que identifique o papel, inclusive só `Review`, `QA`, `Fix` ou `Orquestração`, registre o ID real da própria conversa no cadastro compartilhado `.ai-handoff/sessoes.md`. Use o ID fornecido pelo Codex. Siga a organização em lotes do workspace. Na ausência de cadastro, crie o primeiro lote com uma vaga para cada um dos quatro papéis e uma lista de PRs. Ao editar, use `flock` em `sessoes.md.lock`, releia o arquivo sob o lock e substitua-o atomicamente. O cadastro contém apenas destinos e referências às pastas dos PRs.

Quem entra ocupa a vaga do próprio papel no lote em formação e avisa a Orquestração via `send_message_to_thread`. Se ela entrar por último, lê o cadastro diretamente. A Orquestração comunica o mapa atualizado aos participantes registrados e encaminha as pendências vigentes aos destinatários que acabaram de entrar. Registre quais IDs receberam cada versão do mapa. Uma conversa já cadastrada retoma o próprio lote. Na troca solicitada, o primeiro novo papel abre o próximo lote se preciso e os demais se juntam a ele. Preserve os destinos dos PRs em andamento até uma transferência explícita. No quarto PR, conclua ou encaminhe as pendências antes de sugerir `/new` para o próximo lote.

Ao entregar uma etapa autorizada, envie uma mensagem ao ID do próximo responsável, com repositório/PR, rodada, SHA, caminho absoluto do arquivo e ação esperada. Review, QA e Fix devolvem os resultados à Orquestração. Ela despacha o plano ao Fix e o reteste ao QA. Registre o envio aceito no artefato do remetente e confira destino, plano e versão antes de reenviar. Se faltar o destino ou a ferramenta, registre o handoff pendente para retomada. A conclusão depende do relatório do destinatário.

### Identificar a pasta do PR

Na raiz compartilhada do workspace (inclusive em worktrees), use `.ai-handoff/pr-<numero>-<autor>/`, por exemplo `.ai-handoff/pr-142-joao/`. Sem PR, use `.ai-handoff/<branch>-<autor>/`. Para o PR, consulte o repositório de destino, número, título, branch de origem e login do autor nos metadados do provedor. Para branch avulsa, use o autor identificado no pedido ou na abertura do handoff. Use o autor do último commit (`git log -1 --format='%an'`) como pista, confirmando a identidade antes de reservar a pasta. Para o caminho, normalize cada valor em minúsculas sem acentos, substitua sequências fora de `[a-z0-9]` por um hífen e remova hífens das pontas. Preserve os valores originais no cabeçalho.

Na configuração do workspace, inclua `/.ai-handoff/` no `.gitignore` da raiz compartilhada. Confira a exclusão antes de criar arquivos. Reserve a subpasta com criação exclusiva. Quem a criar publica primeiro `escopo.md` com repositório, PR/título ou branch e autor. Em pasta existente, confira essa identidade antes de acessar os relatórios. Se estiver em inicialização, aguarde a identificação. Se outra identidade ocupar o mesmo nome, acrescente `--<org>-<repo>`; para branches do mesmo repo que normalizem para o mesmo nome, acrescente os 12 primeiros caracteres do SHA-256 do nome original da branch em UTF-8. Reutilize o caminho confirmado entre rodadas. Se a branch ganhar PR, transfira o histórico para o caminho do PR entre rodadas, com as sessões informadas e sem sobrescrever outra entrega.

Mantenha os seis arquivos de handoff, quando aplicáveis, exclusivamente na pasta do PR em questão. Escreva repositório, PR/título, branch, autor, rodada e SHA (ou versão exercitada) em **cada artefato**. Registre em pastas distintas os links, SHAs e dependências dos PRs complementares. Inclua no encaminhamento o caminho absoluto do arquivo. Confira no cadastro o destino do papel para esse PR e lote. Para um ciclo anterior já em andamento, conclua no caminho documentado e preserve suas referências históricas.

Ao concluir, inclusive com impedimento, grave seu relatório em `review.md` nessa pasta. Aceite um handoff no chat quando a pessoa usar a skill avulsa. Mantenha as evidências e os relatórios duráveis previstos no projeto.

Identifique task, PRs e base/head por repositório, objetivo, veredito (aprovado, aprovado com ressalvas, reprovado ou bloqueado) e validações com seus resultados. Atribua IDs estáveis REV-01, REV-02 etc. aos achados e preserve os anteriores nas reanálises. Inclua tipo, severidade, arquivo/linha, regra, impacto, evidência e correção sugerida. Destaque cenários de runtime pendentes para QA. Em revisão parcial, indique o escopo coberto e vincule os PRs complementares com seus SHAs e o veredito informado para cada um. Resuma no chat o veredito, bloqueadores e caminho do relatório. Siga a regra local de comunicação da liberação técnica.

### Antes de usar `/new`

1. Atualize e releia o resumo desta conversa e sua entrada no índice de conversas do workspace. No Locavibe ficam em `api/.codex/docs/`. Registre lote e papel na linha única do índice. No resumo, confira cada PR do lote em uma entrada própria com autor, SHA, decisões, evidências, pendências e próximo responsável.
2. Abra `review.md` com veredito e IDs REV e confira seu cabeçalho, resultado, links de evidência e próxima ação. Registre o caminho absoluto no resumo. Crie apenas os artefatos da etapa alcançada; um bloqueio deve constar com o motivo e o que falta.
3. Entregue o caminho à próxima sessão ou ao usuário conforme o encaminhamento autorizado. Confirme onde a conversa pode ser retomada. Se um registro ou arquivo necessário faltar, complete-o antes de indicar `/new`. Informe quais PRs continuam no lote anterior e onde retomar cada pendência.
