# Backups dos aplicativos

Este repositório privado centraliza cópias de segurança do aplicativo desenvolvido para o usuário. Cada versão da IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem no histórico do GitHub.

## Aplicativo Inter

O backup mais recente é o **Inter 1.2.56/build 176**, gerado a partir do commit [`d4d2849`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/d4d2849d197bcd2b868728aa5bd27c675e5f37db). A IPA está disponível em [`apps/inter/Inter-1.2.56-build-176.ipa`](./apps/inter/Inter-1.2.56-build-176.ipa), e o relatório completo está em [`IPA_AUDIT_1.2.56-build-176.md`](./apps/inter/IPA_AUDIT_1.2.56-build-176.md).

A IPA foi produzida pela [GitHub Action 32599453385](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32599453385), cujo job `Build unsigned iOS IPA for SideStore` terminou com sucesso. O pacote passou no teste de integridade ZIP e contém o aplicativo `Inter.app`, o executável, o `main.jsbundle`, os ícones e o `Info.plist` esperado. O projeto correspondente também passou no TypeScript e nos testes automatizados disponíveis.

Essa evidência confirma que temos uma IPA compilada e estruturalmente válida, mas não equivale a uma validação física completa. Para confirmar que ela funciona no uso real, é necessário instalar a IPA pelo SideStore em um iPhone, abrir o aplicativo e testar navegação, emissão imediata, agendamento, persistência de modelos, histórico e recebimento de notificações pelo iOS.

## Arquivos do backup

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.56-build-176.ipa` | IPA mais recente compilada e auditada |
| `apps/inter/IPA_AUDIT_1.2.56-build-176.md` | Evidências, metadados, hash e limites da auditoria |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão arquivada |
| `apps/inter/Inter-1.2.51-build-171.ipa` | Versão anterior preservada |
| `apps/inter/todo.md` | Histórico de tarefas e decisões do projeto |

## Restauração e instalação

Para baixar a IPA, abra o arquivo na página do repositório privado ou use a opção de download do GitHub. No iPhone, importe o arquivo pelo SideStore e atualize a instalação existente somente depois de confirmar que a versão exibida é **1.2.56/build 176**. Não remova uma versão conhecida como funcional até concluir o teste da nova IPA.

Para restaurar o código-fonte, entre em `apps/inter`, instale as dependências com `pnpm install` e execute `pnpm check`. A cópia do código-fonte segue o histórico do backup; para gerar novas IPAs, o repositório de build é [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App).

## Regra de segurança

Antes de qualquer alteração grande, crie um novo checkpoint e registre a versão, o build, a Action, o SHA-256 e o resultado do teste no iPhone. Não substitua a última versão fisicamente validada até que a nova IPA seja instalada e testada no SideStore.
