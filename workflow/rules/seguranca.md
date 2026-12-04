# Art. 10 — Segurança

1. **Gatilhos de área sensível** (security-reviewer em qualquer tamanho): autenticação/sessão, pagamentos, criptografia/Keystore, dados pessoais, permissões de runtime, componentes `exported`, deep links, WebView, `network_security_config`, armazenamento de tokens, R8, dependência nova.
2. Nunca commitar segredo (API key, token, keystore, `local.properties`, `google-services.json` privado). Segredo vem de variável de ambiente ou secret do CI.
3. Dado sensível em repouso: Keystore, EncryptedSharedPreferences ou DataStore criptografado.
4. HTTPS obrigatório, `cleartextTrafficPermitted=false`, pinning quando o ticket pedir.
5. `exported` justificado; intents e deep links são entrada não confiável.
6. WebView: JavaScript e `addJavascriptInterface` só com justificativa aprovada.
7. Logs sem dado pessoal nem token; nenhum log de debug em release; release com R8.
8. O security-reviewer só reporta. Achado Crítico/Alto bloqueia F4/P3 até ser corrigido ou aceito pelo humano.
