# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de referência atual: 1.2.65
- Build: 185
- Commit de origem: [`b083755`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/b083755)
- IPA correspondente: `Inter-1.2.65-build-185.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 10 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 4 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: aprovada pelo usuário; passou em imagem, preview, notificação com anexo, agendamento, cancelamento e reabertura
- Rollback histórico aprovado: `Inter-1.2.64-build-184.ipa`
- Versão de referência visual aprovada: `Inter-1.2.61-build-181.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32899599671`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32899599671)
- SHA-256: `43285b36600c2bdcb50eb85fb36c9ceb4c0962e8658087434e60f98b61c097bb`
- Relatório: [`IPA_AUDIT_1.2.65-build-185.md`](./IPA_AUDIT_1.2.65-build-185.md)

A versão 1.2.65/build 185 contém a gestão conservadora do cache de imagens anexadas, com retenção de sete dias, proteção de URIs em uso e adiamento da limpeza quando há agendamento pendente com imagem. A versão 1.2.64/build 184 permanece preservada como rollback histórico seguro. O carregamento passou a usar parsing seguro e normalização de dados, e as gravações de registros passaram a ser serializadas e baseadas na referência mais recente, reduzindo o risco de perda por atualizações assíncronas concorrentes. Foram adicionados testes unitários para dados válidos, dados incompletos, status inválido e JSON corrompido.

Não houve alteração na identidade visual aprovada, no ícone, nas cores ou no layout. A IPA foi compilada, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. A versão foi instalada no SideStore e aprovada pelo usuário no teste físico completo, incluindo imagem, preview, notificação com anexo, agendamento, cancelamento e reabertura.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
