# 🛡️ DIO Desafio AWS Safe

## Investigação de incidentes com Amazon GuardDuty

Projeto desenvolvido como parte do **Bootcamp AWS Cybersecurity da DIO**, com o objetivo de criar um prompt estruturado para auxiliar na investigação de alertas de segurança gerados pelo Amazon GuardDuty.

### 🎯 Objetivo

Orientar uma inteligência artificial na análise de um achado de segurança relacionado a tentativas de força bruta contra uma instância Amazon EC2 por meio do protocolo SSH.

O prompt busca organizar a investigação, levantar hipóteses, identificar evidências e avaliar medidas de contenção antes da tomada de decisão.

### 🔎 Cenário analisado

- **Serviço:** Amazon GuardDuty
- **Recurso:** Instância Amazon EC2 em sub-rede pública
- **Achado:** `UnauthorizedAccess:EC2/SSHBruteForce`
- **Severidade:** 8.0 (Alta)
- **Ambiente:** API de homologação de um e-commerce

### 📋 Estrutura da investigação

A resposta da IA deverá apresentar:

1. Explicação do achado em linguagem simples.
2. Hipóteses possíveis, organizadas por probabilidade.
3. Evidências que confirmem ou descartem cada hipótese.
4. Sugestões de contenção, considerando impactos e reversibilidade.
5. Informações adicionais necessárias para concluir a investigação.

### 🧰 Fontes de evidência consideradas

- **Logs do Linux:** investigação das tentativas de autenticação SSH.
- **VPC Flow Logs:** análise do tráfego de rede.
- **AWS CloudTrail:** investigação de ações realizadas na infraestrutura AWS.
- **MFA:** verificação de autenticação multifator na camada de acesso.

### 💡 Aprendizados

O exercício reforça a importância de investigar evidências antes de tomar decisões de contenção, diferenciar eventos de rede de autenticações bem-sucedidas e considerar o impacto operacional das ações de segurança.

## Prompt de investigação
```
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 em uma sub-rede pública, que hospeda a API de homologação de um e-commerce
- Severidade: 8.0, alta
- Quando: entre 02h10 e 03h40 de uma terça-feira, horário de Brasília
- O que o GuardDuty descreve: houve várias tentativas de login por SSH na porta 22, de um único IP externo, durante cerca de 90 minutos.

Quem vai ler sua resposta: a pessoa da equipe de infraestrutura, que conhece Linux e tem conhecimentos de análise de segurança na AWS.

O que eu preciso ao final: decidir se restrinjo temporariamente o acesso à instância, se bloqueio o IP externo na tentativa de acesso ou se continuo investigando antes de agir.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda a API de homologação. Se ela sair do ar, o time de QA para, mas nenhum cliente é afetado.
- Quem acessa é o time de desenvolvimento, por SSH, a partir do escritório e da VPN da empresa.
- O security group libera a porta 22 para qualquer origem, herdado de quando o ambiente foi criado. CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC. A instância usa par de chaves, sem autenticação por senha.
- Ainda não verifiquei se alguma tentativa de login teve sucesso, nem se o endereço de origem aparece em outros achados, nem se o acesso está via VPN da empresa.

Ao investigar as evidências, considere as fontes adequadas para cada tipo de informação:

- Logs do sistema operacional Linux: verificar tentativas de autenticação SSH e identificar se houve login bem-sucedido.
- VPC Flow Logs: analisar os registros de tráfego de rede e verificar o resultado das conexões, como ACCEPT ou REJECT, sem considerar isso como prova de autenticação SSH bem-sucedida.
- CloudTrail: verificar ações realizadas na infraestrutura AWS, como alterações de configuração ou permissões. Não considerar o CloudTrail como fonte direta de autenticações SSH realizadas dentro da instância.
- MFA: verificar se existe autenticação multifator na camada de acesso, como VPN ou bastion host, sem presumir que ela esteja configurada diretamente no SSH. Caso não exista MFA nessa camada, informe essa ausência como uma lacuna de segurança, sem presumir que houve comprometimento.
- Diferencie evidências confirmadas, hipóteses e informações ainda não verificadas. Não apresente uma hipótese como conclusão.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, ID de recurso, endereço IP, número de conta, horário ou configuração ou regra de security group, senhas de acesso, nome de usuário.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
```
---

**Desafio desenvolvido durante o Bootcamp AWS Cybersecurity — DIO.**
