# Roteiro de entregas

As etapas **01**, **01.1** e **02** foram **concluídas e aprovadas**. A Etapa **03** está tecnicamente concluída. A Etapa **04** (Design System) é a próxima entrega planejada, seguida das etapas **05 a 18**. Cada entrega exige escopo autorizado, validação, revisão do diff e aceite antes da próxima.

| Etapa | Entrega                  | Critério de conclusão                                                                                                               |
| ----- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| 01    | Fundação e arquitetura   | Git local em `main`, instalação por lockfile, página mínima, Tailwind, lint, formatação, build, auditoria e documentação revisados. |
| 02    | GitFlow e GitHub         | Estabelecer o GitFlow local, conectar o remoto, aplicar as proteções e documentar o fluxo de integração.                            |
| 03    | Segurança e CI           | Configurar GitHub Actions, Dependabot e verificações obrigatórias de qualidade, segredos e dependências, com permissões mínimas.    |
| 04    | Design System            | Aprovar tokens, fontes locais, contraste, estados interativos e foco.                                                               |
| 05    | Protótipo                | Validar composição, leitura e hierarquia em telas pequenas e grandes com Luciano.                                                   |
| 06    | Header e navegação       | Testar menu responsivo, atalho de conteúdo, seção ativa, foco, teclado e acesso ao contato.                                         |
| 07    | Hero                     | Conferir posicionamento, localização, ilustração fornecida e destinos reais de projetos, currículo e perfis.                        |
| 08    | Sobre mim                | Revisar a trajetória e separar experiência prática de estudos e interesses.                                                         |
| 09    | Experiência              | Confirmar empresas, cargos, datas, atribuições e privacidade das contribuições.                                                     |
| 10    | Competências             | Agrupar por área e distinguir trabalho, projetos e estudos com rótulos acessíveis.                                                  |
| 11    | Projetos                 | Documentar problema, solução, decisões e participação. Revisar imagens, links públicos e dados fictícios.                           |
| 12    | Formação e certificações | Confirmar curso, previsão de conclusão, instituição, datas e links de verificação disponíveis.                                      |
| 13    | Contato e rodapé         | Testar links diretos, e-mail profissional confirmado, currículo revisado e navegação complementar.                                  |
| 14    | Página 404               | Validar status HTTP, mensagem e retorno acessível à página inicial.                                                                 |
| 15    | SEO e compartilhamento   | Confirmar domínio e URLs, metadados, canonical, Open Graph, Twitter Cards, sitemap, robots.txt e Person em JSON-LD.                 |
| 16    | Testes e auditoria       | Verificar fluxos E2E, links, teclado, leitor de tela, responsividade, segurança e desempenho.                                       |
| 17    | Otimizações finais       | Comparar medições antes e depois dos ajustes em imagens, fontes, CSS e JavaScript. Registrar desvios.                               |
| 18    | Release e publicação     | Revisar versão, prévia, HTTPS, cabeçalhos e reversão. Publicar apenas com autorização e conferir o resultado.                       |

## Atividades da Etapa 02

- **02.1 — Versionamento inicial e GitFlow local.** Concluída e aprovada. O commit inicial em `main` serviu de base para `develop`.
- **02.2 — Conexão com o GitHub.** Concluída e aprovada. `main` e `develop` estão publicadas com seus upstreams em `origin`. `main` é a branch padrão do GitHub.
- **02.3 — Governança Git e proteção das branches.** Concluída e aprovada. As [proteções de `main` e `develop`](SECURITY.md#proteção-de-branches) estão ativas. O PR #1 foi integrado a `develop`.

## Atividades da Etapa 03

- **03.1 — GitHub Actions e integração contínua.** Concluída e aprovada. A CI passou no [PR #2](https://github.com/LucianoGarcia1/portfolio/pull/2) e no push em `develop` após o squash merge (`b011f33`).
- **03.2 — Dependabot e gestão de dependências.** Concluída e aprovada. As atualizações de versão de npm e GitHub Actions estão ativas. A configuração entrou em `develop` pelo PR #3 e em `main` pelo PR #5. [PR #3](https://github.com/LucianoGarcia1/portfolio/pull/3) · [PR #5](https://github.com/LucianoGarcia1/portfolio/pull/5)
- **03.3 — Verificação de segredos e segurança do código.** O [PR #4](https://github.com/LucianoGarcia1/portfolio/pull/4) foi integrado em `develop` e a [CI #7](https://github.com/LucianoGarcia1/portfolio/actions/runs/51339729698) passou. O Gitleaks foi validado no Ubuntu 24.04. O [CodeQL](https://github.com/LucianoGarcia1/portfolio/actions/runs/51122659041) executou com sucesso com o Default setup.
- **03.3.1 — Correção da cadeia do SVGO.** A [correção do domutils](SECURITY.md#exceção-temporária-do-svgo) foi integrada pelo PR #4, com auditoria aprovada em `develop`.
- **03.4 — Checks obrigatórios e validação das proteções.** O [ruleset `portfolio-main-develop`](SECURITY.md#proteção-de-branches) está ativo. Exige os dois checks da CI e a atualização da branch do PR em relação à base antes do merge. O PR #5 foi integrado por squash em `main`, onde a [CI #9](https://github.com/LucianoGarcia1/portfolio/actions/runs/51357098507) passou.
- **03.4.4 — Reconciliação do histórico.** O PR #8 integrou `bugfix/sincronizacao-main` em `develop` com um merge commit e registrou a reconciliação na documentação. O commit da release em `main` voltou a fazer parte da ancestralidade de `develop`. [PR #8](https://github.com/LucianoGarcia1/portfolio/pull/8)
- **03.5 — Encerramento técnico.** O PR #6 integrou Prettier 3.10.3 em `develop`. O PR #7 (Astro 7.5.2) foi fechado sem merge e substituído pelo PR #9, que integrou Astro 7.5.3 e revalidou a exceção do SVGO. Após o merge, os dois jobs da CI #18 passaram no commit `0b85be4` de `develop`. [PR #6](https://github.com/LucianoGarcia1/portfolio/pull/6) · [PR #7](https://github.com/LucianoGarcia1/portfolio/pull/7) · [PR #9](https://github.com/LucianoGarcia1/portfolio/pull/9) · [CI #18](https://github.com/LucianoGarcia1/portfolio/actions/runs/52532941300)

## Metas a medir

- Lighthouse com Performance de pelo menos 95 e Accessibility, Best Practices e SEO em 100.
- [Core Web Vitals](https://web.dev/articles/vitals) com LCP de até 2,5 s, CLS de até 0,1 e INP de até 200 ms. Separar avaliações de laboratório de medições de campo.
- WCAG 2.2 AA e os [cenários de responsividade e leitura](DESIGN.md#critérios-para-as-próximas-etapas).

São metas. Registrar ambiente, data, resultado e limitações quando as medições forem executadas.
