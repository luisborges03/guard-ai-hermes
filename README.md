# Guard-AI-Hermes
# DIO Agent: especialização em análise de vulnerabilidades

Evolução do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para conduzir uma análise de segurança como um profissional faria: entender o contexto, avaliar o risco e só então orientar a correção. Nenhum modelo foi treinado: o agente aprende pelo que está escrito nos arquivos.

## A especialização e por quê

O agente original responde direto. Em segurança isso é arriscado: sem saber onde o sistema roda, quem o acessa e o que ele protege, não dá para dizer se uma falha é grave. A skill ensina o agente a perguntar o contexto primeiro (uma pergunta por vez), avaliar impacto, probabilidade e severidade, e só depois orientar a correção, sempre em ambiente de laboratório.

## Arquivos criados ou alterados

| Arquivo | O que é |
| --- | --- |
| `skills/vulnerability-analysis/SKILL.md` | Roteiro que o agente segue (criado) |
| `skills/vulnerability-analysis/README.md` | Explica a skill para pessoas (criado) |
| `agent/knowledge/security-basics.md` | Vulnerabilidade, ameaça, risco, tríade CIA e boas práticas (criado) |
| `agent/persona.md` | Trecho com a postura de analista de segurança (alterado) |
| `AGENTS.md` | Linha na tabela de skills e o novo arquivo de conhecimento (alterado) |
| `agent/app.py` | Login de laboratório usado nos testes (criado) |

## Como rodar

1. Instale o [Hermes](https://hermes-agent.nousresearch.com/docs).
2. Clone este repositório: `git clone https://github.com/SEU_USUARIO/dio-agent-seguranca.git`
3. Abra um terminal **na pasta do projeto** (onde está o `AGENTS.md`) e rode `hermes`.
4. Experimente: "quero analisar uma vulnerabilidade. tenho um servidor Ubuntu de laboratório exposto na internet. não sei por onde começar".

## Melhoria escolhida

Testei a skill com dois cenários diferentes: código (login vulnerável a SQL Injection) e infraestrutura (servidor Ubuntu de laboratório com SSH exposto). (Escreva aqui o que você observou em cada um.)

## Evidências

(Prints: análise do app.py, agente sem a skill vs. com a skill, perguntas de contexto, lista de skills.)

## Aviso

Todos os testes usaram código e servidores próprios, de laboratório.
