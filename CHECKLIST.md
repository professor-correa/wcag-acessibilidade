# Checklist de acessibilidade

Compare `examples/bad.html` com `examples/good.html` usando esta lista.

| # | Problema na versão ruim | Correção | Critério WCAG |
|---|---|---|---|
| 1 | Página sem `lang` | `<html lang="pt-BR">` | 3.1.1 |
| 2 | Título genérico | `<title>` descreve a página | 2.4.2 |
| 3 | `div` no lugar de `h1` | Usar títulos de verdade | 1.3.1 |
| 4 | Imagem sem `alt` | `alt` descrevendo a imagem | 1.1.1 |
| 5 | Texto cinza claro (#bbb) | Contraste de pelo menos 4.5:1 | 1.4.3 |
| 6 | Campos só com placeholder | `<label>` ligado ao campo | 3.3.2 |
| 7 | `div` clicável | `<button>` acessível pelo teclado | 2.1.1 |
| 8 | Link "Clique aqui" | Texto que diz para onde o link leva | 2.4.4 |
| 9 | Foco invisível | Estilo em `:focus-visible` | 2.4.7 |

## Como testar

1. Navegue pela página usando só a tecla **Tab**.
2. Rode o **Lighthouse** no DevTools, na categoria Accessibility.
3. Teste com um leitor de tela: **VoiceOver** (Mac), **NVDA** (Windows) ou **TalkBack** (Android).
