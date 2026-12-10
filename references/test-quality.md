# Testes que detectam comportamento errado

## O critério

Pergunte: **qual falha real este teste detecta, e por qual asserção?**
Um teste pode passar com código errado quando o caminho relevante não é
executado, a entrada não distingue certo de errado ou a asserção não observa
a consequência. Investigue essas possibilidades sem presumir má-fé.

Obtenha o esperado de requisito, contrato, regra documentada, comportamento
acordado ou exemplo calculado independentemente. Divergência entre essas
fontes exige esclarecer a regra; o teste existente não decide por si só.
Teste de caracterização pode registrar um legado deliberadamente: identifique
essa finalidade e não o apresente como prova de correção de negócio.

## Inspeção da proteção

| Verificação | Sinal de proteção insuficiente | Evidência útil |
| --- | --- | --- |
| Código exercitado | O teste implementa uma cópia da função ou mocka a unidade revisada | Executar a função, rota ou componente de produção apropriado |
| Resultado esperado | Usa o mesmo helper/algoritmo do código para obter o esperado | Valor ou relação derivados independentemente da regra |
| Asserções | Só `toBeTruthy`, `toBeDefined`, status 200 ou ausência de exceção para uma regra que exige mais | Resultado de negócio, campos relevantes e efeitos permitidos/proibidos |
| Mocks | Pré-fabricam exatamente o resultado cuja correção é o objeto da revisão | Simular a fronteira externa e manter real a lógica avaliada |
| Entradas | Todos os valores são iguais ou evitam a condição alterada | Casos que distinguem os comportamentos plausíveis e exercitam limites relevantes |
| Caminho usado | Testa um helper que a rota/tela não chama | Rastrear o caminho real e testar a fronteira que pode falhar |
| Erros e efeitos | Verifica a exceção, mas permite gravação/cobrança indevida antes dela | Verificar tanto o erro quanto o estado e a ausência dos efeitos proibidos |
| Execução | Sem `await`, teste ignorado, filtro vazio ou arquivo fora da configuração | Confirmar seleção, execução e conclusão das asserções |
| Isolamento | Estado global, relógio ou ordem de execução altera o resultado | Estado reiniciado e tempo/dados controlados quando influem na regra |

Esses sinais pedem análise, não reprovação automática. Um smoke test pode
legitimamente verificar apenas status 200; ele só não demonstra o cálculo ou
a autorização. Snapshot de interface pode proteger apresentação; comparar
um snapshot de código-fonte não prova comportamento. Verificar chamadas é
adequado quando a chamada, seus argumentos ou sua ausência são o contrato.

Mocks de HTTP externo, relógio e mensageria são úteis. Mockar um repositório
é válido para regras de um caso de uso, mas não prova semântica de uma query,
índice único, transação ou concorrência no banco. Testar um cliente HTTP com
resposta simulada prova seu mapeamento, não que o servidor aceita o contrato.
Prefira uma integração focada quando o risco estiver justamente nessa fronteira;
não imponha E2E a toda mudança.

## Escolher cenários pelo risco alterado

Selecione os casos que discriminam a mudança; a lista não é uma exigência
universal de adicionar testes em todos os PRs.

- **Permissões e escopo:** usuário autorizado, usuário sem permissão, recurso
  de outra unidade/empresa quando aplicável. Além do erro, nenhum efeito
  indevido. Ocultar um botão não prova autorização na API.
- **Valores e cobranças:** esperado calculado independentemente, arredondamento
  e limites que a regra usa; retentativa sem duplicar o efeito quando houver
  idempotência; falha do provedor e reconciliação quando fizerem parte do fluxo.
- **Estoque e estados:** saldo/transição permitidos e proibidos, invariantes
  após a operação e disputa pelo mesmo recurso quando houver concorrência.
- **Consultas e paginação:** registros dentro e fora do filtro, mais dados que
  uma página, ordenação e total coerentes. Um array pronto do mock não testa
  o filtro Mongo nem a paginação do servidor.
- **Datas:** instantes imediatamente antes/depois do limite que a regra usa,
  fuso e relógio controlados quando relevantes.
- **Interface e assíncrono:** ação do usuário pelo componente real, efeito
  observado, estados de carregamento/erro e recuperação que a mudança afeta.
  Testar apenas a formatação não protege a integração da tela.
- **Publicação:** handler testado localmente não prova que a rota foi exposta.
  Confira a configuração de deploy (por exemplo, evento Serverless), método,
  caminho e autorização correspondentes, conforme a arquitetura do projeto.

