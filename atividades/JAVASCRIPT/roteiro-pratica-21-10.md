# Roteiro prático: Implementação da página de detalhes de um produto consultando a FakeStore API

Projeto: Loja FakeStore

Objetivo: ampliar uma aplicação web existente, desenvolvida com HTML, CSS e JavaScript, para permitir que o usuário selecione um produto na listagem, acesse uma página de detalhes e consulte seus dados por meio de uma requisição HTTP à API.

O roteiro segue a organização dos arquivos finais que foram gerados, indicando explicitamente quando devemos criar um novo arquivo e quando devemos editar um arquivo existente.

## Etapa 1 — Compreender a aplicação existente

Ação: nenhum arquivo será criado ou editado nesta etapa.

Antes de implementar a funcionalidade, identifique a responsabilidade de cada arquivo original:

| Arquivo existente | Responsabilidade                                        |
| ----------------- | ------------------------------------------------------- |
| `index.html`      | Estrutura da página de listagem.                        |
| `index.js`        | Busca os produtos na API e cria os cards dinamicamente. |
| `style.css`       | Define o padrão visual da loja.                         |

A API utilizada é a FakeStore API:

```javascript
const URL_API = "https://fakestoreapi.com/products";
```

A listagem já executa uma requisição para obter todos os produtos. Cada objeto retornado contém, entre outras propriedades, `id`, `title`, `price`, `description`, `category`, `image` e `rating`.

Resultado esperado: compreender que a nova funcionalidade deve aproveitar a listagem existente, em vez de reconstruir a aplicação do zero.

## Etapa 2 — Adicionar o acesso aos detalhes na listagem

Nesta etapa, vamos editar dois arquivos existentes. A listagem continuará funcionando como antes, mas cada produto terá um link para a sua página de detalhes.

### 2.1. Editar `index.js`

Arquivo existente — editar

Localize a função `criarCardProduto(produto)`. Ela já cria a imagem, o título, o preço e o botão de adicionar ao carrinho.

Depois da criação do elemento de preço, acrescente o código abaixo:

```javascript
const botaoDetalhes = document.createElement("a");
botaoDetalhes.classList.add("botao-detalhes");
botaoDetalhes.href = `detalhes.html?id=${produto.id}`;
botaoDetalhes.textContent = "Ver detalhes";
```

Agora, localize a instrução que adiciona os elementos ao card:

```javascript
card.append(imagem, titulo, preco, botao);
```

Substitua-a por:

```javascript
card.append(
  imagem,
  titulo,
  preco,
  botaoDetalhes,
  botao
);
```

O que foi feito?

- Criamos um elemento HTML `<a>` usando `document.createElement()`.
- Aplicamos a classe CSS `botao-detalhes`.
- Definimos o endereço da página com o ID do produto.
- Adicionamos o link ao card, antes do botão do carrinho.

Por exemplo, para um produto com ID `3`, o link será `detalhes.html?id=3`.

O uso de uma URL com parâmetros permite identificar qual produto deve ser exibido sem precisar criar uma página HTML para cada produto.

### 2.2. Editar `style.css`

Arquivo existente — editar

Acrescente as regras abaixo ao final do arquivo, preservando todos os estilos que já existem:

```css
.botao-detalhes {
  display: block;
  margin-bottom: 10px;
  padding: 12px;
  border: 2px solid #1976d2;
  border-radius: 6px;
  color: #1976d2;
  text-align: center;
  text-decoration: none;
  font-size: 14px;
  font-weight: bold;
}

.botao-detalhes:hover {
  background-color: #eaf3fc;
}

.botao-detalhes:focus-visible {
  outline: 3px solid #ff9800;
  outline-offset: 2px;
}
```

Essas regras seguem a identidade visual já estabelecida: azul para a ação, cantos arredondados e destaque de foco para navegação pelo teclado.

Ponto de verificação: ao recarregar a listagem, cada card deverá apresentar o link “Ver detalhes”. Nesse momento, o link já poderá apontar para a página futura, mesmo que ela ainda não tenha sido criada.

## Etapa 3 — Criar a página HTML de detalhes

Arquivo novo — criar `detalhes.html`

Crie um arquivo chamado `detalhes.html` na mesma pasta de `index.html`.

O objetivo é montar a estrutura estática da página, deixando o JavaScript responsável por preencher os dados recebidos da API.

Utilize o seguinte conteúdo:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Detalhes do produto - Minha Loja</title>

  <link rel="stylesheet" href="style.css">
  <link rel="stylesheet" href="detalhes.css">

  <script src="detalhes.js" defer></script>
</head>
<body>
  <header class="cabecalho">
    <h1>
      <a class="link-logo" href="index.html">Minha Loja</a>
    </h1>

    <div class="carrinho">
      🛒 Carrinho:
      <span id="quantidade-carrinho">0</span>
      itens
    </div>
  </header>

  <main class="container">
    <a class="link-voltar" href="index.html">
      ← Voltar para os produtos
    </a>

    <section
      id="detalhe-produto"
      class="detalhe-produto"
      aria-live="polite"
    >
      <p>Carregando detalhes do produto...</p>
    </section>
  </main>
