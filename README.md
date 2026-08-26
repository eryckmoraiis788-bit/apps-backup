# Apps Backup

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para comparação e reversão.

## Versão de teste atual

A versão de teste atual é a **Inter 1.2.71/build 191**, gerada a partir do commit [`9b40670`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/9b40670). Ela corrige os ícones da seta de voltar, casa e check com SF Symbols nativos no iPhone, deixa a faixa superior branca, remove os lápis extras e mantém a parte superior do comprovante alinhada à referência antiga. Os campos continuam editáveis e persistentes. A identidade visual aprovada, o ícone, as cores e o layout das telas existentes foram preservados.

A IPA está em [`apps/inter/Inter-1.2.71-build-191.ipa`](./apps/inter/Inter-1.2.71-build-191.ipa). O [relatório técnico](./apps/inter/IPA_AUDIT_1.2.71-build-191.md) registra a auditoria do pacote, e o [manifesto](./apps/inter/BACKUP_VERSION.md) contém o hash e o estado de validação.

A [GitHub Action 32965145173](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32965145173) terminou com sucesso. A IPA passou no teste de integridade ZIP, contém `Inter.app`, executável, `main.jsbundle`, ícone nativo e `Info.plist`, e foi gerada com bundle ID `com.app.notificacaoios` e iOS mínimo 15.1. O TypeScript e os 20 testes automatizados passaram, o lint terminou sem erros e o Expo Doctor registrou **18/18 verificações aprovadas**. SHA-256: `1009b0554857f72182bd9f89d5f61103a607ce177902636dfa2d399a749f6271`.

A IPA 1.2.71/build 191 foi compilada, auditada e arquivada, mas ainda aguarda instalação e comparação no SideStore. Até essa confirmação, a **Inter 1.2.70/build 190** permanece como rollback imediato do topo do comprovante, a **Inter 1.2.69/build 189** permanece como rollback da correção de fonte e máscara, e a **Inter 1.2.65/build 185** continua como referência aprovada.

## Rollbacks preservados

A **Inter 1.2.65/build 185** permanece preservada como rollback seguro aprovado no iPhone. A **Inter 1.2.63/build 183** continua preservada como rollback histórico aprovado. A **Inter 1.2.62/build 182** continua preservada como rollback das correções de baixo risco, e a **Inter 1.2.61/build 181** continua preservada como referência visual histórica aprovada pelo usuário. Nenhuma dessas versões será removida.

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.71-build-191.ipa` | IPA de teste com ícones nativos, faixa superior branca e topo do comprovante ajustado |
| `apps/inter/IPA_AUDIT_1.2.71-build-191.md` | Auditoria da build 191, metadados, testes e hash |
| `apps/inter/Inter-1.2.70-build-190.ipa` | Rollback preservado do ajuste do topo do comprovante |
| `apps/inter/IPA_AUDIT_1.2.70-build-190.md` | Auditoria da build 190, metadados, testes e hash |
| `apps/inter/Inter-1.2.69-build-189.ipa` | Rollback seguro da fonte e máscara CPF/CNPJ |
| `apps/inter/IPA_AUDIT_1.2.69-build-189.md` | Auditoria da fonte e máscara CPF/CNPJ |
| `apps/inter/Inter-1.2.68-build-188.ipa` | Rollback seguro da edição persistente dos comprovantes |
| `apps/inter/IPA_AUDIT_1.2.68-build-188.md` | Auditoria da edição persistente dos campos do comprovante |
| `apps/inter/Inter-1.2.67-build-187.ipa` | Rollback seguro da correção visual do comprovante |
| `apps/inter/IPA_AUDIT_1.2.67-build-187.md` | Auditoria da correção visual, metadados, testes e hash |
| `apps/inter/Inter-1.2.66-build-186.ipa` | Rollback da implementação da aba Comprovantes |
| `apps/inter/IPA_AUDIT_1.2.66-build-186.md` | Auditoria da implementação inicial da aba e do detalhe |
| `apps/inter/Inter-1.2.65-build-185.ipa` | Rollback seguro aprovado no teste físico, com gestão de cache |
| `apps/inter/IPA_AUDIT_1.2.65-build-185.md` | Auditoria da compilação aprovada, metadados, testes e hash |
| `apps/inter/Inter-1.2.64-build-184.ipa` | Rollback histórico aprovado no teste físico, com persistência reforçada |
| `apps/inter/IPA_AUDIT_1.2.64-build-184.md` | Auditoria da compilação aprovada, metadados, testes e hash |
| `apps/inter/Inter-1.2.63-build-183.ipa` | Rollback atual aprovado no teste físico |
| `apps/inter/IPA_AUDIT_1.2.63-build-183.md` | Auditoria da versão aprovada e suas dependências |
| `apps/inter/Inter-1.2.62-build-182.ipa` | Rollback das correções de baixo risco |
| `apps/inter/IPA_AUDIT_1.2.62-build-182.md` | Auditoria da versão de rollback |
| `apps/inter/Inter-1.2.61-build-181.ipa` | IPA aprovada visualmente pelo usuário |
| `apps/inter/IPA_AUDIT_1.2.61-build-181.md` | Auditoria da versão visual aprovada |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão de teste e das referências anteriores |
| `apps/inter/Inter-1.2.60-build-180.ipa` | Versão anterior preservada |
| `apps/inter/Inter-1.2.59-build-179.ipa` | Versão anterior preservada |

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). O checkpoint anterior a esta atualização está na tag [`before-receipt-icons-header-1.2.70-build-190`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-icons-header-1.2.70-build-190). O checkpoint anterior de layout permanece na tag [`before-receipt-top-1.2.69-build-189`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-top-1.2.69-build-189). Os checkpoints anteriores continuam disponíveis nas tags [`before-sdk-patch-1.2.62-build-182`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-sdk-patch-1.2.62-build-182) e [`baseline-inter-1.2.61-build-181`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/baseline-inter-1.2.61-build-181).

Antes de substituir uma referência, registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.

