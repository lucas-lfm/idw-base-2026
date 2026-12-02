# Roteiro prático: Implementação da pesquisa de produtos pelo nome na Loja FakeStore

**Projeto:** Loja FakeStore

**Objetivo:** ampliar uma aplicação web existente, desenvolvida com HTML, CSS e JavaScript, permitindo que o usuário pesquise produtos pelo nome, combinando a pesquisa textual com o filtro por categoria já implementado.

O roteiro utiliza os produtos que já foram carregados da FakeStore API, realizando a pesquisa diretamente no JavaScript, sem a necessidade de novas requisições HTTP a cada alteração do campo de pesquisa.

A implementação deverá aproveitar a estrutura e as funções existentes, especialmente a variável `listaProdutos` e a função `exibirProdutos()`, evitando duplicação de código e alterações significativas na organização do projeto.

O roteiro segue a organização dos arquivos existentes, indicando explicitamente quando devemos criar um novo arquivo e quando devemos editar um arquivo existente.

## Etapa 1 — Compreender a aplicação existente

**Ação: nenhum arquivo será criado ou editado nesta etapa.**

Antes de implementar a nova funcionalidade, identifique a responsabilidade de cada arquivo:

| Arquivo existente | Responsabilidade |
|---|---|
| `index.html` | Estrutura da página de listagem. |
| `js/index.js` | Busca os produtos na API, realiza a filtragem por categoria e cria os cards dinamicamente. |
| `css/style.css` | Define o padrão visual da loja e dos componentes da listagem. |
| `pages/detalhes.html` | Estrutura da página de detalhes de um produto. |
| `js/detalhes.js` | Busca e apresenta os dados individuais de um produto. |
| `css/detalhes.css` | Define os estilos específicos da página de detalhes. |

A API utilizada continua sendo a FakeStore API:

```javascript
const URL_API = "https://fakestoreapi.com/products";
```

Atualmente, a aplicação realiza uma requisição HTTP para obter todos os produtos. Os dados retornados são armazenados na variável `listaProdutos`:

```javascript
let listaProdutos = [];
```

A aplicação também possui a função `filtrarProdutos()`, responsável por recuperar a categoria selecionada e apresentar somente os produtos correspondentes.

Essa filtragem utiliza o método `filter()`:

```javascript
const produtosFiltrados =
  categoria === "all"
    ? listaProdutos
    : listaProdutos.filter(function (produto) {
        return produto.category === categoria;
      });
```

A função `exibirProdutos()` recebe o resultado e constrói os cards dinamicamente.

**Resultado esperado:** compreender que a nova funcionalidade deverá complementar a filtragem existente, permitindo pesquisar produtos pelo nome e combinar os dois critérios de seleção.

## Etapa 2 — Adicionar o campo de pesquisa à página inicial

Nesta etapa, vamos editar o arquivo HTML existente para disponibilizar um campo no qual o usuário poderá digitar o nome ou parte do nome de um produto.

### 2.1. Editar `index.html`

**Arquivo existente — editar**

Localize o elemento responsável pelo título da listagem:

```html
<h2>Nossos produtos</h2>
```

Logo depois desse elemento e antes do seletor de categorias, acrescente o seguinte código:

```html
<div class="pesquisa-produtos">
  <label for="pesquisa">Pesquisar produto:</label>

  <input
    type="search"
    id="pesquisa"
    placeholder="Digite o nome do produto..."
  >
</div>
```

A estrutura da página deverá ficar organizada da seguinte maneira:

