# Arquitetura

## Fluxo da Etapa 01

O site tem uma rota. A [configuração do Astro](../astro.config.mjs) declara `output: 'static'` para deixar explícito que a entrega é pré-renderizada.

1. O Astro lê [`src/pages/index.astro`](../src/pages/index.astro) e resolve o `import` de CSS durante o build.
2. O plugin oficial [`@tailwindcss/vite`](https://tailwindcss.com/docs/installation/framework-guides/astro) processa [`global.css`](../src/styles/global.css). A opção [`source('../')`](https://tailwindcss.com/docs/detecting-classes-in-source-files#setting-your-base-path) limita a detecção de classes a `src/`, a partir da pasta de estilos.
3. O build grava `dist/index.html` e o CSS compilado. O Astro copia `public/icons/layers.svg` sem transformação. A URL no HTML é `/icons/layers.svg`.
4. O navegador solicita os arquivos estáticos. A rota não exige Node.js em execução, hidratação, API, banco de dados ou serviços de terceiros.

## Decisões e consequências

- **Inicialização manual mínima.** O [procedimento do Astro](https://docs.astro.build/en/install-and-setup/#manual-setup) permite configurar os arquivos na raiz sem exemplos, criação automática de commits ou código TypeScript na aplicação. O Astro pode gerar declarações internas em `.astro/`.
- **JavaScript com ES Modules.** `"type": "module"` vale para a configuração do ESLint e os módulos `.js`. Use a área entre `---` do Astro para preparar o conteúdo no build. Um `<script>` no HTML só se justifica por uma interação que precise dele.
- **Build reproduzível.** `.nvmrc` indica a versão de referência do Node.js. `engines.node` permite correções posteriores da linha 24. As versões diretas são exatas e o npm resolve as transitivas em `package-lock.json`. O [ajuste temporário do SVGO](SECURITY.md#exceção-temporária-do-svgo) exige revisão nas atualizações.
- **Uma página por enquanto.** O título, a descrição e a marcação pertencem à única rota. Extraia um layout ao compartilhar estrutura entre páginas. Centralize os valores visuais no Design System quando a paleta for validada.

## Quando ampliar

Crie pastas conforme surgirem consumidores reais.

| Local                                    | Responsabilidade                                                                                               |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `src/pages/` e `src/layouts/`            | Compor rotas e compartilhar a estrutura do documento e os metadados.                                           |
| `src/data/`                              | Manter perfis, experiências, competências, projetos e certificados em dados locais, separados da apresentação. |
| `src/components/ui/` e `layout/`         | Reutilizar elementos visuais e de navegação ou estrutura, respectivamente.                                     |
| `src/components/sections/` e `features/` | Compor seções completas e isolar funcionalidades interativas específicas.                                      |
| `src/styles/` e `src/assets/`            | Definir estilos e tokens, processar fontes, imagens e ilustrações no build.                                    |
| `public/`                                | Entregar diretamente recursos já revisados que precisam de URL estável.                                        |
| `src/scripts/` e `src/utils/`            | Isolar comportamentos do navegador e funções reutilizáveis com finalidade concreta.                            |
| `tests/unit/` e `tests/e2e/`             | Verificar regras isoladas e jornadas reais quando implementadas.                                               |

Nas futuras seções, a página importa os dados locais, seleciona o que pode ser publicado e passa propriedades aos componentes. Preserve o conteúdo principal no HTML e adicione interação progressivamente. Reavalie a saída estática apenas se um requisito aprovado exigir processamento por requisição.
