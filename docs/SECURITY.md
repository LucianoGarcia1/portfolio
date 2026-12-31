# Segurança e privacidade

## Superfície atual

A página é estática. O navegador recebe apenas HTML, CSS e um SVG local. Não há autenticação, formulário, telemetria da aplicação, banco de dados ou necessidade de `.env`. Os principais pontos de revisão são a cadeia de build, o conteúdo público e os arquivos enviados à hospedagem.

- Considere públicos todos os arquivos em `public/` e tudo o que o build escreve em `dist/`. Revise também imagens, metadados de PDFs e links. Não publique informações internas, dados de terceiros ou credenciais.
- Não copie segredos do projeto anterior. Nunca registre valores de `.env` em logs, exemplos ou commits. O `.gitignore` cobre os arquivos de ambiente. Só crie uma amostra com nomes e valores fictícios quando houver necessidade.
- Mantenha a interpolação escapada do Astro. O ESLint rejeita `set:html` em arquivos Astro. Não use `eval`, HTML externo sem sanitização ou scripts de terceiros sem avaliação. Valide protocolos e destinos ao introduzir links dinâmicos.
- Mantenha a comunicação inicial por links diretos. Antes de qualquer coleta de dados, avaliar finalidade, minimização, retenção e privacidade, inclusive os impactos da LGPD.

## Proteção de branches

O ruleset `portfolio-main-develop` está ativo no GitHub e protege `main` e `develop`.

- Pull Request obrigatório para integrar mudanças, com zero aprovações exigidas.
- Todas as conversas de revisão precisam estar resolvidas antes do merge.
- A branch do PR precisa estar atualizada em relação à branch de destino antes do merge.
- Force push e exclusão das branches bloqueados.
- Nenhum bypass configurado.

O ruleset exige os dois checks abaixo em `main` e `develop`. Ambos estão associados ao GitHub Actions, com `integration_id` igual a `15368`.

- `CI / Qualidade, build e auditoria`
- `CI / Verificação de segredos`

