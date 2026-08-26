# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.69
- Build: 189
- Commit de origem: [`5bc922b`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/5bc922b)
- IPA correspondente: `Inter-1.2.69-build-189.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 20 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 4 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback seguro: `Inter-1.2.68-build-188.ipa` — campos editáveis do comprovante; build 185 continua preservada e aprovada
- Versão de referência visual aprovada: `Inter-1.2.61-build-181.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32913489485`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32913489485)
- SHA-256: `b5f4293a39fe649985acd9c97440b1c88a0f01f5c9e96a8be0080d3cf014af38`
- Relatório: [`IPA_AUDIT_1.2.69-build-189.md`](./IPA_AUDIT_1.2.69-build-189.md)

A versão 1.2.69/build 189 ajusta a tipografia do detalhe do comprovante para se aproximar do projeto antigo e corrige o documento para o formato `***.000.000-00`, com três asteriscos no início, seis números centrais e dois dígitos finais visíveis. Os campos continuam editáveis e persistentes; documentos antigos e novos são normalizados para esse padrão. A versão 1.2.68/build 188 permanece preservada como rollback dos campos editáveis, e a 1.2.65/build 185 segue como referência aprovada. O carregamento passou a usar parsing seguro e normalização de dados, e as gravações de registros passaram a ser serializadas e baseadas na referência mais recente, reduzindo o risco de perda por atualizações assíncronas concorrentes. Foram adicionados testes unitários para dados válidos, dados incompletos, status inválido e JSON corrompido.

A identidade visual aprovada e as telas existentes foram preservadas; o detalhe mantém o print como referência e recebeu somente o ajuste de peso tipográfico e máscara solicitado. A IPA foi compilada, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. O teste físico no SideStore ainda precisa ser realizado antes de promover esta build a aprovada.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