```html
<main class="container">
  <h2>Nossos produtos</h2>

  <div class="pesquisa-produtos">
    <label for="pesquisa">Pesquisar produto:</label>

    <input
      type="search"
      id="pesquisa"
      placeholder="Digite o nome do produto..."
    >
  </div>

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

- `<label>`: identifica a finalidade do campo de pesquisa.
- `<input>`: cria um campo para entrada de dados pelo usuário.
- `type="search"`: indica que o campo será utilizado para realizar pesquisas textuais.
- `id="pesquisa"`: permite localizar o elemento utilizando `document.getElementById()`.
- `placeholder`: apresenta uma orientação sobre o conteúdo que deverá ser digitado.

Observe que o campo de pesquisa foi posicionado antes do seletor de categorias. Dessa maneira, o usuário poderá utilizar os dois recursos de forma complementar.

**Ponto de verificação:** ao abrir a página inicial, o campo de pesquisa deverá aparecer acima do seletor de categorias. Neste momento, a digitação ainda não deverá alterar os produtos apresentados.

## Etapa 3 — Implementar a pesquisa textual dos produtos

Nesta etapa, vamos modificar o JavaScript para permitir que a aplicação identifique os produtos cujo título contém o texto informado pelo usuário.

Para isso, utilizaremos os métodos `trim()`, `toLowerCase()` e `includes()`, além do método `filter()` já trabalhado na prática anterior.

### 3.1. Editar `js/index.js`

**Arquivo existente — editar**

Localize a função `filtrarProdutos()`, implementada no roteiro anterior:

```javascript
function filtrarProdutos() {
  const categoria = document.getElementById("categoria").value;

  const produtosFiltrados =
    categoria === "all"
      ? listaProdutos
      : listaProdutos.filter(function (produto) {
          return produto.category === categoria;
        });

  exibirProdutos(produtosFiltrados);
}
```

Vamos substituir essa função por uma nova implementação, que também considere o texto digitado pelo usuário.

Utilize o seguinte código:

```javascript
function filtrarProdutos() {
  const categoria =
    document.getElementById("categoria").value;

  const textoPesquisa =
    document.getElementById("pesquisa").value
      .trim()
      .toLowerCase();

  const produtosFiltrados = listaProdutos.filter(
    function (produto) {
      const correspondeCategoria =
        categoria === "all" ||
        produto.category === categoria;

      const correspondePesquisa =
        produto.title.toLowerCase().includes(textoPesquisa);

      return correspondeCategoria && correspondePesquisa;
    }
  );

  exibirProdutos(produtosFiltrados);
}
```

### 3.2. Compreendendo o funcionamento

Vamos analisar as principais instruções.

**1. Recuperar a categoria selecionada**

```javascript
const categoria =
  document.getElementById("categoria").value;
```

Essa instrução já existia na implementação anterior.

Ela recupera o valor da opção selecionada no componente `<select>`.

Se o usuário selecionar "Eletrônicos", por exemplo, a variável receberá o valor `electronics`.

**2. Recuperar e preparar o texto da pesquisa**

```javascript
const textoPesquisa =
  document.getElementById("pesquisa").value
    .trim()
    .toLowerCase();
```

Essa instrução recupera o conteúdo digitado pelo usuário e realiza duas operações para preparar o texto.

O método `trim()` remove os espaços em branco existentes no início e no final de uma string.

Exemplo:

```javascript
const texto = "  Notebook  ";

console.log(texto.trim());
```

Resultado:

```text
Notebook
```

Já o método `toLowerCase()` converte todos os caracteres alfabéticos de uma string para letras minúsculas.

Exemplo:

```javascript
const texto = "NOTEBOOK";

console.log(texto.toLowerCase());
```

Resultado:

```text
notebook
```

A utilização desses dois métodos permite que a pesquisa seja realizada de maneira mais consistente, evitando problemas causados por espaços desnecessários ou diferenças entre letras maiúsculas e minúsculas.

**3. Verificar se o produto corresponde à categoria selecionada**

```javascript
const correspondeCategoria =
  categoria === "all" ||
  produto.category === categoria;
```

Essa condição verifica se o produto atende ao filtro de categoria.

Observe o operador lógico `||` (OU).

Ele permite que a condição seja verdadeira em duas situações:

- Quando o usuário selecionou a opção `"all"`, indicando que deseja visualizar produtos de todas as categorias.
- Quando a categoria do produto corresponde à categoria selecionada.

Dessa forma, quando todas as categorias estiverem selecionadas, nenhum produto será eliminado por esse critério.

**4. Verificar se o título corresponde ao texto pesquisado**

```javascript
const correspondePesquisa =
  produto.title.toLowerCase().includes(textoPesquisa);
```

Aqui utilizamos dois métodos de manipulação de strings.

O método `toLowerCase()` converte o título do produto para letras minúsculas.

O método `includes()` verifica se uma string contém determinado trecho de texto, retornando:

- `true`: quando o texto procurado é encontrado.
- `false`: quando o texto procurado não é encontrado.

Considere o exemplo:

```javascript
const titulo = "Mens Casual Premium Slim Fit T-Shirts";

