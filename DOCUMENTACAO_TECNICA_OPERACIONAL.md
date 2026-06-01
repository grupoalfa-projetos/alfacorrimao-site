# Documentacao tecnica operacional - Alfa Corrimao

Este documento explica como o ambiente atual do projeto funciona e como operar o fluxo local -> GitHub -> Cloudflare Pages pelo terminal.

Projeto local:

```text
C:\Users\Dinny\Documents\alfacorrimao
```

Site estatico:

```text
C:\Users\Dinny\Documents\alfacorrimao\site-novo
```

Repositorio remoto configurado:

```text
https://github.com/grupoalfa-projetos/alfacorrimao-site.git
```

Branch correta:

```text
main
```

## 1. Visao Geral do Sistema

O fluxo esperado do projeto e:

```text
Computador da Dinny -> GitHub -> Cloudflare Pages -> Site no ar
```

### Papel de cada componente

**Computador local**

Onde o site e editado. Aqui ficam os arquivos HTML, CSS, JavaScript, imagens, documentos e relatorios.

Pasta principal:

```text
C:\Users\Dinny\Documents\alfacorrimao
```

Pasta do site:

```text
site-novo/
```

**Git**

Controla o historico das alteracoes. Ele permite saber o que mudou, voltar versoes e preparar commits.

**GitHub**

Guarda uma copia remota do projeto. Quando o codigo e enviado para o GitHub, ele passa a ficar disponivel para integracoes, revisao e deploy automatico.

**Cloudflare Pages**

Publica o site estatico. Quando conectado ao GitHub, o Cloudflare Pages observa a branch configurada, baixa o codigo novo e publica automaticamente.

**Cloudflare Workers**

Nao e necessario para o site estatico atual, mas pode ser usado no futuro para APIs, formularios, redirecionamentos avancados, funcoes serverless e automacoes.

### O que e deploy

Deploy e o processo de pegar os arquivos do site e colocar em um ambiente publico.

No caso deste projeto:

1. A Dinny altera arquivos localmente.
2. As alteracoes sao salvas no Git.
3. O codigo e enviado para o GitHub.
4. O Cloudflare Pages detecta a mudanca.
5. O Cloudflare publica a nova versao do site.

Em linguagem simples: deploy e "colocar a versao nova do site no ar".

## 2. Arquitetura Atual (Estado Real)

### Estado observado localmente

O projeto local esta organizado assim:

```text
alfacorrimao/
  .git/
  .wrangler/
  site-novo/
  conteudo-marketing/
  enviar para GPT/
  .gitignore
  README_PROJETO.md
  DOCUMENTACAO_TECNICA_OPERACIONAL.md
```

O Git esta iniciado e a branch atual e `main`.

Estado observado:

```text
## No commits yet on main
?? .gitignore
?? .wrangler/
?? README_PROJETO.md
?? conteudo-marketing/
?? "enviar para GPT/"
?? site-novo/
```

Isso significa:

- o repositorio local ja existe;
- ainda nao ha commit inicial;
- os arquivos ainda estao como nao rastreados;
- nada foi enviado para o GitHub a partir deste estado local.

Remote Git configurado:

```text
origin  https://github.com/grupoalfa-projetos/alfacorrimao-site.git
```

### Estado do site

A pasta `site-novo/` contem um site estatico multipaginas com arquivos `.html`, `style.css`, `script.js` e assets.

Exemplos de paginas:

```text
index.html
corrimaos.html
guarda-corpos.html
vidros-temperados.html
portfolio.html
contato.html
politica-de-privacidade.html
termos-de-uso.html
politica-de-cookies.html
garantia-condicoes.html
```

### O que ja esta conectado

Verificado localmente:

- Git iniciado.
- Branch local `main`.
- Remote GitHub `origin` configurado.
- Estrutura do site preparada em `site-novo/`.
- Existe pasta `.wrangler/`, indicando uso/autenticacao local do Wrangler/Cloudflare.

Informado no contexto operacional:

- Cloudflare Pages conectado ao GitHub.
- Cloudflare autenticado via token com permissoes amplas.
- Deploy automatico via Cloudflare Pages conectado ao GitHub.

