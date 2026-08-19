# Backups dos aplicativos

Este repositório privado centraliza cópias de segurança dos aplicativos desenvolvidos para o usuário. Cada aplicativo deve ficar em uma pasta própria, acompanhado de um manifesto da versão e instruções de restauração.

## Aplicativo Inter

O backup atual contém a versão estável do **Inter 1.2.45/build 165**, confirmada funcionando no iPhone via SideStore. Esta versão inclui criação e emissão de notificações locais, modelos Pix, modelos personalizados, agendamento com data e horário, recorrência diária e semanal, histórico com ações rápidas, gerenciamento de pendentes, persistência local e animações de feedback.

O último checkpoint restaurável do projeto é `34a46c8d`. A IPA correspondente foi compilada pela GitHub Action `32248245349` e confirmada no iPhone pelo usuário. O repositório contém o código-fonte e a documentação do backup; artefatos IPA grandes permanecem disponíveis no histórico de Actions para evitar arquivos binários pesados no Git.

## Restauração

Para restaurar o código do Inter, clone este repositório privado, entre em `apps/inter` e instale as dependências com `pnpm install`. Antes de fazer alterações, confirme a versão no `app.config.ts` e execute `pnpm check`.

Se for necessário retornar ao estado gerenciado pelo projeto WebDev, use o checkpoint `34a46c8d` pela opção de histórico de versões. Para gerar uma nova IPA, publique o conteúdo no repositório de build SideStore e execute o workflow `Build SideStore IPA` no GitHub Actions.

## Regra de segurança

Antes de qualquer alteração grande, crie um novo checkpoint e registre a versão, o build, a Action e o resultado do teste no iPhone. Não substitua a última versão estável até que a nova IPA seja instalada e validada no SideStore.
