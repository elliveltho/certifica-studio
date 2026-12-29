# Trilha 01 — Fundamentos (Nuvem, Segurança, Microsoft 365 e IA Corporativa)

Esta trilha consolida os exames de base da arquitetura Microsoft, nivelando vocabulário técnico, modelos de responsabilidade compartilhada, conceitos de segurança *Zero Trust* e adoção responsável de IA generativa e agentes corporativos.

---

## Sequência Recomendada de Estudo

```mermaid
flowchart LR
    AZ["AZ-900 (Nuvem e Azure)"] --> MS["MS-900 (Ecossistema M365)"]
    MS --> SC["SC-900 (Segurança, Compliance e Identidade)"]
    SC --> AB9["AB-900 (Admin. Copilot e Agentes)"]
    MS --> AB7["AB-730 (IA Aplicada a Negócios)"]
```

- **Perfil técnico / infraestrutura / segurança:** `AZ-900` → `MS-900` → `SC-900` → `AB-900` (ponte direta para [MD-102](../02-associado-endpoint/README.md) e [MS-102](../03-expert-arquitetura/README.md)).
- **Perfil negócios / produtividade / liderança:** `MS-900` → `AB-730` (com leitura complementar de governança em `AB-900`).

---

## 1. SC-900 — Microsoft Security, Compliance, and Identity Fundamentals

**Foco:** base conceitual obrigatória de *Zero Trust*, identidade moderna, proteção contra ameaças e governança de dados.

| Domínio Oficial (*Skills Measured*) | Peso | Eixos de Estudo |
| :--- | :--- | :--- |
| Describe the concepts of security, compliance, and identity | 10–15% | Responsabilidade compartilhada, defesa em profundidade, *Zero Trust*, criptografia e residência de dados |
| Describe the capabilities of Microsoft Entra | 25–30% | Microsoft Entra ID, tipos de identidade, autenticação (MFA/SSPR/Passwordless), *Conditional Access*, RBAC e ID Governance |
| Describe the capabilities of Microsoft security solutions | 35–40% | Segurança no Azure, Microsoft Sentinel, Microsoft Defender XDR e Microsoft Security Copilot (visão geral) |
| Describe the capabilities of Microsoft compliance solutions | 20–25% | Microsoft Purview, classificação, *Sensitivity Labels*, DLP, retenção, eDiscovery e Compliance Manager |

---

## 2. AZ-900 — Microsoft Azure Fundamentals

**Foco:** compreensão arquitetural da nuvem Microsoft que sustenta serviços de identidade, rede, computação e governança.

| Domínio Oficial (*Skills Measured*) | Peso | Eixos de Estudo |
| :--- | :--- | :--- |
| Describe cloud concepts | 25–30% | IaaS/PaaS/SaaS, modelos público/híbrido/privado, alta disponibilidade, escalabilidade e CapEx vs. OpEx |
| Describe Azure architecture and services | 35–40% | Regiões, zonas de disponibilidade, computação, redes virtuais, armazenamento e bancos de dados |
| Describe Azure management and governance | 30–35% | Gestão de custos, Azure Policy, RBAC, *Resource Locks*, Azure Arc, Monitor e Service Health |

---

## 3. MS-900 — Microsoft 365 Fundamentals

**Foco:** visão integrada de produtividade, colaboração, segurança e licenciamento do Microsoft 365.

| Domínio Oficial (*Skills Measured*) | Peso | Eixos de Estudo |
| :--- | :--- | :--- |
| Describe cloud concepts | 5–10% | Benefícios e modelos de entrega de nuvem aplicados ao ambiente de trabalho moderno |
| Describe Microsoft 365 apps and services | 45–50% | Teams, SharePoint, OneDrive, Exchange, apps M365, Viva, Loop e capacidades de Copilot |
| Describe security, compliance, privacy, and trust in Microsoft 365 | 25–30% | Zero Trust no M365, Defender, Purview, Service Trust Portal e princípios de privacidade |
| Describe Microsoft 365 pricing, licensing, and support | 10–15% | Planos Business vs. Enterprise, opções de cobrança, ciclo de vida de serviços e suporte Microsoft |

---

## 4. AB-900 — Microsoft 365 Copilot and Agent Administration Fundamentals

**Foco:** governança, proteção de dados e administração operacional segura do Microsoft 365 Copilot e de agentes corporativos.

| Domínio Oficial (*Skills Measured*) | Peso | Eixos de Estudo |
| :--- | :--- | :--- |
| Identify the core features and objects of Microsoft 365 services | 30–35% | Usuários, grupos, Teams, sites SharePoint, bibliotecas, permissões e princípios de segurança M365 |
| Understand data protection and governance tasks for Microsoft 365 and Copilot | 35–40% | Mitigação de *oversharing*, Microsoft Purview, *Sensitivity Labels*, retenção, DSPM for AI e auditoria |
| Perform basic administrative tasks for Copilot and agents | 25–30% | Licenciamento, atribuição, monitoramento de adoção/uso, configurações de prompts e gestão de agentes |

---

## 5. AB-730 — AI Business Professional

**Foco:** uso produtivo, responsável e sem código (*no-code*) de IA generativa, Copilot e agentes em fluxos de negócio.

| Domínio Oficial (*Skills Measured*) | Peso | Eixos de Estudo |
| :--- | :--- | :--- |
| Generative AI fundamentals and responsible use | 25–30% | Capacidades e limites de modelos generativos, contexto organizacional, privacidade e princípios de IA Responsável |
| Prompts and chats | 20–25% | Estruturação iterativa de prompts, refinamento de respostas e uso contextual do Copilot Chat |
| Business content and collaboration | 20–25% | Criação e revisão de documentos, planilhas, apresentações, e-mails, notas e sínteses em Word, Excel, PowerPoint, Outlook e Teams |
| Drive business outcomes with agents | 20–25% | Delegação de tarefas para agentes prontos e personalizados, uso de loja de agentes e orquestração de fluxos de trabalho |

---

## Padrão de Produção desta Trilha

- Roteiros seguem [episodio-roteiro.template.md](../../templates/episodio-roteiro.template.md).
- Demonstrações guiadas e labs introdutórios seguem [laboratorio-pratico.template.md](../../templates/laboratorio-pratico.template.md) usando exclusivamente `contoso.onmicrosoft.com`.
- Consulte os percentuais vigentes diretamente no Microsoft Learn antes de cada ciclo de gravação ou exame.
