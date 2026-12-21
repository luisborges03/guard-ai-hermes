# guard-ai-hermes: DIO Agent especializado em análise de vulnerabilidades

Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para conduzir uma análise de segurança como um profissional faria: entender o contexto, avaliar o risco e só então orientar a correção. Nenhum modelo foi treinado: o agente aprende pelo que está escrito nos arquivos (uma skill, um arquivo de conhecimento e uma persona), rodando no harness **Hermes**.

## A especialização e por quê

O agente original responde direto. Em segurança isso é arriscado: sem saber onde o sistema roda, quem o acessa e o que ele protege, não dá para dizer se uma falha é grave.

Num teste inicial, sem a skill, o pedido "tenho um servidor Ubuntu exposto na internet, não sei por onde começar" fez o agente listar seis comandos com `sudo` antes de perguntar qualquer coisa. A especialização muda esse comportamento: o agente pergunta o contexto primeiro (uma pergunta por vez), não sugere comandos antes de entender o cenário, avalia impacto, probabilidade e severidade e só depois orienta a correção, sempre em ambiente de laboratório.

## Arquivos criados ou alterados

Todos os caminhos abaixo ficam dentro da pasta `dio-agent-main/`.

| Arquivo | O que é |
| --- | --- |
| `skills/vulnerability-analysis/SKILL.md` | Roteiro que o agente segue na análise (criado) |
| `skills/vulnerability-analysis/README.md` | Explica a skill para pessoas (criado) |
| `agent/knowledge/security-basics.md` | Vulnerabilidade, ameaça, risco, tríade CIA, severidade e boas práticas (criado) |
| `agent/persona.md` | Trecho com a postura de analista de segurança (alterado) |
| `AGENTS.md` | Linha da skill na tabela e o novo arquivo na base de conhecimento (alterado) |
| `agent/app.py` | Login de laboratório usado no teste (criado) |

Sobre o `agent/app.py`: ele nasceu com uma consulta SQL montada por concatenação, vulnerável a SQL Injection. O arquivo que está no repositório já é a **versão corrigida pelo próprio agente**, com consulta parametrizada.

## Como rodar

1. Instale o [Hermes](https://hermes-agent.nousresearch.com/docs).
2. Clone o repositório:
   ```
   git clone https://github.com/luisborges03/guard-ai-hermes.git
   ```
3. Entre na pasta do projeto, a que contém o `AGENTS.md`:
   ```
   cd guard-ai-hermes/dio-agent-main
   ```
4. Abra o agente **nessa pasta** (aberto em outro lugar, ele não encontra os arquivos):
   ```
   hermes
   ```
5. Experimente:
   ```
   quero analisar uma vulnerabilidade. tenho servidor ubuntu exposto na internet. nao sei por onde começar
   ```

## Melhoria escolhida

Testei a skill em **dois cenários diferentes**, como o desafio sugere:

- **Código:** o login em `agent/app.py`, vulnerável a SQL Injection.
- **Infraestrutura:** um servidor Ubuntu de laboratório com SSH acessível pela internet.

Além disso, a skill define um formato fixo de avaliação de risco (impacto, probabilidade e severidade), usando os mesmos termos do `security-basics.md`, para permitir comparar casos diferentes.

## Evidências

**Teste 1: análise do `app.py` (agente sem a skill)**
O agente identificou a injeção de SQL (CWE-89), citou a técnica T1190 do MITRE ATT&CK, corrigiu com consulta parametrizada, fechou a conexão com `try/finally` e testou com credencial válida, senha errada e uma entrada no formato de injeção. Admitiu que a severidade final dependia do contexto, mas **não perguntou nada**: foi direto para a alteração do arquivo.

**Teste 2: servidor Ubuntu, sem a skill**
Diante do pedido vago, listou seis comandos com `sudo` e só no fim perguntou se havia acesso ao servidor.

**Teste 3: o mesmo pedido, com a skill**
O agente leu o `SKILL.md`, não sugeriu nenhum comando e conduziu a conversa com uma pergunta por vez: o que o servidor hospeda, como o SSH autentica e que dados ou serviços o servidor protege. Também explicou que SSH exposto não é, por si só, uma vulnerabilidade, e que o risco depende da configuração.

**Teste 4: registro da skill**
Ao perguntar quais skills possuía, o agente passou a listar a análise de vulnerabilidades junto com as seis skills originais do projeto.

> Os prints desses testes serão adicionados ao repositório.

## Limitações e próximos passos

- Em alguns momentos a conversa chegou a recomendações (como restringir o SSH) antes de confirmar que o servidor era de laboratório. A regra de verificar a autorização como primeira pergunta pode ser reforçada.
- Evoluções possíveis: uma skill de testes de segurança, uma trilha de estudos em cibersegurança e a revisão de segurança dentro do fluxo de desenvolvimento (DevSecOps).

## Aviso

Todos os testes usaram código e servidores próprios, de laboratório.
