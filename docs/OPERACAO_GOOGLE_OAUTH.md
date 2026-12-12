# Publicação, domínio e Google OAuth — handoff

Atualizado em 12/12/2026. Evidências do repositório privado Águia Imports foram usadas apenas para preparar o site e o diagnóstico; este documento não contém segredos nem valores de ambiente.

## Decisões e pendências identificadas

| ID      | Impacto                                                            | Alternativas / ação                                                                                                                      |
| ------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| INST-01 | Política e termos não podem ser definitivos nem usados no Branding | Responsável aprovar os textos, identificação do controlador, canal LGPD e condições comerciais; revisar juridicamente quando necessário. |
| INST-02 | Contato institucional incompleto                                   | Autorizar e-mail/canal público; não usar contato pessoal por suposição.                                                                  |
| INST-03 | Domínio personalizado e TLS não verificáveis                       | Responsável com acesso Cloudflare configurar DNS abaixo e confirmar ausência de serviços internos dependentes do apex.                   |
| INST-04 | Callback OAuth retorna 503 na borda pública                        | Hermes verificar Cloudflare Tunnel/reverse proxy e origem Next/API sem trocar a URI por palpite.                                         |
| INST-05 | Google Branding e Search Console pendentes                         | Depois de INST-01 a INST-03, verificar propriedade e preencher URLs no projeto correto.                                                  |

## DNS e GitHub Pages

Consultas públicas em 12/12/2026: o domínio `fabricadesoftware-lab.bid` usa `lars.ns.cloudflare.com` e `suzanne.ns.cloudflare.com`; o apex não publica A, AAAA, CNAME, MX ou CAA. Não resolveu por HTTP. Isso não comprova que não exista dependência de Cloudflare Tunnel não exposta no DNS. Conferir a zona e as rotas do Tunnel no painel antes de alterar.

O domínio `fabricadesoftware-lab.bid` já está vinculado ao GitHub Pages deste repositório e o arquivo `CNAME` foi criado pelo GitHub. Quando o apex for confirmado livre no painel Cloudflare, criar os registros abaixo **sem sobrescrever outros nomes**:

| TIPO | NOME | VALOR                 | PROXY    | FINALIDADE        |
| ---- | ---- | --------------------- | -------- | ----------------- |
| A    | `@`  | `185.199.108.153`     | DNS only | GitHub Pages IPv4 |
| A    | `@`  | `185.199.109.153`     | DNS only | GitHub Pages IPv4 |
| A    | `@`  | `185.199.110.153`     | DNS only | GitHub Pages IPv4 |
| A    | `@`  | `185.199.111.153`     | DNS only | GitHub Pages IPv4 |
| AAAA | `@`  | `2606:50c0:8000::153` | DNS only | GitHub Pages IPv6 |
| AAAA | `@`  | `2606:50c0:8001::153` | DNS only | GitHub Pages IPv6 |
| AAAA | `@`  | `2606:50c0:8002::153` | DNS only | GitHub Pages IPv6 |
| AAAA | `@`  | `2606:50c0:8003::153` | DNS only | GitHub Pages IPv6 |

Esses são os valores publicados na [documentação oficial do GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site). Se o apex estiver ocupado, usar `legal.fabricadesoftware-lab.bid` **somente após nova confirmação do proprietário**. Nesse caso, configurar esse host em Pages e criar `CNAME legal → edualexandre.github.io`, DNS only. Atualizar todos os links e os campos Google para o host escolhido.

Após propagação: `dig +short fabricadesoftware-lab.bid A`, `dig +short fabricadesoftware-lab.bid AAAA`; testar `/`, `/privacidade/`, `/termos/`, `/contato/`, `/404.html` com `curl -IL`; conferir certificado TLS pelo navegador ou `openssl s_client`; ativar **Enforce HTTPS** em Pages. Não adicionar registros conflitantes de apex. Se houver CAA restritivo, permitir `letsencrypt.org` conforme a documentação do GitHub.

## Search Console e Google Auth Platform

