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

GitHub Pages publica a raiz da branch `main`. O domínio personalizado `fabricadesoftware-lab.bid` já está vinculado ao repositório, e o GitHub criou `CNAME` automaticamente. A URL pública só ficará acessível depois que o proprietário configurar o DNS. Os links internos são relativos e devem ser testados novamente no domínio personalizado antes de uso no OAuth.

O domínio Pages da conta (`bonecasdelaco.me`) foi herdado inicialmente por este projeto e não resolve. O vínculo explícito a `fabricadesoftware-lab.bid` evita associar o site àquele domínio e não altera o projeto que o utiliza. Próximas etapas: aplicar o DNS, confirmar resolução, aguardar o certificado e ativar **Enforce HTTPS** em Settings → Pages.

O diagnóstico e a tabela de DNS estão em [docs/OPERACAO_GOOGLE_OAUTH.md](docs/OPERACAO_GOOGLE_OAUTH.md).
