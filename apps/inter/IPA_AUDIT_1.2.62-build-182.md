# Auditoria da IPA Inter 1.2.62/build 182

**Commit de origem:** [`7977aa2`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/7977aa2)  
**GitHub Action:** [`32877842471`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32877842471)  
**Arquivo:** `Inter-1.2.62-build-182.ipa`

## Resultado

> **AUDIT=PASS para compilação, integridade do pacote, metadados e presença das correções de baixo risco.** O teste físico no iPhone ainda é necessário para validar permissão, personalização de imagem e uso de modelos.

| Verificação | Resultado | Evidência |
|---|---:|---|
| Action concluída | PASS | Run `32877842471` |
| Job iOS concluído | PASS | `Build unsigned iOS IPA for SideStore` |
| Pacote ZIP íntegro | PASS | `unzip -t`: nenhum erro |
| Executável presente | PASS | `Payload/Inter.app/Inter` |
| Bundle JavaScript presente | PASS | `Payload/Inter.app/main.jsbundle` |
| Ícone nativo presente | PASS | `AppIcon60x60@2x.png` e `Assets.car` |
| TypeScript | PASS | `pnpm check` |
| Testes | PASS | 5 aprovados; 1 ignorado |
| Lint | PASS com avisos | 0 erros; 4 avisos preexistentes/de manutenção |

## Metadados

| Campo | Valor |
|---|---|
| Nome exibido | `Inter` |
| Versão | `1.2.62` |
| Build | `182` |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS `15.1` |
| SHA-256 | `77905922f2dff18dad9d73f5f5467690e872bfdd9e0906f858da9ad8274a7a63` |

## Correções incluídas

O cartão “Imagem da notificação” da tela Compor agora é acionável, possui papel e rótulo de acessibilidade e abre a rota existente de personalização. Quando há imagem selecionada, o cartão comunica que a imagem pode ser trocada.

A tela Compor passou a consumir os parâmetros de uso e edição enviados pela biblioteca de Modelos. O preview web confirmou o salvamento de um modelo, sua aparição na biblioteca e o retorno à tela Compor com título, subtítulo e mensagem preenchidos ao tocar em “Usar”.

A tela Ajustes deixou de exibir a versão fixa `1.0.0` e passou a mostrar a versão do runtime, incluindo build quando disponível. A atualização do estado de permissão passou a acompanhar o retorno do aplicativo ao foreground por meio de `AppState`.

A dependência peer `expo-asset` foi adicionada e `expo-constants` foi alinhado para eliminar a duplicidade nativa apontada inicialmente pelo Expo Doctor. Após a mudança, o Expo Doctor passou de 16/18 para 17/18 verificações; permanece apenas o alerta de versões patch do SDK 54, planejado para etapa separada.

## Limites e teste recomendado

A IPA foi compilada e auditada, mas esta auditoria não substitui o teste físico. No iPhone, instale especificamente a **1.2.62/build 182** e confirme: abertura do app; versão exibida em Ajustes; autorização e revogação de notificações; abertura do seletor ao tocar em Imagem da notificação; salvamento e uso de um modelo; e preservação dos dados após fechar e reabrir o app.

A IPA aprovada **1.2.61/build 181** permanece preservada no backup para rollback. Se algo falhar, ela continua sendo a versão de referência aprovada.
