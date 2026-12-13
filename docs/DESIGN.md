# Direção visual e experiência

## O que existe

A página provisória centraliza o nome e um aviso em fundo azul-marinho. Usa a fonte do sistema e um único SVG de camadas, compartilhado com o favicon. O ícone é decorativo no conteúdo e tem `alt=""`. A identidade definitiva e a Hero serão avaliadas em etapas próprias.

## Direção a validar

Organizar a leitura para que recrutadores identifiquem o perfil e que líderes técnicos possam examinar a contribuição individual nos projetos. Usar composição editorial, hierarquia tipográfica, espaço em branco e contraste para distinguir responsabilidades, evidências práticas e estudos.

- A assinatura visual pode explorar o monograma LG. A ilustração do Pão de Açúcar com conexões digitais depende da imagem que Luciano fornecerá.
- Testar Space Grotesk em títulos e DM Sans nos textos, com fontes locais otimizadas e alternativas de sistema. Reservar monoespaçada para conteúdo técnico.
- Avaliar o [portfólio anterior](https://lucianogarcia.vercel.app/) apenas como referência de contexto. Criar composição própria. Evitar repetição de cartões, brilhos, gradientes, transparências, sombras e movimento sem função.
- Nas competências, usar rótulos textuais para experiência profissional, projetos e estudo. Evitar barras de porcentagem e distinções baseadas apenas em cor.

## Paleta candidata

| Papel inicial             | Cores                 |
| ------------------------- | --------------------- |
| Fundos escuros            | `#040923` e `#0B203B` |
| Ação principal e destaque | `#124EDB` e `#2865FF` |
| Acento turquesa           | `#70EBDF`             |
| Superfícies claras        | `#FFFFFF` e `#F4F7FB` |
| Texto em fundo claro      | `#0A1733` e `#40516A` |

Razões calculadas por luminância relativa para cores opacas, arredondadas para duas casas. A [WCAG 2.2, critério 1.4.3](https://www.w3.org/TR/WCAG22/#contrast-minimum) pede pelo menos 4,5:1 para texto comum. Recalcular com os estados e fundos efetivos antes de aprovar os tokens.

| Texto     | Fundo     | Contraste | Uso em texto comum       |
| --------- | --------- | --------: | ------------------------ |
| `#FFFFFF` | `#040923` |   19,65:1 | Título atual             |
| `#70EBDF` | `#040923` |   13,70:1 | Aviso atual              |
| `#0A1733` | `#F4F7FB` |   16,52:1 | Candidato                |
| `#40516A` | `#F4F7FB` |    7,51:1 | Candidato                |
| `#FFFFFF` | `#124EDB` |    6,69:1 | Candidato                |
| `#FFFFFF` | `#2865FF` |    4,78:1 | Reavaliar em cada estado |
| `#2865FF` | `#040923` |    4,11:1 | Evitar                   |
| `#70EBDF` | `#FFFFFF` |    1,43:1 | Evitar                   |

## Critérios para as próximas etapas

- No Design System, centralizar cores primitivas e semânticas, tipografia, espaçamento, raios, sombras, containers, breakpoints, camadas, transições, foco e estados. Integrar CSS custom properties ao tema do Tailwind sem duplicar valores.
- Projetar primeiro para 320 px. Conferir também 375, 390, 430, 768, 1024, 1280, 1440 e 1920 px, textos longos, zoom, fontes alternativas e conexões lentas.
- Aplicar WCAG 2.2 AA. Validar landmarks, ordem de headings, textos alternativos, rótulos, navegação por teclado, foco visível, alvos de toque e leitor de tela. Incluir atalho para o conteúdo ao introduzir navegação repetida.
- Manter a leitura sem JavaScript e respeitar `prefers-reduced-motion`. Evitar interações indispensáveis disponíveis só com mouse ou efeitos que atrasem a leitura.