### O que ainda depende de configuracao ou verificacao manual

Como ainda nao existe commit inicial, o fluxo automatico completo depende de:

1. Revisar arquivos que devem entrar no repositorio.
2. Adicionar arquivos selecionados ao Git.
3. Criar commit inicial.
4. Fazer push para `main`.
5. Confirmar no painel ou via CLI/API se o Cloudflare Pages esta apontando para:
   - repositorio correto;
   - branch `main`;
   - pasta de build correta, provavelmente `site-novo`;
   - comando de build vazio ou adequado para site estatico.

### O que foi feito via autenticacao Cloudflare

Pelo estado local, existe cache do Wrangler:

```text
.wrangler/cache/pages.json
.wrangler/cache/wrangler-account.json
```

Isso indica que o Wrangler ja conseguiu consultar informacoes da conta/projetos Cloudflare em algum momento.

Importante: tokens e credenciais nao devem ser documentados em texto aberto, commitados ou compartilhados.

## 3. Acessos e Permissoes (Cloudflare)

O contexto informa que o token atual tem permissoes amplas, incluindo:

- Workers
- KV
- Pages
- DNS
- Account/User

### Workers

Workers sao funcoes serverless na borda da Cloudflare.

Uso pratico:

- criar uma API simples;
- processar formulario de contato;
- criar redirecionamentos inteligentes;
- validar dados antes de enviar para outro servico;
- servir conteudo dinamico sem servidor tradicional.

Exemplo:

```powershell
npx wrangler init alfa-worker
cd alfa-worker
npx wrangler deploy
```

O primeiro comando cria um projeto Worker. O segundo entra na pasta. O terceiro publica o Worker.

### KV

KV e um banco chave-valor distribuido da Cloudflare.

Uso pratico:

- guardar configuracoes simples;
- armazenar leads temporarios;
- controlar flags de funcionalidades;
- guardar pequenas listas ou parametros usados por Workers.

Exemplo:

```powershell
npx wrangler kv namespace create ALFA_CONFIG
```

Esse comando cria um namespace KV chamado `ALFA_CONFIG`.

Adicionar valor:

```powershell
npx wrangler kv key put --namespace-id ID_DO_NAMESPACE chave valor
```

Ler valor:

```powershell
npx wrangler kv key get --namespace-id ID_DO_NAMESPACE chave
```

### Pages

Pages publica sites estaticos e frontends.

Uso pratico:

- publicar o site da Alfa Corrimao;
- conectar deploy automatico com GitHub;
- gerar preview deployments por commit/branch;
- configurar dominio customizado.

Deploy manual, se necessario:

```powershell
npx wrangler pages deploy site-novo --project-name alfacorrimao-site
```

Esse comando publica diretamente a pasta `site-novo` no projeto Pages informado.

### DNS

DNS controla dominios e apontamentos.

Uso pratico:

- apontar `alfacorrimao.com.br` para Cloudflare Pages;
- criar subdominios;
- configurar registros TXT para verificacoes;
- gerenciar CNAME, A, AAAA, MX e outros registros.

Exemplo conceitual via API:

```powershell
curl -X GET "https://api.cloudflare.com/client/v4/zones" `
  -H "Authorization: Bearer SEU_TOKEN" `
  -H "Content-Type: application/json"
```

Esse comando lista zonas/dominios acessiveis pelo token.

### Account/User

Permissoes de conta/usuario permitem consultar dados da conta Cloudflare e alguns recursos administrativos.

Uso pratico:

- descobrir `account_id`;
- listar contas acessiveis;
- validar se a autenticacao esta funcionando.

Exemplo:

```powershell
npx wrangler whoami
```

Esse comando mostra qual conta/usuario o Wrangler esta usando.

## 4. Operacoes Via Terminal (Pratico)

### Ver estado do Git

```powershell
git status
```

Mostra arquivos modificados, novos, deletados e branch atual.

Versao curta:

```powershell
git status --short --branch
```

### Ver remote configurado

```powershell
git remote -v
```

Mostra para qual repositorio GitHub o projeto aponta.

### Criar novo projeto local

