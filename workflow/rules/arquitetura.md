# Art. 8 — Arquitetura, stack e regras de código (obrigatórias em projeto novo)

## 8.1 SOLID
- **S:** um motivo para mudar. ViewModel orquestra; UseCase tem uma regra; Repository coordena fontes; DataSource fala com uma fonte.
- **O:** estender com novas implementações de interface, não com `when` crescente.
- **L:** toda implementação de repositório e fonte pode ser trocada por um fake nos testes.
- **I:** interfaces pequenas (`UserReader`, `UserWriter`) quando os consumidores usam partes diferentes.
- **D:** depender de interfaces do domínio, tudo por injeção.

## 8.2 Clean Architecture: `presentation → domain ← data`
- **domain:** Kotlin puro (módulo JVM, zero `android.*`). Modelos, interfaces de repositório, UseCases (`operator fun invoke`).
- **data:** implementa o domínio. DTOs, entidades Room, mappers, Retrofit, DataSources. Exceção de infraestrutura vira `Result` ou erro de domínio.
- **presentation:** ViewModel + Compose, modelos de UI e mappers domínio → UI.
- Cada camada tem seus modelos: DTO e entidade nunca chegam à UI.

## 8.3 MVVM + MVI
- Um único `StateFlow<UiState>` (`data class` imutável); `UiIntent` (`sealed interface`) com entrada única `onIntent(intent)`; `UiEffect` de uma vez (navegação, snackbar) via `Channel` exposto como `Flow`.
- Transições por funções puras `reduce(state, resultado) -> state`.
- `XxxRoute` (stateful, `collectAsStateWithLifecycle`) + `XxxScreen(state, onIntent)` (stateless, com preview).
- Proibido: vários `StateFlow` soltos por tela, regra de negócio em Composable, Composable chamando repositório.

## 8.4 Modularização
`:app` (só composição) · `:build-logic` (convention plugins) · `:core:common` · `:core:designsystem` · `:core:ui` · `:core:network` · `:core:database` · `:core:datastore` · `:core:testing` (MainDispatcherRule, fakes) · `:feature:<nome>:domain` (JVM) · `:feature:<nome>:data` → domain · `:feature:<nome>:presentation` → domain.
- A regra de dependência é garantida pelo Gradle: `presentation` não enxerga `data`.
- Feature não depende da `presentation` de outra; navegação por contratos de rota. Ligação data ↔ domain via Hilt (`@Binds`).

## 8.5 Bibliotecas
Kotlin · Coroutines + Flow · Compose + Material 3 · Navigation Compose (type-safe, Kotlinx Serialization) · Hilt · Retrofit + OkHttp + Kotlinx Serialization · Room · DataStore · Coil · Timber (sem log em release) · Gradle KTS + version catalog + convention plugins · Android Lint + ktlint + detekt · Testes: JUnit 4, coroutines-test, Turbine, Truth, Compose UI Test, Robolectric, MockK só em fronteira externa.
- Versão estável mais recente, **só** no `libs.versions.toml`.
- Biblioteca fora da lista: ADR aprovado + security-reviewer. Trocar uma da lista: emenda.

## 8.6 Regras de código
1. Sem `GlobalScope`, sem bloquear a main thread; dispatchers injetados.
2. Sem `!!` em produção.
3. Strings em `strings.xml`.
4. Acessibilidade: `contentDescription`, alvo ≥ 48dp, contraste AA, fonte escalada, TalkBack.
5. Lint, ktlint e detekt sem nova supressão injustificada.
6. **Zero comentários** (`//`, `/* */`, KDoc) em produção e testes, em `.kt` e `.kts`. Precisou explicar? Extraia função ou variável com nome que diga o porquê.
7. **Nomes que revelam intenção:**
   - tipos são substantivos claros, nunca `Manager`, `Helper`, `Utils`, `Data` ou `Info`;
   - funções são verbos; booleanos são perguntas (`isExpired`, `canRetry`);
   - sem abreviação (`usr`, `tmp`) e sem letra solta (exceto `i` em laço curto e `it`);
   - constantes no lugar de números e strings mágicos;
   - um conceito, uma palavra (não misture `get`, `fetch` e `load`);
   - funções pequenas, até 3 parâmetros. **Exceção:** `@Composable` segue a convenção do Compose (`modifier` primeiro, os demais com padrão);
   - `PascalCase` para tipos, `camelCase` para funções e variáveis, `SCREAMING_SNAKE_CASE` para constantes.
8. Não contam como comentário: `@Suppress` justificado no review e `//` dentro de string (ex.: URL).

## 8.7 Projeto existente
As convenções reais do `ARCHITECTURE.md` vencem 8.1 a 8.6; divergências são informação, não defeito. Migrar é um ticket próprio, com ADR. **Exceção:** 8.6.6 a 8.6.8 valem em todo código escrito ou alterado pelos agentes; o código antigo fora do ticket não é mexido.
