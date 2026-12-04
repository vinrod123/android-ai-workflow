# Art. 9 — Testes

## 9.1 Escrita
AAA · um motivo para falhar · asserções que dizem esperado e obtido · nome `should <comportamento> when <condição>` · isolado, rápido e determinístico (sem rede, sem relógio real, sem depender de ordem) · fakes em vez de mocks complexos · cobertura por comportamento, não por % de linhas · teste instável ou duplicado é removido · testar o resultado, nunca "chamou o método X?".

## 9.2 Pirâmide e onde cada teste mora
Maioria unitária, alguns de integração, poucos E2E (só jornadas críticas).
- `domain`: UseCases com repositórios fake (JVM).
- `presentation`: ViewModel (intent → state/effect, com Turbine) + Compose UI Test no `Screen` stateless.
- `data`: repositório com fontes fake, Room in-memory, MockWebServer.

## 9.3 Rastreabilidade e caracterização
- Todo teste referencia o AC **no nome**, nunca em comentário. AC sem teste bloqueia o P2.
  - `test/` (JVM): pode usar backticks, ex.: `` `should show empty state when list is empty (AC-3)` ``.
  - `androidTest/`: sem espaços nem parênteses (o Android só aceita a partir da API 30), ex.: `ac3_shouldShowEmptyState_whenListIsEmpty`.
- Área alterada sem testes: primeiro testes de **caracterização** (travam o comportamento atual e passam), depois os RED.
