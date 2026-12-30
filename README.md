# Certifica Studio

[![Gitleaks Secret Scan](https://github.com/elliveltho/certifica-studio/actions/workflows/gitleaks.yml/badge.svg)](https://github.com/elliveltho/certifica-studio/actions/workflows/gitleaks.yml)
[![Licença: MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-blue.svg)](LICENSE)

> Iniciativa de **engenharia de conteúdo educacional e laboratórios práticos** para certificações oficiais Microsoft — cobrindo **Microsoft 365**, **Azure**, **Segurança, Conformidade e Identidade**, **Gestão de Endpoints** e **IA Corporativa (Copilot & Agentes)**.

O **Certifica Studio** estrutura o preparo para exames oficiais Microsoft como um pipeline de engenharia: cada trilha parte do guia oficial *Skills Measured* do Microsoft Learn, converte domínios em roteiros técnicos auditáveis, storyboards em código (**React / Remotion**), laboratórios práticos em tenants de demonstração isolados e revisões técnicas antes de qualquer publicação.

---

## Pipeline Editorial e de Produção

```mermaid
flowchart LR
    A["Blueprint Oficial Microsoft Learn (Skills Measured)"] --> B["Roteiro Didático e Mapa de Decisão"]
    B --> C["Storyboard & Motion Programático (React / Remotion)"]
    C --> D["Laboratório Isolado (contoso.onmicrosoft.com)"]
    D --> E["Revisão Técnica e QA Editorial"]
```

O detalhamento de cada estágio, critérios de aceite e controle de versão está documentado em [PIPELINE-PRODUCAO.md](docs/PIPELINE-PRODUCAO.md). A metodologia pedagógica está descrita em [METODOLOGIA-DIDATICA.md](docs/METODOLOGIA-DIDATICA.md).

---

## Matriz de Trilhas de Certificação

| Trilha | Exame | Título Oficial | Nível | Foco Principal | Prioridade |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [03 — Expert & Arquitetura](trilhas/03-expert-arquitetura/README.md) | **MS-102** | Microsoft 365 Administrator Expert | Expert / Role-based | Tenant M365, Microsoft Entra, Defender XDR e Microsoft Purview | **Destaque Principal** |
| [02 — Associado & Endpoint](trilhas/02-associado-endpoint/README.md) | **MD-102** | Endpoint Administrator Associate | Associate | Microsoft Intune, Autopilot, segurança de endpoints e MAM | Alta |
| [01 — Fundamentos](trilhas/01-fundamentos/README.md) | **AB-900** | Microsoft 365 Copilot and Agent Administration Fundamentals | Fundamentals | Governança, proteção de dados e administração de Copilot/Agentes | Alta |
| [01 — Fundamentos](trilhas/01-fundamentos/README.md) | **AB-730** | AI Business Professional | Fundamentals | IA generativa aplicada, prompts, colaboração e agentes no-code | Média-Alta |
| [01 — Fundamentos](trilhas/01-fundamentos/README.md) | **SC-900** | Security, Compliance, and Identity Fundamentals | Fundamentals | Zero Trust, Microsoft Entra, Defender e Purview | Base |
| [01 — Fundamentos](trilhas/01-fundamentos/README.md) | **MS-900** | Microsoft 365 Fundamentals | Fundamentals | Nuvem, apps M365, segurança/trust e licenciamento | Base |
| [01 — Fundamentos](trilhas/01-fundamentos/README.md) | **AZ-900** | Microsoft Azure Fundamentals | Fundamentals | Conceitos de nuvem, arquitetura Azure e governança | Base |

> **Observação:** Os percentuais e títulos de domínios refletem os guias oficiais de estudo (*Study Guides*) publicados no Microsoft Learn. Consulte sempre a documentação oficial vigente antes de agendar o exame.

---

## Estrutura do Repositório

```text
certifica-studio/
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── .gitignore
├── .gitattributes
├── .github/
│   └── workflows/
│       └── gitleaks.yml
├── config/
│   └── studio.config.example.json
├── docs/
│   ├── METODOLOGIA-DIDATICA.md
│   └── PIPELINE-PRODUCAO.md
├── templates/
│   ├── episodio-roteiro.template.md
│   └── laboratorio-pratico.template.md
└── trilhas/
    ├── 01-fundamentos/
    │   └── README.md
    ├── 02-associado-endpoint/
    │   └── README.md
    └── 03-expert-arquitetura/
        └── README.md
```

### Índice Rápido de Documentos

- **Documentação de Engenharia Educacional**
  - [docs/METODOLOGIA-DIDATICA.md](docs/METODOLOGIA-DIDATICA.md) — decomposição de *Skills Measured*, mapas de decisão arquitetural e estudos de caso estilo exame.
  - [docs/PIPELINE-PRODUCAO.md](docs/PIPELINE-PRODUCAO.md) — arquitetura de produção editorial, motion programático (React / Remotion), versionamento e QA técnico.
- **Templates Reutilizáveis**
  - [templates/episodio-roteiro.template.md](templates/episodio-roteiro.template.md) — roteiro técnico estruturado por blocos, narração e marcações visuais.
  - [templates/laboratorio-pratico.template.md](templates/laboratorio-pratico.template.md) — guia de laboratório com pré-requisitos, tenant fictício, validação e rollback.
- **Trilhas de Certificação**
  - [trilhas/01-fundamentos/README.md](trilhas/01-fundamentos/README.md) — `SC-900`, `AZ-900`, `MS-900`, `AB-900` e `AB-730`.
  - [trilhas/02-associado-endpoint/README.md](trilhas/02-associado-endpoint/README.md) — `MD-102`.
  - [trilhas/03-expert-arquitetura/README.md](trilhas/03-expert-arquitetura/README.md) — `MS-102` (destaque principal com detalhamento dos 4 domínios oficiais).
- **Configuração e Governança do Repositório**
  - [config/studio.config.example.json](config/studio.config.example.json) — modelo sanitizado de configuração local de renderização e caminhos relativos.
  - [SECURITY.md](SECURITY.md) — política de segurança, sanitização e reporte de vulnerabilidades.
  - [CONTRIBUTING.md](CONTRIBUTING.md) — diretrizes para contribuição de roteiros, laboratórios e revisões técnicas.
  - [.github/workflows/gitleaks.yml](.github/workflows/gitleaks.yml) — varredura contínua de segredos com Gitleaks em `git` e `dir`.
  - [LICENSE](LICENSE) — licença MIT.

---

## Princípios de Segurança em Laboratórios

Todo o conteúdo produzido no **Certifica Studio** segue cinco regras inegociáveis de isolamento e proteção de dados:

1. **Tenants exclusivamente de demonstração e isolados:** nenhum roteiro, captura ou script utiliza ambientes produtivos de clientes. Exemplos usam domínios fictícios padrão (`contoso.onmicrosoft.com` e `contoso.com`).
2. **Zero dados reais e zero segredos:** é proibido versionar chaves de API, *client secrets*, tokens JWT, *Tenant IDs* reais, *Subscription IDs* reais, endereços de e-mail pessoais ou arquivos `.env`.
3. **Configuração parametrizada:** parâmetros locais de renderização seguem o exemplo sanitizado [config/studio.config.example.json](config/studio.config.example.json), mantendo saídas em diretórios ignorados pelo Git (`./output`).
4. **Rollback obrigatório:** todo laboratório prático documenta explicitamente o procedimento de reversão das políticas e remoção dos objetos de teste criados.
5. **Verificação automatizada:** alterações passam por varredura de segredos via [gitleaks.yml](.github/workflows/gitleaks.yml) antes da integração à branch principal.

---

## Licença

Distribuído sob a licença MIT. Consulte [LICENSE](LICENSE) para detalhes.

---

## Portfólio e Ecossistema

Parte do portfólio técnico de [**Elliveltho Barbosa**](https://github.com/elliveltho) — explore os demais projetos relacionados:

| Projeto | Foco |
| :--- | :--- |
| [**m365-toolkit**](https://github.com/elliveltho/m365-toolkit) | Toolkit PowerShell 7 *read-only* para auditoria e governança Microsoft 365 (`MS-102`) |
| [**m365-places-qr-checkin**](https://github.com/elliveltho/m365-places-qr-checkin) | Solução de check-in com QR Code integrada ao ecossistema Microsoft 365 |
| [**infraestrutura-ia**](https://github.com/elliveltho/infraestrutura-ia) | Arquitetura de referência *Zero Trust* para operação de IA local multi-agente |

<sub>Mantido por [Elliveltho Barbosa](https://github.com/elliveltho) · Perfil principal: [github.com/elliveltho](https://github.com/elliveltho)</sub>
