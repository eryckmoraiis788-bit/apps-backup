# Auditoria da IPA Inter 1.2.77/build 197

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.77 |
| Build | 197 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`784c267`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/784c267) |
| Checkpoint anterior | [`before-receipt-lower-fine-1.2.76-build-196`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-fine-1.2.76-build-196) |
| GitHub Action | [`32988945980`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32988945980) |
| Arquivo no backup | `Inter-1.2.77-build-197.ipa` |
| Tamanho | 10.388.680 bytes |
| SHA-256 | `115d6e6cad9df8fcd5519ae7775d391ae93e9201fdda941835eff32f20cfb01b` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.77` |
| Versão de build | `197` |
| Bundle ID | `com.app.notificacaoios` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 21 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.77, build 197, bundle ID correto |
| `git diff --check` | PASS |

## Escopo da revisão fina

A build 197 reduz o espaçamento entre as linhas `Nome`, `CPF/CNPJ` e `Instituição` para aproximar a distribuição vertical do projeto antigo. O botão `Realizar novo Pix` recebeu uma superfície interna explícita, largura total, altura mínima de 48 pontos, contorno de 1,5 ponto, fundo branco e `overflow: hidden`, para que o quadro contornado permaneça visível no iOS. O botão de compartilhar mantém o bloco laranja e permanece sem ação.

A auditoria do `main.jsbundle` confirmou a presença dos marcadores `newPixButtonSurface`, `recipientRow`, `F2B16E`, `EA7900`, `Compartilhar comprovante`, `Realizar novo Pix` e `***.000.000-**`. Isso confirma que os ajustes foram incorporados ao bundle nativo da IPA 197.

Os campos continuam editáveis por toque e persistentes. A máscara permanece no padrão da referência `***.484.813-**`, com números centrais variáveis e asteriscos finais.

> **Estado de validação:** a IPA nativa foi compilada, auditada e arquivada, mas aguarda nova comparação física no SideStore. A build 197 é de teste e não deve ser considerada aprovada antes da confirmação do usuário.
