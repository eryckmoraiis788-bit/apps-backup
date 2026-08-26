# Auditoria da IPA Inter 1.2.75/build 195

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.75 |
| Build | 195 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Origem do payload | IPA 1.2.74/build 194 auditada |
| Commit do código | [`32a1583`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/32a1583) |
| Configuração de versão no código | Commit [`8277a43`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/8277a43) |
| Checkpoint anterior | [`before-receipt-lower-test-1.2.74-build-194`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-test-1.2.74-build-194) |
| Workflow solicitado | [`32984843744`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32984843744) — ficou preso na fila do runner macOS |
| Arquivo no backup | `Inter-1.2.75-build-195.ipa` |
| Tamanho | 10.316.672 bytes |
| SHA-256 | `e8f86cf96cde6f139ec373b5caca0dc6d9903b7535b1706cd3591df4f759557d` |

## Observação sobre a geração

O workflow nativo da build 195 foi solicitado, mas permaneceu na fila do runner macOS por mais de vinte minutos sem criar job. Para não fazer o usuário esperar, foi criado este pacote de teste **sem assinatura**, a partir da IPA 1.2.74/build 194 já auditada. O pacote foi reempacotado atualizando exclusivamente `CFBundleShortVersionString` para `1.2.75` e `CFBundleVersion` para `195`.

Isto não é apresentado como uma nova compilação nativa. O executável e o `main.jsbundle` são byte a byte iguais aos da IPA 194; a diferença é apenas o metadado de versão/build e a compressão do contêiner ZIP. A execução nativa 32984843744 permanece registrada separadamente e poderá ser aproveitada se sair da fila.

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.75` |
| Versão de build | `195` |
| Bundle ID | `com.app.notificacaoios` |
| Executável 194/195 idêntico | PASS |
| `main.jsbundle` 194/195 idêntico | PASS |

## Estado dos ajustes do comprovante

A IPA contém exatamente os ajustes inferiores da build 194: divisor tracejado visível, seção `Quem recebeu` compactada, valores em uma linha quando couber, botão `Compartilhar comprovante` visualmente laranja porém sem ação funcional, e botão `Realizar novo Pix` com largura total, fundo branco, borda laranja clara e texto centralizado. Também mantém os ícones nativos, a faixa superior branca, a tipografia compacta, a edição por toque e a persistência dos campos.

> **Estado de validação:** o pacote é de teste imediato e aguarda instalação no SideStore. A aprovação física continua pendente. A build 1.2.74/build 194 permanece preservada como rollback anterior e o checkpoint 1.2.74 permanece disponível.
