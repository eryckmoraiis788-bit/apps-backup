# Manifesto do backup Inter

- Aplicativo: Inter
- Versão de teste atual: 1.2.89
- Build: 209
- Commit da correção de código: [`bc54673`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/bc54673)
- Commit no qual o workflow foi executado: [`9622118`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/9622118)
- IPA correspondente: `Inter-1.2.89-build-209.ipa`
- Auditoria estrutural/ZIP: PASS
- TypeScript: PASS
- Testes automatizados: PASS — 21 testes; 1 teste de logout ignorado por configuração existente
- Lint: PASS sem erros — 6 avisos em arquivos fora desta correção
- Expo Doctor: não executado nesta atualização
- Validação física desta versão: pendente de instalação e teste no iPhone/SideStore
- Versão anterior preservada: `Inter-1.2.82-build-202.ipa` — teste físico também pendente
- Referência geral aprovada no iPhone: `Inter-1.2.65-build-185.ipa`
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`40377257886`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/40377257886)
- SHA-256: `49ecd469330c805a1404b9249e094cc3eab2737c6b3662d61640fae294f8306c`
- Relatório: [`IPA_AUDIT_1.2.89-build-209.md`](./IPA_AUDIT_1.2.89-build-209.md)
- Rollback seguro fisicamente aprovado: `Inter-1.2.65-build-185.ipa`
- Rollback anterior: `Inter-1.2.80-build-200.ipa` — tentativa de grade determinística; preservado porque os valores continuaram abaixo dos rótulos no iPhone
- Rollback anterior: `Inter-1.2.79-build-199.ipa` — centralização do botão; permanece preservado e ainda não aprovado fisicamente
- Rollback anterior: `Inter-1.2.78-build-198.ipa` — correção estrutural inferior
- Rollback anterior: `Inter-1.2.77-build-197.ipa` — revisão fina inferior
- Rollback anterior: `Inter-1.2.76-build-196.ipa` — máscara e botões
- Rollback histórico: `Inter-1.2.75-build-195.ipa` — pacote de teste anterior
- Rollback histórico: `Inter-1.2.74-build-194.ipa` — parte inferior
- Rollback histórico: `Inter-1.2.73-build-193.ipa` — tipografia e geometria
- Rollback histórico: `Inter-1.2.72-build-192.ipa` — ícones nativos e área segura
- Rollback histórico: `Inter-1.2.71-build-191.ipa` — versão anterior do detalhe
- Rollback histórico: `Inter-1.2.70-build-190.ipa` — topo do comprovante
- Rollback de fonte/máscara: `Inter-1.2.69-build-189.ipa`

## Versão anterior preservada — Inter 1.2.82/build 202

- IPA: `Inter-1.2.82-build-202.ipa` — validação física pendente
- Bundle ID: `com.app.notificacaoios`
- Sistema mínimo: iOS 15.1
- GitHub Action: [`33020848587`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/33020848587)
- SHA-256: `b0efb0aa232637c255757dbe38f1c3091d4889686606e93e8e9540386df6e0cd`
- Relatório: [`IPA_AUDIT_1.2.82-build-202.md`](./IPA_AUDIT_1.2.82-build-202.md)

A versão 1.2.89/build 209 é a versão de teste atual após comparar o aplicativo com os vídeos do comprovante original. A interface não mostra a linha `Chave Pix`, que não aparece na referência; a seção `Quem pagou` e os botões de ação permanecem. Foram refinados o ícone de início, a posição da primeira seção e os tamanhos dos textos dos botões. Os dados subjacentes do comprovante e os arquivos históricos foram preservados.

A IPA foi compilada pela Action 40377257886 e passou na auditoria estrutural. O `Info.plist` confirma bundle ID `com.app.notificacaoios`, versão 1.2.89, build 209 e iOS mínimo 15.1; o `main.jsbundle` contém os dois botões, `Quem pagou`, `home-outline` e a cor `EA7100`. A validação física no SideStore ainda está pendente; esta build é de teste e não deve ser chamada de aprovada.

As versões 1.2.81/build 201, 1.2.80/build 200, 1.2.79/build 199, 1.2.78/build 198, 1.2.77/build 197, 1.2.76/build 196, 1.2.75/build 195, 1.2.74/build 194, 1.2.73/build 193, 1.2.72/build 192, 1.2.71/build 191, 1.2.70/build 190, 1.2.69/build 189, 1.2.68/build 188, 1.2.67/build 187, 1.2.66/build 186 e as versões anteriores continuam preservadas. A Inter 1.2.65/build 185 permanece como referência geral aprovada no iPhone. Nenhum arquivo anterior foi removido ou sobrescrito.

A versão 1.2.63/build 183 permanece intacta como rollback aprovado pelo usuário, com abertura, notificações, permissão, imagem, modelos, agendamento e persistência já validados no iPhone. As versões 1.2.62/build 182 e 1.2.61/build 181 também permanecem preservadas como histórico e rollback. O checkpoint desta revisão é `before-receipt-spacing-1.2.81-build-201`, e os checkpoints anteriores `before-receipt-recipient-rows-1.2.80-build-200` e `before-receipt-recipient-grid-1.2.79-build-199` permanecem preservados.
