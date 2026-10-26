# Auditoria da Inter 1.2.90/build 210

## Origem e artefato

- Aplicativo: Inter
- Bundle ID: `com.app.notificacaoios`
- Versão: `1.2.90`
- Build iOS: `210`
- Sistema mínimo: iOS `15.1`
- IPA: [`Inter-1.2.90-build-210.ipa`](./Inter-1.2.90-build-210.ipa)
- Tamanho: `11,229,800` bytes
- SHA-256: `e054d94023b180816161d1c24ce7419a7ea9287029934ae58db5cb52a249553e`
- GitHub Actions: [execução 40383659797](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/40383659797), concluída com sucesso
- Código-fonte: [commit `b0cc5b9`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/b0cc5b9c960865df254c97a0de2c9d9123bfaee9)
- Arquivo gerado pelo workflow: `notificacao-ios-sidestore.ipa`

## Verificações

- Arquivo ZIP do artefato da Action: PASS — teste `unzip -t`
- Integridade interna da IPA: PASS — `ZipFile.testzip()` sem membro corrompido
- `Info.plist`: PASS — bundle ID, versão, build e mínimo iOS conferidos
- Bundle JavaScript Hermes: PASS — textos e ações em UTF-8/UTF-16; confirmado “Pix recebido”, “Sobre a transação”, “Quem enviou”, “Devolver Pix”, “Adicionar descrição”, cópia do ID e aviso de demonstração sem movimentação financeira
- TypeScript (`pnpm check`): PASS
- Testes (`pnpm test`): PASS — 22 aprovados; 1 teste de logout ignorado por configuração existente
- Lint (`pnpm lint`): PASS sem erros — 6 avisos preexistentes em outras telas/arquivos
- Configuração Expo: PASS — versão `1.2.90`, build iOS `210`
- Sincronização local do código: PASS — os 152 arquivos rastreados conferem com as cópias na raiz do `apps-backup` e em `apps/inter`
- Teste físico no iPhone/SideStore: **pendente**. Esta IPA é uma build de teste, ainda não aprovada fisicamente.

## Alterações do Pix recebido

A tela de Pix recebido foi separada visualmente do comprovante enviado, com cabeçalho “Pix recebido”, navegação de voltar e ajuda, seta para baixo, valor e remetente, categoria editável localmente, data/hora/ID, cópia do ID, descrição local editável, dados de quem enviou e ação inferior “Devolver Pix”. A tela de Pix enviado mantém sua apresentação e botões anteriores.

Categoria e descrição ficam salvas no armazenamento local do aplicativo junto ao comprovante. A ação “Devolver Pix” é **somente demonstrativa**: exibe um aviso e não inicia devolução nem movimenta dinheiro. Não há integração bancária implementada por esta alteração.

A versão anterior 1.2.89/build 209 e os rollbacks históricos permanecem preservados.
