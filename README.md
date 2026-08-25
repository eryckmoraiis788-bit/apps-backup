# Apps Backup

Este repositório privado centraliza cópias de segurança do aplicativo Inter. Cada IPA fica em `apps/inter`, acompanhada por um manifesto e por um relatório de auditoria. As versões anteriores permanecem preservadas para comparação e reversão.

## Versão de teste atual

A versão mais recente é a **Inter 1.2.62/build 182**, gerada a partir do commit [`7977aa2`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/7977aa2). Ela contém o primeiro lote de melhorias de baixo risco: versão dinâmica em Ajustes, atualização da permissão ao retornar ao app, cartão de imagem acionável e acessível na tela Compor, consumo dos parâmetros da biblioteca de Modelos e a dependência peer `expo-asset`.

A IPA está em [`apps/inter/Inter-1.2.62-build-182.ipa`](./apps/inter/Inter-1.2.62-build-182.ipa). O [relatório técnico](./apps/inter/IPA_AUDIT_1.2.62-build-182.md) registra a auditoria do pacote, e o [manifesto](./apps/inter/BACKUP_VERSION.md) contém o hash e o estado de validação.

A [GitHub Action 32877842471](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32877842471) terminou com sucesso. A IPA passou no teste de integridade ZIP, contém `Inter.app`, executável, `main.jsbundle`, ícone nativo e `Info.plist`, e foi gerada com bundle ID `com.app.notificacaoios` e iOS mínimo 15.1. O projeto passou no TypeScript e nos testes automatizados disponíveis. O preview web confirmou salvamento e uso de um modelo, e confirmou que o cartão de imagem é exposto como botão acessível.

A versão 1.2.62/build 182 ainda precisa ser instalada no SideStore para validar no iPhone a permissão, a abertura do seletor de imagem e o uso dos modelos. **Não substitua a versão aprovada antes desse teste.**

## Versão de referência aprovada e rollback

A versão de referência aprovada continua sendo a **Inter 1.2.61/build 181**. O usuário instalou e testou essa atualização no iPhone, informou que ela melhorou bastante e aprovou visualmente o resultado do ícone.

A IPA aprovada está em [`apps/inter/Inter-1.2.61-build-181.ipa`](./apps/inter/Inter-1.2.61-build-181.ipa), acompanhada do [relatório de auditoria](./apps/inter/IPA_AUDIT_1.2.61-build-181.md). Ela deve ser usada como rollback caso a nova versão apresente qualquer regressão.

## Histórico

| Arquivo | Finalidade |
|---|---|
| `apps/inter/Inter-1.2.62-build-182.ipa` | IPA de teste com as correções de baixo risco |
| `apps/inter/IPA_AUDIT_1.2.62-build-182.md` | Auditoria da nova compilação, metadados, correções e hash |
| `apps/inter/Inter-1.2.61-build-181.ipa` | IPA aprovada visualmente pelo usuário e rollback |
| `apps/inter/IPA_AUDIT_1.2.61-build-181.md` | Auditoria da versão aprovada |
| `apps/inter/BACKUP_VERSION.md` | Manifesto da versão de teste e da referência aprovada |
| `apps/inter/Inter-1.2.60-build-180.ipa` | Versão anterior preservada |
| `apps/inter/Inter-1.2.59-build-179.ipa` | Versão anterior preservada |

O código-fonte de build continua em [eryckmoraiis788-bit/iOS-App](https://github.com/eryckmoraiis788-bit/iOS-App). Para restaurar o estado aprovado, use a tag [`baseline-inter-1.2.61-build-181`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/baseline-inter-1.2.61-build-181), instale as dependências com `pnpm install` e execute `pnpm check`.

Antes de substituir a referência aprovada, crie um novo checkpoint e registre versão, build, Action, SHA-256 e resultado do teste físico no iPhone.
