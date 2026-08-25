# Backups dos aplicativos

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para reversão.

## Versão mais recente

O backup atual é o **Inter 1.2.57/build 177**, gerado a partir do commit [`34bbc44`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/34bbc44). Esta versão contém a correção visual solicitada: o símbolo laranja foi reduzido moderadamente e reposicionado para aproximar a composição do ícone da direita na referência enviada pelo usuário, sem alterar o fundo escuro full-bleed.

A IPA está em [`apps/inter/Inter-1.2.57-build-177.ipa`](./apps/inter/Inter-1.2.57-build-177.ipa). O relatório técnico está em [`IPA_AUDIT_1.2.57-build-177.md`](./apps/inter/IPA_AUDIT_1.2.57-build-177.md), e o manifesto da versão está em [`BACKUP_VERSION.md`](./apps/inter/BACKUP_VERSION.md).

A [GitHub Action 32854183722](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32854183722) terminou com sucesso. A IPA passou no teste de integridade ZIP e contém `Inter.app`, o executável, o `main.jsbundle`, os ícones e o `Info.plist` esperado. O projeto correspondente também passou no TypeScript e nos testes automatizados disponíveis.

## Como confirmar no iPhone

Instale pelo SideStore a versão **1.2.57/build 177** e compare o ícone exibido na tela inicial com a referência. O símbolo laranja deve aparecer menor e mais compacto, com mais espaço preto ao redor, principalmente acima e à esquerda, enquanto o desenho continua dominante e ancorado no canto inferior direito. Mantenha a versão 1.2.56/build 176 disponível até aprovar visualmente a nova versão.

A auditoria de compilação não substitui esse teste físico. Ela comprova a geração e a integridade do pacote, mas somente o iPhone pode confirmar como o sistema aplica a máscara, a escala e o cache do ícone na tela inicial. Se o iPhone continuar mostrando a composição antiga, remova a versão anterior antes de reinstalar a nova IPA para evitar cache visual do SpringBoard.

## Histórico de arquivos

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.57-build-177.ipa` | IPA corrigida para teste no SideStore |
| `apps/inter/IPA_AUDIT_1.2.57-build-177.md` | Auditoria da compilação, metadados e hash |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão mais recente |
| `apps/inter/Inter-1.2.56-build-176.ipa` | Versão anterior preservada como fallback |
| `apps/inter/todo.md` | Histórico de tarefas do projeto |

## Código-fonte e restauração

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). Para restaurar o estado correspondente à IPA, use o commit `34bbc44`, instale as dependências com `pnpm install` e execute `pnpm check`.

Antes de substituir uma versão validada, crie um novo checkpoint e registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.
