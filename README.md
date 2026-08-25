# Backups dos aplicativos

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para comparação e reversão.

## Versão de referência aprovada

A versão de referência atual é a **Inter 1.2.61/build 181**, gerada a partir do commit [`9f24156`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/9f24156). O usuário instalou e testou a atualização no iPhone, informou que ela melhorou bastante e aprovou visualmente o resultado do ícone.

A IPA está em [`apps/inter/Inter-1.2.61-build-181.ipa`](./apps/inter/Inter-1.2.61-build-181.ipa). O relatório técnico está em [`IPA_AUDIT_1.2.61-build-181.md`](./apps/inter/IPA_AUDIT_1.2.61-build-181.md), e o manifesto está em [`BACKUP_VERSION.md`](./apps/inter/BACKUP_VERSION.md).

A [GitHub Action 32859644695](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32859644695) terminou com sucesso. A IPA passou no teste de integridade ZIP, contém `Inter.app`, executável, `main.jsbundle`, ícone nativo e `Info.plist`, e foi gerada com `Inter 1.2.61/build 181`, bundle ID `com.app.notificacaoios` e iOS mínimo 15.1. O projeto também passou no TypeScript e nos testes automatizados disponíveis.

## Resultado visual registrado

A versão aprovada preserva o tamanho e a posição do símbolo laranja alinhados à referência `IMG_0060`, usa o fundo carvão `#2E2E2E` e o laranja `#EA702D`. Os assets full-color estão sincronizados, sem borda branca, halo, transparência ou cantos arredondados embutidos.

## Histórico e restauração

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.61-build-181.ipa` | IPA aprovada visualmente pelo usuário |
| `apps/inter/IPA_AUDIT_1.2.61-build-181.md` | Auditoria da compilação, metadados, medidas e hash |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão aprovada |
| `apps/inter/Inter-1.2.60-build-180.ipa` | Versão anterior preservada |
| `apps/inter/Inter-1.2.59-build-179.ipa` | Versão anterior preservada |

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). Para restaurar o estado correspondente à IPA, use o commit `9f24156`, instale as dependências com `pnpm install` e execute `pnpm check`.

Antes de substituir esta referência, crie um novo checkpoint e registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.
