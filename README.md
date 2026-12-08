<p align="center">
  <img src=".github/assets/banner.svg" width="100%" alt="Logo do Node em vermelho, centralizado sobre fundo creme com blocos pixelados vermelhos na base. Um fio vermelho pulsante com laçadas amarra quatro nós: filme, livro, série e música.">
</p>

<p align="center">
  <b>Um diário social para quem enxerga ligação entre o que assiste, lê e ouve.</b><br>
  <sub>App iOS · SwiftUI + UIKit · CloudKit · Core ML · Apple Developer Academy, 2025</sub>
</p>

<p align="center">
  <a href="#pitch">o pitch</a> ·
  <a href="#app">o app</a> ·
  <a href="#meu-papel">o meu papel</a> ·
  <a href="#trama">a arquitetura</a> ·
  <a href="#contato">contato</a>
</p>

<a id="pitch"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/no-01-escuro.svg">
  <img src=".github/assets/no-01-claro.svg" width="100%" alt="Fio vermelho com uma laçada, amarrado no nó 01">
</picture>

## Ponta do fio

Um filme te lembra um livro. Uma música te leva de volta a uma série.
Só que cada coisa mora num app diferente, e a ligação entre elas se perde no caminho.

O **Node** transforma essa ligação no conteúdo principal. Você junta mídias de tipos diferentes num mesmo card, registra o que consumiu num diário e escreve sobre isso para quem te segue.

<!-- TODO: subir _videos/Node/node-vitrine.mp4 (7 s, 0,2 MB) pela interface do GitHub
     (editar o README no site e arrastar o arquivo) e colar aqui o link user-attachments gerado. -->

<a id="app"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/no-02-escuro.svg">
  <img src=".github/assets/no-02-claro.svg" width="100%" alt="Fio vermelho com uma laçada, amarrado no nó 02">
</picture>

## Três jeitos de amarrar

<img align="right" width="210" src=".github/assets/frame-feed.svg" alt="Tela Feed do Node, pendurada por um fio vermelho: cards de nodes com capas de músicas e as abas For You e Friends">

### Nodes

Um node é uma coleção curta: **até 4 mídias** de tipos diferentes, um título e uma descrição de até 120 caracteres.
Um álbum, uma série e um livro que, pra você, contam a mesma história.

Os nodes aparecem no feed, em duas abas: **For You** e **Friends**.

<!-- TODO: subir _videos/Node/node-criar-node.mp4 (43 s, 1 MB) e colar o link aqui. -->

<br clear="right">

<img align="left" width="210" src=".github/assets/frame-diario.svg" alt="Tela Diary do Node, pendurada por um fio vermelho: lista de mídias com datas de início e fim e notas">

### Diary

O diário guarda o que você assistiu, leu ou ouviu.
Cada entrada tem **datas de início e fim**, **nota de até 5 estrelas** (com meia estrela), favorito e a marcação de **relog** para quando você volta a algo que já conhecia.

A review escrita ali pode virar publicação.

<!-- TODO: subir _videos/Node/node-criar-diario.mp4 (55 s, 1,3 MB) e colar o link aqui. -->

<br clear="left">

<img align="right" width="210" src=".github/assets/frame-perfil.svg" alt="Tela de perfil do Node, pendurada por um fio vermelho: foto, seguidores e as abas Posts e Nodes">

### Posts

Quando um card não basta, entra o post: texto longo, título, imagem de capa e **até 10 mídias** relacionadas.

No perfil, posts e nodes ficam lado a lado, com seguidores e favoritos.
E a aba **Explore** sugere filmes e livros a partir de modelos de recomendação que rodam no próprio aparelho.

<br clear="right">

<a id="meu-papel"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/no-03-escuro.svg">
  <img src=".github/assets/no-03-claro.svg" width="100%" alt="Fio vermelho com uma laçada, amarrado no nó 03">
</picture>

## O meu nó

Fui um dos cinco desenvolvedores do Node. Este é o pedaço do fio que passou pelas minhas mãos:

<!-- TODO: confirmar esta lista. Ela foi montada a partir dos commits do repositório original. -->

- **Os três fluxos de criação.** Construí o front-end de adicionar node, entrada de diário e post: formulários, limites de mídia e de texto, e as telas de conclusão.
- **A busca de mídia.** As telas que consultam filmes, séries, livros e músicas e devolvem o resultado dentro de cada fluxo.
- **Feed e diário.** Ajustes no feed For You e a lista e os cards do diário.
- **Recomendação de livros.** A integração do modelo de livros com o Google Books.
- **Revisão de código.** Revisei e integrei pull requests da equipe na branch de desenvolvimento.

