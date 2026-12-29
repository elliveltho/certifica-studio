# Trilha 03 — Expert & Arquitetura (`MS-102` — Destaque Principal)

Esta é a trilha principal do **Certifica Studio**, dedicada ao exame **MS-102: Microsoft 365 Administrator**, peça central para a certificação **Microsoft 365 Certified: Administrator Expert**.

O foco não é memorizar telas, mas dominar a **arquitetura integrada** entre administração de tenant, identidade e acesso (**Microsoft Entra**), defesa contra ameaças (**Microsoft Defender XDR**) e governança/conformidade de dados (**Microsoft Purview**).

> **Trilhas recomendadas anteriormente:** `SC-900` e `MS-900` ([Trilha 01](../01-fundamentos/README.md)) e domínio prático de endpoints em `MD-102` ([Trilha 02](../02-associado-endpoint/README.md)).

---

## Visão Geral dos 4 Domínios Oficiais (*Skills Measured*)

| Domínio | Título Oficial (Microsoft Learn) | Peso no Exame | Prioridade de Produção |
| :--- | :--- | :--- | :--- |
| **D1** | Deploy and manage a Microsoft 365 tenant | 25–30% | Alta |
| **D2** | Implement and manage Microsoft Entra identity and access | 25–30% | Alta |
| **D3** | Manage security and threats by using Microsoft Defender XDR | 30–35% | **Máxima** |
| **D4** | Manage compliance by using Microsoft Purview | 10–15% | Estratégica |

```mermaid
flowchart TD
    T["D1: Tenant Microsoft 365 (25-30%)"] --> ID["D2: Microsoft Entra Identity & Access (25-30%)"]
    ID --> DEF["D3: Microsoft Defender XDR (30-35%)"]
    ID --> PUR["D4: Microsoft Purview Compliance (10-15%)"]
    DEF --> OPS["Postura Integrada Zero Trust e Resposta a Incidentes"]
    PUR --> OPS
```

---

## D1 — Gerenciar um Tenant Microsoft 365 (25–30%)

**Competência central:** estruturar, operar e monitorar a fundação administrativa de um tenant corporativo (`contoso.onmicrosoft.com` / `contoso.com`).

### Eixos Técnicos Detalhados
- **Configuração inicial e domínios personalizados:** adição e validação DNS (`TXT`, `MX`, `CNAME`, `SPF`, `DKIM`, `DMARC`), definição de domínio padrão e configurações organizacionais.
- **Gestão de usuários, grupos e licenciamento:** criação em massa, grupos de segurança vs. grupos Microsoft 365, grupos dinâmicos, licenciamento baseado em grupo (*group-based licensing*) e resolução de conflitos de SKU.
- **Delegação administrativa e RBAC:** princípio do menor privilégio, funções integradas do Microsoft 365 / Entra, *Administrative Units* e gestão segura de contas *break-glass*.
- **Saúde, monitoramento e suporte:** *Service Health*, *Message Center*, relatórios de adoção, gerenciamento de incidentes e solicitações de suporte no Microsoft 365 admin center.

### Laboratórios Sugeridos
- `MS102-D1-LAB01`: Planejamento de *Administrative Units* e delegação de suporte por unidade regional em `contoso.onmicrosoft.com`.
- `MS102-D1-LAB02`: Licenciamento baseado em grupos dinâmicos e auditoria de alertas de serviço.

---

## D2 — Implementar e Gerenciar Identidades e Acesso com Microsoft Entra (25–30%)

**Competência central:** projetar identidades seguras em nuvem e híbridas, aplicando *Zero Trust* em todas as solicitações de acesso.

### Eixos Técnicos Detalhados
- **Identidade híbrida e sincronização:** planejamento entre *Microsoft Entra Connect Sync* e *Microsoft Entra Cloud Sync*, seleção do método de autenticação (**PHS**, **PTA**, Federação), *Seamless SSO* e monitoramento do *Entra Connect Health*.
- **Autenticação e resiliência:** métodos resistentes a phishing (FIDO2, *passkeys*, *Certificate-Based Authentication*), *Authentication Methods Policy*, *Self-Service Password Reset* (SSPR) e *Smart Lockout*.
- **Acesso Condicional (*Conditional Access*):** desenho de políticas baseadas em risco, sinal de dispositivo, localização nomeada, controles de sessão, exclusão obrigatória de contas emergenciais e validação com **Report-only** + **What If**.
- **Microsoft Entra ID Protection e PIM:** detecção de usuários/entradas de risco, políticas automatizadas de remediação, ativação *just-in-time* com *Privileged Identity Management* (PIM) e revisões de acesso (*Access Reviews*).

### Mapa de Decisão Crítico — Método de Autenticação Híbrida