Os dois checks passaram na [CI #7 em `develop`](https://github.com/LucianoGarcia1/portfolio/actions/runs/51339729698) após o PR #4 e na [CI #9 em `main`](https://github.com/LucianoGarcia1/portfolio/actions/runs/51357098507) após o PR #5.

## Integração contínua

- O evento `pull_request` permite verificar contribuições de forks sem segredos personalizados. O GitHub pode exigir aprovação para executar contribuições externas. Revise mudanças no workflow e nos scripts antes de aprovar. O job solicita apenas `contents: read` e o checkout usa `persist-credentials: false`.
- Uma nova execução do mesmo PR cancela a anterior. O grupo distingue workflow, evento e número do PR. Cada push tem seu próprio grupo pelo ID da execução. Não há filtros de caminhos.
- Fixe as Actions oficiais por SHA completo e anote a versão em comentário. Ao atualizar, confira a release, o commit da tag no repositório oficial, os requisitos do runner e os avisos de segurança.
- Um job de até 10 minutos compartilha uma instalação limpa entre as [etapas de validação](../README.md#integração-contínua). O cache automático do npm está desativado. Os scripts de instalação ficam desativados, mas os comandos de validação executam código do projeto. A primeira falha interrompe as etapas seguintes.
- A auditoria inclui as ferramentas de desenvolvimento porque elas geram o site. Qualquer vulnerabilidade de severidade baixa ou superior reprova o job. Se o registro falhar, confirme a disponibilidade e repita a execução. Para um alerta, rastreie a dependência com `npm explain <pacote>`, avalie o aviso e proponha a correção separadamente.

## Verificação de segredos e segurança do código

O proprietário confirmou a configuração de Private vulnerability reporting, Dependency graph, Dependabot alerts, Malware alerts, Dependabot security updates, Secret Protection, Push protection e CodeQL com Default setup. A primeira execução do CodeQL em `main` para JavaScript/TypeScript terminou com sucesso. A execução bem-sucedida confirma que a análise rodou. A cobertura e os alertas devem ser avaliados separadamente. [Execução do CodeQL](https://github.com/LucianoGarcia1/portfolio/actions/runs/51122659041)

- **Gitleaks** verifica padrões de segredos nas alterações dos commits do PR ou push. Arquivos `.astro` entram como texto quando há diffs textuais. A análise depende das regras e do conteúdo examinado.
- **Secret Protection** reúne recursos do GitHub para detectar e acompanhar segredos. **Push protection** verifica padrões suportados no envio e pode bloquear o push antes da entrada no repositório.
- **CodeQL** analisa código para localizar problemas de segurança nas linguagens suportadas. Verifique o que o extrator alcança em JavaScript e TypeScript. A execução em JavaScript/TypeScript não estabelece cobertura do frontmatter, dos scripts embutidos e dos templates em `.astro`. Revise essas áreas manualmente.
- **Dependabot** acompanha versões e vulnerabilidades de dependências. **Private vulnerability reporting** permite receber relatos em privado.

### Gitleaks na CI

O job `CI / Verificação de segredos` roda em paralelo ao job de qualidade. Usa Ubuntu 24.04, histórico completo, acesso de leitura e checkout sem persistência de credenciais. No PR, examina `base..head` com os SHAs do evento, incluindo os commits do fork. No push, examina `before..after`. No primeiro push ou quando o commit anterior estiver indisponível, examina o histórico alcançável a partir do commit final. Um PR com base indisponível ou evento com commit final indisponível reprova. Um evento de exclusão não introduz commits.

A CLI usa as regras embutidas e lê os objetos Git fora da árvore de trabalho. Arquivos de configuração ou supressão do PR e comentários de exceção não são usados. A CI conta os bytes da saída do scanner com o nível de log em erro e publica somente um resumo do resultado. Achados, diagnósticos de erro com retorno zero e falhas operacionais reprovam o job. A análise é limitada aos intervalos selecionados e aos padrões reconhecidos. Revise alterações ao próprio workflow como mudanças de segurança, pois um PR pode modificar a definição executada pelo evento `pull_request`.

Para atualizar o Gitleaks, consulte a release oficial, as mudanças incompatíveis e os avisos de segurança. Compare o SHA-256 do arquivo Linux x64 com o manifesto oficial e atualize versão e checksum juntos. Repita os testes com repositório limpo, dado fictício e falha operacional antes de revisar a execução no GitHub. [Releases oficiais](https://github.com/gitleaks/gitleaks/releases)

### Resposta a uma exposição

1. Investigue em ambiente privado e identifique a credencial pelo serviço, escopo e commit. Evite copiar valores para comentários, tickets ou logs.
2. Revogue ou desative a credencial exposta imediatamente e rotacione-a no provedor. Atualize os consumidores pelo mecanismo aprovado de segredos e verifique o funcionamento.
3. Avalie o período de exposição, os acessos registrados e os sistemas afetados. Retire o valor do código e revise também logs, artefatos e cópias. Uma eventual limpeza do histórico exige coordenação e autorização próprias.
4. Documente o incidente sem incluir o valor. Repita as verificações e encerre o alerta após confirmar a contenção.

## Dependências

1. Conferir origem, manutenção, versão estável, requisitos do Node.js, dependências pares, changelog, scripts de instalação e avisos de segurança. Justificar novas dependências e obter aprovação antes de instalar pacotes de produção.
2. Usar npm e revisar `package.json` e `package-lock.json` juntos. Gerar o lockfile pelo npm e mantê-lo no controle de versão. Para uma instalação limpa, usar [`npm ci`](https://docs.npmjs.com/cli/v11/commands/npm-ci/) com `--ignore-scripts` enquanto os pacotes permitirem.
3. Conferir `npm ls --all` e [`npm audit`](https://docs.npmjs.com/cli/v11/commands/npm-audit/) incluindo dependências de desenvolvimento. Investigar origem, alcance e atualização compatível de cada alerta. Consultar também os avisos do [Node.js](https://nodejs.org/en/blog/vulnerability) e do [Astro](https://github.com/withastro/astro/security/advisories). A auditoria cobre riscos conhecidos e não certifica o site.
4. Registrar decisões e revalidar build, página, lint e formatação. Não executar `npm audit fix --force` nem fazer atualizações em massa.

### Dependabot

A [configuração](../.github/dependabot.yml) entrou em `develop` pelo [PR #3](https://github.com/LucianoGarcia1/portfolio/pull/3) e em `main` pelo [PR #5](https://github.com/LucianoGarcia1/portfolio/pull/5). Os version updates estão ativos para npm e GitHub Actions.

Em `develop`, o Dependabot atualizou o Prettier para 3.10.3 e o Astro para 7.5.3. A proposta intermediária para Astro 7.5.2 foi fechada sem merge. A branch padrão `main` usa Astro 7.5.1 e Prettier 3.10.2 na base da release do PR #5. [Resultados da Etapa 03](ROADMAP.md#atividades-da-etapa-03)

| Recurso          | Finalidade                                                                                      |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| Alerts           | Sinalizar vulnerabilidades conhecidas identificadas no grafo de dependências da branch padrão.  |
| Security updates | Propor PRs de correção para a branch padrão quando o recurso estiver habilitado.                |
| Version updates  | Propor PRs de atualização de rotina para `develop`, conforme o agendamento de cada ecossistema. |

As atualizações de versão de npm e GitHub Actions estão agendadas para segunda-feira às 09:00 no fuso `America/Sao_Paulo`, com até três e dois PRs simultâneos, respectivamente. Os limites, o agendamento e os grupos dessas entradas se aplicam às atualizações de versão em `develop`. Os alerts e as atualizações de segurança dependem das configurações de segurança do GitHub.

No npm, agrupar minor e patch de Tailwind, ESLint e Prettier com seus respectivos plugins. O Astro tem PR próprio, pois seus plugins diretos no projeto integram as ferramentas de lint e formatação. Atualizações major ficam fora dos grupos. Revisar changelog, breaking changes, peer dependencies, compatibilidade com Node.js e o lockfile. Preservar versões exatas no manifesto e exigir revisão humana e CI aprovada antes do merge. Nas Actions, conferir o SHA completo, o comentário da release oficial e a compatibilidade com o runner. O Dependabot pode atualizar o SHA e o comentário de versão juntos.

Ao revisar atualizações automáticas, confira o ecossistema, a branch de destino e o resultado dos checks obrigatórios. Para PRs de segurança integrados em `main`, levar a correção de volta a `develop` por PR conforme o fluxo de hotfix.

### Exceção temporária do SVGO

Na Etapa 01, o Astro 7.5.1 resolveu SVGO 4.1.0, que depende de `css-what` 7 diretamente e via `css-select` 6. Os quatro apontamentos moderados na árvore tinham origem em três avisos sobre [delimitadores CSS](https://github.com/advisories/GHSA-4x64-245j-54h4), [análise](https://github.com/advisories/GHSA-2xp8-p559-r942) e [serialização de seletores](https://github.com/advisories/GHSA-9j36-46c5-8qff). O site atual não recebe seletores ou SVGs de visitantes.

Na Etapa 03.3.1, a [auditoria do PR #4](https://github.com/LucianoGarcia1/portfolio/actions/runs/51322416905) apontou quatro pacotes na mesma cadeia. Os seis avisos sobre `domutils@3.2.2` envolvem consumo excessivo de recursos e estouro da pilha. As correções chegaram em [domutils 4.1.0](https://github.com/fb55/domutils/releases/tag/v4.1.0). O risco para este site está concentrado nas ferramentas de build e no processamento de entradas externas.

O [manifesto](../package.json) restringe os [overrides do npm](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/#overrides) a `svgo@4.1.0`. O SVGO declara `css-select@^6` e `css-what@^7`. A exceção usa `css-select@7.0.0` e mantém `css-what@8.1.0`. O primeiro aceita `domutils@^4.0.2`, e o lockfile resolve `4.1.2`. A faixa também permite versões vulneráveis, portanto confira a resolução efetiva ao regenerar o lockfile.

O [css-select 7](https://github.com/fb55/css-select/releases/tag/v7.0.0) usa ESM, exige Node.js 20.19.0 ou posterior e remove exports obsoletos. O teste com o adaptador do SVGO confirmou `is`, `selectOne` e `selectAll`. A pseudoclasse `:enabled` passou a corresponder apenas a controles de formulário. Um `<rect>` deixou de corresponder nos testes. Revise esse seletor ao importar SVGs.

A revisão do Astro 7.5.3 confirmou que o SVGO 4.1.0 e as versões efetivas de `css-select`, `css-what` e `domutils` foram preservados. A auditoria estrita passou e os testes diretos com SVGO cobriram seletores, estilos, entradas inválidas, `:enabled` e a otimização do ícone do projeto. Os overrides seguem necessários porque as faixas declaradas pelo SVGO ainda não incluem as versões corrigidas usadas no projeto. [PR #9](https://github.com/LucianoGarcia1/portfolio/pull/9)

A cada atualização de Astro ou SVGO, confira `npm ls astro svgo css-select css-what domutils` e `npm explain domutils`. Reavalie cada override e remova-o quando a árvore oficial resolver versões corrigidas e compatíveis por conta própria. Regenere o lockfile pelo npm, faça uma instalação limpa e repita a auditoria estrita e os testes de seletores, estilos e otimização. Exercite o SVGO diretamente, pois o build copia o ícone em `public/`.

O Astro 7.5.3 continua fixando `get-tsconfig@5.0.0-beta.7` internamente. O lockfile inclui versões beta opcionais de `@emnapi/core` e `@emnapi/runtime` para WebAssembly. As dependências diretas usam versões estáveis. Acompanhar os pacotes de origem antes de substituir dependências internas.

## Revisão antes da publicação

- Inspecionar o diff e os arquivos novos, verificar segredos localmente sem exibir valores e revisar o resultado em `dist/`. Usar só dados fictícios nas demonstrações.
- Revisar as permissões e os SHAs das Actions e conferir os resultados da CI para o commit a publicar.
- Em prévia autorizada, verificar HTTPS e [cabeçalhos de segurança](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html). Definir CSP conforme os recursos reais, incluindo [`frame-ancestors`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors). Testar `X-Content-Type-Options`, `Referrer-Policy` e `Permissions-Policy` sem interromper CSS, fontes, imagens ou navegação.
- Essas políticas e a hospedagem ainda não foram configuradas. Não fazer testes invasivos em produção ou em serviços externos. Confirmar autorização antes de publicar.
