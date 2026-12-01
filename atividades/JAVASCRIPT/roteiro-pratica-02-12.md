# Roteiro prático: Implementação de filtros de produtos por categoria na Loja FakeStore

**Projeto:** Loja FakeStore

**Objetivo:** ampliar uma aplicação web existente, desenvolvida com HTML, CSS e JavaScript, permitindo que o usuário filtre os produtos apresentados na listagem de acordo com suas categorias.

O roteiro utiliza os produtos que já foram carregados da FakeStore API, realizando a filtragem diretamente no JavaScript, sem a necessidade de novas requisições HTTP a cada alteração do filtro.

O roteiro segue a organização dos arquivos existentes, indicando explicitamente quando devemos criar um novo arquivo e quando devemos editar um arquivo existente.

## Etapa 1 — Compreender a aplicação existente

**Ação: nenhum arquivo será criado ou editado nesta etapa.**

Antes de implementar a nova funcionalidade, identifique a responsabilidade de cada arquivo:

| Arquivo existente | Responsabilidade |
|---|---|
| `index.html` | Estrutura da página de listagem. |
| `js/index.js` | Busca os produtos na API e cria os cards dinamicamente. |
| `css/style.css` | Define o padrão visual da loja e dos componentes da listagem. |
| `pages/detalhes.html` | Estrutura da página de detalhes de um produto. |
| `js/detalhes.js` | Busca e apresenta os dados individuais de um produto. |
| `css/detalhes.css` | Define os estilos específicos da página de detalhes. |

A API utilizada continua sendo a FakeStore API:

```javascript
const URL_API = "https://fakestoreapi.com/products";
```

Atualmente, a aplicação realiza uma requisição HTTP para obter todos os produtos. Os dados retornados são utilizados para construir os cards da página inicial.

Cada produto possui, entre outras propriedades, `id`, `title`, `price`, `description`, `category`, `image` e `rating`.

A propriedade `category` identifica a categoria à qual cada produto pertence.

A FakeStore API disponibiliza quatro categorias:

- `electronics`
- `jewelery`
- `men's clothing`
- `women's clothing`

**Resultado esperado:** compreender que a nova funcionalidade deverá aproveitar os produtos que já foram carregados, permitindo filtrar a listagem sem reconstruir os cards e sem realizar novas requisições à API.

## Etapa 2 — Adicionar o seletor de categorias à página inicial

Nesta etapa, vamos editar o arquivo HTML existente para disponibilizar um componente que permita ao usuário selecionar a categoria desejada.

### 2.1. Editar `index.html`

**Arquivo existente — editar**

Localize o elemento responsável pelo título da listagem:

```html
<h2>Nossos produtos</h2>
```

Logo depois desse elemento e antes da `div` que contém os produtos, acrescente o seguinte código:

```html
<div class="filtro-categorias">
  <label for="categoria">Filtrar por categoria:</label>

  <select id="categoria">
    <option value="all">Todas as categorias</option>
    <option value="electronics">Eletrônicos</option>
    <option value="jewelery">Joias</option>
    <option value="men's clothing">Roupas masculinas</option>
    <option value="women's clothing">Roupas femininas</option>
  </select>
</div>
```

A estrutura da página deverá ficar organizada da seguinte maneira:

```html
<main class="container">
  <h2>Nossos produtos</h2>

  <div class="filtro-categorias">
    <label for="categoria">Filtrar por categoria:</label>

    <select id="categoria">
      <option value="all">Todas as categorias</option>
      <option value="electronics">Eletrônicos</option>
      <option value="jewelery">Joias</option>
      <option value="men's clothing">Roupas masculinas</option>
      <option value="women's clothing">Roupas femininas</option>
    </select>
  </div>

  <div id="produtos" class="grade-produtos">
    <p>Carregando produtos...</p>
  </div>
</main>
```

### Compreendendo as decisões

- `<label>`: identifica a finalidade do componente de seleção.
- `<select>`: cria uma lista de opções que o usuário poderá selecionar.
- `<option>`: representa cada categoria disponível.
- `value`: define o valor que será recuperado pelo JavaScript quando uma opção for selecionada.
- `id="categoria"`: permite localizar o componente utilizando `document.getElementById()`.

Observe que os valores das opções correspondem exatamente aos nomes das categorias retornadas pela API.

