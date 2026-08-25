# Auditoria da IPA Inter 1.2.63/build 183

**Commit de origem:** [`651a831`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/651a831)  
**GitHub Action:** [`32891997317`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32891997317)  
**Arquivo:** `Inter-1.2.63-build-183.ipa`

## Resultado

> **AUDIT=PASS para compilação, integridade do pacote, metadados, alinhamento de dependências e teste físico.** O usuário instalou e aprovou a versão no iPhone.

| Verificação | Resultado | Evidência |
|---|---:|---|
| Action concluída | PASS | Run `32891997317` |
| Job iOS concluído | PASS | `Build unsigned iOS IPA for SideStore` |
| Pacote ZIP íntegro | PASS | `unzip -t`: nenhum erro |
| Executável presente | PASS | `Payload/Inter.app/Inter` |
| Bundle JavaScript presente | PASS | `Payload/Inter.app/main.jsbundle` |
| Ícone nativo presente | PASS | `AppIcon60x60@2x.png` e `Assets.car` |
| TypeScript | PASS | `pnpm check` |
| Testes | PASS | 5 aprovados; 1 ignorado |
| Expo Doctor | PASS | 18/18 verificações aprovadas |
| Lint | PASS com avisos | 0 erros; 4 avisos de manutenção |

## Metadados

| Campo | Valor |
|---|---|
| Nome exibido | `Inter` |
| Versão | `1.2.63` |
| Build | `183` |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS `15.1` |
| SHA-256 | `1166e0deb49d1e075357c221921dc1fb5e9b710bbbad46ddba16429a0636ab97` |

## Alteração desta etapa

As dependências patch do Expo SDK 54 foram alinhadas de forma conservadora às versões recomendadas pelo Expo Doctor. Foram atualizados `expo`, `expo-audio`, `expo-font`, `expo-linking`, `expo-notifications`, `expo-router`, `expo-splash-screen`, `expo-video`, `expo-web-browser` e os pacotes de navegação compatíveis. Nenhuma versão major foi alterada e a lógica das telas não foi modificada nesta etapa.

Após a atualização, o Expo Doctor passou de 17/18 para **18/18 verificações aprovadas**. O lockfile foi regenerado, a configuração Expo continuou produzindo SDK 54, e a Action conseguiu gerar a IPA nativa com sucesso.

## Limites e teste recomendado

A IPA foi compilada, auditada e instalada no SideStore. O usuário confirmou abertura, emissão imediata, agendamento, modelos, permissão, personalização de imagem e persistência local. Como o código funcional é o mesmo da etapa anterior, a aprovação confirma também que o alinhamento das dependências não introduziu regressão perceptível nesses fluxos.

A versão **1.2.62/build 182** continua preservada como rollback histórico das correções de baixo risco, e a **1.2.61/build 181** permanece preservada como referência visual anterior aprovada pelo usuário.
