# Trilha 02 — Associado & Gestão de Endpoints (`MD-102`)

Esta trilha é dedicada à certificação **Exam MD-102: Endpoint Administrator Associate**, cobrindo o ciclo de vida completo de dispositivos corporativos e pessoais (BYOD) com foco em **Microsoft Intune**, **Windows Autopilot**, **Microsoft Entra** e **Microsoft Defender for Endpoint**.

> **Pré-requisito recomendado:** base consolidada de `SC-900` e `MS-900` na [Trilha 01 — Fundamentos](../01-fundamentos/README.md).  
> **Próximo passo natural:** aprofundamento arquitetural em [Trilha 03 — Expert & Arquitetura (`MS-102`)](../03-expert-arquitetura/README.md).

---

## Mapa Oficial de Domínios (*Skills Measured*)

| Domínio Oficial (*Skills Measured*) | Peso | Foco Prático |
| :--- | :--- | :--- |
| **1. Prepare infrastructure for devices** | 20–25% | Tipos de ingresso no Entra ID, *enrollment* automático/manual, Windows Autopilot, perfis de implantação e requisitos de plataforma |
| **2. Manage and maintain devices** | 25–30% | Perfis de configuração (*Settings Catalog*), políticas de atualização, conformidade (*Compliance Policies*), ações remotas e co-gestão |
| **3. Protect devices** | 15–20% | *Security Baselines*, antivírus Defender, firewall, criptografia BitLocker/FileVault, regras ASR e integração com Defender for Endpoint |
| **4. Manage and secure applications** | 15–20% | Implantação Win32/LOB/Store, *App Protection Policies* (MAM) sem registro, proteção em cenários BYOD e atualizações de apps |
| **5. Optimize endpoint operations by using automation, monitoring, and reporting** | 10–15% | *Remediations*, *Endpoint Analytics*, relatórios de conformidade/atualização e diagnóstico proativo |

---

## Arquitetura de Referência do Laboratório MD-102

```mermaid
flowchart TD
    EID["Microsoft Entra ID (Identidade e Grupos Dinâmicos)"] --> AP["Windows Autopilot (Provisionamento Zero-Touch)"]
    EID --> CA["Conditional Access (Exige Device Compliant ou App Protection)"]
    AP --> INT["Microsoft Intune (MDM)"]
    INT --> CFG["Perfis de Configuração e Atualizações"]
    INT --> SEC["Segurança de Endpoint (Defender, BitLocker, Firewall, ASR)"]
    INT --> APP["Apps Win32 / MAM (App Protection Policies)"]
    SEC --> CA
    CFG --> EA["Endpoint Analytics e Remediations"]
```

---

## Roteiro de Laboratórios Isolados Recomendados

Todos os laboratórios abaixo devem ser construídos a partir de [laboratorio-pratico.template.md](../../templates/laboratorio-pratico.template.md) em tenant de demonstração isolado (`contoso.onmicrosoft.com`):

| Código | Laboratório | Domínio | Validação Principal |
| :--- | :--- | :--- | :--- |
| `MD102-LAB-01` | Escopo de registro automático MDM e grupos dinâmicos de dispositivos | Prepare infrastructure | Dispositivo ingressado registra automaticamente no Intune |
| `MD102-LAB-02` | Perfil de *Windows Autopilot* e *Enrollment Status Page* (ESP) | Prepare infrastructure | Provisionamento padronizado sem imagem monolítica |
| `MD102-LAB-03` | Política de conformidade Windows + integração *Conditional Access* (`Report-only`) | Manage and maintain | Dispositivo fora do baseline sinalizado nos logs |
| `MD102-LAB-04` | Políticas de *Endpoint Security*: BitLocker, Firewall e antivírus | Protect devices | Aplicação validada sem conflito entre perfis |
| `MD102-LAB-05` | *App Protection Policy* (MAM) para BYOD iOS/Android | Manage and secure applications | Bloqueio de cópia/colar para apps não gerenciados |
| `MD102-LAB-06` | Diagnóstico com *Endpoint Analytics* e script de remediação | Optimize operations | Detecção e correção rastreadas no painel de status |

---

## Pontos Críticos de Decisão para o Exame

- **MDM vs. MAM:** dispositivos corporativos recebem gerenciamento completo (MDM + *Compliance*); dispositivos pessoais (BYOD) privilegiam *App Protection Policies* (MAM) sem exigir controle total do aparelho.
- **Conflito de perfis:** evitar sobrepor configurações idênticas em *Security Baselines*, *Settings Catalog* e *Endpoint Security* simultaneamente — planejar uma única fonte de verdade por configuração.
- **Filtro de atribuição vs. grupo dinâmico:** usar *Assignment Filters* para refinamento rápido por propriedade de dispositivo (ex.: modelo, versão do SO, propriedade corporativa/pessoal) e reduzir sobrecarga de avaliação.
- **Estratégia de rollback:** toda política criada em laboratório recebe prefixo `LAB-MD102-` e grupo piloto dedicado para reversão segura.

---

## Referências

- Metodologia pedagógica e mapas de decisão: [METODOLOGIA-DIDATICA.md](../../docs/METODOLOGIA-DIDATICA.md)
- Template de roteiro técnico: [episodio-roteiro.template.md](../../templates/episodio-roteiro.template.md)
- Template de laboratório prático: [laboratorio-pratico.template.md](../../templates/laboratorio-pratico.template.md)
