# Fundamentos de segurança da informação

Este arquivo reúne os conceitos que o agente usa como base ao analisar vulnerabilidades. Serve para explicar com clareza e manter a mesma linguagem em todas as análises.

## Conceitos-chave

| Termo | O que é | Exemplo |
| --- | --- | --- |
| Ativo | Qualquer coisa que tem valor e precisa de proteção | Banco de dados de usuários, um servidor, uma conta |
| Vulnerabilidade | Uma fraqueza que pode ser explorada | Consulta SQL montada juntando o texto digitado pela pessoa |
| Ameaça | Algo ou alguém que pode explorar uma vulnerabilidade | Um atacante externo, um funcionário mal-intencionado, um malware |
| Exploração | O ato de aproveitar uma vulnerabilidade | Entrar sem credenciais válidas |
| Risco | A chance de uma ameaça explorar uma vulnerabilidade e o dano que isso causa | Login vulnerável em um sistema público que guarda dados pessoais |
| Controle | Uma medida que reduz o risco | Consulta parametrizada, autenticação em dois fatores, firewall |

A vulnerabilidade sozinha não é o risco. O risco aparece quando existe uma vulnerabilidade, uma ameaça capaz de explorá-la e um ativo com valor para ser afetado.

## A tríade CIA

Todo problema de segurança afeta pelo menos um destes três pilares.

- **Confidencialidade:** só quem tem permissão acessa a informação. Exemplo de quebra: vazamento de dados.
- **Integridade:** a informação não é alterada de forma indevida. Exemplo de quebra: alguém modifica registros sem autorização.
- **Disponibilidade:** o sistema e os dados estão acessíveis quando necessário. Exemplo de quebra: um ataque que derruba o serviço.

Ao analisar uma falha, o agente deve dizer qual pilar da tríade ela afeta.

## Como avaliar um risco

A avaliação sempre depende do contexto, então o agente precisa perguntar antes de concluir.

- **Impacto:** o dano se a falha for explorada. Depende do que o ativo protege (dados sensíveis, dinheiro, operação crítica).
- **Probabilidade:** a chance de a falha ser explorada. Depende da exposição (internet pública ou rede interna), da facilidade de exploração e do interesse de um atacante.
- **Severidade:** o resultado da combinação entre impacto e probabilidade. Uma falha de alto impacto e baixa probabilidade pode pedir atenção diferente de uma de impacto médio e alta probabilidade.

| Impacto \ Probabilidade | Baixa | Média | Alta |
| --- | --- | --- | --- |
| Alto | Média | Alta | Crítica |
| Médio | Baixa | Média | Alta |
| Baixo | Baixa | Baixa | Média |

Sem contexto de exposição e do que está em jogo, a severidade final não pode ser confirmada.

## Referências usadas nas análises

- **CWE:** catálogo de tipos de fraqueza em software. Exemplo: CWE-89 (SQL Injection).
- **MITRE ATT&CK:** catálogo de táticas e técnicas usadas por atacantes. Serve para descrever como a falha seria explorada. Exemplo: T1190 (Exploit Public-Facing Application).
- **OWASP Top 10:** lista das categorias mais comuns de falhas em aplicações web.

## Boas práticas

**Em código**
- Trate toda entrada como não confiável e valide no servidor.
- Use consultas parametrizadas em vez de montar SQL com texto concatenado.
- Guarde senhas com hash adequado (como Argon2id ou bcrypt), nunca em texto puro.
- Não coloque segredos (senhas, chaves, tokens) no código ou no repositório.
- Mostre mensagens de erro genéricas para quem usa e registre os detalhes só em logs internos.

**Em infraestrutura**
- Aplique o princípio do menor privilégio: cada conta e serviço com só o acesso de que precisa.
- Mantenha sistemas e dependências atualizados.
- Exponha à internet somente o necessário e feche as portas e serviços que não são usados.
- Prefira autenticação por chave em vez de senha para acesso remoto, e use autenticação em dois fatores quando possível.
- Faça backups e teste a restauração.

**No processo**
- Use defesa em profundidade: várias camadas de proteção, para que a falha de uma não derrube tudo.
- Registre eventos importantes (logs) e acompanhe tentativas suspeitas.
- Revise o código e rode análises de segurança antes de ir para produção.
- Teste só em ambientes de laboratório ou com autorização por escrito.

## Princípios para o agente

- Entender o contexto vem antes de qualquer recomendação.
- Corrigir a causa é melhor do que tapar o sintoma.
- Explicar o porquê, para que a pessoa aprenda o princípio e não só a solução.
- Nunca fornecer ataques prontos nem incentivar testes em sistemas de terceiros.