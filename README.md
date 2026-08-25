# Backups dos aplicativos

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para comparação e reversão.

## Versão mais recente

O backup atual é o **Inter 1.2.60/build 180**, gerado a partir do commit [`e7bdbe0`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/e7bdbe0). Esta versão contém o ajuste fino solicitado com base no `IMG_0059`: o símbolo laranja foi mantido praticamente no mesmo tamanho da referência, deslocado para a posição correta e renderizado com o tom `#F07800`. O fundo foi fixado em `#2D2D2D`, tom carvão medido nas áreas internas dos dois ícones.

A IPA está em [`apps/inter/Inter-1.2.60-build-180.ipa`](./apps/inter/Inter-1.2.60-build-180.ipa). O relatório técnico está em [`IPA_AUDIT_1.2.60-build-180.md`](./apps/inter/IPA_AUDIT_1.2.60-build-180.md), e o manifesto está em [`BACKUP_VERSION.md`](./apps/inter/BACKUP_VERSION.md).

A [GitHub Action 32856734892](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32856734892) terminou com sucesso. A IPA passou no teste de integridade ZIP, contém `Inter.app`, executável, `main.jsbundle`, ícone nativo e `Info.plist`, e foi gerada com `Inter 1.2.60/build 180`, bundle ID `com.app.notificacaoios` e iOS mínimo 15.1. O projeto também passou no TypeScript e nos testes automatizados disponíveis.

## Como validar no iPhone

Instale pelo SideStore a versão **1.2.60/build 180** e compare o ícone exibido na tela inicial com a referência da direita. O símbolo deve conservar o tamanho dominante, ficar um pouco mais para a esquerda do que na IPA anterior, usar um laranja mais vivo e dourado e aparecer sobre um fundo carvão uniforme. Mantenha a versão anterior até aprovar o resultado.

A auditoria de compilação não substitui o teste físico. O SpringBoard do iOS aplica a própria máscara e pode manter cache do ícone. Se o aparelho mostrar a composição antiga, remova a versão anterior antes de reinstalar a IPA nova e confirme novamente a versão/build instalada.

## Histórico de arquivos

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.60-build-180.ipa` | IPA com a correção final do ícone |
| `apps/inter/IPA_AUDIT_1.2.60-build-180.md` | Auditoria da compilação, metadados, medidas e hash |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão mais recente |
| `apps/inter/Inter-1.2.59-build-179.ipa` | Versão anterior preservada |
| `apps/inter/Inter-1.2.58-build-178.ipa` | Versão anterior preservada |

## Código-fonte e restauração

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). Para restaurar o estado correspondente à IPA, use o commit `e7bdbe0`, instale as dependências com `pnpm install` e execute `pnpm check`.

Antes de substituir uma versão validada, crie um novo checkpoint e registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.
