# Águia Imports — site institucional

Site estático público da Águia Imports. HTML e CSS, sem runtime, cookies próprios ou dependências de build. Este repositório não contém a aplicação da loja.

## Estado editorial

As páginas de Privacidade e Termos são **minutas** autorizadas para publicação como tal em 12/12/2026. Não devem ser usadas no Google Auth Platform enquanto não forem aprovadas, completadas com identificação jurídica e canal de contato, e testadas no domínio definitivo. Todas as páginas têm `noindex` até a revisão editorial.

## Páginas

- `/` — apresentação institucional e estado de homologação.
- `/privacidade/` — minuta de Política de Privacidade.
- `/termos/` — minuta de Termos de Uso.
- `/contato/` — estado do contato institucional autorizado.
- `/404.html` — página de erro.

O logotipo foi reutilizado de `apps/web/app/aguia-logo.webp` do projeto Águia Imports. O esquema de cores usa os tokens Obsidian Dark da loja, especialmente `#050507` e `#FF9B07`.

## Publicação e domínio

GitHub Pages deve publicar a raiz da branch `main`. Enquanto o DNS e o conteúdo jurídico não forem concluídos, a URL de visualização é `https://edualexandre.github.io/aguia-imports-institutional/`. Os links são relativos para que a navegação também funcione na prévia em subcaminho. Ainda é necessário validar todas as páginas no domínio personalizado antes de uso no OAuth.

**Não criar `CNAME` nem configurar o custom domain em Pages antes de confirmar a intenção de apontar DNS**, pois isso pode fazer a prévia redirecionar para um domínio ainda sem resolução. Depois que o proprietário configurar os registros e os conteúdos forem aprovados, configurar o domínio personalizado `fabricadesoftware-lab.bid` em Settings → Pages, criar `CNAME` com esse único host, aguardar o certificado e ativar **Enforce HTTPS**. O GitHub recomenda vincular o domínio em Pages antes de apontar o DNS; nessa etapa, a ordem segura é vincular o domínio, conferir `CNAME`, aplicar DNS e validar HTTPS.

O diagnóstico e a tabela de DNS estão em [docs/OPERACAO_GOOGLE_OAUTH.md](docs/OPERACAO_GOOGLE_OAUTH.md).
