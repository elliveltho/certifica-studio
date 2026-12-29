# Template — Roteiro Técnico de Episódio

> Copie este arquivo para a pasta da trilha correspondente e substitua todos os campos entre colchetes `[...]`. Nunca inclua dados reais de clientes, credenciais ou identificadores privados.

---

## Metadados do Episódio

| Campo | Valor |
| :--- | :--- |
| **Código do Episódio** | `[EXEMPLO: MS102-D03-EP01]` |
| **Certificação / Exame** | `[EXEMPLO: MS-102]` |
| **Domínio Oficial (Skills Measured)** | `[Nome exato do domínio e peso percentual]` |
| **Objetivo(s) Coberto(s)** | `[Lista dos subtópicos do Microsoft Learn]` |
| **Título** | `[Título objetivo e técnico]` |
| **Duração Alvo** | `[EXEMPLO: 08:00 – 12:00]` |
| **Nível** | `[Fundamentals / Associate / Expert]` |
| **Laboratório Associado** | `[Link relativo ou N/A]` |
| **Última Revisão Técnica** | `[AAAA-MM-DD]` |

---

## Objetivo de Aprendizagem

Ao concluir este episódio, o estudante será capaz de:

1. `[Verbo operacional + ação + contexto técnico]`
2. `[Verbo operacional + ação + critério de decisão]`
3. `[Verbo operacional + erro comum a evitar no exame]`

---

## Pré-requisitos e Referências

- **Conhecimento prévio:** `[Ex.: Conceitos básicos de Microsoft Entra ID]`
- **Licenciamento de referência:** `[Ex.: Microsoft 365 E5 de demonstração]`
- **Documentação oficial:** `[URL pública do Microsoft Learn]`

---

## Estrutura de Cenas e Narração

| Bloco | Tempo Est. | Visual / Componente (React / Remotion) | Narração (Pontos-Chave) |
| :--- | :--- | :--- | :--- |
| **01. Abertura e Contexto** | `00:00–00:45` | Card de título + badge do exame + peso do domínio | Apresentar o problema real que justifica o tema e como ele aparece na prova. |
| **02. Conceito Central** | `00:45–03:00` | Diagrama arquitetural animado (componentes e fluxo) | Explicar o mecanismo técnico com nomenclatura oficial vigente. |
| **03. Mapa de Decisão** | `03:00–05:30` | Fluxograma condicional / tabela comparativa | Demonstrar trade-offs entre opções válidas e critérios de exclusão. |
| **04. Demonstração / Lab** | `05:30–08:30` | Walkthrough sanitizado (`contoso.onmicrosoft.com`) | Executar passos essenciais e destacar configurações críticas. |
| **05. Armadilhas de Exame** | `08:30–10:00` | Highlight comparativo *"Parece certo vs. Correto"* | Esclarecer distratores frequentes e exceções importantes. |
| **06. Síntese Executiva** | `10:00–10:45` | Checklist de 3 a 5 takeaways + próximo episódio | Recapitular critérios de decisão e indicar o laboratório prático. |

---

## Questão de Fixação (Estilo Exame)

**Cenário:**
`[Descreva um cenário breve envolvendo a organização fictícia Contoso Ltda., com requisitos objetivos e restrições claras.]`

**Pergunta:**
`[O que você deve configurar / recomendar para atender aos requisitos com menor esforço administrativo?]`

- **A)** `[Opção A]`
- **B)** `[Opção B]`
- **C)** `[Opção C]`
- **D)** `[Opção D]`

**Gabarito Comentado:**
- **Resposta correta:** `[Letra]` — `[Justificativa técnica objetiva]`.
- **Por que as demais falham:** `[Análise breve de cada distrator]`.

---

## Checklist de Revisão Antes da Produção

- [ ] Alinhado ao *Skills Measured* vigente do Microsoft Learn.
- [ ] Terminologia oficial conferida (Microsoft Entra, Defender XDR, Purview, Intune, Copilot).
- [ ] Nenhum dado real, tenant privado, credencial ou caminho local pessoal presente.
- [ ] Exemplos utilizam apenas `contoso.onmicrosoft.com` ou placeholders genéricos.
- [ ] Cues visuais suficientes para montagem das cenas em React / Remotion.
