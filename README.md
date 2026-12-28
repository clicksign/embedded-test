# Clicksign Embedded Test

O projeto pode ser utilizado para testes e/ou como base ou referência para aplicação do script [embedded](https://developers.clicksign.com/docs/instalacao-do-widget-embedded) em sites (HTML).

## Como utilizar
Com os links abaixo, você pode checar como foi feita a implementação de forma simples ou até mesmo utilizar para checar se o carregamento é esperado dentro da versão utilizada na API:
- [**API v1** (Batches)](https://clicksign.github.io/embedded-test)
- [**API v2** (Envelopes)](https://clicksign.github.io/embedded-test/v2)
- [**Tokenless**](https://clicksign.github.io/embedded-test/tokenless)

Para o uso em testes para o Tokenless, você pode utilizar o link: [**Tokenless**](clicksign.github.io/embedded-test/tokenless)


## Ambiente local
1. Você precisará do [Node.js](https://nodejs.org) **≥ 22.12** (o Vite 8 também aceita o 20.19, mas a linha 20 saiu do suporte; o Docker usa `node:24-alpine`).
2. Um gerenciador de dependências NPM para instalação da única dependência: [Vite](https://vitejs.dev)
   > Estamos utilizando o [Yarn](https://yarnpkg.com/)
4. Instalar as dependências setadas no projeto: `yarn install`
5. Executar o comando para rodar em modo de desenvolvimento `yarn dev`

## Ambiente docker
1. Você precisará do [docker](https://www.docker.com/) instalado.
2. Você precisará do [docker-compose](https://docs.docker.com/compose/) instalado.
3. Executar o comando `docker-compose up` para subir as aplicações (v1 e v2).
    1. Executar o comando `docker-compose up batch` para subir apenas a aplicação v1 (batch).
    2. Executar o comando `docker-compose up envelope` para subir apenas a aplicação v2 (envelope).
4. Acessar a aplicação em `http://127.0.0.1:5173` para a versão v1 (batch) ou `http://127.0.0.1:5174` para a versão v2 (envelope).

> O ambiente Docker publica as portas do Vite apenas em `127.0.0.1` no host. O flag `--host` nos Dockerfiles existe só para o dev server responder dentro do container; a demonstração pública em produção é o [GitHub Pages](https://clicksign.github.io/embedded-test) (build estático, sem Vite em runtime).

## Como contribuir
A sua contribuição é bem-vinda!

Ao encontrar algum problema ou tenha ideia de alguma melhoria pode abrir uma [_issue_](https://github.com/clicksign/embedded-test/issues).
Em caso de sugestões de melhorias no código, pode submeter um [_pull request_ ](https://github.com/clicksign/embedded-test/pulls) onde será revisado pelo time técnico e acompanhado.


### Compilando
Caso precise buildar o projeto para ser feito deploy ou subir de alguma outra maneira:
`yarn build`


## Suporte
Em caso de dúvidas ou problemas, envie um e-mail para ajuda@clicksign.com.