console.log(
  titulo.toLowerCase().includes("casual")
);
```

Resultado:

```text
true
```

Isso acontece porque a palavra `casual` está presente no título do produto.

Observe que não é necessário informar o título completo para encontrar um produto. A pesquisa poderá ser realizada utilizando apenas uma palavra ou parte dela.

**5. Combinar os dois critérios de pesquisa**

```javascript
return correspondeCategoria && correspondePesquisa;
```

Aqui utilizamos o operador lógico `&&` (E).

Diferentemente do operador `||`, o operador `&&` exige que as duas condições sejam verdadeiras simultaneamente.

Portanto, um produto somente será apresentado quando:

- Pertencer à categoria selecionada, caso exista uma categoria específica selecionada.
- Apresentar no título o texto informado pelo usuário.

Quando todas as categorias estiverem selecionadas, a primeira condição será verdadeira para todos os produtos, permitindo que a pesquisa textual seja realizada sem restrição de categoria.

**6. Atualizar a listagem**

```javascript
exibirProdutos(produtosFiltrados);
```

Após a filtragem, utilizamos novamente a função `exibirProdutos()`.

Essa função já existe na aplicação e continua sendo responsável por construir os cards dinamicamente.

Observe que não precisamos criar uma segunda função para apresentar os resultados da pesquisa. A mesma função atende à listagem completa, à filtragem por categoria e à combinação entre categoria e pesquisa textual.

### 3.3. Entendendo o método `includes()`

Considere os seguintes exemplos:

```javascript
const titulo = "Mens Casual Premium Slim Fit T-Shirts";

console.log(titulo.includes("Casual"));
console.log(titulo.includes("Premium"));
console.log(titulo.includes("Notebook"));
```

Resultados:

```text
true
true
false
```

O primeiro e o segundo resultados são verdadeiros porque os textos procurados estão presentes no título.

O terceiro resultado é falso porque a palavra `Notebook` não aparece no título.

É importante lembrar que o método `includes()` diferencia letras maiúsculas de minúsculas. Por isso, utilizamos `toLowerCase()` tanto no título quanto no texto digitado pelo usuário.

### 3.4. Entendendo a combinação dos filtros

Considere que o usuário tenha selecionado a categoria `electronics` e digitado `phone` no campo de pesquisa.

A aplicação deverá verificar cada produto utilizando as seguintes condições:

| Produto | Categoria | Contém "phone"? | Resultado |
|---|---|---|---|
| Smartphone | electronics | Sim | Apresentar |
| Notebook | electronics | Não | Não apresentar |
| Phone Case | jewelery | Sim | Não apresentar |
| Monitor | electronics | Não | Não apresentar |

Observe que o produto precisa atender simultaneamente aos dois critérios.

**Ponto de verificação:** a função `filtrarProdutos()` deverá estar atualizada, considerando tanto a categoria selecionada quanto o texto digitado. Ainda precisamos configurar o evento que permitirá executar a função durante a digitação.

## Etapa 4 — Associar o evento de pesquisa ao campo de entrada

Nesta etapa, vamos configurar o campo de pesquisa para atualizar a listagem automaticamente sempre que o usuário modificar seu conteúdo.

### 4.1. Editar `js/index.js`

**Arquivo existente — editar**

Localize o final do arquivo. Atualmente, a aplicação possui o seguinte trecho:

```javascript
const seletorCategoria = document.getElementById("categoria");

seletorCategoria.addEventListener("change", filtrarProdutos);

buscarProdutos();
```

Vamos acrescentar o evento responsável por monitorar o campo de pesquisa.

Antes da chamada de `buscarProdutos()`, acrescente:

```javascript
const campoPesquisa =
  document.getElementById("pesquisa");