A primeira opção utiliza o valor especial `all`, que representará a exibição de todos os produtos, independentemente da categoria.

**Ponto de verificação:** ao abrir a página inicial, o seletor deverá aparecer acima da listagem, apresentando as cinco opções disponíveis. Neste momento, a seleção ainda não deverá alterar os produtos exibidos.

## Etapa 3 — Armazenar os produtos carregados da API

Nesta etapa, vamos modificar o JavaScript para manter os produtos recebidos da API disponíveis durante a execução da aplicação.

Isso será necessário porque a filtragem deverá utilizar os dados que já foram carregados, evitando novas requisições HTTP.

### 3.1. Editar `js/index.js`

**Arquivo existente — editar**

No início do arquivo, localize a declaração da URL da API:

```javascript
const URL_API = "https://fakestoreapi.com/products";
```

Logo abaixo, acrescente a seguinte declaração:

```javascript
let listaProdutos = [];
```

Essa variável será responsável por armazenar o array contendo todos os produtos retornados pela API.

Agora, localize a função `buscarProdutos()`:

```javascript
async function buscarProdutos() {
  const containerProdutos = document.getElementById("produtos");

  try {
    const resposta = await fetch(URL_API);

    if (!resposta.ok) {
      throw new Error(`Erro HTTP: ${resposta.status}`);
    }

    const produtos = await resposta.json();

    exibirProdutos(produtos);
  } catch (error) {
    containerProdutos.textContent =
      "Erro ao carregar produtos. Tente novamente mais tarde.";

    console.error("Erro ao buscar produtos:", error);
  }
}
```

Observe a seguinte instrução:

```javascript
const produtos = await resposta.json();
```

Ela converte a resposta da API em um array de objetos JavaScript.

Vamos substituir essa instrução por:

```javascript
listaProdutos = await resposta.json();
```

Em seguida, mantenha a chamada da função de exibição:

```javascript
exibirProdutos(listaProdutos);
```

A função deverá ficar assim:

```javascript
async function buscarProdutos() {
  const containerProdutos = document.getElementById("produtos");

  try {
    const resposta = await fetch(URL_API);

    if (!resposta.ok) {
      throw new Error(`Erro HTTP: ${resposta.status}`);
    }

    listaProdutos = await resposta.json();

    exibirProdutos(listaProdutos);
  } catch (error) {
    containerProdutos.textContent =
      "Erro ao carregar produtos. Tente novamente mais tarde.";

    console.error("Erro ao buscar produtos:", error);
  }
}
```

### Compreendendo as decisões

- `let listaProdutos = []`: cria uma variável que inicialmente contém um array vazio.
- `listaProdutos = await resposta.json()`: armazena os produtos retornados pela API.
- `exibirProdutos(listaProdutos)`: continua utilizando a função existente para construir os cards.

A utilização de `let` permite que a variável receba posteriormente o array retornado pela API.

É importante observar que não estamos criando uma nova requisição. Os dados serão carregados uma única vez e permanecerão disponíveis para as operações de filtragem.

**Ponto de verificação:** após realizar essa alteração, a aplicação deverá continuar apresentando todos os produtos normalmente, sem qualquer mudança no comportamento da listagem.

## Etapa 4 — Implementar a função de filtragem dos produtos

Esta é a principal etapa da implementação. Vamos criar uma função responsável por identificar a categoria selecionada e apresentar somente os produtos correspondentes.

### 4.1. Criar a função `filtrarProdutos()`

**Arquivo existente — editar `js/index.js`**

Localize a função `exibirProdutos(produtos)`, que já é responsável por limpar o conteúdo anterior e construir os cards.

Logo depois dessa função, acrescente:

```javascript
function filtrarProdutos() {
  const categoria =
    document.getElementById("categoria").value;

  const produtosFiltrados =
    categoria === "all"
      ? listaProdutos
      : listaProdutos.filter(function (produto) {
          return produto.category === categoria;
        });

  exibirProdutos(produtosFiltrados);
}
```

### 4.2. Compreendendo o funcionamento

Vamos analisar as principais instruções.

**1. Recuperar a categoria selecionada**

```javascript
const categoria =
  document.getElementById("categoria").value;
```

Primeiro, localizamos o componente `<select>` pelo seu ID.

A propriedade `.value` recupera o valor da opção selecionada pelo usuário.

