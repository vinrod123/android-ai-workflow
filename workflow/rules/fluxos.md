# Art. 5 e 6 — Fluxos

## Art. 5 — Cenário A: Fundação
Humano cria o projeto e o repositório → product-owner alinha o backlog (**F1**) → tech-lead define ou mapeia a casca (**F2**) → developer constrói a casca e abre o PR (pulado no modo mapeamento) → tech-lead revisa → devops faz o plano de implantação (**F3**) e aplica → verifier valida → humano faz o merge (**F4**). No modo mapeamento sem mudança de CI não há PR: o F4 vira confirmação explícita.

## Art. 6 — Cenário B: Feature

### 6.1 Dimensionamento (manager; na dúvida, sobe um tamanho)
| Tamanho | Critério | Efeito |
|---------|----------|--------|
| S | Ajuste local, 1 módulo, sem UI nova, sem mudar contrato | Fluxo expresso (6.4) |
| M | Feature contida, até ~3 módulos | Fluxo normal |
| L | Feature nova com UI, dados e rede | Designer obrigatório se houver UI |
| C | Atravessa a arquitetura, migração, vários épicos | A PO fatia em tickets S/M/L |

Área sensível (Art. 10.1) chama o security-reviewer em qualquer tamanho.

### 6.2 Fluxo
Story (ou demanda nova → **P0**) → product-owner refina o `ticket.md` (designer faz o `ui-spec.md` em paralelo, se houver UI) → planner confere a DoR (lacuna volta à PO; impacto no código ele mesmo levanta) e escreve o `plan.md` (**P1**) → test-engineer escreve os testes RED (**P2**) → developer implementa e abre o PR → reviews: tech-lead sempre, security se sensível, designer se UI → opcionais: refactorer, docs-writer, devops → verifier (FAIL volta como correção, Art. 13) → humano faz o merge (**P3**).

### 6.3 Definition of Ready (checklist do planner)
- [ ] Story *Como / quero / para*, com valor claro
- [ ] Todo AC em Gherkin, com ID (`AC-n`), testável e observável
- [ ] Estados de borda aplicáveis: vazio, erro, carregando, offline, sem permissão, entrada inválida, rotação/morte de processo
- [ ] Requisitos não funcionais mensuráveis (dizer quanto, não "rápido")
- [ ] Dependências resolvidas ou explicitadas
- [ ] `ui-spec.md` aprovado pelo designer (se houver UI)
- [ ] Fora de escopo declarado
- [ ] Zero perguntas abertas
- [ ] Tamanho até L (ticket C já fatiado)

### 6.4 Fluxo expresso (tamanho S)
1. Sem designer, refactorer, docs-writer nem devops.
2. A PO escreve o ticket já com as perguntas abertas; o manager leva todas ao humano **de uma vez**, e o planner faz o check e o plano numa chamada só (sem rodada de volta à PO, salvo lacuna nova).
3. O `plan.md` é curto: ACs, arquivos tocados, mapa AC → teste.
4. Reviews: só o tech-lead (e o security-reviewer se a área for sensível).
5. Gates **P1, P2 e P3 continuam**. Se o tamanho crescer no meio, o manager volta ao fluxo normal.
