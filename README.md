# Apps Backup

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para comparação e reversão.

## Versão de teste atual

A versão mais recente é a **Inter 1.2.63/build 183**, gerada a partir do commit [`651a831`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/651a831). Esta versão contém o alinhamento conservador das dependências patch do Expo SDK 54, sem alteração de versões major ou da lógica das telas.

A IPA está em [`apps/inter/Inter-1.2.63-build-183.ipa`](./apps/inter/Inter-1.2.63-build-183.ipa). O [relatório técnico](./apps/inter/IPA_AUDIT_1.2.63-build-183.md) registra a auditoria do pacote, e o [manifesto](./apps/inter/BACKUP_VERSION.md) contém o hash e o estado de validação.

A [GitHub Action 32891997317](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32891997317) terminou com sucesso. A IPA passou no teste de integridade ZIP, contém `Inter.app`, executável, `main.jsbundle`, ícone nativo e `Info.plist`, e foi gerada com bundle ID `com.app.notificacaoios` e iOS mínimo 15.1. O TypeScript, os testes automatizados e o Expo Doctor passaram; o Expo Doctor registrou **18/18 verificações aprovadas**.

Esta IPA ainda precisa ser instalada no SideStore. Após instalar, confirme abertura, emissão imediata, agendamento, modelos, permissão e persistência local. Dê atenção especial ao primeiro carregamento e às notificações, pois esta etapa atualiza dependências nativas.

## Rollbacks preservados

A **Inter 1.2.62/build 182** continua preservada como rollback das correções de baixo risco. A **Inter 1.2.61/build 181** continua como referência visual aprovada pelo usuário. Nenhuma dessas versões será removida ou substituída antes do teste da 1.2.63/build 183.

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.63-build-183.ipa` | IPA de teste com dependências patch alinhadas |
| `apps/inter/IPA_AUDIT_1.2.63-build-183.md` | Auditoria da nova compilação, dependências, metadados e hash |
| `apps/inter/Inter-1.2.62-build-182.ipa` | Rollback das correções de baixo risco |
| `apps/inter/IPA_AUDIT_1.2.62-build-182.md` | Auditoria da versão de rollback |
| `apps/inter/Inter-1.2.61-build-181.ipa` | IPA aprovada visualmente pelo usuário |
| `apps/inter/IPA_AUDIT_1.2.61-build-181.md` | Auditoria da versão visual aprovada |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão de teste e das referências anteriores |
| `apps/inter/Inter-1.2.60-build-180.ipa` | Versão anterior preservada |
| `apps/inter/Inter-1.2.59-build-179.ipa` | Versão anterior preservada |

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). O checkpoint anterior a esta atualização está na tag [`before-sdk-patch-1.2.62-build-182`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-sdk-patch-1.2.62-build-182). Para restaurar a referência visual aprovada, use a tag [`baseline-inter-1.2.61-build-181`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/baseline-inter-1.2.61-build-181).

Antes de substituir uma referência, registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.
