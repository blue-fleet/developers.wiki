Sabia tudo sobre os ambientes, autenticação e formatos

## Ambientes / Hosts
A Blue Fleet possui infraestrutura completamente separada para os ambientes de Sandbox e Produção.

O ambiente de Sandbox foi criado para os desenvolvedores realizarem seus testes, validações e integração. Quando tudo estiver pronto e homologado, apenas as variáveis de Host e Access Token precisarão ser atualizadas para o ambiente de produção.

Os ambientes estão sempre na mesma versão, portanto quando ocorre uma atualização em Produção, a mesma atualização ocorre no ambiente Sandbox.


AMBIENTE | HOST
-- | --
Produção | https://api.bluefleet.com.br
Sandbox | https://api.qa.bluefleet.com.br

## Autenticação
A API da Blue Fleet utiliza o padrão de autenticação OAuth2.0 com Client Credentials.

É desejável que você possua conhecimento prévio do protocolo de autenticação OAuth2.0 com Cliente Credentials: https://www.oauth.com/oauth2-servers/access-tokens/client-credentials

Para realizar a autenticação você deve obter previamente o client_id e client_secret para utilização da API. Caso não possua estes dados, solicite para equipe de suporte através do e-mail [suporte@bluefleet.com.br](mailto:suporte@bluefleet.com.br).

A obtenção do token é feita a partir de uma requisição https via método POST no endereço abaixo:

AMBIENTE | URL
-- | --
Produção | https://auth.bluefleet.com.br/connect/token
Sandbox | https://auth.qa.bluefleet.com.br/connect/token

### Exemplo de obtenção de token

Produção
```url
https://auth.bluefleet.com.br/connect/token?grant_type=client_credentials&client_id=MEU_USUARIO&client_secret=MINHA_SENHA
```

Sandbox
```url
https://auth.qa.bluefleet.com.br/connect/token?grant_type=client_credentials&client_id=MEU_USUARIO&client_secret=MINHA_SENHA
```

> Informe o seu client_id e client_secret para gerar um Token válido.

O resultado desta requisição será um JWT Access Token que deverá ser utilizado nas chamadas da API.

Por padrão o Access Token expira em uma hora. Após este período um novo Access Token deve ser gerado.

## Formatação de datas
Para padronização, todas as datas devem ser formatadas de acordo com a norma [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601), por exemplo:

```
2022-09-10T18:32:10.335-03:00
```

As respostas das requisições sempre estarão no fuso horário UTC.