</body>
</html>
```

### Compreendendo as decisões

- `style.css`: reutiliza o estilo compartilhado da loja, como cabeçalho, tipografia, cores e contêiner.
- `detalhes.css`: será responsável apenas pelo layout e pelos componentes específicos dos detalhes.
- `detalhes.js`: será executado após o documento ser analisado, devido ao atributo `defer`.
- `id="detalhe-produto"`: identifica o elemento que receberá os dados do produto.
- `aria-live="polite"`: ajuda tecnologias assistivas a perceberem atualizações dinâmicas nesse conteúdo.
- O link de retorno permite voltar à listagem sem depender do histórico do navegador.

Observe que não colocamos o nome, a imagem ou o preço de um produto diretamente no HTML. Esses dados serão inseridos dinamicamente após a resposta da API.

## Etapa 4 — Criar o JavaScript específico da página

Arquivo novo — criar `detalhes.js`

Esta é a principal etapa da implementação. Crie `detalhes.js` e desenvolva a funcionalidade seguindo a mesma organização geral do JavaScript original: constantes, funções assíncronas para requisições, funções para renderização e tratamento de erros.

### 4.1. Definir a URL da API e obter o ID

No início do arquivo, declare:

```javascript
const URL_API = "https://fakestoreapi.com/products";

async function buscarProduto() {
  const containerDetalhe =
    document.getElementById("detalhe-produto");

  const parametros =
    new URLSearchParams(window.location.search);

  const id = parametros.get("id");

}
```

A expressão `window.location.search` recupera a parte da URL que contém os parâmetros de consulta. `URLSearchParams` facilita a leitura desses parâmetros.

Por exemplo:

| URL                  | Valor de `id` |
| -------------------- | ------------- |
| `detalhes.html?id=1` | `"1"`         |
| `detalhes.html?id=3` | `"3"`         |


### 4.2. Realizar a requisição HTTP

Dentro da função `buscarProduto()`, depois da validação, acrescente o bloco `try/catch`:

```javascript
try {
  const resposta = await fetch(`${URL_API}/${id}`);

  if (!resposta.ok) {
    throw new Error(`Erro HTTP: ${resposta.status}`);
  }

  const produto = await resposta.json();

  if (!produto || !produto.id) {
    exibirMensagem("Produto não encontrado.");
    return;
  }

  exibirDetalhesProduto(produto);
} catch (error) {
  exibirMensagem(
    "Erro ao carregar os detalhes do produto. Tente novamente mais tarde."
  );

  console.error("Erro ao buscar produto:", error);
}
```

A requisição usa o endereço específico do produto, como `https://fakestoreapi.com/products/3`.

O fluxo de execução é:

1. `fetch()` envia a requisição HTTP.
2. `await` aguarda a resposta.
3. `resposta.ok` verifica se o status HTTP indica sucesso.
4. `resposta.json()` converte o corpo da resposta em um objeto JavaScript.
5. `exibirDetalhesProduto(produto)` inicia a construção da interface.
6. `catch` trata falhas de rede ou erros lançados no bloco.

O uso de `try/catch` evita que uma falha na comunicação deixe a página sem uma mensagem compreensível para o usuário.

### 4.3. Criar os elementos da interface

Agora, implemente a função responsável por apresentar os dados recebidos:

```javascript
function exibirDetalhesProduto(produto) {
  const containerDetalhe =
    document.getElementById("detalhe-produto");

  containerDetalhe.replaceChildren();

  const imagem = document.createElement("img");
  imagem.classList.add("detalhe-imagem");
  imagem.src = produto.image;
  imagem.alt = produto.title;

  const informacoes = document.createElement("div");
  informacoes.classList.add("detalhe-informacoes");

  const categoria = document.createElement("p");
  categoria.classList.add("detalhe-categoria");
  categoria.textContent = produto.category;

  const titulo = document.createElement("h2");
  titulo.classList.add("detalhe-titulo");
  titulo.textContent = produto.title;

  const preco = document.createElement("p");
  preco.classList.add("detalhe-preco");
  preco.textContent = produto.price.toLocaleString("pt-BR", {
    style: "currency",
    currency: "USD",
  });

  const descricaoTitulo = document.createElement("h3");
  descricaoTitulo.classList.add("detalhe-subtitulo");
  descricaoTitulo.textContent = "Descrição";

  const descricao = document.createElement("p");
  descricao.classList.add("detalhe-descricao");
  descricao.textContent = produto.description;

  const avaliacao = document.createElement("p");
  avaliacao.classList.add("detalhe-avaliacao");
  avaliacao.textContent =
    `★ ${produto.rating.rate} de 5 (${produto.rating.count} avaliações)`;

  const botao = document.createElement("button");
  botao.classList.add("botao-carrinho");
  botao.textContent = "Adicionar ao carrinho";

  botao.addEventListener("click", function () {
    adicionarAoCarrinho(produto);
  });

  informacoes.append(
    categoria,
    titulo,
    preco,
    descricaoTitulo,
    descricao,
    avaliacao,
    botao
  );

  containerDetalhe.append(imagem, informacoes);
  document.title = `${produto.title} - Minha Loja`;
}
```

