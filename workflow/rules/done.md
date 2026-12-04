# Art. 12 — Definition of Done

## 12.1 Feature (antes do P3)
- [ ] Todo AC com teste, todos passando (saída anexada)
- [ ] Build, lint, ktlint e detekt passando
- [ ] Nenhum teste alterado depois do P2 sem reabrir o P2
- [ ] Código respeita o `ARCHITECTURE.md` (camadas, MVI, módulos)
- [ ] Zero comentários e nomes claros no código novo ou alterado (Art. 8.6)
- [ ] Review do tech-lead sem bloqueantes; security sem Crítico/Alto aberto; designer ok (se UI)
- [ ] Nenhum arquivo do workflow no diff (Art. 11.8)
- [ ] Nenhum rastro de IA ou do workflow em commits, PR, comentários e issue (Art. 11.9)
- [ ] Validação PASS publicada no PR pelo modelo limpo
- [ ] `STATUS.md` com os gates registrados

## 12.2 Casca (antes do F4)
- [ ] Todos os módulos do `ARCHITECTURE.md` existem e compilam
- [ ] Regra de dependência garantida pelo Gradle (`domain` sem `android.*`; `presentation` não enxerga `data`)
- [ ] Convention plugins e version catalog, sem versão solta em módulo
- [ ] `:core:testing` com `MainDispatcherRule` e um teste exemplo passando
- [ ] Todos os comandos do `CLAUDE.md` executam de verdade
- [ ] CI verde no PR e proteção de branch conforme o `DEPLOY-PLAN.md`
- [ ] `.git/info/exclude` configurado; nada do workflow rastreado ou no diff
- [ ] Nenhum rastro de IA ou do workflow em commits, PR e issues
- [ ] Validação PASS
