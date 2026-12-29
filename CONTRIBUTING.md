# Guia de Contribuição — Certifica Studio

Obrigado pelo interesse em contribuir com o **Certifica Studio**. Toda contribuição deve preservar o rigor técnico em relação aos guias oficiais do Microsoft Learn, a clareza didática em português brasileiro e os padrões rigorosos de sanitização.

---

## 1. Tipos de Contribuição Bem-Vindas

- Atualização de domínios e percentuais *Skills Measured* conforme revisões oficiais do Microsoft Learn.
- Novos roteiros técnicos baseados em [episodio-roteiro.template.md](templates/episodio-roteiro.template.md).
- Novos laboratórios práticos isolados baseados em [laboratorio-pratico.template.md](templates/laboratorio-pratico.template.md).
- Estudos de caso e questões comentadas estilo exame.
- Correções de links relativos, diagramas Mermaid, ortografia e clareza técnica.

---

## 2. Fluxo de Trabalho

1. Crie uma branch a partir da `main` usando nomenclatura clara:
   - `docs/<tema>`
   - `trilha/<codigo-exame>`
   - `template/<nome>`
2. Siga a metodologia descrita em [METODOLOGIA-DIDATICA.md](docs/METODOLOGIA-DIDATICA.md) e o processo editorial em [PIPELINE-PRODUCAO.md](docs/PIPELINE-PRODUCAO.md).
3. Utilize mensagens de commit semânticas:
   - `docs: atualiza pesos oficiais do MS-102`
   - `feat: adiciona guia de laboratorio MD102-LAB-02`
   - `fix: corrige link relativo na trilha de fundamentos`
   - `security: reforca regra de sanitizacao no template`
4. Abra um Pull Request descrevendo o objetivo, o exame/domínio impactado e a data de consulta ao Microsoft Learn.

---

## 3. Checklist Obrigatório antes de Abrir o PR

- [ ] Nenhuma credencial, token, *Tenant ID* real, domínio privado ou caminho pessoal foi adicionado.
- [ ] Todos os exemplos usam apenas `contoso.onmicrosoft.com` / `contoso.com` ou placeholders genéricos.
- [ ] Todos os links relativos apontam para arquivos existentes no repositório.
- [ ] Diagramas Mermaid renderizam corretamente sem rótulos inválidos.
- [ ] Laboratórios incluem aviso de isolamento, pré-requisitos, validação e procedimento de rollback.
- [ ] A varredura do workflow [gitleaks.yml](.github/workflows/gitleaks.yml) passa sem alertas.

---

## 4. Licença das Contribuições

Ao enviar uma contribuição, você concorda que ela será distribuída sob os mesmos termos da [Licença MIT](LICENSE) adotada pelo projeto.
