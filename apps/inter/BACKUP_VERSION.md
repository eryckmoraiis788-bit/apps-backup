# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.67
- Build: 187
- Commit de origem: [`a69199e`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/a69199e)
- IPA correspondente: `Inter-1.2.67-build-187.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 15 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 4 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback seguro: `Inter-1.2.66-build-186.ipa` — teste físico anterior da aba Comprovantes; build 185 continua preservada e aprovada
- Versão de referência visual aprovada: `Inter-1.2.61-build-181.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32907555035`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32907555035)
- SHA-256: `a80fd783f4f518ce6c4267ba1fef01e604a5fa9ba10c1aa66b66a41a1247a3da`
- Relatório: [`IPA_AUDIT_1.2.67-build-187.md`](./IPA_AUDIT_1.2.67-build-187.md)

A versão 1.2.67/build 187 corrige a fidelidade da tela de detalhe do comprovante. Ela usa a hora real da emissão imediata ou o horário programado do agendamento, mostra a data completa no formato do print e gera um ID visual determinístico iniciado por `E004`. A escala do círculo verde, check, cabeçalho, espaçamentos e botões foi ajustada para se aproximar da referência. A versão 1.2.66/build 186 permanece preservada como rollback da implementação da aba Comprovantes, e a 1.2.65/build 185 segue como referência aprovada. O carregamento passou a usar parsing seguro e normalização de dados, e as gravações de registros passaram a ser serializadas e baseadas na referência mais recente, reduzindo o risco de perda por atualizações assíncronas concorrentes. Foram adicionados testes unitários para dados válidos, dados incompletos, status inválido e JSON corrompido.

A identidade visual aprovada e as telas existentes foram preservadas; somente o detalhe do comprovante foi ajustado. A IPA foi compilada, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. O teste físico no SideStore ainda precisa ser realizado antes de promover esta build a aprovada.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
