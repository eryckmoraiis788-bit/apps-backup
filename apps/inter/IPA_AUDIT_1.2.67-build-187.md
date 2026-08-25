# Auditoria da IPA Inter 1.2.67/build 187

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.67 |
| Build | 187 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`a69199e`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/a69199e) |
| Checkpoint anterior | [`before-receipt-fidelity-1.2.66-build-186`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-fidelity-1.2.66-build-186) |
| GitHub Action | [`32907555035`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32907555035) |
| Artefato | `notificacao-ios-sidestore-ipa` |
| Arquivo no backup | `Inter-1.2.67-build-187.ipa` |
| Tamanho | 10.382.567 bytes |
| SHA-256 | `a80fd783f4f518ce6c4267ba1fef01e604a5fa9ba10c1aa66b66a41a1247a3da` |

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
| Versão curta | `1.2.67` |
| Versão de build | `187` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 15 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 4 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.67, build 187, bundle ID correto |
| Preview web | PASS — data/hora imediatas e agendadas verificadas, detalhe revisado |
| `git diff --check` | PASS |

## Escopo desta versão

A versão 1.2.67/build 187 corrige a fidelidade da tela de detalhe do comprovante. O comprovante de uma notificação imediata usa a hora real de emissão; o comprovante de uma notificação agendada usa o horário programado do evento. A data aparece no formato completo com dia da semana, dia, mês e ano, e o horário aparece no formato `19h07`.

O ID mostrado ao usuário é determinístico, começa com `E004`, incorpora o timestamp do evento e não expõe diretamente o identificador nativo da notificação. A escala do círculo verde, do check, do cabeçalho, dos espaçamentos, da tipografia e dos botões foi ajustada para ficar mais próxima do print de referência. O botão **Compartilhar comprovante** continua visível, porém inativo.

A lista e o detalhe continuam derivados dos registros locais, sem abrir o comprovante automaticamente. A aba permanece posicionada imediatamente à direita de **Agendar** e antes de **Ajustes**. Não houve alteração no ícone aprovado, nas cores gerais ou nas telas existentes.

> **Estado de validação:** a IPA foi compilada, auditada e arquivada, mas ainda aguarda instalação e teste no SideStore. A versão 1.2.66/build 186 permanece como rollback seguro até a confirmação física do usuário.
