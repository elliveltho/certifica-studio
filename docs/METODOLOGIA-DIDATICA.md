# Metodologia Didática — Certifica Studio

Este documento estabelece o padrão pedagógico adotado pelo **Certifica Studio** para transformar blueprints oficiais do Microsoft Learn em trilhas de estudo claras, rigorosas e orientadas a decisão arquitetural.

---

## 1. Decomposição de Domínios (*Skills Measured*)

Cada exame é tratado como um grafo de competências mensuráveis. A decomposição segue quatro etapas:

1. **Mapeamento integral do guia oficial:** extração fiel dos domínios, subtópicos e pesos percentuais publicados no Microsoft Learn.
2. **Priorização por peso e interdependência:** domínios com maior peso percentual (por exemplo, segurança e ameaças no `MS-102`, com 30–35%) recebem mais episódios, laboratórios e estudos de caso; conceitos pré-requisito são posicionados antes de decisões compostas.
3. **Conversão de objetivos em verbos operacionais:** cada item do blueprint é reescrito em uma entrega verificável (*configurar*, *diagnosticar*, *comparar*, *auditar*, *reverter*), evitando resumos puramente conceituais.
4. **Rastreabilidade bidirecional:** cada episódio e cada laboratório referencia explicitamente o código do exame, o domínio e o objetivo específico atendido.

### Matriz de Tradução (Objetivo → Artefato)

| Nível Cognitivo no Exame | Tipo de Artefato Primário | Evidência de Domínio |
| :--- | :--- | :--- |
| Identificar / Descrever | Episódio conceitual + diagrama comparativo | Diferenciar serviços, licenças e limites sem ambiguidade |
| Configurar / Implementar | Laboratório prático isolado | Execução reprodutível com checklist de validação |
| Planejar / Projetar | Mapa de decisão arquitetural | Escolha justificada entre duas ou mais alternativas válidas |
| Monitorar / Solucionar | Estudo de caso + cenário de falha controlada | Identificação da causa-raiz e correção de menor impacto |

---

## 2. Mapas de Decisão Arquitetural

Certificações de nível Associate e Expert raramente cobram memorização isolada; elas avaliam **trade-offs**. Por isso, todo módulo crítico inclui um mapa de decisão explícito contendo:

- **Requisito de negócio / restrição técnica** (custo de licenciamento, conformidade regulatória, convivência híbrida, experiência do usuário).
- **Critérios de exclusão** (o que torna determinada opção inviável mesmo que pareça tecnicamente possível).
- **Solução recomendada pela Microsoft** e alternativa de transição quando aplicável.
- **Armadilhas clássicas de exame** (por exemplo, confundir escopo de política de *Conditional Access* com *RBAC*, ou *Retention Label* com *Sensitivity Label*).

### Exemplo Estrutural de Mapa de Decisão

```mermaid
flowchart TD
    Q["Objetivo: restringir acesso a dados corporativos em dispositivos não gerenciados"] --> D1{"Aplicativo suporta Intune MAM?"}
    D1 -- "Sim (BYOD)" --> A1["App Protection Policy + Conditional Access (exigir proteção de app)"]
    D1 -- "Não" --> D2{"Dispositivo corporativo?"}
    D2 -- "Sim" --> A2["Registro no Intune + Compliance Policy + Conditional Access"]
    D2 -- "Não" --> A3["Conditional Access com Session Control (acesso web restrito) ou bloqueio"]
```

---

## 3. Estudos de Caso Estilo Exame

Cada unidade encerra com pelo menos um estudo de caso estruturado no padrão de análise executiva utilizado pela Microsoft:

1. **Contexto organizacional fictício:** empresa de referência (por exemplo, *Contoso Ltda.*), domínio `contoso.onmicrosoft.com`, tamanho de equipe e cenário de adoção (nuvem pura ou híbrido).
2. **Estado atual e licenciamento disponível:** premissas claras sobre assinaturas (Microsoft 365 E3/E5, Business Premium ou equivalentes de demonstração).
3. **Requisitos técnicos e de segurança:** lista objetiva separando requisitos obrigatórios de desejáveis.
4. **Questão de decisão com múltiplas alternativas:** justificativa detalhada não apenas do motivo pelo qual a resposta correta atende aos requisitos, mas também do motivo pelo qual cada distrator falha.
5. **Ligação direta com a prática:** referência ao laboratório ou comando de verificação que comprova o comportamento descrito.

---

## 4. Critérios de Clareza e Rigor Técnico

- **Terminologia atualizada:** usar denominações oficiais vigentes (Microsoft Entra ID, Microsoft Defender XDR, Microsoft Purview, Microsoft Intune, Microsoft 365 Copilot).
- **Sem "atalhos" que comprometem segurança:** exemplos sempre privilegiam *least privilege*, autenticação multifator resistente a phishing e princípio *Zero Trust*.
- **Separação entre fato de produto e recomendação didática:** mudanças frequentes de portal ou licenciamento são sinalizadas com nota de data de revisão.
- **Português brasileiro técnico e acessível:** termos consagrados de produto permanecem em inglês (ex.: *Conditional Access*, *Sensitivity Labels*, *Autopilot*), explicados na primeira ocorrência.

---

## Referências Cruzadas

- Pipeline de produção e QA: [PIPELINE-PRODUCAO.md](PIPELINE-PRODUCAO.md)
- Template de roteiro: [episodio-roteiro.template.md](../templates/episodio-roteiro.template.md)
- Template de laboratório: [laboratorio-pratico.template.md](../templates/laboratorio-pratico.template.md)