Por exemplo:

| Opção selecionada | Valor recuperado |
|---|---|
| Todas as categorias | `all` |
| Eletrônicos | `electronics` |
| Joias | `jewelery` |
| Roupas masculinas | `men's clothing` |
| Roupas femininas | `women's clothing` |

**2. Verificar se todas as categorias foram selecionadas**

```javascript
categoria === "all"
  ? listaProdutos
  : ...
```

Aqui utilizamos o operador ternário para verificar se o usuário selecionou a opção de exibir todos os produtos.

Se a categoria for `all`, utilizamos diretamente o array completo.

Caso contrário, executamos a filtragem.

**3. Utilizar o método `filter()`**

```javascript
listaProdutos.filter(function (produto) {
  return produto.category === categoria;
});
```

O método `filter()` percorre os elementos de um array e retorna um novo array contendo somente os elementos que atendem a uma determinada condição.

Nesse caso:

- `listaProdutos`: array original com todos os produtos.
- `produto`: representa cada produto analisado durante a filtragem.
- `produto.category`: recupera a categoria do produto atual.
- `categoria`: contém a categoria selecionada pelo usuário.
- `return`: determina se o produto deverá permanecer no novo array.

Por exemplo, se o usuário selecionar `electronics`, somente os produtos cuja propriedade `category` seja igual a `electronics` serão incluídos no resultado.

**4. Atualizar a listagem**

```javascript
exibirProdutos(produtosFiltrados);
```

Depois de realizar a filtragem, utilizamos novamente a função `exibirProdutos()`.

Essa função já existe na aplicação e é responsável por construir os cards dinamicamente.

Observe que não precisamos criar uma segunda função para montar os cards. A mesma função continuará atendendo tanto à listagem completa quanto à listagem filtrada.

### 4.3. Entendendo o método `filter()`

Considere o seguinte exemplo simplificado:

```javascript
const produtos = [
  { nome: "Notebook", categoria: "electronics" },
  { nome: "Anel", categoria: "jewelery" },
  { nome: "Smartphone", categoria: "electronics" },
  { nome: "Camisa", categoria: "men's clothing" }
];

const resultado = produtos.filter(function (produto) {
  return produto.categoria === "electronics";
});

console.log(resultado);
```

O resultado será um novo array contendo apenas:

```javascript
[
  { nome: "Notebook", categoria: "electronics" },
  { nome: "Smartphone", categoria: "electronics" }
]
```

Observe que o array original continua contendo todos os produtos. O método `filter()` não modifica o array original, mas retorna um novo array com os elementos que atendem à condição.

**Ponto de verificação:** a função `filtrarProdutos()` deverá estar implementada e pronta para ser utilizada. Entretanto, ainda precisamos configurar o evento responsável por executá-la quando o usuário alterar a seleção.

## Etapa 5 — Associar o evento ao seletor e estilizar o componente

Nesta etapa, vamos integrar a função de filtragem à interface e aplicar os estilos necessários para manter a identidade visual da loja.

### 5.1. Adicionar o evento `change`

**Arquivo existente — editar `js/index.js`**

Localize o final do arquivo. Atualmente, a aplicação termina com a chamada:

```javascript
buscarProdutos();
```

Antes dessa chamada, acrescente:

```javascript
const seletorCategoria =
  document.getElementById("categoria");

seletorCategoria.addEventListener(
  "change",
  filtrarProdutos
);
```

O trecho final do arquivo deverá ficar assim:

```javascript
const seletorCategoria =
  document.getElementById("categoria");

seletorCategoria.addEventListener(
  "change",
  filtrarProdutos
);

buscarProdutos();
```

### Compreendendo o evento

O método `addEventListener()` permite associar uma função a determinado evento de um elemento HTML.

Neste caso:

- `seletorCategoria`: representa o elemento `<select>`.
- `"change"`: identifica o evento disparado quando o usuário altera a opção selecionada.
- `filtrarProdutos`: é a função executada quando o evento acontece.

Observe que não utilizamos parênteses em `filtrarProdutos`.

Isso acontece porque estamos passando a referência da função para o `addEventListener()`. Dessa maneira, ela será executada somente quando o evento ocorrer.

Como o JavaScript é carregado com o atributo `defer` no HTML, o elemento `select` já estará disponível quando essa instrução for executada.

### 5.2. Editar `css/style.css`

