# Template — Laboratório Prático Isolado

> **Aviso de segurança:** execute este laboratório **exclusivamente** em um tenant de demonstração isolado (`contoso.onmicrosoft.com`). Nunca teste políticas de identidade, segurança, conformidade ou gerenciamento de dispositivos em ambientes de produção ou de clientes reais.

---

## Metadados do Laboratório

| Campo | Valor |
| :--- | :--- |
| **Código do Laboratório** | `[EXEMPLO: MS102-LAB-01]` |
| **Exame / Domínio** | `[EXEMPLO: MS-102 — Implement and manage Microsoft Entra identity and access]` |
| **Duração Estimada** | `[EXEMPLO: 30–45 minutos]` |
| **Nível de Risco em Produção** | `[Baixo / Médio / Alto — sempre executar em ambiente isolado]` |
| **Tenant Fictício de Referência** | `contoso.onmicrosoft.com` |
| **Última Revisão Técnica** | `[AAAA-MM-DD]` |

---

## 1. Objetivo

Descrever em 2–3 frases o resultado técnico verificável que o estudante obterá ao concluir o laboratório e qual competência de exame é exercitada.

---

## 2. Pré-requisitos

- **Ambiente:** tenant de demonstração isolado (`contoso.onmicrosoft.com`).
- **Licenciamento mínimo:** `[Ex.: Microsoft 365 E3/E5 Trial ou Entra ID P2]`
- **Função administrativa (menor privilégio possível):** `[Ex.: Security Administrator / Conditional Access Administrator / Intune Administrator]`
- **Contas fictícias de teste:**
  - Administrador de teste: `admin.lab@contoso.onmicrosoft.com`
  - Usuário padrão de teste: `usuario.lab@contoso.onmicrosoft.com`
  - Grupo piloto: `SG-Lab-Piloto`
- **Ferramentas locais (quando aplicável):** `[Ex.: PowerShell 7 + módulo Microsoft.Graph em sessão isolada]`

---

## 3. Aviso de Segurança e Isolamento

- [ ] Confirmo que estou conectado a um tenant de laboratório isolado (não produtivo).
- [ ] Confirmo que políticas de bloqueio ou *Conditional Access* serão testadas em modo **Report-only** antes de ativação e com escopo restrito ao grupo `SG-Lab-Piloto`.
- [ ] Confirmo que existe uma conta de acesso emergencial (*break-glass*) devidamente excluída do escopo das políticas criadas.
- [ ] Nenhum segredo, token, *Tenant ID* real ou dado pessoal será salvo em arquivos versionados.

---

## 4. Procedimento Passo a Passo

### Tarefa 1 — `[Preparação de Escopo]`
1. Acesse `[Portal oficial — ex.: Microsoft Entra admin center]`.
2. Crie ou valide o grupo de segurança `SG-Lab-Piloto` e adicione `usuario.lab@contoso.onmicrosoft.com`.
3. `[Registre parâmetros exatos sem usar IDs reais.]`

### Tarefa 2 — `[Configuração Principal]`
1. Navegue até `[Caminho de menu atual do portal]`.
2. Configure os parâmetros abaixo:

| Parâmetro | Valor de Laboratório | Justificativa (Foco no Exame) |
| :--- | :--- | :--- |
| Nome da política | `LAB-[EXAME]-[Recurso]-Piloto` | Facilita auditoria e rollback |
| Escopo / Atribuição | `SG-Lab-Piloto` | Evita impacto amplo |
| Estado inicial | `Report-only` (quando suportado) | Valida impacto antes da imposição |

3. Salve a configuração e aguarde a propagação indicada pelo portal.

### Tarefa 3 — `[Validação Funcional]`
Exemplo de verificação via PowerShell com placeholders genéricos:

```powershell
# Conecte apenas ao tenant isolado de demonstração
Connect-MgGraph -TenantId "<tenant-id-demonstracao>" -Scopes "Policy.Read.All"

# Consulte o recurso criado (ajuste o cmdlet conforme o domínio do lab)
Get-MgIdentityConditionalAccessPolicy |
    Where-Object { $_.DisplayName -like "LAB-*" } |
    Select-Object DisplayName, State
```

---

## 5. Checklist de Validação

- [ ] O recurso aparece ativo (ou em `Report-only`) exclusivamente para o escopo `SG-Lab-Piloto`.
- [ ] Os logs de auditoria ou entrada registram o comportamento esperado para `usuario.lab@contoso.onmicrosoft.com`.
- [ ] A conta de acesso emergencial permanece sem bloqueio.
- [ ] Capturas ou anotações de estudo foram revisadas e não contêm dados reais.

---

## 6. Procedimento de Rollback e Limpeza

Execute os passos abaixo ao término da prática para restaurar o estado inicial do tenant de demonstração:

1. Alterar o estado das políticas criadas para **Disabled / Off** (ou modo não impositivo).
2. Confirmar que não há sessões ou dispositivos de teste presos em estado inesperado.
3. Remover os objetos criados com prefixo `LAB-` e o grupo `SG-Lab-Piloto` (caso não sejam reutilizados).
4. Desconectar sessões administrativas do terminal:

```powershell
Disconnect-MgGraph
```

5. Registrar no diário de estudos o resultado obtido, dúvidas encontradas e o ponto de revisão para o exame.
