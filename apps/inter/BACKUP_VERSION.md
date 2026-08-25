# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.68
- Build: 188
- Commit de origem: [`3f6739c`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/3f6739c)
- IPA correspondente: `Inter-1.2.68-build-188.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 20 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 4 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback seguro: `Inter-1.2.67-build-187.ipa` — correção visual anterior; build 185 continua preservada e aprovada
- Versão de referência visual aprovada: `Inter-1.2.61-build-181.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32911547414`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32911547414)
- SHA-256: `c2b55d7b292a949789807b41acaeb3827774070f1f0c047bd846a5251c6b9f72`
- Relatório: [`IPA_AUDIT_1.2.68-build-188.md`](./IPA_AUDIT_1.2.68-build-188.md)

A versão 1.2.68/build 188 adiciona edição persistente aos dados do comprovante. O valor, o nome de quem recebeu, o CPF/CNPJ mascarado e a instituição podem ser tocados e editados. O nome inicial é extraído da notificação, os números centrais do documento são novos a cada comprovante e a instituição começa como **Cloudwalk Ip LTDA**. A versão 1.2.67/build 187 permanece preservada como rollback da correção visual, e a 1.2.65/build 185 segue como referência aprovada. O carregamento passou a usar parsing seguro e normalização de dados, e as gravações de registros passaram a ser serializadas e baseadas na referência mais recente, reduzindo o risco de perda por atualizações assíncronas concorrentes. Foram adicionados testes unitários para dados válidos, dados incompletos, status inválido e JSON corrompido.

A identidade visual aprovada e as telas existentes foram preservadas; o detalhe mantém o print como referência e ganhou somente os campos editáveis solicitados. A IPA foi compilada, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. O teste físico no SideStore ainda precisa ser realizado antes de promover esta build a aprovada.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
