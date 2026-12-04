# Art. 11 — Git e GitHub

1. Nunca commitar direto em `main`/`master`/`develop`.
2. Branch: `<tipo>/<issue>-<slug>`, ex.: `feat/42-login-biometrico`, `chore/1-casca`.
3. Conventional Commits com a issue: `feat(login): valida biometria (#42)`.
4. Ordem na feature: `test:` → `feat:`/`fix:` → `refactor:` → `docs:` (só documentação do app).
5. A issue é a fonte de verdade do ticket: o manager publica nela o ticket refinado e o plano. Como os artefatos não são commitados, a issue e o PR são o único registro compartilhado.
6. Proibido a qualquer agente: `gh pr merge`, merge em branch protegida, `push --force`, `gh pr review --approve`, apagar branch remota, reescrever histórico publicado. O `git_guard.py` bloqueia.
7. Configuração do repositório (proteção de branch, secrets, webhooks) só pelo devops, com F3.
8. **O repositório é só do app.**
   - Nunca commitado: `CONSTITUTION.md`, `CLAUDE.md`, `CLAUDE.local.md`, `.claude/` e `workflow/` (lista em `workflow/git-exclude.txt`).
   - Commitado: código, testes, Gradle, recursos, `.github/workflows/`, README e CHANGELOG do app.
   - O workflow fica local via `.git/info/exclude`, configurado pelo `/bootstrap` e pelo `/feature`. O guard bloqueia `git add` e `git commit` desses caminhos.
   - O que o time precisa ver vai como **texto** para a issue e o PR. Os artefatos locais não têm backup no repositório.
9. **Sem rastro de IA nem do workflow** em commits, título, descrição e comentários de PR, reviews, issues e nomes de branch. Tudo parece escrito por uma pessoa do time.
   - **Proibido:** `Co-Authored-By` de IA, "Generated with", "gerado por/com", 🤖, Claude, Anthropic, GPT, LLM, IA/AI; qualquer arquivo `.md`; `workflow/`, `.claude/`; artigos ("Art. 8.6"); gates (F1–F4, P0–P3); `/feature`, `/bootstrap`; nomes de agente.
   - **Publicação:** sempre pelos modelos limpos de `workflow/github/`, renderizados em `workflow/out/`, nunca pelo artefato cru. Review com as próprias palavras, nunca citando regra.
   - **Imposição:** o `settings.json` desliga a atribuição automática, o `CLAUDE.md` proíbe atribuição acima do padrão da ferramenta e o guard bloqueia o texto com rastro.
