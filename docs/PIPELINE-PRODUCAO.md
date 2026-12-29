# Pipeline de Produção Editorial e Audiovisual — Certifica Studio

Este documento descreve a arquitetura técnica e operacional para produzir, versionar e auditar episódios educacionais e laboratórios práticos do **Certifica Studio**, com foco em previsibilidade, reutilização e segurança.

---

## 1. Visão Geral da Arquitetura

```mermaid
flowchart TD
    S1["1. Blueprint (Microsoft Learn)"] --> S2["2. Roteiro Versionado (Markdown)"]
    S2 --> S3["3. Storyboard & Cenas (React / Remotion)"]
    S3 --> S4["4. Validação em Laboratório Isolado"]
    S4 --> S5["5. QA Técnico, Editorial e Segurança"]
    S5 --> S6["6. Artefato Final Publicável (./output)"]
```

Cada etapa produz um artefato versionado em Git (texto, diagramas, código declarativo de cena e checklists). Binários renderizados (vídeo, áudio bruto, caches e arquivos temporários) permanecem fora do repositório, gravados em `./output` e protegidos pelo `.gitignore`.

---

## 2. Etapas do Pipeline

### Etapa 1 — Curadoria do Blueprint Oficial
- **Entrada:** guia oficial *Skills Measured* do Microsoft Learn e notas de atualização do exame.
- **Saída:** mapa de domínios no `README.md` da trilha correspondente.
- **Critério de conclusão:** todos os domínios e percentuais conferidos e datados.

### Etapa 2 — Roteirização Estruturada
- **Entrada:** objetivo específico da trilha.
- **Ferramenta/Formato:** Markdown baseado em [episodio-roteiro.template.md](../templates/episodio-roteiro.template.md).
- **Diretrizes:**
  - Divisão em blocos curtos (gancho técnico → conceito → mapa de decisão → demonstração → resumo para prova).
  - Marcações explícitas de tempo estimado e cue visual para o storyboard.
  - Revisão de nomenclatura oficial Microsoft antes da etapa visual.

### Etapa 3 — Storyboard e Motion Programático (React / Remotion)
Como conceito arquitetural de produção audiovisual reproduzível, o estúdio adota **composição programática de vídeo** usando **React** e **Remotion**:

- **Cenas como componentes declarativos:** diagramas de arquitetura, comparativos de licenciamento, tabelas de decisão e fluxos *Zero Trust* são definidos em código, permitindo atualização rápida quando um nome de portal ou percentual de exame muda.
- **Design system educacional padronizado:** tipografia, paleta de alto contraste, margens de segurança e transições consistentes configuradas de forma centralizada.
- **Parametrização desacoplada:** resolução, taxa de quadros (`fps`), codec e diretórios relativos de saída são lidos de um arquivo de configuração local derivado de [studio.config.example.json](../config/studio.config.example.json).
- **Renderização determinística:** a mesma revisão do código gera a mesma sequência visual, facilitando correções pontuais sem regravar telas inteiras.

> **Nota de arquitetura:** este repositório publica a documentação conceitual, templates e padrões de configuração sanitizados; pipelines locais de renderização e mídias binárias não são versionados aqui.

### Etapa 4 — Execução em Laboratório Isolado
- **Entrada:** roteiro validado + [laboratorio-pratico.template.md](../templates/laboratorio-pratico.template.md).
- **Ambiente:** tenant de demonstração isolado com nomenclatura fictícia (`contoso.onmicrosoft.com`).
- **Requisitos obrigatórios:**
  - Documentar exatamente os pré-requisitos de licença e função administrativa (ex.: *Security Administrator*, *Intune Administrator*, *Global Administrator* restrito ao lab).
  - Incluir comandos e critérios objetivos de validação.
  - Incluir procedimento completo de rollback e limpeza.

### Etapa 5 — QA Técnico, Editorial e Segurança
Nenhuma peça é aprovada sem passar pelos três portões abaixo:

| Portão de QA | Verificações Obrigatórias |
| :--- | :--- |
| **QA Técnico** | Termos oficiais vigentes, fidelidade ao *Skills Measured*, comandos testados em tenant isolado e rollback confirmado. |
| **QA Editorial** | Coerência entre narração e elementos visuais, ritmo didático, clareza do português e ausência de ambiguidades. |
| **QA de Segurança** | Ausência de dados reais, domínios privados, identificadores de tenant/assinatura, credenciais ou segredos — reforçado por varredura Gitleaks em CI. |

---

## 3. Controle de Versão e Estratégia de Branches

- **`main`:** contém apenas documentação, templates e trilhas revisadas e aprovadas pelo CI.
- **Branches de trabalho:** `docs/<tema>`, `trilha/<codigo-exame>`, `template/<nome>`.
- **Commits semânticos:** prefixos `docs:`, `feat:`, `fix:`, `chore:`, `security:` com escopo claro e objetivo.
- **Revisão por Pull Request:** alterações passam por revisão textual, conferência de links relativos e workflow [gitleaks.yml](../.github/workflows/gitleaks.yml).

---

## 4. Ciclo de Manutenção Pós-Publicação

Como os exames Microsoft sofrem revisões periódicas (alteração de pesos, novos recursos ou aposentadoria de funcionalidades):

1. Registrar a data da última revisão técnica em cada trilha.
2. Revisar trilhas prioritárias (`MS-102`, `MD-102`, `AB-900` e `AB-730`) a cada ciclo trimestral ou quando houver atualização oficial do *Study Guide*.
3. Marcar seções impactadas antes de atualizar roteiros e cenas em React / Remotion, mantendo histórico auditável no Git.
