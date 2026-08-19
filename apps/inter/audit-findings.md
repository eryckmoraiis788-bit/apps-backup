# Auditoria das telas brancas — 19/08/2026

## Evidência do preview web

A rota `https://8081-isqttqdw6ztyctkcnhty3-4271ca08.us3.manus.computer/history` montou corretamente. O preview exibiu o cabeçalho `REGISTROS DO APP`, o título `Histórico`, o estado vazio `Nenhuma notificação ainda` e a barra inferior com Compor, Histórico, Agendar e Ajustes. Isso demonstra que a rota, o provider raiz e a estrutura de layout funcionam no web.

## Estado do código comparado ao build

Os hashes SHA-256 dos arquivos locais e do repositório usado pela Action são idênticos para `history.tsx`, `schedule.tsx`, `settings.tsx`, `app/(tabs)/_layout.tsx`, `app/_layout.tsx`, `components/animated-screen.tsx`, `components/ui/icon-symbol.ios.tsx`, `lib/notification-store.tsx`, `package.json`, `pnpm-lock.yaml` e `app.config.js`.

## Hipótese atual

Como o web funciona e o problema persiste no iPhone em versões históricas, a falha está provavelmente em uma dependência ou montagem exclusiva do runtime iOS release, não em ausência de conteúdo das rotas. Os principais candidatos restantes são imports nativos executados durante a avaliação da rota, especialmente `@react-native-community/datetimepicker` em `schedule.tsx`, ou uma exceção nativa/JS silenciosa no release. A troca de `SymbolView` por MaterialIcons foi insuficiente e não deve ser tratada como causa confirmada.

## Descoberta estrutural principal

As abas Histórico, Agendar, Ajustes e Ícone usam `ScreenContainer`, enquanto Compor renderiza seu próprio `ScrollView` sem esse contêiner. `ScreenContainer` usa `SafeAreaView` de `react-native-safe-area-context`, e `app/(tabs)/_layout.tsx` chama `useSafeAreaInsets()`. Porém, `app/_layout.tsx` não monta nenhum `SafeAreaProvider`. O preview web tolera essa ausência, mas o runtime nativo iOS pode produzir uma área de conteúdo vazia ou uma exceção silenciosa. A correção de diagnóstico deve envolver o `Stack` raiz com `SafeAreaProvider`, antes de alterar telas individuais.

## Varredura adicional — dependências e diagnóstico

A dependência `@react-native-community/datetimepicker` está declarada no `package.json`, instalada na versão 8.4.4 e presente no lockfile; a hipótese de pacote ausente foi descartada. O `SafeAreaProvider` já foi adicionado ao layout raiz e as rotas continuam montando no preview web.

Foi adicionado um `AppErrorBoundary` ao layout raiz para transformar uma exceção JavaScript de montagem em mensagem visível. Em `schedule.tsx`, o DateTimePicker deixou de ser importado como módulo nativo no topo e passou a ser carregado somente quando o usuário abre o seletor, com fallback textual caso esteja indisponível. TypeScript, lint, testes e exportação web passaram; o lint apresenta somente warnings, incluindo o `require` intencional do teste A/B.

A causa raiz ainda não deve ser declarada confirmada sem um build nativo. O próximo experimento deve gerar uma IPA diagnóstica com o ErrorBoundary e o carregamento tardio; se o erro aparecer, teremos a exceção concreta. Se as abas passarem a renderizar, o DateTimePicker no carregamento inicial será confirmado como causa.