A função segue o padrão da função `criarCardProduto()` existente, mas monta uma interface mais completa.

O método `replaceChildren()` remove a mensagem inicial de carregamento antes de inserir o conteúdo definitivo. O método `append()` organiza os elementos criados no DOM.

O preço continua formatado em dólares americanos, conforme o código original.

### 4.4. Tratar mensagens e manter o comportamento do carrinho

Ainda em `detalhes.js`, acrescente as funções:

```javascript
function exibirMensagem(mensagem) {
  const containerDetalhe =
    document.getElementById("detalhe-produto");

  containerDetalhe.textContent = mensagem;
}

let quantidadeCarrinho = 0;

function adicionarAoCarrinho(produto) {
  quantidadeCarrinho++;

  const contador =
    document.getElementById("quantidade-carrinho");

  contador.textContent = quantidadeCarrinho;

  console.log("Produto adicionado:", produto.title);
}

buscarProduto();
```

A primeira função centraliza a apresentação de mensagens de erro. A segunda preserva o comportamento demonstrativo do carrinho na página de detalhes, seguindo o padrão já utilizado na listagem.

A última instrução inicia a busca assim que o script é carregado.

Ponto de verificação: com `detalhes.html?id=3`, a página deverá buscar e apresentar os dados do produto 3. Com um ID inválido ou uma falha na requisição, deverá exibir uma mensagem apropriada.

## Etapa 5 — Criar o CSS específico da página

Arquivo novo — criar `detalhes.css`

Crie o arquivo `detalhes.css` na mesma pasta dos demais arquivos.

O objetivo é evitar que o CSS da listagem fique sobrecarregado com regras específicas de uma única página.

Acrescente o seguinte conteúdo:

```css
.link-logo {
  color: white;
  text-decoration: none;
}

.link-voltar {
  display: inline-block;
  margin-bottom: 20px;
  color: #1976d2;
  font-weight: bold;
  text-decoration: none;
}

.link-voltar:hover {
  text-decoration: underline;
}

.detalhe-produto {
  display: grid;
  grid-template-columns: minmax(250px, 1fr) minmax(300px, 1.2fr);
  align-items: start;
  gap: 36px;
  padding: 30px;
  background-color: white;
  border-radius: 10px;
  box-shadow: 0 2px 8px #00000015;
}

.detalhe-imagem {
  width: 100%;
  max-height: 440px;
  object-fit: contain;
}

.detalhe-informacoes {
  min-width: 0;
}

.detalhe-categoria {
  margin: 0 0 10px;
  color: #607d8b;
  font-size: 14px;
  text-transform: capitalize;
}

.detalhe-titulo {
  margin: 0 0 16px;
  font-size: 28px;
  line-height: 1.3;
}

.detalhe-preco {
  margin: 0 0 24px;
  color: #2e7d32;
  font-size: 28px;
  font-weight: bold;
}

.detalhe-subtitulo {
  margin-bottom: 8px;
  font-size: 18px;
}

.detalhe-descricao {
  line-height: 1.7;
}

.detalhe-avaliacao {
  margin: 24px 0;
  color: #8a5a00;
  font-weight: bold;
}

.detalhe-produto .botao-carrinho {
  width: 100%;
  max-width: 320px;
}

@media (max-width: 700px) {
  .detalhe-produto {
    grid-template-columns: 1fr;
    gap: 24px;
    padding: 20px;
  }

  .detalhe-imagem {
    max-height: 300px;
  }

  .detalhe-titulo {
    font-size: 23px;
  }
}
```

### Por que separar os estilos?

O CSS compartilhado continua responsável pelo padrão visual comum da loja. Já o novo arquivo define a disposição da imagem, a área de informações, os tamanhos dos textos e o comportamento responsivo da página de detalhes.

A regra `@media` adapta o layout para dispositivos menores, colocando imagem e informações uma abaixo da outra.

## Etapa 6 — Testar a aplicação completa

Ação: nenhum arquivo novo será criado nesta etapa. Agora, vamos validar o resultado.

Teste a aplicação completa, navegando da listagem para a página de detalhes de um produto.

Também teste diretamente `detalhes.html?id=3` e `detalhes.html?id=999`, verificando como a aplicação se comporta diante de um produto válido e de um ID que não corresponde a um produto existente.
