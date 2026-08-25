# Auditoria da IPA Inter 1.2.60/build 180

**Data do build:** 25/08/2026  
**Commit de origem:** [`e7bdbe0`](https://github.com/eryckmoraiis788-bit/iOS-App/commit/e7bdbe0)  
**GitHub Action:** [`32856734892`](https://github.com/eryckmoraiis788-bit/iOS-App/actions/runs/32856734892)  
**Arquivo:** `Inter-1.2.60-build-180.ipa`

## Resultado

> **AUDIT=PASS para compilação, integridade do pacote, metadados e incorporação do asset corrigido.** Ainda é necessário instalar esta versão no iPhone para confirmar visualmente a equivalência com a referência da direita.

| Verificação | Resultado | Evidência |
|---|---:|---|
| Action concluída | PASS | Run `32856734892` |
| Job iOS concluído | PASS | `Build unsigned iOS IPA for SideStore` |
| Commit de origem | PASS | `e7bdbe0` |
| Pacote ZIP íntegro | PASS | `unzip -t`: nenhum erro |
| Executável presente | PASS | `Payload/Inter.app/Inter` |
| Bundle JavaScript presente | PASS | `Payload/Inter.app/main.jsbundle` |
| Ícone nativo presente | PASS | `AppIcon60x60@2x.png` e `Assets.car` |
| TypeScript | PASS | `pnpm check` |
| Testes | PASS | 5 aprovados; 1 ignorado |

## Metadados do `Info.plist`

| Campo | Valor |
|---|---|
| Nome exibido | `Inter` |
| Versão | `1.2.60` |
| Build | `180` |
| Bundle ID | `com.app.notificacaoios` |
| Sistema mínimo | iOS `15.1` |
| Executável | `Inter` |
| Famílias de dispositivos | iPhone e iPad (`1, 2`) |

## Ajustes comparados com IMG_0059

A análise objetiva do screenshot mediu o símbolo esquerdo em aproximadamente 112 × 109 px e o símbolo direito em aproximadamente 110 × 108 px. O símbolo final foi ajustado para permanecer praticamente no mesmo tamanho, com bounding box `421,441,1510,1510` em um canvas de 1920 × 1920. O posicionamento foi deslocado para a esquerda em relação à IPA anterior, aproximando as margens da referência direita.

A mediana do fundo nas áreas internas dos dois ícones do screenshot ficou próxima de `(45,45,45)`, por isso o asset final usa `#2D2D2D`. O laranja foi normalizado para `#F07800`, mantendo o tom vivo e dourado de marca observado na referência. Os assets `icon.png`, `android-icon-foreground.png`, `favicon.png` e `splash-icon.png` foram sincronizados.

## SHA-256

```text
03d4e5d7ea6fba389b54a8725616fd015bdc7231cd872c58850ede506327eb7f
```

## Limite da auditoria

As verificações confirmam que a IPA foi compilada, que o pacote não está corrompido e que os metadados e o asset corrigido estão presentes no bundle nativo. A auditoria não pode confirmar a aparência renderizada pelo SpringBoard nem eliminar cache do ícone. Para a aprovação final, instale a versão **1.2.60/build 180** pelo SideStore, remova ou atualize a versão anterior conforme necessário e compare o ícone no iPhone com a referência da direita. Mantenha a IPA anterior até concluir essa conferência.
