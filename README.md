# Backups dos aplicativos

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para comparação e reversão.

## Versão mais recente

O backup atual é o **Inter 1.2.61/build 181**, gerado a partir do commit [`9f24156`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/9f24156). Esta versão mantém o tamanho e a posição do símbolo alinhados à referência `IMG_0060` e corrige a diferença cromática observada: fundo carvão `#2E2E2E` e laranja `#EA702D`.

A IPA está em [`apps/inter/Inter-1.2.61-build-181.ipa`](./apps/inter/Inter-1.2.61-build-181.ipa). O relatório técnico está em [`IPA_AUDIT_1.2.61-build-181.md`](./apps/inter/IPA_AUDIT_1.2.61-build-181.md), e o manifesto está em [`BACKUP_VERSION.md`](./apps/inter/BACKUP_VERSION.md).

A [GitHub Action 32859644695](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32859644695) terminou com sucesso. A IPA passou no teste de integridade ZIP, contém `Inter.app`, executável, `main.jsbundle`, ícone nativo e `Info.plist`, e foi gerada com `Inter 1.2.61/build 181`, bundle ID `com.app.notificacaoios` e iOS mínimo 15.1. O projeto também passou no TypeScript e nos testes automatizados disponíveis.

## Como validar no iPhone

Instale pelo SideStore especificamente a versão **1.2.61/build 181** e compare o ícone exibido na tela inicial com a referência da direita. O símbolo deve manter o mesmo tamanho e a mesma posição da versão anterior, mas o fundo deve parecer mais escuro e uniforme, e o laranja deve ser um pouco mais profundo e menos amarelado.

A auditoria de compilação não substitui o teste físico. O SpringBoard do iOS aplica a própria máscara e pode manter cache do ícone. Se o aparelho mostrar a composição antiga, remova a versão anterior antes de reinstalar a IPA nova e confirme novamente a versão/build instalada. Mantenha a IPA 1.2.60/build 180 preservada até aprovar esta nova aparência.

## Histórico de arquivos

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.61-build-181.ipa` | IPA com as cores finais do ícone |
| `apps/inter/IPA_AUDIT_1.2.61-build-181.md` | Auditoria da compilação, metadados, medidas e hash |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão mais recente |
| `apps/inter/Inter-1.2.60-build-180.ipa` | Versão anterior preservada |
| `apps/inter/Inter-1.2.59-build-179.ipa` | Versão anterior preservada |

## Código-fonte e restauração

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). Para restaurar o estado correspondente à IPA, use o commit `9f24156`, instale as dependências com `pnpm install` e execute `pnpm check`.

Antes de substituir uma versão validada, crie um novo checkpoint e registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.