Não reproduza a implementação inteira no teste. Confira os campos e efeitos
que compõem o contrato, sem amarrar o teste a detalhes internos irrelevantes.
Um único cenário bem escolhido pode detectar mais regressões que dezenas de
variações do mesmo caminho feliz. Quantidade e cobertura são sinais auxiliares.

## Contraprova: o teste falha quando deveria?

Use uma mudança errada, pequena e plausível para esclarecer uma dúvida
importante, sem adotar uma ferramenta de mutation testing ou uma meta de
mutation score por rotina. Exemplos: remover a checagem de permissão, ignorar
o filtro de unidade, trocar uma comparação no limite, remover uma gravação
necessária ou permitir o segundo efeito de uma retentativa.

1. Rode os testes selecionados na versão correta e confirme o comportamento
   esperado. Sem uma execução válida de referência, não interprete a mutação.
2. Prepare uma cópia ou worktree descartável e isolada, sem modificar arquivos
   do usuário ou de outras sessões. Preserve o SHA e as configurações da revisão;
   não copie credenciais de produção para esse ambiente.
3. Aplique uma única alteração comportamental pertinente e rode os mesmos
   testes, um processo por vez. Não altere simultaneamente os testes.
4. Confirme se a falha veio da asserção da regra e não de sintaxe, importação,
   configuração, timeout ou outro defeito no experimento.
5. Registre a mutação, teste/asserção e resultado. Retenha a árvore de trabalho
   original intacta; não use reset/checkout para apagar alterações alheias.

Se o teste continuar verde, confirme que a alteração mudou o comportamento
no cenário pretendido. Mutação equivalente ou fora do contrato não denuncia
teste fraco. Falhar com uma mutação demonstra sensibilidade a ela, não prova
correção completa. Se isolamento ou recursos não permitirem executar, relate
a contraprova como hipótese baseada na inspeção, sem afirmar reprodução.

Em correções de bug, prefira o teste de regressão na implementação defeituosa
e depois na corrigida, quando viável. O teste deve falhar pelo bug e passar
pela correção. Compare o mesmo comportamento e explique diferenças de ambiente.

## Exemplo de expectativa independente

Para uma regra ilustrativa de desconto de 10%, cujo contrato usa centavos:

```ts
// Fraco: se o helper estiver errado, implementação e esperado erram juntos.
const expected = calculateDiscount(10000, 10);
expect(checkoutTotal(10000, 10)).toBe(10000 - expected);

// Protege a regra: R$ 100,00 menos 10% deve resultar em R$ 90,00.
expect(checkoutTotal(10000, 10)).toBe(9000);
```

Esse caso detecta ignorar o desconto, mas não demonstra arredondamento,
validação ou persistência. Acrescente casos somente se essas responsabilidades
forem afetadas. Usar um helper para montar a fixture não é o mesmo que usá-lo
para determinar o resultado cuja correção está em julgamento.

## Ao escrever testes sob autorização

- Expresse primeiro cenário, regra, resultado e efeitos proibidos. Adicione o
  menor teste que distingue certo de errado usando os padrões do projeto.
- Importe a unidade real. Simule dependências nas fronteiras adequadas e
  mantenha dados suficientemente realistas para alcançar o caminho afetado.
- Para testes assíncronos, aguarde o resultado e as rejeições; evite sleeps
  arbitrários. Controle o relógio somente onde ele participa do contrato.
- Se um teste falhar, verifique a fonte da regra antes de alterar o esperado.
  Não remova a asserção, aceite qualquer resultado, atualize snapshots
  indiscriminadamente ou use `skip` para encobrir um defeito.
- Não crie testes cosméticos para mudanças triviais nem testes que só repetem
  a implementação. Reforce os testes relevantes; não reescreva toda a suíte.

## Relatar sem exagerar a evidência

Use termos precisos: **proteção demonstrada para o cenário**, **proteção parcial**,
**lacuna comprovada por contraprova**, **lacuna identificada por inspeção** ou
**não verificado**. Não chame uma suíte inteira de confiável por um experimento.

Exemplo de achado: "O teste verifica apenas que `charge` foi chamado; não
confere a chave de idempotência nem a repetição. Por inspeção, não protege
contra cobrança duplicada na retentativa. Não executei contraprova. Adicionar
um cenário de repetição que confira um único efeito financeiro."

A lacuna não prova que a cobrança duplica hoje. Relate separadamente um bug
funcional somente se a análise ou reprodução do código sustentar essa conclusão.
Fundamente a severidade no risco concreto e diferencie esse risco do grau de
certeza da evidência. Sugestões de estilo ou falta de teste trivial não bloqueiam.
