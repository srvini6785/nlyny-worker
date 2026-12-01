# Relatório de segurança — nlynyworker

## Escopo e estado

A análise cobre o aplicativo desktop Electron local em `/src`, o armazenamento JSON local e a ponte IPC. O sistema ainda não é uma plataforma SaaS multiusuário e não deve ser liberado para produção como serviço de publicação financeira. Não foram usados dados reais, credenciais de produção ou testes contra plataformas externas.

## Controles aplicados

O Electron usa `contextIsolation`, `sandbox`, `nodeIntegration:false` e uma Content Security Policy restritiva. O preload expõe apenas operações nomeadas; o renderer não recebe acesso direto a Node. A abertura de links externos exige HTTPS e allowlist de hosts oficiais.

As credenciais de integração são recebidas pelo processo principal e armazenadas por `safeStorage` do sistema operacional. Elas não retornam ao renderer, não são incluídas no estado exibido e não são enviadas aos modelos. O arquivo local é salvo com permissão restrita quando suportado pelo sistema.

A auditoria registra ator local, resultado, correlação, hash anterior e hash SHA-256 do evento. A central SOC verifica a cadeia e exibe falhas históricas sem transformar o resultado em pontuação artificial.

O piloto automático tem parada de emergência, aprovação obrigatória, limite financeiro e estados persistentes. Nenhuma publicação real é executada sem um conector oficial implementado e autorizado.

## Superfície de ataque identificada

A superfície atual inclui entradas de formulários, dados de produtos, nomes de contas, credenciais recebidas pelo modal, navegação para documentação, arquivos do pacote Electron e o estado JSON local. Não existe endpoint HTTP de backend no app atual, nem webhook, fila remota ou callback OAuth implementado.

## Modelagem resumida

| Ameaça | Impacto | Controle atual | Estado |
|---|---|---|---|
| XSS/HTML injection no renderer | Alto | Escape de valores dinâmicos, CSP, isolamento | Parcialmente coberto |
| Exposição de token ao renderer | Crítico | Segredos somente no processo principal + safeStorage | Coberto no escopo local |
| Open redirect/URL maliciosa | Alto | HTTPS + allowlist de documentação | Coberto no escopo local |
| Adulteração de auditoria | Alto | Hash encadeado e verificação SOC | Coberto para novos eventos |
| Prompt injection via catálogo | Alto | Conteúdo externo não executa comandos; ações ainda não autônomas | Parcial |
| IDOR/BOLA/RBAC | Crítico | Não há multiusuário/backend no app local | Não aplicável localmente; bloqueia SaaS |
| OAuth state/PKCE/nonce | Crítico | Não há callback OAuth real ainda | Pendente |
| SSRF/webhook financeiro | Crítico | Não há fetch de URL arbitrária nem endpoint webhook | Bloqueado por ausência de backend |
| Fraude de comissão/métrica | Crítico | Painel não inventa dados e não aceita webhook | Pendente para integração real |
| Dependência vulnerável | Alto | lockfile e `npm audit` executado | Requer correção antes de produção |

## Testes executados

Foram executados `node --check` nos três arquivos JavaScript, inspeção de padrões perigosos (`eval`, `new Function`, `child_process`, shell inseguro e localStorage), empacotamento Electron Windows x64 em modo de diretório e inspeção do conteúdo do `app.asar`. O Electron foi atualizado para `45.5.0` e o Electron Builder para `26.18.0`. O scan de runtime com `npm audit --omit=dev` retornou zero vulnerabilidades; o scan completo ainda reporta seis moderadas em ferramentas de build transitivas, que permanecem como risco de pipeline e devem ser acompanhadas. O pacote ainda depende de execução em Windows/CI Windows para gerar um instalador NSIS completo; o ambiente Linux não possui Wine.

## Riscos residuais e bloqueios de produção

Ainda faltam autenticação MFA/passkeys, backend com RBAC/ABAC, isolamento multi-tenant, OAuth Authorization Code + PKCE, rotação/revogação de tokens, webhooks assinados, banco transacional, filas idempotentes, uploads sandboxed, SCA/SBOM no CI, backup testado, red team automatizado e conectores oficiais por plataforma. Esses itens não devem ser marcados como concluídos sem infraestrutura, contas sintéticas e evidência.

## Critério de liberação

O aplicativo está adequado para desenvolvimento local controlado e configuração inicial de integrações, mas **não está aprovado para produção autônoma ou publicação financeira**. A liberação deve permanecer bloqueada até os riscos críticos acima terem implementação e testes de regressão correspondentes.