campoPesquisa.addEventListener(
  "input",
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

const campoPesquisa =
  document.getElementById("pesquisa");

campoPesquisa.addEventListener(
  "input",
  filtrarProdutos
);

buscarProdutos();
```

### Compreendendo o evento `input`

O método `addEventListener()` permite associar uma função a determinado evento de um elemento HTML.

Neste caso:

- `campoPesquisa`: representa o campo de entrada de texto.
- `"input"`: identifica o evento disparado quando o conteúdo do campo é alterado.
- `filtrarProdutos`: é a função executada quando o evento acontece.

O evento `input` é adequado para essa funcionalidade porque permite atualizar os resultados enquanto o usuário digita, sem a necessidade de clicar em um botão para confirmar a pesquisa.

Observe que estamos utilizando a mesma função `filtrarProdutos()` para dois eventos diferentes:

```javascript
seletorCategoria.addEventListener(
  "change",
  filtrarProdutos
);

campoPesquisa.addEventListener(
  "input",
  filtrarProdutos
);
```

Isso significa que a alteração da categoria ou do texto pesquisado executará a mesma função, que verificará os dois critérios e atualizará a listagem.

**Ponto de verificação:** ao digitar no campo de pesquisa, os produtos deverão ser atualizados automaticamente. A alteração da categoria também deverá continuar funcionando, inclusive quando houver um texto informado no campo de pesquisa.

## Etapa 5 — Estilizar o campo de pesquisa e tratar a ausência de resultados

Nesta etapa, vamos aplicar os estilos necessários ao novo componente e melhorar o comportamento da aplicação quando a pesquisa não encontrar produtos correspondentes.

### 5.1. Editar `css/style.css`

**Arquivo existente — editar**

Acrescente as seguintes regras ao final do arquivo, preservando todos os estilos que já existem:

```css
.pesquisa-produtos {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin: 20px 0;
}

.pesquisa-produtos label {
  font-weight: bold;
}

.pesquisa-produtos input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  background-color: white;
  color: #333;
  font-size: 14px;
}

