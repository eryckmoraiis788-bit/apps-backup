# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.76
- Build: 196
- Commit de origem: [`003c12d`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/003c12d)
- IPA correspondente: `Inter-1.2.76-build-196.ipa`
- Auditoria estrutural: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 21 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 3 warnings preexistentes
- Expo Doctor: 18/18 verificações aprovadas
- Validação física desta versão: pendente de instalação e teste pelo usuário
- Rollback imediato: `Inter-1.2.75-build-195.ipa` — pacote de teste anterior; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.74-build-194.ipa` — parte inferior
- Rollback histórico: `Inter-1.2.73-build-193.ipa` — tipografia e geometria
- Rollback histórico: `Inter-1.2.72-build-192.ipa` — ícones nativos e área segura
- Rollback histórico: `Inter-1.2.71-build-191.ipa` — versão anterior do detalhe
- Rollback histórico: `Inter-1.2.70-build-190.ipa` — topo do comprovante
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`
- Versão de referência geral aprovada: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`32986610649`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32986610649)
- SHA-256: `e4d1679d3e311247d20270dbb921cd1685899af0e4da7d59d658fe1c8366cb2a`
- Relatório: [`IPA_AUDIT_1.2.76-build-196.md`](./IPA_AUDIT_1.2.76-build-196.md)

A versão 1.2.76/build 196 é a compilação nativa da correção solicitada para a máscara e os botões. A máscara normaliza documentos para três asteriscos iniciais, seis números centrais variáveis e dois asteriscos finais, no formato `***.484.813-**`, inclusive para comprovantes antigos carregados do armazenamento. `Compartilhar comprovante` é visualmente laranja, permanece sem ação funcional e não recebe opacidade automática. `Realizar novo Pix` usa fundo branco, contorno laranja claro, largura total interna e texto centralizado.

A IPA foi compilada pela Action 32986610649, passou na auditoria estrutural e contém os marcadores da máscara e dos dois botões no `main.jsbundle`. A validação física no SideStore ainda está pendente; portanto, esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.75/build 195, 1.2.74/build 194, 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-mask-buttons-1.2.75-build-195`.
