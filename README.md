# nlynyworker

Aplicativo desktop Electron para operação segura de marketing de afiliados.

## O que está implementado

- Dashboard desktop em PT-BR com visão geral, KPIs locais, atividade e estado operacional.
- Central de 23 integrações catalogadas, com status desconectado/pendente/conectado, conta, sincronização e diagnóstico básico.
- Cofre de credenciais usando `safeStorage` do sistema operacional; nenhum segredo é salvo em texto puro.
- Radar manual de produtos com score explicável de 0 a 100 usando desconto comprovado, comissão, avaliação, demanda e estoque.
- Gestão de campanhas com estados persistidos, criação, mudança de status e histórico.
- Copiloto de textos em português brasileiro com identificação comercial e bloqueio conceitual contra alegações não verificadas.
- Piloto automático com modos manual, assistido, semiautomático e automático, orçamento, aprovação obrigatória e parada de emergência.
- Auditoria local de ações e persistência sobrevivendo a reinicializações.
- IPC com `contextIsolation`, `nodeIntegration:false`, CSP e validação de URLs externas HTTPS.
- Login oficial no navegador para Meta, Google/YouTube/Analytics, Pinterest e TikTok usando Authorization Code, `state`, PKCE e callback local em `http://127.0.0.1:43871/oauth/callback`.

## Limitações honestas desta primeira versão

As APIs de Facebook, Instagram, WhatsApp, TikTok, marketplaces, provedores de IA e publicação real exigem OAuth, credenciais, aprovação de aplicativo, políticas e contratos de cada fornecedor. O app não simula essas integrações: elas aparecem como pendentes até que sejam configuradas e validadas. Métricas, vendas, comissões e publicações reais ainda não são apresentadas como se existissem.

Para usar o login oficial, crie um aplicativo no portal de desenvolvedores da plataforma, informe o Client ID no modal de configuração e cadastre exatamente `http://127.0.0.1:43871/oauth/callback` como redirect URI quando o provedor exigir. O usuário será enviado ao domínio oficial, fará login e autorizará as permissões; o app troca o código por token sem receber a senha. Client IDs, permissões, revisão do aplicativo e disponibilidade de escopos continuam sendo responsabilidade de cada plataforma.

Para produção, o próximo ciclo deve adicionar backend/filas, OAuth real por fornecedor, banco de dados remoto opcional, validação de links, conectores de catálogos, testes E2E, rate limiting de API e revisão jurídica/LGPD.

## Build

```bash
npm install
npm start
npm run dist
npm run dist:setup
npm run dist:portable
```

`npm run dist` gera o instalador NSIS e o executável portable. `npm run dist:setup` gera somente o instalador Setup x64 e `npm run dist:portable` gera somente o portable. Em Linux, a geração do instalador Windows exige Wine; neste projeto existe o workflow `.github/workflows/build-windows.yml` para produzir os artefatos em `windows-latest` via GitHub Actions. O instalador continua sem assinatura digital até que um certificado de código Windows seja configurado.

## Aplicativo mobile

O planejamento técnico da versão mobile está em [MOBILE-PLAN.md](MOBILE-PLAN.md). A versão mobile deve usar Expo/React Native como cliente de um backend seguro: Client Secrets e tokens das plataformas não podem ser empacotados no Android ou iOS. O plano separa fundação, OAuth real, operação, testes em dispositivos e publicação. Um preview mobile não será tratado como aplicativo funcional até que esses fluxos sejam testados com contas reais ou de teste autorizadas.

## Tema e atualizações do desktop

O desktop agora possui alternância persistente entre tema claro e escuro no cabeçalho. A preferência é salva nas configurações locais do usuário e continua válida ao reabrir o aplicativo.

O mecanismo de atualização usa `electron-updater` com verificação, download controlado, progresso e reinício para instalar. Por segurança, ele só é ativado em builds empacotados quando `NLYNY_UPDATE_FEED_URL` aponta para um feed HTTPS oficial contendo os artefatos do Windows e o arquivo `latest.yml`. Em desenvolvimento ou antes da publicação desse feed, o botão informa que a atualização automática ainda não está configurada, sem tentar acessar um endereço inventado.

Fluxo de publicação recomendado:

1. Incrementar a versão em `package.json`.
2. Gerar `latest.yml`, o instalador NSIS e o portable com Electron Builder.
3. Publicar os artefatos em um servidor HTTPS ou GitHub Releases.
4. Configurar o feed oficial no ambiente de build com `NLYNY_UPDATE_FEED_URL`.
5. Distribuir uma primeira versão com o atualizador habilitado; os próximos computadores poderão verificar, baixar e instalar versões novas pelo próprio app.

O atualizador não remove os dados locais em `%APPDATA%\\nlynyworker`; configurações e integrações permanecem no perfil do usuário, desde que a desinstalação não seja solicitada com remoção de dados.

## Interface 0.4.0

A interface desktop agora oferece quatro ambientes visuais persistentes: Aurora, Grafite, Papel e Oceano. A seleção fica salva nas preferências locais e respeita `prefers-reduced-motion` para reduzir animações quando o sistema solicitar.

As integrações prioritárias usam um catálogo local de SVGs do Simple Icons, empacotado em `assets/brands.json`, para que as marcas apareçam mesmo sem internet. O fallback de iniciais continua disponível para plataformas sem um símbolo no catálogo.
