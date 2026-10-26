# Auditoria da Inter 1.2.89/build 209

## Origem e artefato

- Aplicativo: Inter
- Bundle ID: `com.app.notificacaoios`
- Versão: `1.2.89`
- Build iOS: `209`
- Sistema mínimo: iOS `15.1`
- Executável no pacote: `Inter`
- IPA: [`Inter-1.2.89-build-209.ipa`](./Inter-1.2.89-build-209.ipa)
- Tamanho: `11,223,097` bytes
- SHA-256: `49ecd469330c805a1404b9249e094cc3eab2737c6b3662d61640fae294f8306c`
- GitHub Actions: [execução 40377257886](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/40377257886), concluída com sucesso
- Código da correção: [commit `bc54673`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/bc54673); o workflow foi executado no commit `962211814edadcc24bd3b0a71c60f8c77c0dac0f`, que preserva esse código

## Verificações

- Integridade do arquivo de artefato ZIP: PASS
- Integridade do ZIP IPA: PASS
- `Info.plist` conferido: versão `1.2.89`, build `209`, bundle ID `com.app.notificacaoios`, mínimo iOS `15.1`
- Marcadores do `main.jsbundle`: PASS — “Compartilhar comprovante”, “Realizar novo Pix”, “Quem pagou”, `home-outline` e `EA7100`
- TypeScript (`pnpm check`): PASS
- Testes (`pnpm test`): PASS — 21 aprovados; 1 teste de logout ignorado por configuração existente
- Lint (`pnpm lint`): PASS sem erros — 6 avisos em outros arquivos, fora dos arquivos alterados nesta correção
- Configuração Expo: PASS — versão `1.2.89`, build `209`
- Teste físico no iPhone/SideStore: **pendente**. Esta IPA é uma versão de teste e não está marcada como aprovada fisicamente.

## Alterações nesta versão

Comparada com os vídeos enviados, a tela não exibe a linha “Chave Pix”, que não aparece no original; os dados subjacentes do comprovante não foram apagados. A seção “Quem pagou” e os botões de compartilhar e novo Pix permanecem no conteúdo/layout. O ícone de início passou para o contorno `home-outline`, e foram refinados a posição da primeira seção e os tamanhos dos textos dos botões.

As versões anteriores do backup, incluindo `Inter-1.2.82-build-202.ipa` e a referência geral aprovada `Inter-1.2.65-build-185.ipa`, foram preservadas e não sobrescritas.