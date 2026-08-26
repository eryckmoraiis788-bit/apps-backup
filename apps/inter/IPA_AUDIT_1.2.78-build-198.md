# Auditoria da IPA Inter 1.2.78/build 198

## Identificação

| Campo | Valor |
|---|---|
| Aplicativo | Inter |
| Versão | 1.2.78 |
| Build | 198 |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS 15.1 |
| Commit de origem | [`ad536d9`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/ad536d9) |
| Checkpoint anterior | [`before-receipt-lower-structure-1.2.77-build-197`](https://github.com/eryckmoraiis788-bit/iOS-App/tree/before-receipt-lower-structure-1.2.77-build-197) |
| GitHub Action | [`32992586772`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32992586772) |
| Arquivo no backup | `Inter-1.2.78-build-198.ipa` |
| Tamanho | 10.388.518 bytes |
| SHA-256 | `bb1ab2d2ebcf499a2b7de8f858f278f3d4b7b68c420e4831ed6efe3ccec71cb6` |

## Auditoria estrutural

| Verificação | Resultado |
|---|---|
| ZIP íntegro (`unzip -t`) | PASS |
| `Payload/Inter.app` presente | PASS |
| `Info.plist` presente | PASS |
| Executável nativo `Inter` presente | PASS |
| `main.jsbundle` presente | PASS |
| Ícone nativo presente | PASS |
| Versão curta | `1.2.78` |
| Versão de build | `198` |
| Bundle ID | `com.app.notificacaoios` |
| Arquivos no payload | 106 |

## Validações de projeto

| Verificação | Resultado |
|---|---|
| TypeScript (`pnpm check`) | PASS |
| Testes automatizados (`pnpm test`) | PASS — 21 testes; 1 teste de logout ignorado por configuração existente |
| Lint (`pnpm lint`) | PASS sem erros — 3 warnings preexistentes |
| Expo Doctor | PASS — 18/18 verificações |
| Configuração Expo | PASS — versão 1.2.78, build 198, bundle ID correto |
| `git diff --check` | PASS |

## Escopo da correção estrutural

A build 198 cria um `View` externo `newPixButtonFrame` para desenhar o contorno do botão `Realizar novo Pix` independentemente do `Pressable`, com fundo branco, largura total, altura mínima de 48 pontos, borda de 1,5 ponto, raio de 9 pontos e recorte de conteúdo. O texto permanece centralizado e o botão continua navegável para a tela inicial.

O divisor entre `Sobre a transação` e `Quem recebeu` deixou de usar o estilo tracejado e passou a ter uma borda sólida explícita com cor `#E4E4E4`, para evitar que o tracejado desapareça no iOS. As linhas da seção do recebedor continuam compactadas em 6 pontos entre si. O compartilhamento permanece um bloco laranja visualmente ativo, acessível como indisponível e sem função.

A auditoria do `main.jsbundle` confirmou os marcadores `newPixButtonFrame`, `recipientRow`, `F2B16E`, `EA7900`, `Compartilhar comprovante` e `Realizar novo Pix`. Isso confirma que os ajustes estruturais foram incorporados ao bundle nativo da IPA 198.

> **Estado de validação:** a IPA nativa foi compilada, auditada e arquivada, mas aguarda a comparação física do usuário no SideStore. A build 198 não deve ser considerada aprovada antes de o usuário confirmar que o contorno, o divisor e os espaçamentos aparecem corretamente no iPhone.
