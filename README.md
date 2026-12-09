# Frontend — Formigas-de-embaúba

Este repositório contém a versão compilada do frontend do site da Formigas-de-embaúba, desenvolvido em Next.js e exportado como site estático.

## Estrutura do repositório

A pasta `frontend` contém todos os arquivos necessários para a publicação do site, incluindo HTML, CSS, JavaScript, fontes, imagens e vídeos.

## Como baixar

```bash
git clone https://github.com/IanGodoi/frontend-formigas.git
cd frontend-formigas
```

## Git LFS

O repositório utiliza Git Large File Storage (Git LFS) para armazenar o vídeo `frontend/assets/videos/video-mobile.webm`, cujo tamanho ultrapassa o limite de 100 MiB do GitHub.

Após clonar o repositório, execute:

```bash
git lfs install
git lfs pull
```

Essa etapa garante que o vídeo seja baixado integralmente, sem perda de qualidade.

Caso o Git LFS não esteja instalado, ele pode ser obtido em:

https://git-lfs.github.com

## Publicação

Todo o conteúdo da pasta `frontend` deve ser publicado no diretório público correspondente ao domínio:

https://formigas.org.br

Não é necessário instalar Node.js, executar `npm install` ou gerar uma nova build, pois os arquivos já estão compilados.

O servidor deve estar configurado para resolver as rotas estáticas do site, incluindo as páginas em português e inglês.

## API

O frontend já está configurado para consumir a API Laravel em produção:

https://api.formigas.org.br/api

Os dados dinâmicos do site são carregados diretamente dessa API.

Os domínios utilizados na publicação devem estar autorizados na configuração de CORS do backend.
