# Auditoria de Compilação - Inter 1.2.81 (Build 201)

## Resumo da Atualização
Esta build corrige o desalinhamento horizontal na seção "Quem recebeu". A estrutura de cada linha editável foi substituída por um contêiner visual fixo com overlay de toque absoluto, garantindo que o rótulo e o valor permaneçam na mesma linha horizontal no iOS.

## Metadados da IPA
- **App Name:** Inter
- **Bundle ID:** com.app.notificacaoios
- **Versão:** 1.2.81
- **Build:** 201
- **SHA-256:** `1a62d03c1e3a05d132525997657fcb686d0e24b0e95e534549d12c75da6113d6`
- **Data:** 2026-08-26 20:56:19 UTC

## Verificações de Integridade
- **ZIP Test:** PASS
- **Payload:** PASS
- **Info.plist:** PASS (1.2.81/201)
- **main.jsbundle:** PASS (Marcadores estruturais confirmados)

## Marcadores de Código (main.jsbundle)
- `absoluteFillObject`: Confirmado (Overlay de toque)
- `Realizar novo Pix`: Confirmado (Botão centralizado preservado)
- `***.000.000-**`: Confirmado (Máscara padrão)

## Notas de Teste
O preview local confirmou que rótulos e valores agora ocupam a mesma linha horizontal. Esta build deve ser testada fisicamente para validar se o iOS renderiza os pares corretamente com a nova hierarquia de View.
