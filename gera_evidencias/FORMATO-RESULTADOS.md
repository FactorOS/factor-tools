# Formato do `resultados.json` (versão `resultados-verificacao@1`)

O `resultados.json` é o único dado de entrada do script `gera_evidencias.py`. Ele fica na subpasta da rodada, `.factor/iniciativas/<iniciativa>/evidencias/<rodada>/`, ao lado dos arquivos de evidência. O `README.md` e o `evidencias.html` saem dele; nenhum número é escrito duas vezes.

> **Atenção:** o nome do Repositório em `versao_testada` vai no campo **`repositorio`**, não em `nome`. O script recusa `nome`.

Regras gerais:

- Arquivo em UTF-8, um objeto JSON só.
- Todo caminho de arquivo é **relativo à subpasta da rodada** (por exemplo `prints/CT1.png`), sem `..`, sem barra no começo e com `/` como separador.
- A ordem das listas é a ordem do relatório. Escreva os casos na ordem dos códigos (CT1, CT2...).
- Campo marcado "opcional" pode faltar ou vir `null`. Os demais são obrigatórios.
- Os nomes seguem `ONTOLOGIA.md` onde há correspondência (indicada em cada campo).

## Topo

- `formato` (texto): sempre `resultados-verificacao@1`.
- `iniciativa` (objeto):
  - `id` (texto): id da iniciativa (`iniciativa_id` dos objetos);
  - `nome` (texto): nome da iniciativa, como aparece no título do relatório.
- `rodada` (objeto), da Rodada de verificação:
  - `codigo` (texto): `rodada-1` ou `reteste-<n>`, igual ao nome da subpasta (`rodada_verificacao.codigo`);
  - `numero` (inteiro, 1 ou mais): `rodada_verificacao.numero`;
  - `tipo` (texto): `primeira` ou `reteste` (`rodada_verificacao.tipo`);
  - `rodada_verificacao_id` (texto, opcional): id da Rodada no OS.
- `versao_testada` (lista, ao menos um item): um item por Repositório que subiu no ambiente:
  - `repositorio` (texto): nome do Repositório (`repositorio.nome`, Fase 1);
  - `branch` (texto): branch da iniciativa testada;
  - `commit` (texto): hash do commit testado, de 7 a 40 caracteres hexadecimais;
  - `pr` (inteiro, opcional): número do PR final (Fase 4) desse Repositório;
  - `build_pacote_id` (texto, opcional): id do Build ou Pacote (Fase 4) testado.
- `data` (texto): data e hora da rodada, ISO 8601 (por exemplo `2026-12-10T14:30:00-03:00`). É a data que aparece no relatório; o script não usa o relógio.
- `criterio_aprovacao` (texto): o `criterio_aprovacao` do Plano de Testes, literal.
- `historias` (lista, pode ser vazia): uma por história com tela, dona do GIF da jornada:
  - `codigo` (texto): código da história (Item de Backlog, Fase 2);
  - `titulo` (texto): título da história;
  - `gif` (texto, opcional): caminho do GIF da jornada; ausente quando a história não tem GIF.
- `casos` (lista, ao menos um item): ver abaixo.
- `defeitos` (lista, pode ser vazia): ver abaixo.
- `aceite_pm` (objeto, opcional): ver abaixo. Fica ausente até o PM decidir.

## Cada item de `casos`

Um item por Caso de Teste executado na rodada. Se o caso foi executado mais de uma vez na rodada (bloqueado e depois retomado), entra só a última execução; a bloqueada continua registrada no OS.

- `codigo` (texto, `CT<n>`): `caso_teste.codigo`.
- `tipo` (texto): `aceite`, `nao_funcional` ou `regressao` (`caso_teste.tipo`).
- `requisito` (objeto):
  - `codigo` (texto, `CA<n>`, `RNF<n>` ou `CP<n>`): `caso_teste.requisito_id`;
  - `texto` (texto): o requisito em uma frase curta, como está no Critério, no Requisito não funcional ou no comportamento a preservar.
- `historia` (texto, opcional): código da história (deve existir em `historias`) quando o caso tem tela.
- `passos` (lista de texto, ao menos um): os passos feitos, resumidos, um por item (`caso_teste.passos`).
- `resultado_esperado` (texto): `caso_teste.resultado_esperado`.
- `observado` (texto): o que a execução mostrou, em uma ou duas frases.
- `resultado` (texto): `aprovado`, `reprovado` ou `bloqueado` (`execucao_verificacao.resultado`).
- `motivo_bloqueio` (texto): obrigatório só quando `bloqueado` (`execucao_verificacao.motivo_bloqueio`).
- `evidencias` (lista): os arquivos desta execução, como em `execucao_verificacao.evidencias`. Obrigatória com ao menos um item quando `aprovado` ou `reprovado`; pode ser vazia quando `bloqueado`. Cada item:
  - `tipo` (texto): `print` (PNG ou JPG, até 300 KB), `gif` (GIF, até 3 MB) ou `texto` (TXT, LOG, JSON ou MD: chamada, resposta e saída);
  - `caminho` (texto): caminho relativo do arquivo;
  - `descricao` (texto): o que o arquivo mostra, em uma frase.

  O caso com tela pode citar também o GIF da história dele. O relatório mostra cada GIF de história uma vez só, na seção "Jornadas por história"; no bloco do caso fica o aviso.
- `execucao_verificacao_id` (texto, opcional): id da Execução de Teste no OS.

## Cada item de `defeitos`

Um item por Defeito ligado a uma Execução desta rodada, mais os Defeitos retestados nela. A etapa de execução grava a lista vazia; quem a completa, a partir dos Defeitos registrados, é a etapa de evidências.

