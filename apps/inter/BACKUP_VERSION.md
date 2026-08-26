# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.70
- Build: 190
- Commit de origem: [`03e0692`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/03e0692)
- IPA correspondente: `Inter-1.2.70-build-190.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 20 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 4 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback seguro: `Inter-1.2.69-build-189.ipa` — fonte e máscara CPF/CNPJ; build 185 continua preservada e aprovada
- Versão de referência visual aprovada: `Inter-1.2.61-build-181.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32961360388`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32961360388)
- SHA-256: `0ced8826c2ebd644d7824e9db85eeedb12b5e7cdb24e769927e44540c6e8dbe7`
- Relatório: [`IPA_AUDIT_1.2.70-build-190.md`](./IPA_AUDIT_1.2.70-build-190.md)

A versão 1.2.70/build 190 ajusta a parte superior do comprovante para reproduzir a referência definitiva: cabeçalho, título centralizado, ícones laterais, círculo verde grande, check, espaçamentos, `Pix enviado` e valor centralizado. A versão 1.2.69/build 189 permanece preservada como rollback da correção de fonte e máscara, e a 1.2.65/build 185 segue como referência aprovada. O carregamento passou a usar parsing seguro e normalização de dados, e as gravações de registros passaram a ser serializadas e baseadas na referência mais recente, reduzindo o risco de perda por atualizações assíncronas concorrentes. Foram adicionados testes unitários para dados válidos, dados incompletos, status inválido e JSON corrompido.

A identidade visual aprovada e as telas existentes foram preservadas; somente a composição superior do detalhe foi ajustada conforme a nova referência. A IPA foi compilada, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. O teste físico no SideStore ainda precisa ser realizado antes de promover esta build a aprovada.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