```powershell
mkdir novo-projeto
cd novo-projeto
git init
```

Cria uma pasta nova, entra nela e inicia Git.

### Conectar projeto local ao GitHub

```powershell
git remote add origin https://github.com/ORGANIZACAO/REPOSITORIO.git
```

Adiciona o repositorio remoto chamado `origin`.

No projeto atual, o remote ja esta configurado.

### Preparar arquivos para commit sem usar `git add .`

Use adicionamento seletivo:

```powershell
git add .gitignore
git add README_PROJETO.md
git add DOCUMENTACAO_TECNICA_OPERACIONAL.md
git add site-novo/index.html
git add site-novo/style.css
```

Ou adicionar pastas especificas:

```powershell
git add site-novo
git add conteudo-marketing/00-admin/MAPA_IMAGENS_SERVICOS.md
git add "enviar para GPT"
```

Evite `git add .` quando a pasta tem muitos arquivos ainda nao revisados.

### Criar commit

```powershell
git commit -m "Organiza site estatico multipaginas"
```

Cria um ponto de historico com os arquivos adicionados.

### Enviar para GitHub

```powershell
git push -u origin main
```

Envia a branch `main` para o GitHub e define o upstream.

### Atualizar site depois de novas alteracoes

Fluxo comum:

```powershell
git status
git add site-novo/index.html
git add site-novo/style.css
git commit -m "Atualiza conteudo da home"
git push
```

Quando o push chega no GitHub, o Cloudflare Pages deve iniciar deploy automatico, se estiver conectado corretamente.

### Criar Worker

```powershell
npx wrangler init nome-do-worker
cd nome-do-worker
npx wrangler deploy
```

Cria e publica um Worker.

Uso futuro no projeto:

- API de contato;
- recebimento de formulario;
- integracao com e-mail;
- validacao de leads.

### Criar KV

```powershell
npx wrangler kv namespace create ALFA_LEADS
```

Cria armazenamento chave-valor.

Uso futuro:

- guardar configuracoes;
- armazenar dados temporarios;
- persistir pequenas informacoes para Workers.

### Configurar dominio

Via Cloudflare Pages normalmente:

1. Projeto Pages.
2. Custom domains.
3. Adicionar dominio.
4. Confirmar DNS.

Via API/terminal, o processo depende do `account_id`, `project_name` e zona DNS. Exemplo de listagem:

```powershell
npx wrangler pages project list
```

Listar zonas via API:

```powershell
curl -X GET "https://api.cloudflare.com/client/v4/zones" `
  -H "Authorization: Bearer SEU_TOKEN" `
  -H "Content-Type: application/json"
```

### Fazer deploy manual do Pages

Use somente quando quiser publicar sem depender do GitHub:

```powershell
npx wrangler pages deploy site-novo --project-name alfacorrimao-site
```

Esse comando envia a pasta `site-novo` diretamente para Cloudflare Pages.

## 5. Fluxo de Publicacao (Passo a Passo)

### Fluxo ideal com GitHub e Cloudflare Pages

1. Dinny altera arquivos em `site-novo/`.
2. Dinny testa localmente abrindo:

```text
C:\Users\Dinny\Documents\alfacorrimao\site-novo\index.html
```

3. Dinny verifica o Git:

```powershell
git status
```

4. Dinny adiciona arquivos revisados:

```powershell
git add site-novo
```

5. Dinny cria commit:

```powershell
git commit -m "Atualiza site"
```

6. Dinny envia para GitHub:

```powershell
git push
```

7. GitHub recebe o commit.
8. Cloudflare Pages detecta a mudanca na branch `main`.
9. Cloudflare baixa o codigo.
10. Cloudflare publica a nova versao.
11. O site fica atualizado.

### Onde pode dar erro

**Antes do GitHub**

- arquivo errado adicionado ao commit;
- imagem com caminho quebrado;
- HTML com link errado;
- pasta errada no commit;
- commit criado na branch errada.

**No GitHub**

- push bloqueado por permissao;
- remote incorreto;
- branch diferente de `main`;
- conflito com historico remoto.

**No Cloudflare Pages**