**Arquivo existente — editar**

Acrescente as seguintes regras ao final do arquivo, preservando todos os estilos que já existem:

```css
.filtro-categorias {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 20px 0;
  padding: 16px;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px #00000010;
}

.filtro-categorias label {
  font-weight: bold;
}

.filtro-categorias select {
  min-width: 220px;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  background-color: white;
  color: #333;
  font-size: 14px;
  cursor: pointer;
}

.filtro-categorias select:focus-visible {
  outline: 3px solid #1976d2;
  outline-offset: 2px;
}

@media (max-width: 500px) {
  .filtro-categorias {
    flex-direction: column;
    align-items: stretch;
  }

  .filtro-categorias select {
    width: 100%;
    min-width: 0;
  }
}
```

### Por que adicionar essas regras?

- `display: flex`: organiza o rótulo e o seletor na mesma linha.
- `align-items: center`: alinha os elementos verticalmente.
- `gap`: define o espaçamento entre os elementos.
- `padding`: adiciona espaçamento interno.
- `border-radius`: arredonda os cantos do componente.
- `:focus-visible`: destaca o seletor quando recebe foco pela navegação por teclado.
- `@media`: adapta o componente para dispositivos com telas menores.

**Ponto de verificação:** ao recarregar a aplicação, o filtro deverá aparecer com o padrão visual da loja. Ao selecionar outra categoria, a listagem deverá ser atualizada automaticamente.

## Etapa 6 — Testar a aplicação completa

**Ação: nenhum arquivo novo será criado nesta etapa.**

Agora, vamos validar o funcionamento da nova funcionalidade e verificar se ela está integrada corretamente às funcionalidades já existentes.

Realize os seguintes testes:

### 6.1. Testar a listagem inicial

- Abra a página inicial da Loja FakeStore.
- Verifique se todos os produtos são apresentados inicialmente.
- Confirme se a opção "Todas as categorias" está selecionada.

**Resultado esperado:** todos os produtos deverão aparecer normalmente.

### 6.2. Testar a filtragem por categoria

Selecione cada uma das categorias disponíveis:

- Eletrônicos.
- Joias.
- Roupas masculinas.
- Roupas femininas.

**Resultado esperado:** a listagem deverá apresentar somente os produtos pertencentes à categoria selecionada.

### 6.3. Testar o retorno à listagem completa

Depois de selecionar uma categoria, selecione novamente a opção "Todas as categorias".

**Resultado esperado:** todos os produtos deverão voltar a ser apresentados.

### 6.4. Testar a navegação para os detalhes

- Selecione uma categoria.
- Escolha um dos produtos apresentados.
- Clique em "Ver detalhes".
- Verifique se a página de detalhes apresenta corretamente as informações do produto.
- Utilize o link para retornar à página inicial.

**Resultado esperado:** a navegação deverá continuar funcionando normalmente, inclusive quando o produto tiver sido localizado por meio do filtro.

### 6.5. Testar a responsividade

Redimensione a janela do navegador ou utilize as ferramentas de inspeção para simular dispositivos móveis.

**Resultado esperado:** o seletor deverá se adaptar à largura disponível, sem comprometer a organização da página.

---

## Resultado final esperado

Ao concluir o roteiro, a Loja FakeStore deverá apresentar as seguintes funcionalidades:

- Listagem de todos os produtos obtidos da FakeStore API.
- Navegação para a página de detalhes de cada produto.
- Apresentação das informações individuais dos produtos.
- Filtragem dos produtos por categoria.
- Atualização dinâmica da listagem após a seleção de uma categoria.
- Retorno à listagem completa.
- Manutenção do layout responsivo.

**Arquivos modificados:**

| Arquivo | Alteração realizada |
|---|---|
| `index.html` | Inclusão do seletor de categorias. |
| `js/index.js` | Armazenamento dos produtos e implementação da filtragem. |
| `css/style.css` | Estilização do componente de filtro. |

Os demais arquivos da aplicação deverão permanecer inalterados.

**Conceitos trabalhados nesta prática:**

- Arrays em JavaScript.
- Variáveis e escopo.
- Método `filter()`.
- Funções e callbacks.
- Operador ternário.
- Manipulação do DOM.
- Eventos JavaScript.
- Elementos de formulário HTML.
- Estilização e responsividade com CSS.
