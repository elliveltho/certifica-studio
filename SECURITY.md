# Política de Segurança — Certifica Studio

## 1. Escopo e Compromisso

O **Certifica Studio** é um repositório público de documentação educacional, templates de roteiro, guias de laboratório isolado e padrões de configuração sanitizados para certificações Microsoft.

Nenhum ambiente produtivo, dado pessoal de terceiros, credencial ou configuração sensível deve ser armazenado neste repositório.

---

## 2. Regras de Sanitização Obrigatórias

Qualquer contribuição (documentação, script de exemplo, diagrama ou configuração) deve obedecer estritamente às diretrizes abaixo:

1. **Domínios e tenants fictícios:** utilize apenas `contoso.onmicrosoft.com`, `contoso.com` ou placeholders explícitos (`<tenant-id-demonstracao>`, `<subscription-id-exemplo>`).
2. **Proibição de segredos e identificadores reais:** nunca inclua senhas, *client secrets*, tokens OAuth/JWT, chaves de API, certificados, *Tenant IDs* reais, *Subscription IDs* reais ou caminhos locais pessoais.
3. **Configurações locais fora do Git:** arquivos de configuração reais e saídas renderizadas (`./output`) devem permanecer apenas localmente e ignorados pelo `.gitignore`.
4. **Laboratórios isolados:** todo exemplo prático deve recomendar execução em tenant de demonstração isolado, modo `Report-only` / simulação quando disponível e procedimento claro de rollback.

---

## 3. Verificação Automatizada

Este repositório executa varredura contínua de segredos por meio do workflow [gitleaks.yml](.github/workflows/gitleaks.yml), inspecionando tanto o histórico Git (`gitleaks git`) quanto os arquivos do diretório de trabalho (`gitleaks dir`).

---

## 4. Como Reportar um Incidente ou Exposição

Se você identificar um possível segredo, identificador real ou vulnerabilidade de segurança em qualquer arquivo ou histórico deste repositório:

1. **Não** abra uma *issue* pública contendo o dado sensível ou passos de exploração.
2. Utilize o recurso privado **Report a vulnerability** na aba **Security** deste repositório no GitHub (Security Advisories).
3. Informe o caminho do arquivo afetado, o commit aproximado (se aplicável) e uma descrição objetiva do risco.

Caso uma credencial real seja exposta acidentalmente em um fork ou Pull Request, a rotação/revogação imediata da credencial é obrigatória antes da limpeza do histórico Git.