1. Um proprietário/editor do projeto Google `aguia-imports-homolog` deve abrir [Search Console](https://search.google.com/search-console), adicionar propriedade do tipo **Domínio** para `fabricadesoftware-lab.bid` e copiar o TXT gerado pelo Google. Adicionar esse TXT em `@` na Cloudflare, sem apagar TXT existentes. Clicar **Verificar** e registrar o resultado. Não inventar token.
2. Depois da revisão jurídica, contato autorizado, DNS e HTTPS funcionais, retirar `noindex` e publicar sitemap/canônicas para o domínio escolhido. A homepage e a Política precisam ser acessíveis sem login e conter links idênticos aos informados ao Google.
3. Em Google Auth Platform → Branding do projeto `aguia-imports-homolog`, preencher homepage `https://fabricadesoftware-lab.bid/`, Política `https://fabricadesoftware-lab.bid/privacidade/`, Termos `https://fabricadesoftware-lab.bid/termos/` e domínio autorizado `fabricadesoftware-lab.bid`. Preservar `fabricadesoftware-lab.store` enquanto a aplicação ou callback o usar. Conferir todos os domínios do cliente OAuth. Manter público **Externo**, status **Testando** e usuários de teste existentes; não publicar ao público geral.

Requisitos consultados: [Google — verificação de marca](https://support.google.com/cloud/answer/13464321?hl=en), [Google — homepage](https://support.google.com/cloud/answer/13807376?hl=en), [Google — privacidade](https://support.google.com/cloud/answer/13806988?hl=en). A propriedade do domínio deve ser verificada por conta com papel adequado no projeto Google.

## Callback OAuth — diagnóstico separado

O código de `homolog` define a rota NestJS `@Controller('customer')` + `@Get('auth/google/callback')` sob prefixo global `api/v1`: **`/api/v1/customer/auth/google/callback`**. O frontend Next.js reescreve `/api/v1/:path*` para `API_ORIGIN`, uma origem HTTP(S) configurada no ambiente. O início do login ocorre em `/api/v1/customer/auth/google/begin`; o callback é servido pela API, através da borda da aplicação, e depende de cookie de correlação `__Host-aguia_google_oauth`. O cliente Google recebe exatamente `GOOGLE_REDIRECT_URI`. `APP_PUBLIC_URL` é usado em outros fluxos e como origem padrão da proteção CSRF; não substitui o callback.

Em 12/12/2026, `https://aguia.fabricadesoftware-lab.store/` e `https://aguia.fabricadesoftware-lab.store/api/v1/customer/auth/google/callback` retornaram **HTTP 503** pela Cloudflare, com certificado TLS válido. O texto observado pelo usuário, `no available server`, indica falha de disponibilidade/roteamento na borda; isso não prova erro na URI registrada no Google. O callback sem `code` e `state` deverá redirecionar a uma página de erro da aplicação quando a API estiver acessível, não retornar 503 da borda.

Handoff para Hermes, sem alterar segredos em chat ou neste repositório:

1. Conferir se o host público efetivo de homologação é `aguia.fabricadesoftware-lab.store` e se há outro host do frontend/API. Confirmar que o Tunnel e reverse proxy apontam para um servidor disponível e para a porta correta; consultar health checks e logs da borda.
2. Conferir `API_ORIGIN` no Next.js e testar a origem da API **internamente**, depois `/api/v1/customer/auth/google/status` e a rota de callback via host público. Distinguir falha no frontend, rewrite e API.
3. Conferir **sem divulgar valores sensíveis** `GOOGLE_AUTH_ENABLED`, `GOOGLE_REDIRECT_URI`, `APP_PUBLIC_URL` e `CUSTOMER_AUTH_ORIGIN`. A URI de redirecionamento deve usar HTTPS e corresponder exatamente ao host e caminho públicos que chegam ao NestJS. Não apontá-la ao GitHub Pages.
4. Só depois de a rota pública responder, inserir a URI exata em Google Auth Platform → Clientes → Cliente OAuth Web → URIs de redirecionamento autorizados. Preservar entradas em uso e testar com usuário de teste, verificando `state`, cookie, retorno a `/perfil` e sessão.

Uma URI **candidata**, baseada na URL observada, é `https://aguia.fabricadesoftware-lab.store/api/v1/customer/auth/google/callback`. Ela depende da confirmação do host e do roteamento pelo Hermes; não foi verificada como callback operacional.
