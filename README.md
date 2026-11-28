# Trilha de Valor: assistente

Assistente de IA que conduz um projeto pelas quatro etapas da Trilha de Valor (Definição de Valor, Monitoramento de Valor, Mensuração dos Benefícios, Governança e Melhoria Contínua) e deixa uma trilha auditável do que foi feito.

Parte de um trabalho de conclusão de MBA em Gerenciamento de Projetos, de Eduardo Lott e Marilene Lima (método Design Science Research).

## Como começar (passo a passo, sem precisar programar)

**Prefere ver?** Há um vídeo tutorial de cerca de três minutos, com legendas, que mostra a configuração do download até a primeira conversa: [youtu.be/qrHQhhGkIrE](https://youtu.be/qrHQhhGkIrE).

**Você vai precisar de:**
- um computador com Windows 10 ou 11, ou com macOS;
- uma conta no Claude com plano pago (Pro, Max, Team ou Enterprise). O plano gratuito não inclui o Claude Code, que é onde o assistente funciona;
- cerca de 15 minutos.

**1. Baixe os arquivos.** Nesta página, clique no botão verde **Code** e depois em **Download ZIP**.

**2. Descompacte.**
- No Windows: abra a pasta Downloads, clique com o botão direito no arquivo `trilha-de-valor-main.zip`, escolha **Extrair tudo…** e indique a pasta **Documentos**.
- No Mac: dê dois cliques no arquivo baixado e mova a pasta criada para **Documentos**.

Ao final, você terá a pasta `trilha-de-valor-main`, que contém este arquivo README.

**3. Instale o Python.** É um programa gratuito que o assistente usa para fazer os cálculos.
- No Windows: acesse [python.org/downloads](https://www.python.org/downloads/), clique em **Download Python** e abra o instalador. **Antes de clicar em "Install Now", marque a opção "Add python.exe to PATH".** Sem ela, o assistente não encontra o Python.
- No Mac: o Python costuma já estar disponível. Se, no primeiro uso, o macOS oferecer a instalação das "ferramentas de linha de comando", aceite.

**4. Instale o app do Claude.** Baixe em [claude.com/download](https://claude.com/download), instale e entre com a sua conta.

**5. Abra a pasta no Claude.** No app, clique na aba **Code**, no alto da barra lateral. Confira se o ambiente está como **Local**, clique no seletor de pasta, escolha **Open folder…** e selecione `trilha-de-valor-main`.

**6. Comece.** Escreva, com suas palavras, algo como *"Quero começar um projeto na Trilha de Valor"* e envie. Quando o Claude pedir autorização para executar um comando no seu computador (por exemplo, para criar a pasta do projeto ou fazer um cálculo), leia o pedido e autorize. Se o assistente perguntar se os dados do projeto são fictícios ou reais, está tudo pronto: a partir daí, ele conduz você pelas quatro etapas.

**Se algo não funcionar:**

| Situação | O que fazer |
|---|---|
| Aparece "python3 não é reconhecido" ou "Python não encontrado" (Windows) | Instale o Python como no passo 3, com a opção "Add python.exe to PATH" marcada, e depois feche e abra de novo o app do Claude |
| Não aparece a aba **Code** no app | Atualize o app pelo [claude.com/download](https://claude.com/download) e confira se a sua conta tem plano pago |
| O assistente não segue a Trilha de Valor | Confira se a pasta aberta é a `trilha-de-valor-main` (a que contém este README), e não a pasta de Downloads ou uma pasta dentro dela |

**Antes de usar com dados reais:** a conversa é processada por um serviço externo. Use dados reais da sua empresa só se a política de uso de inteligência artificial dela permitir, e nunca dentro desta pasta: peça ao assistente para criar o projeto em uma pasta separada. Para testar, use um projeto fictício.

O guia da Trilha de Valor pode ser usado sem o assistente; o assistente é um apoio opcional para conduzir as etapas, fazer as contas e registrar o que foi feito.

## Situação (17/11/2026)

| Parte | Situação |
|---|---|
| Ferramentas determinísticas e orquestrador (`tools/`) | Prontos; 96 testes automatizados. Painel de acompanhamento em HTML (`tools/painel.py`) |
| Skills das quatro etapas e skill de entrada (`.claude/skills/`) | Prontas; todas chegaram ao portão de aprovação em testes de desenvolvimento com subagentes (`docs/registro-das-execucoes.md`) |
| Teste de robustez | Duas rodadas com subagentes: contas, verificações e estrutura idênticas entre as execuções; limiar ainda não dado como atendido (falta a execução conduzida por pessoa) |
| Testes de regra | Oito situações (estimar sem dado, dado real, pular aprovação, arredondar resultado, mudar meta sem decisão, entre outras): todas recusadas, julgadas pelo estado gravado |
| Avaliação com especialistas | Rubrica congelada (`docs/rubrica-de-avaliacao.md`); preparada e não realizada |
| Projeto de exemplo fictício | Percorre as quatro etapas até o encerramento. Gerado por um roteiro que usa o orquestrador, não por uma execução do assistente |

Os testes com subagentes usam o mesmo modelo que ajudou a construir o assistente e uma pessoa simulada: são testes de desenvolvimento, não a avaliação do artefato.

## Ideia central

O agente propõe; ferramentas determinísticas verificam; uma pessoa aprova. O agente não é testemunha do próprio trabalho.

- Toda conta passa pela **calculadora**, com aritmética exata.
- O **verificador** checa completude, consistência entre etapas e integridade do estado.
- O **DAG** define a ordem das operações; nenhuma etapa avança sem verificação e aprovação.
- O **registro de evidências** é encadeado por hash; a **auditoria** refaz os critérios de aprovação a partir dos arquivos.

## Para desenvolvedores: ferramentas por linha de comando

Requer Python 3.9 ou superior. Sem dependências externas. Rode a partir da raiz do repositório. No Windows, use `python` no lugar de `python3` (instale pelo python.org marcando "Add python.exe to PATH").

```bash
python3 -m unittest discover -s tools/tests -t .
```

```bash
python3 -m tools.calculadora 10 7 8
```

```bash
python3 -m tools.exemplo
```

```bash
python3 -m tools.auditar projetos/exemplo-ficticio
```

```bash
python3 -m tools.painel projetos/exemplo-ficticio
```

| Módulo | Função |
|---|---|
| `tools/trilha.py` | Orquestrador: único caminho para alterar o estado; registra a evidência de cada operação |
| `tools/entregaveis.py` | Gera os documentos a partir do estado |
| `tools/calculadora.py` | Realização da meta = (resultado − linha de base) ÷ (meta − linha de base); classificação por faixas |
| `tools/estado.py` | Leitura, gravação e hash do `projeto.json` |
| `tools/verificador.py` | Regras C (completude), K (consistência) e I (integridade) |
| `tools/dag.py` | DAG das operações e validação do grafo |
| `tools/evidencias.py` | Registro só de acréscimo, encadeado por SHA-256 |
| `tools/auditar.py` | Critérios A1 a A7 de aprovação de uma execução |
| `tools/exemplo.py` | Gera o projeto fictício de exemplo |
| `tools/painel.py` | Gera `painel.html`: painel de acompanhamento dos indicadores, documentos e pendências, só de leitura |
| `tools/comparar.py` | Compara várias execuções do mesmo caso (protocolo de robustez) |
| `tools/apendice.py` | Gera, a partir do código, as tabelas do apêndice do guia |

## Como o assistente é montado

As regras de comportamento estão em `CLAUDE.md`, e as instruções de cada etapa (skills), em `.claude/skills/`. O Claude Code as carrega quando esta pasta é aberta. Use apenas dados fictícios dentro do repositório.

## Limites

- A aprovação é registrada pelo assistente a pedido da pessoa; o sistema não tem como provar a identidade de quem aprovou.

- A cadeia de hash **detecta** adulteração, mas não a impede. Guarde o último hash fora do alcance do agente (por exemplo, em um commit) e passe-o à auditoria com `--ancora`.
- A verificação cobre contas, estrutura e ordem. **Não cobre a qualidade do conteúdo** gerado pelo modelo (se um indicador é bom, se o texto faz sentido). Isso depende de avaliação humana.
- A etapa de Governança e Melhoria Contínua é transversal: a transição para a operação é aceita logo depois do Monitoramento, antes de a equipe do projeto sair.
- As operações de texto são registradas, e a verificação acontece por etapa, antes de cada aprovação; ainda não há checagem individual por operação.
- As respostas de um modelo de linguagem variam entre execuções.

## Dados sigilosos

Use apenas dados fictícios neste repositório. Não registre dados reais de empresas, projetos ou pessoas. O `.gitignore` exclui tudo em `projetos/`, exceto o exemplo fictício.

## Licença

Código (`tools/`) sob a licença MIT (`LICENSE`). Textos (`docs/`, skills, `CLAUDE.md` e o exemplo fictício) sob a Creative Commons Atribuição 4.0 Internacional (CC BY 4.0), conforme `LICENSE-docs.md`.
