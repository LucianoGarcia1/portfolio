# Roteiro de entregas

As etapas **01** (fundação e arquitetura) e **01.1** (revisão técnica e refinamento da fundação) foram **concluídas e aprovadas**. A **Etapa 02** está **em andamento**. As etapas **03 a 18** estão planejadas. Cada entrega exige escopo autorizado, validação, revisão do diff e aceite antes da próxima.

| Etapa | Entrega                  | Critério de conclusão                                                                                                               |
| ----- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| 01    | Fundação e arquitetura   | Git local em `main`, instalação por lockfile, página mínima, Tailwind, lint, formatação, build, auditoria e documentação revisados. |
| 02    | GitFlow e GitHub         | Estabelecer o GitFlow local, conectar o repositório remoto autorizado e configurar as proteções e regras de revisão acordadas.      |
| 03    | Segurança e CI           | Validar permissões mínimas, Dependabot e verificações automatizadas de qualidade, segredos e dependências.                          |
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

- **02.1 — Versionamento inicial e GitFlow local.** Revisão dos arquivos, primeiro commit em `main` e criação de `develop` a partir desse commit.
- **02.2 — Conexão com o GitHub.** O repositório remoto foi criado manualmente e ainda aguarda conexão com o projeto local.
- **02.3 — Proteções e configurações do repositório.** Revisar as opções disponíveis e aplicar as proteções e regras aprovadas.

## Metas a medir

- Lighthouse com Performance de pelo menos 95 e Accessibility, Best Practices e SEO em 100.
- [Core Web Vitals](https://web.dev/articles/vitals) com LCP de até 2,5 s, CLS de até 0,1 e INP de até 200 ms. Separar avaliações de laboratório de medições de campo.
- WCAG 2.2 AA e os [cenários de responsividade e leitura](DESIGN.md#critérios-para-as-próximas-etapas).

São metas. Registrar ambiente, data, resultado e limitações quando as medições forem executadas.
