# Verificação da especificação

## Implementado nesta versão

- [x] App desktop Electron com nome `nlynyworker`.
- [x] Dashboard e navegação modular.
- [x] Catálogo central de integrações sem simular conexões.
- [x] Persistência local e auditoria.
- [x] Cofre de credenciais com criptografia do sistema.
- [x] Radar de produtos e score 0–100 explicável.
- [x] Gestão de campanhas e estados.
- [x] Gerador de rascunhos publicitários PT-BR com identificação comercial.
- [x] Piloto automático com modos, orçamento, aprovação e parada de emergência.
- [x] Controles básicos de segurança Electron e CSP.

## Parcial / depende de credenciais e APIs oficiais

- [ ] OAuth e publicação real por Facebook, Instagram, WhatsApp, Telegram, Pinterest, TikTok, YouTube, Threads.
- [ ] APIs e sincronização real de Shopee, Amazon, Mercado Livre, AliExpress, Magalu, Hotmart, Kiwify, Eduzz, Monetizze, Awin e Admitad.
- [ ] Provedores de IA, geração de imagens/vídeos, roteamento de modelos e controle de custos por provedor.
- [ ] Métricas reais de vendas, comissões, conversões, ROI e atribuição.
- [ ] Filas/workers/agendador remoto, webhooks e recuperação distribuída.
- [ ] Site público de ofertas, SEO, sitemap e domínio.
- [ ] Testes A/B baseados em dados reais.

## Próximo ciclo recomendado

1. Definir os provedores prioritários e fornecer credenciais via cofre.
2. Implementar um conector oficial por vez, começando por um programa de afiliados e Meta Pages.
3. Adicionar banco remoto, filas idempotentes e serviço de scheduler.
4. Criar testes unitários, integração, E2E, segurança e recuperação.
5. Rodar build Windows em CI/Windows para gerar o instalador NSIS e o pacote portable.
