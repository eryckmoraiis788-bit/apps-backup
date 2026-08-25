# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de referência atual: 1.2.64
- Build: 184
- Commit de origem: [`ce2f7d8`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/ce2f7d8)
- IPA correspondente: `Inter-1.2.64-build-184.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 8 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 4 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: aprovada pelo usuário; passou em abertura, persistência, modelos, histórico, notificações, agendamento e cancelamento
- Rollback histórico aprovado: `Inter-1.2.63-build-183.ipa`
- Versão de referência visual aprovada: `Inter-1.2.61-build-181.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32894384278`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32894384278)
- SHA-256: `f602ef18b7952e30672771ca037f7a5f407f67324e09f9a02bed3956fd757d75`
- Relatório: [`IPA_AUDIT_1.2.64-build-184.md`](./IPA_AUDIT_1.2.64-build-184.md)

A versão 1.2.64/build 184 contém o reforço da persistência local dos registros de notificações. O carregamento passou a usar parsing seguro e normalização de dados, e as gravações de registros passaram a ser serializadas e baseadas na referência mais recente, reduzindo o risco de perda por atualizações assíncronas concorrentes. Foram adicionados testes unitários para dados válidos, dados incompletos, status inválido e JSON corrompido.

Não houve alteração na identidade visual aprovada, no ícone, nas cores ou no layout. A IPA foi compilada, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. A versão foi instalada no SideStore e aprovada pelo usuário no teste físico completo. Ela passa a ser a nova referência do aplicativo; a versão 1.2.63/build 183 continua preservada como rollback histórico aprovado.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
