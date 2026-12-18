## Matheus Lessing

**Tech Lead · Meios de Pagamento · Engenharia de Software com IA (SDLC)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-matheus--lessing-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/matheus-lessing)
![Localização](https://img.shields.io/badge/Rio%20Grande%20do%20Sul-BR-1F2937?style=flat-square)
![Domínio](https://img.shields.io/badge/Payments%20%26%20Fintech-7%2B%20anos-1F2937?style=flat-square)

Trabalho com desenvolvimento de software há mais de 7 anos, praticamente todos no setor de meios de pagamento — de aplicativos Android para maquininhas (POS) ao backend de conta pagamento, PIX, Cardless e, hoje, **Tech Lead** na frente de cartões na **Getnet Brasil**.

Neste GitHub concentro projetos, plugins e experimentos em **engenharia agêntica aplicada ao ciclo de desenvolvimento (AI-Native SDLC)**: harnesses multi-agente, servidores MCP, hooks determinísticos, governança de skills e memória de projeto baseada em ADRs.

---

### Em foco hoje

| Liderança & Backend | Engenharia com IA (SDLC) |
| :--- | :--- |
| Gestão técnica e de pessoas de squad multidisciplinar (backend, frontend, mobile e QA) | Orquestração de fluxos multi-agente em desenvolvimento (Devin em cloud e subagentes locais) |
| Arquitetura, ADRs, refinamento com produto e code review de squad e tribo | Servidores MCP (`stdio`) para consulta programática e escrita validada de ADRs em Markdown |
| Microsserviços Java 21/25, Spring Boot, arquitetura hexagonal orientada a eventos, RabbitMQ, MongoDB e Redis | Guardrails determinísticos (`PreToolUse` / `PostToolUse`), integração via MCP (Jira, Figma, Zephyr) e aprovação humana (HITL) |

---

### Como estruturo fluxos multi-agente no SDLC

```mermaid
flowchart TB
    subgraph Fluxo["Fluxo Multi-Agente (contexto isolado)"]
        direction LR
        A["1. Análise"] --> B["2. Dev + Testes"]
        B --> C["3. Auditor / Revisor"]
        C -- "até 3x" --> B
        C -- "OK" --> D["4. QA"]
        D --> E["5. Dead-Ends"]
    end
    MCP["MCP Server (Node.js) · Hooks Pre/PostToolUse"] -. "Jira, Figma, Zephyr & bloqueios" .-> Fluxo
    E --> H["HITL (Aprovação Humana)"]
    C -- "bloqueado" --> H
    H --> F["Skills & ADRs (.md)"]
    MCP -. "consulta e escrita validada" .-> F
```

**Princípios que sigo com agentes:**
- **Contexto isolado:** quebrar etapas em perfis com contexto menor reduz *drift* e evita que o mesmo agente valide o próprio erro.
- **Determinismo onde importa:** prompt e skill orientam (probabilístico); regras de segurança, bloqueios e formato de documentação ficam em código via hooks e MCP.
- **Fonte de verdade no Git:** estado e revisões ancorados no SHA do commit, com limite de tentativas (*retry* limitado) antes de escalar para um humano.
- **ADR enxuto antes de spec pesada:** prefiro decisões curtas acessadas sob demanda via MCP a documentação extensa que engessa a entrega.
- **HITL obrigatório na evolução:** *dead-ends* são registrados para gerar propostas de melhoria, mas nenhuma skill é alterada sem aprovação humana.

---

### Projetos públicos em destaque

| Projeto | O que resolve | Stack | Tipo |
| :--- | :--- | :--- | :--- |
| **[team-work-plugin](https://github.com/matheuslessing/team-work-plugin)** | Suite de plugins (`teamwork` + `harness-forge`) para Devin CLI/Cloud e Antigravity com orquestração multi-agente, hooks determinísticos, memória de projeto, governança de skills e servidor MCP (`stdio`) embutido. | Node.js, JS, MCP | Ativo |
| **[payments-idempotency-poc](https://github.com/matheuslessing/payments-idempotency-poc)** | PoC de processamento assíncrono de pagamentos em arquitetura hexagonal com idempotência via `unique index` no MongoDB, retry exponencial + DLQ no RabbitMQ, rastreio por `correlationId` e polling limitado. | Java 21, Spring Boot, RabbitMQ, MongoDB | PoC |
| **[adr-mcp-server](https://github.com/matheuslessing/adr-mcp-server)** | Servidor MCP `stdio` (JSON-RPC 2.0) sem dependências externas para listar, buscar, ler (`adr://<id>`) e criar ADRs validados em Markdown, acompanhado de um hook determinístico `PreToolUse`. | Node.js, MCP, JSON-RPC | Ativo |
| **[devin-speckit-plugin](https://github.com/matheuslessing/devin-speckit-plugin)** | Plugin nativo para Devin integrando [`github/spec-kit`](https://github.com/github/spec-kit), skills customizadas, checagem de drift contra upstream e servidor MCP local para experimentos de *spec-driven development* (SDD). | Python, MCP, uv | Experimento |
| **[dev_assistant_pro_v2](https://github.com/matheuslessing/dev_assistant_pro_v2)** | Protótipo desktop de assistente para dev estruturado em Clean Architecture (Ports & Adapters), LangGraph, LangChain e SQLAlchemy (estudo de 2025). | Python, PyQt6, LangGraph | Estudo |

> **Outros estudos e labs (repositórios privados):** plugins para IntelliJ em Kotlin integrando LLMs, servidor MCP para automação local de pipelines de mídia (FFmpeg/NVENC) e protótipos de agentes conversacionais com FastAPI e Next.js.

---

### Stack principal

**Backend & Dados**  
![Java](https://img.shields.io/badge/Java%2021%2F25-1F2937?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-1F2937?style=flat-square&logo=springboot&logoColor=6DB33F)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-1F2937?style=flat-square&logo=rabbitmq&logoColor=FF6600)
![MongoDB](https://img.shields.io/badge/MongoDB-1F2937?style=flat-square&logo=mongodb&logoColor=47A248)
![Redis](https://img.shields.io/badge/Redis-1F2937?style=flat-square&logo=redis&logoColor=FF4438)
![MySQL](https://img.shields.io/badge/MySQL-1F2937?style=flat-square&logo=mysql&logoColor=4479A1)
![Node.js](https://img.shields.io/badge/Node.js-1F2937?style=flat-square&logo=nodedotjs&logoColor=5FA04E)
![Python](https://img.shields.io/badge/Python-1F2937?style=flat-square&logo=python&logoColor=3776AB)
![Kotlin](https://img.shields.io/badge/Kotlin-1F2937?style=flat-square&logo=kotlin&logoColor=7F52FF)

**AI Engineering (SDLC)**  
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol%20(MCP)-1F2937?style=flat-square)
![Multi-Agent](https://img.shields.io/badge/Multi--Agent%20Workflows-1F2937?style=flat-square)
![Devin](https://img.shields.io/badge/Devin-1F2937?style=flat-square)
![Agent Harness](https://img.shields.io/badge/Agent%20Harnesses%20%26%20Hooks-1F2937?style=flat-square)
![HITL](https://img.shields.io/badge/HITL%20%26%20ADRs-1F2937?style=flat-square)

**Plataforma, Observabilidade & Qualidade**  
![Kubernetes](https://img.shields.io/badge/Kubernetes-1F2937?style=flat-square&logo=kubernetes&logoColor=326CE5)
![OpenShift](https://img.shields.io/badge/OpenShift-1F2937?style=flat-square&logo=redhatopenshift&logoColor=EE0000)
![Docker](https://img.shields.io/badge/Docker-1F2937?style=flat-square&logo=docker&logoColor=2496ED)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-1F2937?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1F2937?style=flat-square&logo=githubactions&logoColor=2088FF)
![Jenkins](https://img.shields.io/badge/Jenkins-1F2937?style=flat-square&logo=jenkins&logoColor=D24939)
![Datadog](https://img.shields.io/badge/Datadog-1F2937?style=flat-square&logo=datadog&logoColor=632CA6)
![AppDynamics](https://img.shields.io/badge/AppDynamics-1F2937?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-1F2937?style=flat-square)
![Appium](https://img.shields.io/badge/Appium-1F2937?style=flat-square&logo=appium&logoColor=EE3768)
![SonarQube](https://img.shields.io/badge/SonarQube-1F2937?style=flat-square&logo=sonarqubeserver&logoColor=4E9BCD)
![Trivy](https://img.shields.io/badge/Trivy-1F2937?style=flat-square&logo=trivy&logoColor=1904DA)
![Fortify](https://img.shields.io/badge/Fortify-1F2937?style=flat-square)