> [!TIP]
> **No caminho, pratiquei:** SwiftUI com componentes UIKit · consumo de três APIs REST · CloudKit · Core ML · trabalho em equipe com branches e pull requests.

<a id="trama"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/no-04-escuro.svg">
  <img src=".github/assets/no-04-claro.svg" width="100%" alt="Fio vermelho com uma laçada, amarrado no nó 04">
</picture>

## A trama

Por baixo dos cards, o caminho que uma mídia faz dentro do app:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FEFAF4','primaryTextColor':'#1A0A08','primaryBorderColor':'#C30101','lineColor':'#C30101','clusterBkg':'#FEFAF4','clusterBorder':'#C30101','fontFamily':'Helvetica, Arial, sans-serif'}}}%%
flowchart LR
  subgraph fontes["fontes"]
    TMDB["TMDb<br/>filmes e séries"]
    GB["Google Books<br/>livros"]
    AM["Apple Music<br/>músicas"]
  end
  fontes --> MI(["MediaItem<br/>um formato só"])
  MI --> N["Node<br/>até 4 mídias"]
  MI --> D["Diary<br/>datas · nota · review"]
  MI --> P["Post<br/>até 10 mídias"]
  N --> CK[("CloudKit")]
  D --> CK
  P --> CK
  CK --> F["Feed<br/>For You · Friends"]
  ML["Core ML<br/>modelos do CreateML"] --> E["Explore<br/>recomendações"]
  classDef no fill:#C30101,stroke:#C30101,color:#FEFAF4
  class MI,CK,ML no
```

Três decisões que seguram a trama:

1. **Um formato para quatro mídias.** Cada API responde de um jeito. O `MediaItem` normaliza tudo, e o resto do app não precisa saber de onde a mídia veio.
2. **Social sem servidor próprio.** Usuários, seguidores, nodes, entradas de diário e posts vivem no CloudKit.
3. **Recomendação no aparelho.** Dois modelos de recomendação treinados no CreateML, um para filmes e outro para livros, rodam com Core ML na aba Explore.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/no-05-escuro.svg">
  <img src=".github/assets/no-05-claro.svg" width="100%" alt="Fio vermelho com uma laçada, amarrado no nó 05">
</picture>

## O fio em números

| 9 semanas | 5 pessoas | 3 APIs | 30+ pull requests |
|:---:|:---:|:---:|:---:|
| <sub>de junho a agosto de 2025</sub> | <sub>desenvolvimento em equipe</sub> | <sub>TMDb · Google Books · Apple Music</sub> | <sub>revisados antes de entrar</sub> |

Quarto challenge da **Apple Developer Academy**.

### Quem puxou o fio comigo

<!-- TODO: confirmar o nome. No slide de apresentação e no git aparece "Cecília Vianna". -->

**Agnes Manoel** · **Gabriel Lima** · **Maria Cecília** · **Vinícius Garcia**

<details>
<summary><b>Por baixo do tecido</b> · a stack completa</summary>
<br>

| Camada | Tecnologia |
|---|---|
| Interface | Swift · SwiftUI, com UIKit via `UIViewControllerRepresentable` |
| Dados e social | CloudKit (usuários, seguidores, nodes, diário, posts) |
| Mídias | TMDb API · Google Books API · Apple Music API |
| Recomendação | Core ML · modelos treinados no CreateML · TabularData |
| Plataforma | iOS 18 · iPhone e iPad |

</details>

<details>
<summary><b>Créditos das fontes</b></summary>
<br>

> [!NOTE]
> Textos de atribuição exibidos dentro do app:
>
> - *This application uses TMDb and the TMDb APIs but is not endorsed, certified, or otherwise approved by TMDb.*
> - *This application uses the Google Books API but is not endorsed or certified by Google.*
> - *Content provided by Apple Music. Apple Music is a trademark of Apple Inc.*

</details>

<a id="contato"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/no-06-escuro.svg">
  <img src=".github/assets/no-06-claro.svg" width="100%" alt="Fio vermelho com uma laçada, amarrado no nó 06">
</picture>

## Fim do fio

Quer conversar sobre o Node, sobre SwiftUI ou sobre um projeto seu? A outra ponta está aqui:

<p>
  <a href="https://github.com/marlonribasoficial"><b>GitHub</b></a> ·
  <a href="https://www.linkedin.com/in/marlon-ribas/"><b>LinkedIn</b></a>
</p>
