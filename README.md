# Reforça Aí

Site de mercado da bola e montagem de elenco dos 40 clubes das Séries A e B.
Endereço: https://vrsoftwares.github.io/reforca-ai/

O site é só o `index.html` e os arquivos de dados ao lado dele. Não precisa instalar nem compilar nada.
**Tudo neste repositório é público, inclusive as versões antigas.** Não coloque aqui senhas, dados pessoais nem fotos sem licença.

## Editar
- Telas, textos e cores: `index.html`.
- Notícias novas: `banco-noticias.json`. Chegadas, saídas, contundidos e a hora da atualização: `banco-site.json`.
- Estatísticas por temporada: `temporadas-00.json` a `temporadas-39.json` (o arquivo é o código do jogador dividido por 40, o resto). São gerados por programa; não edite à mão.
- Base de jogadores, clubes, elencos e notícias antigas: os demais `.json`. O time montado e a lista de cada pessoa ficam só no navegador dela.

Pelo site do GitHub: abra o arquivo, clique no lápis, mude e clique em **Commit changes**.

## Testar antes de publicar
Abrir o `index.html` com dois cliques não funciona, porque o navegador bloqueia a leitura dos dados. Na pasta do projeto, com o Python instalado, rode:

    python -m http.server 8000

Abra http://localhost:8000 e confira a tela que mudou. Aperte F12 e veja se a aba Console está sem erros.

## Publicar
Todo commit no ramo `main` vai para o ar sozinho, em geral em poucos minutos:

    git add .
    git commit -m "O que mudou"
    git push

A aba **Actions** mostra se a publicação deu certo.

## Atualizar as notícias
Em `banco-noticias.json`, copie uma notícia existente, troque o identificador (`aaaammdd-assunto`) e preencha:

| Campo | O que é |
|---|---|
| `d` | data, `AAAA-MM-DD` |
| `s` | `especulado`, `interesse`, `negociando`, `assinar`, `fechado`, `emprestado`, `renovacao` ou `negociavel` (o clube aceita negociar: vira etiqueta no elenco e nas indicações, sem cartão) |
| `o` | 1 se o clube anunciou, 0 se é relato da imprensa. Só com 1 aparece como "Fechado" |
| `c` | siglas dos clubes, primeiro o que contrata |
| `t`, `r` | título e resumo, com palavras próprias |
| `f`, `u` | veículo e link da matéria |
| `j` | jogadores na imagem: `n` nome, `k` último clube |
| `v` | **obrigatório em notícia de jogador**: uma linha por jogador, com `n` nome, `id` código na base (se houver), `de` origem, `para` destino, `z` posição, `s` status só dele, `x` valor pago e `ng` 1 se o clube aceita vender. Clube das Séries A e B vai pela sigla. Quem fica no clube tem `de` igual a `para`. O que a fonte não informa fica vazio, sem deduzir |
| `troca` | título exato da notícia antiga que esta substitui |

Depois, mude `em`, no `banco-site.json`, para a hora atual (em UTC). Só entra notícia com fonte e link. Se uma vírgula ou aspas faltar, o site abre sem as novidades: confira o Console.

## Voltar à versão anterior
    git log --oneline
    git revert <código do commit>
    git push

Pelo site: abra o arquivo, clique em **History**, abra a versão boa, copie o conteúdo e salve por cima.

## Fontes
Os créditos, as licenças e os limites de cada fonte estão na página **Dados** do site. Os dados e os escudos pertencem aos seus donos. O `noindex` pede aos buscadores que não listem o site; para liberar, apague essa linha no início do `index.html`.