- `codigo` (texto, `DF<n>`): `defeito.codigo`.
- `severidade` (texto): `baixa`, `media`, `alta` ou `critica` (`defeito.severidade`).
- `status` (texto): `aberto`, `em_correcao`, `corrigido`, `verificado` ou `encerrado` (`defeito.status`).
- `resumo` (texto): o problema em uma frase; na etapa de evidências, o `resultado_obtido` do Defeito, literal.
- `caso_teste_codigo` (texto, `CT<n>`): o caso de origem; deve existir em `casos` (`defeito.caso_teste_codigo`).
- `casos_ligados` (lista de texto `CT<n>`, opcional, desde o script 1.2.0): os outros casos reprovados pelo mesmo problema, que viraram um Defeito só. Cada código deve existir em `casos` e não repete o `caso_teste_codigo`. Esses casos contam como casos com Defeito.

## `aceite_pm` (opcional)

Fica ausente na primeira passada da etapa de evidências. Na segunda (`atualizar_evidencias`, depois do aceite), o agente o preenche lendo a Validação e Aceite da rodada; nada é deduzido.

- `resultado` (texto): `aceito`, `aceito_com_ressalvas` ou `rejeitado` (`validacao_aceite.resultado`).
- `avaliador` (texto): nome e papel, como o PM informou (`validacao_aceite.avaliador`).
- `data` (texto): data da decisão, ISO 8601: o `respondido_em` da Resposta do PM apontada por `validacao_aceite.resposta_pm_id`.
- `observacoes` (texto, opcional): justificativa, das palavras do PM (`validacao_aceite.observacoes`).
- `ressalvas` (lista, opcional): só com `aceito_com_ressalvas`, e nesse caso com ao menos um item; cada item com `codigo` (`RS<n>`), `descricao` e `defeito_codigo` (opcional, `DF<n>`), como em `validacao_aceite.ressalvas`.

## O que o script confere

- Campos obrigatórios, valores permitidos e formato dos códigos.
- Códigos repetidos (caso, defeito, história, ressalva).
- Todo arquivo citado existe na subpasta; nenhum caminho sai dela.
- Print até 300 KB (307.200 bytes) e GIF até 3 MB (3.145.728 bytes); a extensão bate com o tipo.
- Todo GIF tem 3 quadros ou mais, e cada quadro fica 1 segundo ou mais na tela.
- Aprovado ou reprovado com ao menos uma evidência; bloqueado com motivo.
- Todo caso reprovado tem ao menos um Defeito (pelo `caso_teste_codigo` ou por `casos_ligados`), e todo Defeito aponta casos que existem.
- História citada por caso existe em `historias`.
- Ressalva só em `aceito_com_ressalvas`.

Todos os problemas saem de uma vez, em pt-BR, e o código de saída é 1. Erro de uso (pasta inexistente, sem `resultados.json`, JSON inválido) sai com código 2.

## Exemplo completo (neutro)

```json
{
  "formato": "resultados-verificacao@1",
  "iniciativa": {"id": "ini-0001", "nome": "Cadastro de contatos"},
  "rodada": {"codigo": "rodada-1", "numero": 1, "tipo": "primeira", "rodada_verificacao_id": "rod-0001"},
  "versao_testada": [
    {"repositorio": "aplicacao-web", "branch": "iniciativa/cadastro-de-contatos", "commit": "3f2a9c1d8e7b6a5f4e3d2c1b0a9f8e7d6c5b4a3f", "pr": 42, "build_pacote_id": "bld-0001"},
    {"repositorio": "servico-api", "branch": "iniciativa/cadastro-de-contatos", "commit": "a1b2c3d4e5f60718293a4b5c6d7e8f9012345678", "pr": 17}
  ],
  "data": "2026-12-10T14:30:00-03:00",
  "criterio_aprovacao": "Todos os casos aprovados e nenhum defeito aberto de severidade média ou maior.",
  "historias": [
    {"codigo": "H1", "titulo": "Cadastrar um contato", "gif": "gifs/H1.gif"}
  ],
  "casos": [
    {
      "codigo": "CT1",
      "tipo": "aceite",
      "requisito": {"codigo": "CA1", "texto": "Salvar um contato com nome e e-mail válidos mostra o contato na lista."},
      "historia": "H1",
      "passos": ["Abrir a lista de contatos", "Clicar em Novo contato", "Preencher nome e e-mail válidos", "Clicar em Salvar"],
      "resultado_esperado": "O contato aparece no topo da lista com o nome e o e-mail informados.",
      "observado": "O contato apareceu no topo da lista.",
      "resultado": "aprovado",
      "evidencias": [{"tipo": "print", "caminho": "prints/CT1.png", "descricao": "Lista com o contato novo no topo."}]
    },
    {
      "codigo": "CT2",
      "tipo": "nao_funcional",
      "requisito": {"codigo": "RNF1", "texto": "A listagem responde em até 500 ms com 1.000 contatos."},
      "passos": ["Carregar 1.000 contatos de teste", "Chamar a listagem 20 vezes e medir o tempo"],
      "resultado_esperado": "Tempo de resposta até 500 ms em todas as chamadas.",
      "observado": "Maior tempo medido: 310 ms.",
      "resultado": "aprovado",
      "evidencias": [{"tipo": "texto", "caminho": "textos/CT2.txt", "descricao": "Chamadas, respostas e tempos medidos."}]
    }
  ],
  "defeitos": [],
  "aceite_pm": {
    "resultado": "aceito",
    "avaliador": "Nome do PM, Product Manager",
    "data": "2026-12-11T10:00:00-03:00",
    "observacoes": "Critérios atendidos."
  }
}
```

O exemplo usado na prova do script, com oito casos (aprovados, um reprovado com defeito, um bloqueado, um sem tela), está em `ferramentas/exemplo/rodada-1/resultados.json`.