.pesquisa-produtos input:focus-visible {
  outline: 3px solid #1976d2;
  outline-offset: 2px;
}
```

### Por que adicionar essas regras?

- `display: flex`: organiza os elementos utilizando o modelo Flexbox.
- `flex-direction: column`: posiciona o rótulo acima do campo de pesquisa.
- `gap`: define o espaçamento entre os elementos.
- `margin`: estabelece o espaçamento externo do componente.
- `padding`: adiciona espaçamento interno ao campo.
- `border-radius`: arredonda os cantos do campo de pesquisa.
- `:focus-visible`: destaca o campo quando ele recebe foco pela navegação por teclado.

As regras seguem o padrão visual já utilizado no seletor de categorias, mantendo a identidade visual da loja.

### 5.2. Tratar a ausência de resultados

**Arquivo existente — editar `js/index.js`.**

Atualmente, a função `exibirProdutos(produtos)` é responsável por limpar a listagem anterior e construir os cards dos produtos recebidos.

Sua implementação começa assim:

```javascript
function exibirProdutos(produtos) {
  const containerProdutos = document.getElementById("produtos");

  containerProdutos.replaceChildren();

  for (const produto of produtos) {
    const card = criarCardProduto(produto);
    containerProdutos.appendChild(card);
  }
}
```

Vamos acrescentar uma condição para verificar se o array recebido está vazio.

Logo depois da instrução `containerProdutos.replaceChildren()`, acrescente:

```javascript
if (produtos.length === 0) {
  containerProdutos.textContent =
    "Nenhum produto encontrado.";

  return;
}
```

A função completa deverá ficar assim:

```javascript
function exibirProdutos(produtos) {
  const containerProdutos = document.getElementById("produtos");

  containerProdutos.replaceChildren();

  if (produtos.length === 0) {
    containerProdutos.textContent =
      "Nenhum produto encontrado.";

    return;
  }

  for (const produto of produtos) {
    const card = criarCardProduto(produto);
    containerProdutos.appendChild(card);
  }
}
```

### Compreendendo as decisões

- `produtos.length`: recupera a quantidade de elementos presentes no array.
- `produtos.length === 0`: verifica se o array não possui elementos.
- `textContent`: apresenta uma mensagem na interface.
- `return`: encerra a execução da função, evitando que o restante do código seja executado.

Observe que o tratamento foi implementado dentro de `exibirProdutos()` e não diretamente em `filtrarProdutos()`.

Essa decisão é importante porque a função `exibirProdutos()` é responsável pela apresentação dos resultados, independentemente de eles terem sido obtidos pela listagem completa, pelo filtro de categoria ou pela pesquisa textual.

Assim, a mensagem de ausência de resultados será apresentada corretamente sempre que nenhum produto for encontrado.

**Ponto de verificação:** ao pesquisar um nome que não corresponda a nenhum produto, a página deverá apresentar a mensagem "Nenhum produto encontrado." em vez de deixar a área de listagem vazia.

## Etapa 6 — Testar a aplicação completa

**Ação: nenhum arquivo novo será criado nesta etapa.**

Agora, vamos validar o funcionamento da nova funcionalidade e verificar se ela está integrada corretamente aos recursos já existentes.

### 6.1. Testar a listagem inicial

- Abra a página inicial da Loja FakeStore.
- Verifique se todos os produtos são apresentados inicialmente.
- Confirme se o campo de pesquisa está vazio.
- Verifique se a opção "Todas as categorias" está selecionada.

**Resultado esperado:** todos os produtos deverão aparecer normalmente.

### 6.2. Testar a pesquisa por nome

Realize pesquisas utilizando diferentes termos.

Experimente:

- Digitar o nome completo de um produto.
- Digitar apenas uma palavra presente no título.
- Digitar apenas parte de uma palavra.
- Utilizar letras maiúsculas.
- Utilizar letras minúsculas.

**Resultado esperado:** a listagem deverá apresentar somente os produtos cujos títulos contenham o texto pesquisado, independentemente de diferenças entre letras maiúsculas e minúsculas.

### 6.3. Testar a pesquisa combinada com o filtro de categoria

- Selecione a categoria "Eletrônicos".
- Digite um termo no campo de pesquisa.
- Observe os produtos apresentados.
- Altere a categoria sem apagar o texto pesquisado.
- Verifique como a listagem se comporta.

**Resultado esperado:** somente os produtos que atendam simultaneamente à categoria selecionada e ao texto pesquisado deverão ser apresentados.

### 6.4. Testar a limpeza da pesquisa

- Digite um termo no campo de pesquisa.
- Observe a redução da quantidade de produtos.
- Apague todo o conteúdo do campo.
- Verifique novamente a listagem.

**Resultado esperado:** ao limpar o campo, todos os produtos da categoria selecionada deverão voltar a ser apresentados. Se a opção "Todas as categorias" estiver selecionada, todos os produtos deverão ser exibidos.

### 6.5. Testar a ausência de resultados

Pesquise um termo que não esteja presente no título de nenhum produto, por exemplo:

```text
videogame
```

**Resultado esperado:** a aplicação deverá apresentar a mensagem:

```text
Nenhum produto encontrado.
```

### 6.6. Testar a navegação para os detalhes

- Realize uma pesquisa por nome.
- Selecione um dos produtos encontrados.
- Clique em "Ver detalhes".
- Verifique se a página de detalhes apresenta corretamente as informações do produto.
- Utilize o link para retornar à página inicial.

**Resultado esperado:** a navegação deverá continuar funcionando normalmente, mesmo quando o produto tiver sido localizado por meio da pesquisa textual.

### 6.7. Testar a responsividade

Redimensione a janela do navegador ou utilize as ferramentas de inspeção para simular dispositivos móveis.

**Resultado esperado:** o campo de pesquisa e o seletor de categorias deverão permanecer organizados, sem comprometer a apresentação da página em telas menores.

---

## Resultado final esperado

Ao concluir o roteiro, a Loja FakeStore deverá apresentar as seguintes funcionalidades:

- Listagem de todos os produtos obtidos da FakeStore API.
- Navegação para a página de detalhes de cada produto.
- Apresentação das informações individuais dos produtos.
- Filtragem dos produtos por categoria.
- Pesquisa de produtos pelo nome ou por parte do título.
- Combinação entre pesquisa textual e filtro por categoria.
- Atualização automática da listagem durante a digitação.
- Apresentação de mensagem quando nenhum produto for encontrado.
- Manutenção do layout responsivo.

**Arquivos modificados:**

| Arquivo | Alteração realizada |
|---|---|
| `index.html` | Inclusão do campo de pesquisa. |
| `js/index.js` | Integração da pesquisa com o filtro por categoria e tratamento da ausência de resultados. |
| `css/style.css` | Estilização do campo de pesquisa. |

Os demais arquivos da aplicação deverão permanecer inalterados.

**Conceitos trabalhados nesta prática:**

- Manipulação de strings em JavaScript.
- Método `trim()`.
- Método `toLowerCase()`.
- Método `includes()`.
- Método `filter()`.
- Funções e callbacks.
- Operadores lógicos `&&` e `||`.
- Manipulação do DOM.
- Eventos JavaScript (`input` e `change`).
- Propriedade `length` de arrays.
- Estruturas condicionais.
- Estilização e responsividade com CSS.