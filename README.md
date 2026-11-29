# Manual do SocialReport

Fonte do manual do usuário do SocialReport (`https://docs.socialreport.rit.org.br`), no modelo Starlight da casa
(`v3rtech-infra/manuais/modelo-starlight`). Este repositório tem **só conteúdo e identidade**; o serviço de manuais
do truenas-v3rtech monta o manual dentro do modelo e publica o `dist/`.

| Item | O que é |
|---|---|
| `conteudo/` | páginas em Markdown (o caminho do arquivo é o endereço; os textos legais têm o `slug` no cabeçalho porque o endereço leva ponto, como `/privacidade/1.6/`) |
| `produto.config.json` | nome, cores, logo, papéis, temas, sinônimos de busca, suporte |
| `publico/` | imagens, logos e a ferramenta de abrir cópias de segurança, servidos em `/assets/…` |
| `redirecionamentos.json` | endereços antigos → novos (vazio: todos os endereços foram mantidos) |
| `urls-antigas.txt` | todos os endereços do site anterior (páginas e arquivos); o teste exige 200 em cada um |
| `testes/busca.json` | buscas que precisam achar a página certa |

**Textos legais.** `/privacidade/` e `/termos/` (e as versões `/privacidade/1.0/` … e `/termos/1.0/` …) são os endereços
gravados pelo aplicativo como prova de aceite e cadastrados na Meta, no Google e no LinkedIn (`/privacidade/#exclusao-de-dados`
é o endereço de exclusão de dados). Não mude endereço, versão nem a âncora sem alinhar com o aplicativo.

**Publicar.** Um commit no ramo `main` que mude esta pasta é publicado sozinho em até 2 minutos. Para acompanhar:
`tools/manuais.sh publicar socialreport` (repositório `v3rtech-scripts`).

Build local: `MANUAL_DIR=$PWD npm run build` dentro do modelo (veja o README dele). Os arquivos do tema antigo
(`_config.yml`, `_includes`, `_sass`, `CNAME`, `assets/css`, `assets/fonts`, `assets/js`) saíram: o visual, as fontes e a
ampliação das capturas vêm do modelo.
