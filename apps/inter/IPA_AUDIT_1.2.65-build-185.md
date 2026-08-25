# Auditoria da IPA Inter 1.2.65/build 185

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.65 |
| Build | 185 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`b083755`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/b083755) |
| Checkpoint anterior | [`before-cache-1.2.64-build-184`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-cache-1.2.64-build-184) |
| GitHub Action | [`32899599671`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32899599671) |
| Artefato | `notificacao-ios-sidestore-ipa` |
| Arquivo no backup | `Inter-1.2.65-build-185.ipa` |
| Tamanho | 10.372.701 bytes |
| SHA-256 | `43285b36600c2bdcb50eb85fb36c9ceb4c0962e8658087434e60f98b61c097bb` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Bundle ID | `com.app.notificacaoios` |
| Versão curta | `1.2.65` |
| Versão de build | `185` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 10 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 4 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.65, build 185, bundle ID correto |
| `git diff --check` | PASS |

## Escopo desta versão

A versão 1.2.65/build 185 implementa gestão conservadora do cache de imagens anexadas. Cópias geradas para notificações recebem nomes com timestamp e sufixo aleatório. A limpeza considera somente arquivos com o prefixo `notification-attachment-`, data de modificação confiável e idade superior a sete dias.

A rotina preserva URIs usadas pela imagem selecionada e pelos registros. Quando existe qualquer agendamento pendente com imagem, a limpeza é adiada, pois os registros atuais persistem a URI original e não a URI da cópia nativa do anexo. Falhas de leitura, metadados ou exclusão são capturadas sem interromper a abertura ou o fluxo principal.

Não houve alteração de ícone, cores, layout ou identidade visual. A versão 1.2.64/build 184 permanece como referência aprovada e rollback seguro até a validação física desta nova build.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas ainda aguarda instalação e teste no SideStore. Não deve ser promovida a referência aprovada antes da confirmação física do usuário.
