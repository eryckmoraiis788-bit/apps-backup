# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.66
- Build: 186
- Commit de origem: [`0a9e6f5`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/0a9e6f5)
- IPA correspondente: `Inter-1.2.66-build-186.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 13 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 4 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback seguro aprovado: `Inter-1.2.65-build-185.ipa`
- Versão de referência visual aprovada: `Inter-1.2.61-build-181.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32905785782`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32905785782)
- SHA-256: `358f1e1ee053d9eda3d3ccbe37655e523e2bfcf9d08d46817ca0aa1f0fd2add0`
- Relatório: [`IPA_AUDIT_1.2.66-build-186.md`](./IPA_AUDIT_1.2.66-build-186.md)

A versão 1.2.66/build 186 adiciona a aba **Comprovantes** imediatamente à direita de **Agendar** e antes de **Ajustes**. Ela salva localmente comprovantes das notificações imediatas e dos agendamentos entregues, apresenta a tela de detalhe inspirada no print fornecido pelo usuário e mantém o compartilhamento visível, porém inativo. A versão 1.2.65/build 185 permanece como referência aprovada e rollback seguro. O carregamento passou a usar parsing seguro e normalização de dados, e as gravações de registros passaram a ser serializadas e baseadas na referência mais recente, reduzindo o risco de perda por atualizações assíncronas concorrentes. Foram adicionados testes unitários para dados válidos, dados incompletos, status inválido e JSON corrompido.

A identidade visual aprovada e as telas existentes foram preservadas; a nova aba segue a paleta e o padrão do aplicativo, enquanto o detalhe reproduz a referência enviada. A IPA foi compilada, passou na auditoria estrutural, no teste de integridade ZIP, no TypeScript, nos testes automatizados, no lint sem erros e no Expo Doctor 18/18. O teste físico no SideStore ainda precisa ser realizado antes de promover esta build a aprovada.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback.
