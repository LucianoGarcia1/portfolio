# Portfólio profissional de Luciano Garcia

Portfólio profissional de Luciano Garcia, reunindo experiências em suporte de TI, sistemas, integrações, APIs e desenvolvimento web, além de estudos em automação de processos e inteligência artificial.

As etapas **01 e 01.1** foram concluídas e aprovadas. A **Etapa 02** está em andamento com o versionamento inicial e o GitFlow local. A rota `/` exibe o nome e um aviso de desenvolvimento em português. As entregas futuras estão no [roteiro de entregas](docs/ROADMAP.md).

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

### Fluxo Git

`main` recebe versões estáveis e `develop` integra o trabalho aprovado. Crie `feature/*`, `bugfix/*` e `release/*` a partir de `develop`. Para correções urgentes em produção, crie `hotfix/*` a partir de `main`. Siga Conventional Commits com descrição em português, como `chore: inicializa a fundação do portfólio com Astro e Tailwind CSS`.

O repositório remoto foi criado manualmente no GitHub e ainda aguarda conexão com o repositório local. A conexão está prevista na Etapa 02.2. As proteções e configurações ficam para a Etapa 02.3. [Repositório no GitHub](https://github.com/LucianoGarcia1/portfolio)

### Publicação futura

A Vercel é o destino previsto. Antes da primeira publicação, validar conteúdo e privacidade, conferir a versão de Node.js, instalar as dependências de build, gerar `dist/` e revisar uma prévia autorizada. Confirmar domínio, HTTPS, cabeçalhos e plano de reversão antes de promover a versão aprovada. Toda publicação depende de autorização explícita.
