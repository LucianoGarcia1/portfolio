# Portfólio profissional de Luciano Garcia

Portfólio profissional de Luciano Garcia, reunindo experiências em suporte de TI, sistemas, integrações, APIs e desenvolvimento web, além de estudos em automação de processos e inteligência artificial.

A rota `/` exibe o nome e um aviso de desenvolvimento em português. A infraestrutura de CI e segurança chegou a `main` pelo [PR #5](https://github.com/LucianoGarcia1/portfolio/pull/5). O encerramento da Etapa 03 depende da integração da sincronização do histórico e da revisão das atualizações pendentes do Dependabot. Consulte o [roteiro de entregas](docs/ROADMAP.md).

## Como executar

Use Node.js 24 LTS (mínimo 24.24.0) e npm. A versão de referência está em [`.nvmrc`](.nvmrc). A fundação foi verificada com npm 11.21.3. Nenhuma variável de ambiente, conta externa ou chave é necessária.

Na raiz, com o NVM carregado, instale a versão indicada caso ainda não esteja disponível.

```bash
nvm install
nvm use
npm ci --ignore-scripts
npm run dev
```

Sem NVM, use a versão indicada de Node.js e execute os dois comandos do npm. Abra o endereço mostrado pelo Astro, normalmente [http://localhost:4321](http://localhost:4321). Encerre o servidor em primeiro plano com `Ctrl+C`.

Todas as ferramentas estão em `devDependencies` e devem estar disponíveis no ambiente de build. O comando `npm ci` recria `node_modules/` a partir do lockfile. A opção `--ignore-scripts` desativa os scripts de ciclo de vida durante a instalação.

## Comandos

| Comando                | Finalidade                                                                 |
| ---------------------- | -------------------------------------------------------------------------- |
| `npm run dev`          | Iniciar o servidor de desenvolvimento com recarga local.                   |
| `npm run build`        | Gerar o site estático em `dist/`.                                          |
| `npm run preview`      | Servir o último build para conferência local.                              |
| `npm run lint`         | Analisar JavaScript e Astro com ESLint, sem tolerar avisos.                |
| `npm run format:check` | Conferir formatação com Prettier.                                          |
| `npm run format`       | Formatar os arquivos suportados no diretório de trabalho.                  |
| `npm audit`            | Consultar os alertas conhecidos da árvore de dependências no registro npm. |

## Arquitetura e estrutura

O Astro 7 transforma a página em HTML no build. O plugin `@tailwindcss/vite` gera o CSS do Tailwind 4 a partir das classes usadas em `src/`. O JavaScript usa ES Modules e fica nas ferramentas e no build. A página atual funciona sem scripts no navegador.

```text
src/pages/index.astro    Rota inicial, metadados e conteúdo provisório
src/styles/global.css    Entrada do Tailwind CSS
public/icons/layers.svg  Ícone local usado na página e na aba
astro.config.mjs         Saída estática e integração com Vite
eslint.config.js         Regras para JavaScript e Astro
package.json             Scripts e versões das ferramentas
package-lock.json        Resolução reproduzível das dependências
docs/                    Arquitetura, design, segurança e roteiro
AGENTS.md                Instruções para as próximas sessões
```

Consulte as [decisões de arquitetura](docs/ARCHITECTURE.md) e as [diretrizes de design](docs/DESIGN.md) antes de criar componentes ou seções.

## Desenvolvimento e validação

1. Leia [AGENTS.md](AGENTS.md), confira `git status --short --branch` e delimite a etapa autorizada.
2. Preserve as alterações existentes. Ao mudar um comportamento, teste o caminho esperado, falhas e limites que afetam o usuário.
3. Execute `npm run lint`, `npm run format:check`, `npm run build` e `npm audit`. Revise o diff, os arquivos novos e o [procedimento de segurança](docs/SECURITY.md).
4. Após o build, execute `npm run preview`. Desative JavaScript e confira o título, o nome, o aviso e o ícone em `/`. A 320 px, a página deve caber sem rolagem horizontal. A partir de 640 px, o título deve aumentar. Confira também a leitura com zoom de 200%.

Ainda não há script `test`. Playwright está previsto para fluxos de navegação e acessibilidade. Vitest entra quando houver lógica de aplicação relevante.

### Integração contínua

O [workflow CI](.github/workflows/ci.yml) verifica PRs destinados a `develop` ou `main` e pushes nessas branches. O job `CI / Qualidade, build e auditoria` usa Ubuntu 24.04 e a versão do Node.js indicada em `.nvmrc`. Os dois jobs passaram na [CI #7 em `develop`](https://github.com/LucianoGarcia1/portfolio/actions/runs/51339729698) após o PR #4 e na [CI #9 em `main`](https://github.com/LucianoGarcia1/portfolio/actions/runs/51357098507) após o PR #5. As duas branches exigem os [checks da CI](docs/SECURITY.md#proteção-de-branches) e que a branch do PR esteja atualizada antes do merge.

Para reproduzir as etapas na raiz, use o Node.js de referência. A instalação recria `node_modules/`. No Windows PowerShell, substitua `npm` por `npm.cmd` se a política de execução bloquear `npm.ps1`.

```bash
npm ci --ignore-scripts
npm run lint
npm run format:check
npm run build
npm audit --include=dev --audit-level=low
```

Em caso de falha, abra a execução em **Actions → CI**, identifique a primeira etapa com erro e repita o comando no mesmo commit. Para erros de instalação, confira a versão do Node.js, a conexão com o registro e a consistência entre manifesto e lockfile. Para erros de formatação no Windows, confira LF com `git ls-files --eol`. Para alertas, siga a [política de auditoria](docs/SECURITY.md#integração-contínua).

O job paralelo `CI / Verificação de segredos` examina os commits do evento com Gitleaks e foi validado no Ubuntu 24.04. Consulte o procedimento para investigar uma falha com segurança. [Verificação de segredos e segurança do código](docs/SECURITY.md#verificação-de-segredos-e-segurança-do-código)

### Fluxo Git

O remoto `origin` está conectado via HTTPS. `main` é a branch padrão no GitHub. [Repositório oficial](https://github.com/LucianoGarcia1/portfolio)

| Branch      | Base      | Responsabilidade                            |
| ----------- | --------- | ------------------------------------------- |
| `main`      | —         | Manter as versões estáveis.                 |
| `develop`   | —         | Integrar as entregas para a próxima versão. |
| `feature/*` | `develop` | Desenvolver funcionalidades e melhorias.    |
| `bugfix/*`  | `develop` | Corrigir problemas em desenvolvimento.      |
| `release/*` | `develop` | Preparar e estabilizar uma versão.          |
| `hotfix/*`  | `main`    | Corrigir problemas urgentes em produção.    |

Toda mudança em `main` ou `develop` passa por Pull Request (PR). Confira a branch de destino, descreva o escopo, registre as verificações executadas e resolva as conversas de revisão antes de integrar. [Proteções de branches](docs/SECURITY.md#proteção-de-branches)

Use Conventional Commits com descrição em português e escopo opcional, como `docs(git): documenta a governança do repositório`.

#### Estratégia de merge

- **Features e bugfixes curtos destinados a `develop`.** Use **Squash and merge** para consolidar o PR em um único commit. Ajuste a mensagem final ao padrão Conventional Commits em português.
- **Releases e hotfixes destinados a `main`.** Use **Create a merge commit** no PR. Em seguida, integre `main` em `develop` por outro PR com merge commit. Assim, os commits da entrega e a ancestralidade entre as branches de longa duração ficam preservados.
- **Reconciliação de histórico após a release do PR #5.** O squash merge deixou `main` e `develop` com o mesmo conteúdo e históricos divergentes. O merge local em `bugfix/sincronizacao-main` preservou a árvore de arquivos. A integração dessa branch em `develop` deve preservar o merge commit para concluir a reconciliação.

### Publicação futura

A Vercel é o destino previsto. Antes da primeira publicação, validar conteúdo e privacidade, conferir a versão de Node.js, instalar as dependências de build, gerar `dist/` e revisar uma prévia autorizada. Confirmar domínio, HTTPS, cabeçalhos e plano de reversão antes de promover a versão aprovada. Toda publicação depende de autorização explícita.
