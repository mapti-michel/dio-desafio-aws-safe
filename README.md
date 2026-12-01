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

---

**Desafio desenvolvido durante o Bootcamp AWS Cybersecurity — DIO.**
