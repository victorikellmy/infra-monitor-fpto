# Infra Monitor: painel de monitoramento da infraestrutura com agentes de IA

> **Repositório vitrine.** O código-fonte é privado e pertence à Fundação Pró-Tocantins. Aqui ficam a visão geral, a arquitetura e as decisões técnicas. Nenhum endereço ou credencial da rede aparece aqui.

Painel em tempo real da infraestrutura da Fundação. Mostra servidores Linux e Windows, containers Docker, discos, backups, atualizações pendentes, Active Directory e DNS, internet e alertas, tudo numa tela só, com atualização ao vivo. Tem também **agentes de IA (Claude via Spring AI)** que ajudam a investigar problemas, usando ferramentas controladas e com aprovação humana para qualquer ação.

**Meu papel:** projetei e desenvolvi o back-end, o front-end, os coletores, os agentes e o empacotamento.

---

## ✨ Funcionalidades

| Módulo | O que faz |
|---|---|
| **Servidores** | CPU, RAM, rede, load e disponibilidade de cada servidor |
| **Containers** | Status dos containers Docker, saúde e reinícios |
| **Armazenamento** | Volumes, ocupação de discos e topologia |
| **Backups** | Verificação diária dos backups, com alerta quando algum falha |
| **Atualizações** | Pacotes e atualizações pendentes |
| **Diretório** | Saúde do Active Directory e do DNS dos domínios |
| **Rede e firewall** | Testes de internet e de serviços, e visão das regras de firewall |
| **Alertas** | Alertas em tempo real por WebSocket e notificação por e-mail |
| **Acionadores** | Ações operacionais pré-definidas, com confirmação |
| **Agentes de IA** | Ajudam a diagnosticar e a conferir, usando os próprios serviços do monitor como ferramentas |

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    subgraph Servidores
      L[Linux] 
      W[Windows]
      D[Docker]
    end
    COL[Coletores<br/>SSH e PowerShell] --> L & W & D
    SCH[Agendador] --> COL
    COL --> SVC[Serviço de monitoramento]
    SVC --> DB[(PostgreSQL)]
    SVC --> AL[Alertas]
    AL -->|STOMP / WebSocket| UI[React 19 + Tailwind]
    AL --> MAIL[E-mail]
    AG[Agentes de IA<br/>Spring AI + Claude] -->|ferramentas @Tool| SVC
    UI --> AG
```

- **Coletores plugáveis:** SSH (JSch) para Linux, PowerShell para Windows, teste de rede e um modo simulado para desenvolvimento
- **Tempo real:** os alertas e métricas chegam ao navegador por STOMP sobre WebSocket
- **Jar único:** o front-end React é embutido no jar do Spring Boot e servido no mesmo host da API
- **Docker multi-stage** (Node → JDK → JRE), com usuário sem privilégio, healthcheck no Actuator e banco sem porta publicada
- Política de retenção para manter o histórico de métricas sob controle

---

## 🤖 Agentes de IA com guardrails

- Feito com **Spring AI** e o starter oficial da Anthropic. Os próprios serviços do monitor são as ferramentas (`@Tool`) do agente, com injeção, transação e testes
- **Aprovação humana na camada da aplicação:** antes de executar uma ação, o sistema guarda quem aprovou e executa exatamente o que foi aprovado
- Guardrails em camadas, onde a camada de baixo vale mesmo se a de cima falhar: permissões do sistema operacional, lista fechada de ferramentas e confirmação
- Uma aba "Agentes" para pedir ajuda e conferir o que cada agente fez
- Documento de arquitetura com prompts de sistema, riscos conhecidos e fases de implantação

---

## 🔐 Segurança

- O usuário de monitoramento nos servidores é dedicado e acessa por chave SSH
- Segredos apenas em `.env` com permissão restrita
- Spring Security no painel
- Banco de dados sem porta exposta

---

## 🧪 Qualidade

- 17 arquivos de testes automatizados

---

## 🛠️ Stack

`Java 25` `Spring Boot 4` `Spring AI` `Claude (Anthropic)` `WebSocket/STOMP` `JPA` `PostgreSQL` `JSch` `React 19` `TypeScript` `Vite` `Tailwind 4` `Docker`

---

Quer ver o sistema funcionando? Faço uma demonstração ao vivo mediante solicitação. Contato no [meu perfil](https://github.com/victorikellmy).
