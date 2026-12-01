# Plano mobile do nlynyworker

## Objetivo

Criar uma aplicação mobile para Android e iOS que permita acompanhar e operar o nlynyworker com segurança, sem transformar o telefone em um lugar para armazenar Client Secrets, senhas ou tokens em texto puro. O mobile será um cliente autenticado de um backend central, enquanto o Electron continuará sendo o centro administrativo avançado.

## Arquitetura proposta

- **Aplicativo:** Expo Router, React Native, TypeScript e NativeWind.
- **Backend:** API autenticada com sessões de curta duração, refresh token rotativo, rate limiting e filas para sincronizações.
- **Banco:** PostgreSQL/MySQL transacional para usuários, organizações, integrações, campanhas, produtos, eventos e auditoria.
- **Segredos:** cofre server-side; o celular recebe apenas dados mínimos e tokens de sessão, nunca Client Secret de Meta, Google, TikTok, Pinterest ou marketplaces.
- **Jobs:** worker separado para OAuth callback, sincronização de catálogos, métricas, publicação autorizada e renovação de tokens.
- **Notificações:** push para autorização concluída, erro de sincronização, aprovação pendente, orçamento atingido e venda confirmada por fonte oficial.

## Telas do MVP funcional

1. **Acesso e segurança:** login, recuperação, MFA/passkey quando disponível, seleção de organização e encerramento de sessões.
2. **Visão geral:** plataformas conectadas, campanhas, tarefas pendentes, alertas e dados confirmados.
3. **Integrações:** lista de provedores, status, permissões, expiração, revogação e botão de conexão que abre o navegador oficial usando deep link seguro.
4. **Tutorial:** passo a passo específico da plataforma, redirect URI, permissões, revisão e diagnóstico de erros.
5. **Radar:** oportunidades cadastradas, filtros, evidências, comissão informada pela fonte e aprovação manual.
6. **Campanhas:** criação, conteúdo em rascunho, checklist de conformidade, aprovação e status de publicação.
7. **Estúdio:** copy assistida, variações, mídia, identificação comercial e histórico de prompts/resultados.
8. **Distribuição:** fila, canal autorizado, prévia, aprovação humana, agendamento e logs de retorno.
9. **Vendas e comissões:** somente eventos confirmados por fonte oficial, com distinção entre confirmado, estimado e indisponível.
10. **Aprendizado:** comparação de campanhas baseada em métricas reais, sem fabricar conversão ou ROI.
11. **Segurança:** dispositivos, sessões, auditoria encadeada, limites, parada de emergência e revogação.

## Fluxo OAuth mobile

1. O usuário toca em **Conectar** no celular.
2. O backend cria `state`, PKCE e uma tentativa de conexão com expiração curta.
3. O app abre o domínio oficial usando navegador do sistema ou AppAuth; nunca captura senha.
4. O provedor retorna ao universal link/app link HTTPS ou deep link registrado.
5. O backend troca o código pelo token e armazena o segredo no cofre server-side.
6. O aplicativo recebe apenas o resultado sanitizado: conta, escopos, status e expiração aproximada.
7. A tela oferece teste de conexão e revogação.

## Fases de entrega

### Fase 1 — Fundação

- Inicializar Expo Router com identificadores Android/iOS.
- Criar autenticação, organizações, sessões e permissões.
- Implementar API tipada, migrações e auditoria.
- Configurar ícone, splash, deep links e ambientes de desenvolvimento/staging/produção.

### Fase 2 — Integrações

- Migrar o catálogo de integrações do Electron para o backend.
- Implementar OAuth real por provedor com adaptadores separados.
- Adicionar renovação, expiração, revogação, consentimento e tratamento de erros.
- Criar testes com contas de teste e sandbox onde o provedor oferecer.

### Fase 3 — Operação

- Radar, produtos, campanhas, copy, aprovação e filas.
- Webhooks e sincronizações idempotentes.
- Métricas com origem, timestamp, período e status de confirmação.
- Push notifications e ações seguras no celular.

### Fase 4 — Qualidade e publicação

- Testes unitários, integração, E2E e testes em dispositivos reais.
- Verificação de acessibilidade, modo offline somente para leitura, consumo de rede e crash reporting sem segredos.
- Revisão LGPD, política de privacidade, termos e permissões mínimas.
- Build Android AAB/APK e iOS TestFlight via EAS/CI; publicação somente após validação real.

## Regras de segurança

- Nunca pedir senha de uma rede social dentro do app.
- Nunca receber ou armazenar cookies de sessão.
- Nunca colocar Client Secret em bundle mobile, logs, analytics ou notificações.
- Usar PKCE, state anti-CSRF, redirect allowlist, nonce quando aplicável e refresh-token rotation.
- Separar tenant/organização em toda consulta e aplicar RBAC no backend.
- Exigir aprovação humana antes de qualquer publicação ou gasto, conforme configuração.
- Registrar quem autorizou, qual escopo foi concedido, origem, horário e revogação.

## Critérios para chamar o mobile de funcional

O app só será considerado funcional quando houver backend implantado, login real, integração testada com contas de teste, OAuth concluído no Android e iOS, sincronização verificável, tratamento de expiração/revogação, auditoria, testes automatizados e builds reais assinados. A interface sozinha ou um Expo Preview não comprovam esses critérios.