- projeto Pages conectado ao repositorio errado;
- branch configurada diferente de `main`;
- pasta de publicacao errada;
- comando de build errado;
- dominio customizado nao configurado;
- DNS pendente.

**No site**

- CSS nao carrega;
- imagens nao carregam;
- links internos quebrados;
- cache do navegador mostrando versao antiga.

## 6. Diferenca Entre Deploy Automatico e Deploy Direto

### Deploy automatico pelo GitHub

Fluxo:

```text
git push -> GitHub -> Cloudflare Pages -> site no ar
```

Quando usar:

- fluxo padrao do projeto;
- alteracoes revisadas;
- historico controlado;
- trabalho mais seguro;
- quando quiser manter GitHub como fonte da verdade.

Vantagens:

- tudo fica versionado;
- facil rastrear o que mudou;
- permite rollback;
- reduz risco de publicar algo local sem historico.

### Deploy direto pela Cloudflare CLI/API

Fluxo:

```text
computador local -> Cloudflare Pages
```

Comando:

```powershell
npx wrangler pages deploy site-novo --project-name alfacorrimao-site
```

Quando usar:

- teste rapido;
- emergencia;
- preview isolado;
- quando o GitHub estiver indisponivel;
- quando conscientemente quiser publicar fora do fluxo Git.

Risco:

- pode publicar algo que nao esta no GitHub;
- pode dificultar rollback;
- pode deixar o site no ar diferente do codigo versionado.

Regra pratica:

Use deploy automatico pelo GitHub como padrao. Use deploy direto somente em caso controlado.

## 7. Riscos e Cuidados

### Risco de perder codigo sem GitHub

Se tudo fica apenas no computador, um problema local pode causar perda de trabalho.

Boas praticas:

```powershell
git status
git add arquivos-revisados
git commit -m "Mensagem clara"
git push
```

### Risco de token Cloudflare com permissao total

Um token amplo pode:

- alterar DNS;
- publicar Workers;
- mexer em Pages;
- acessar KV;
- alterar recursos sensiveis.

Cuidados minimos:

- nunca commit usar token em arquivo;
- nunca enviar token por WhatsApp, e-mail ou documento;
- usar variaveis de ambiente;
- preferir tokens com permissao minima por tarefa;
- revogar token se houver suspeita de vazamento.

### Cuidados com `.wrangler/`

A pasta `.wrangler/` contem cache local do Wrangler.

Recomendacao:

- nao subir `.wrangler/` para GitHub;
- adicionar `.wrangler/` ao `.gitignore`, se ainda nao estiver;
- manter credenciais fora do repositorio.

Sugestao para `.gitignore`:

```text
.wrangler/
node_modules/
.env
*.log
```

### Boas praticas minimas

- Sempre trabalhar na branch `main`, salvo estrategia diferente.
- Sempre rodar `git status` antes de commit.
- Evitar `git add .` sem revisao.
- Conferir o site localmente antes de push.
- Conferir Cloudflare Pages apos push.
- Separar site de conteudo/marketing, como ja foi iniciado.

## 8. Diagrama Para Structurizr

Modelo inicial em Structurizr DSL:

```dsl
workspace "Alfa Corrimao - Arquitetura atual" "Fluxo local, GitHub e Cloudflare Pages" {
    model {
        dinny = person "Dinny" "Opera o projeto pelo computador local e terminal."

        local = softwareSystem "Computador local Windows" "Ambiente de desenvolvimento local em C:\\Users\\Dinny\\Documents\\alfacorrimao." {
            terminal = container "Terminal" "Interface principal de operacao." "PowerShell / Git / Wrangler"
            workspace = container "Workspace local" "Arquivos do projeto, site estatico e documentacao." "HTML, CSS, JS, Markdown"
            gitLocal = container "Git local" "Controle de versao local na branch main." "Git"
        }

        github = softwareSystem "GitHub" "Repositorio remoto do projeto." {
            repo = container "alfacorrimao-site" "Repositorio remoto conectado ao Cloudflare Pages." "GitHub Repository"
        }

        cloudflare = softwareSystem "Cloudflare" "Plataforma de publicacao, DNS e funcoes de borda." {
            pages = container "Cloudflare Pages" "Publica o site estatico a partir do GitHub." "Cloudflare Pages"
            workers = container "Cloudflare Workers" "Opcional para APIs e automacoes futuras." "Cloudflare Workers"
            kv = container "Cloudflare KV" "Opcional para armazenamento chave-valor usado por Workers." "Cloudflare KV"
            dns = container "Cloudflare DNS" "Gerencia dominios e apontamentos." "DNS"
        }

        dinny -> terminal "Opera via comandos"
        terminal -> workspace "Edita e valida arquivos"
        terminal -> gitLocal "Executa git status, add, commit e push"
        gitLocal -> repo "Envia codigo via git push"
        repo -> pages "Dispara deploy automatico"
        pages -> dinny "Entrega site publicado aos visitantes"
        terminal -> pages "Pode fazer deploy direto com wrangler pages deploy"
        terminal -> workers "Pode criar e publicar Workers com wrangler"
        workers -> kv "Pode ler e gravar dados"
        terminal -> dns "Pode consultar/configurar DNS via API ou Wrangler"
    }

    views {
        systemContext cloudflare "Sistema-Cloudflare" {
            include *
            autolayout lr
        }

        container cloudflare "Containers-Cloudflare" {
            include *
            autolayout lr
        }

        theme default
    }
}
```

## 9. Sugestoes de Melhoria (Avancado)

### Segurança

1. Criar tokens Cloudflare separados por finalidade:
   - token apenas para Pages;
   - token apenas para DNS;
   - token apenas para Workers/KV.

2. Adicionar `.wrangler/` ao `.gitignore`.

3. Usar `.env` local para variaveis sensiveis e nunca commitar.

4. Ativar protecao de branch no GitHub depois do primeiro push:
   - proteger `main`;
   - exigir pull request, se houver equipe;
   - bloquear push direto em cenarios maiores.

### Operacao

1. Criar um checklist antes de cada deploy:
   - abrir home localmente;
   - testar links principais;
   - testar WhatsApp;
   - rodar busca por termos proibidos;
   - rodar `git status`;
   - commitar apenas arquivos revisados.

2. Criar scripts simples:

```text
scripts/verificar-site.ps1
scripts/status.ps1
scripts/deploy-pages-manual.ps1
```

3. Criar `wrangler.toml` se houver Workers no futuro.

4. Criar documentacao de publicacao:

```text
docs/PUBLICACAO.md
docs/CLOUDFLARE.md
docs/GITHUB.md
```

### Escala

Quando o site crescer:

- considerar um gerador estatico;
- padronizar componentes de header/footer;
- automatizar criacao de paginas;
- usar previews por branch;
- separar conteudo comercial de codigo;
- criar pipeline de validacao de links;
- usar Cloudflare Turnstile em formularios;
- usar Worker para envio seguro de leads;
- usar KV/D1 apenas quando houver necessidade real de dados.

### Arquitetura futura sugerida

```text
site-novo/               site estatico
workers/                 APIs futuras
docs/                    documentacao tecnica
conteudo-marketing/      materiais de campanha
scripts/                 automacoes locais
```

Fluxo futuro ideal:

```text
Dinny altera site
Dinny testa localmente
Git commit
Git push main
GitHub aciona Cloudflare Pages
Cloudflare publica
Worker opcional recebe leads
KV/D1 opcional armazena dados
```

## Comandos mais usados no dia a dia

```powershell
cd C:\Users\Dinny\Documents\alfacorrimao
git status --short --branch
git remote -v
git add site-novo
git commit -m "Atualiza site"
git push
npx wrangler whoami
npx wrangler pages project list
npx wrangler pages deploy site-novo --project-name alfacorrimao-site
```

## Resumo operacional

- Fonte local do site: `site-novo/`.
- Fonte remota do codigo: GitHub.
- Publicacao principal: Cloudflare Pages conectado ao GitHub.
- Branch correta: `main`.
- Operacao principal: terminal.
- Deploy recomendado: automatico via `git push`.
- Deploy direto: usar apenas quando necessario.
- Tokens Cloudflare: tratar como credenciais sensiveis.
