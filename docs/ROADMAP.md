# Roteiro de entregas

As etapas **01**, **01.1** e **02** foram **concluídas e aprovadas**. A Etapa **03** está em andamento. As etapas **04 a 18** estão planejadas. Cada entrega exige escopo autorizado, validação, revisão do diff e aceite antes da próxima.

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
- **03.2 — Dependabot e gestão de dependências.** Concluída e aprovada. A configuração foi integrada por squash pelo [PR #3](https://github.com/LucianoGarcia1/portfolio/pull/3) e a CI passou no PR e em `develop`. Os version updates aguardam a promoção a `main`.
- **03.3 — Verificação de segredos e segurança do código.** Em revisão no [PR #4](https://github.com/LucianoGarcia1/portfolio/pull/4). O job Gitleaks passou no GitHub. O CodeQL usa o Default setup.
- **03.3.1 — Correção da cadeia do SVGO.** Em revisão local. A auditoria falhou na primeira execução do PR #4. A [correção temporária](SECURITY.md#exceção-temporária-do-svgo) aguarda nova execução da CI no GitHub.
- **03.4 — Checks obrigatórios e validação das proteções.** Planejada. Confirmar o nome do check em execuções reais antes de alterar o ruleset.

## Metas a medir

- Lighthouse com Performance de pelo menos 95 e Accessibility, Best Practices e SEO em 100.
- [Core Web Vitals](https://web.dev/articles/vitals) com LCP de até 2,5 s, CLS de até 0,1 e INP de até 200 ms. Separar avaliações de laboratório de medições de campo.
- WCAG 2.2 AA e os [cenários de responsividade e leitura](DESIGN.md#critérios-para-as-próximas-etapas).

São metas. Registrar ambiente, data, resultado e limitações quando as medições forem executadas.