```mermaid
flowchart TD
    Q["Escolha de autenticação híbrida"] --> R1{"Requisito estrito de validação on-premises em tempo real ou MFA legado local?"}
    R1 -- "Sim" --> PTA["Pass-through Authentication (PTA) ou Federação (se exigido por política específica)"]
    R1 -- "Não" --> PHS["Password Hash Synchronization (PHS) — menor complexidade e resiliência em queda local"]
```

### Laboratórios Sugeridos
- `MS102-D2-LAB01`: Política de *Conditional Access* exigindo MFA resistente a phishing para funções privilegiadas (modo `Report-only`).
- `MS102-D2-LAB02`: Fluxo de ativação *just-in-time* com PIM e revisão periódica de membros privilegiados.

---

## D3 — Gerenciar Segurança e Ameaças com Microsoft Defender XDR (30–35%)

**Competência central:** configurar prevenção, detecção e resposta coordenada em identidades, e-mail/colaboração, endpoints e aplicativos em nuvem.

### Eixos Técnicos Detalhados
- **Postura de segurança e *Secure Score*:** interpretação de métricas, priorização de recomendações de alto impacto e planejamento de mitigação com baixo atrito ao usuário.
- **Microsoft Defender for Office 365:** políticas predefinidas (*Standard* / *Strict*), *Safe Links*, *Safe Attachments*, anti-phishing, proteção contra *impersonation*, *Attack Simulation Training*, *Threat Explorer* e investigação de quarentena.
- **Microsoft Defender for Identity:** arquitetura de sensores em controladores de domínio, detecção de movimentação lateral, ataques de credencial e postura de identidade híbrida.
- **Microsoft Defender for Endpoint (nível arquitetural):** integração com o portal Defender XDR, onboarding de dispositivos, *Automated Investigation and Remediation* (AIR), indicadores de comprometimento e alertas de vulnerabilidade.
- **Microsoft Defender for Cloud Apps:** descoberta de *Shadow IT*, políticas de sessão e acesso com *Conditional Access App Control*, governança de aplicativos OAuth e detecção de anomalias.
- **Gestão unificada de incidentes:** correlação de alertas no Microsoft Defender XDR, triagem, contenção e automação de resposta.

### Laboratórios Sugeridos
- `MS102-D3-LAB01`: Comparativo e aplicação controlada de *Preset Security Policies* no Defender for Office 365 em grupo piloto.
- `MS102-D3-LAB02`: Simulação de análise de incidente correlacionado e política de governança de app OAuth (sem dados reais).

---

## D4 — Gerenciar Compliance com Microsoft Purview (10–15%)

**Competência central:** proteger informações sensíveis durante todo o ciclo de vida, independentemente de onde residem ou são compartilhadas.

### Eixos Técnicos Detalhados
- **Classificação e *Sensitivity Labels*:** tipos de informações sensíveis (*SITs*), classificadores treináveis, rótulos manuais e automáticos, criptografia, marca d'água e aplicação em arquivos, e-mails, sites SharePoint e equipes Teams.
- **Prevenção contra perda de dados (*Data Loss Prevention — DLP*):** desenho de políticas para Exchange, SharePoint, OneDrive, Teams e endpoints; simulação antes da imposição; *Policy Tips* e gestão de exceções.
- **Governança do ciclo de vida de dados:** *Retention Policies* vs. *Retention Labels*, regras de preservação legal (*hold*), precedência de retenção (*principle of retention*: retenção vence exclusão) e descarte revisado.
- **Auditoria, eDiscovery e Compliance Manager:** pesquisa em logs de auditoria, casos de descoberta eletrônica (*eDiscovery*), *insider risk* (conceitos fundamentais) e acompanhamento de ações de melhoria regulatória.

### Armadilha Clássica de Exame — *Sensitivity* vs. *Retention*
- **Sensitivity Labels:** classificam e **protegem** o acesso (ex.: criptografia, restrição de compartilhamento externo, acesso condicional em containers).
- **Retention Labels / Policies:** controlam **quanto tempo** o conteúdo permanece disponível e quando pode ser excluído definitivamente.

### Laboratórios Sugeridos
- `MS102-D4-LAB01`: Criação de *Sensitivity Label* de teste (`LAB-Confidencial`) e validação de aplicação em ambiente isolado.
- `MS102-D4-LAB02`: Política de DLP em modo de simulação para detectar compartilhamento externo indevido de dados fictícios.

---

## Sequência de Execução e Artefatos Associados

1. Utilize [episodio-roteiro.template.md](../../templates/episodio-roteiro.template.md) para estruturar cada episódio por domínio (`MS102-D1` a `MS102-D4`).
2. Utilize [laboratorio-pratico.template.md](../../templates/laboratorio-pratico.template.md) garantindo tenant isolado, escopo piloto e rollback documentado.
3. Valide a aderência pedagógica com [METODOLOGIA-DIDATICA.md](../../docs/METODOLOGIA-DIDATICA.md) e o pipeline técnico com [PIPELINE-PRODUCAO.md](../../docs/PIPELINE-PRODUCAO.md).
