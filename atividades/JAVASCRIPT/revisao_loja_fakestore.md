# Lista de exercícios -- Revisão para avaliação

**Disciplina:** Introdução ao Desenvolvimento Web\
**Projeto:** Loja FakeStore\
**Conteúdos:** JavaScript, DOM, arrays, funções, eventos, consumo de
APIs e manipulação de dados.

## Orientações

-   Leia atentamente cada questão.
-   Nas questões objetivas, assinale apenas uma alternativa.
-   Nas questões discursivas, fundamente suas respostas nos conceitos e
    códigos trabalhados nas práticas.

------------------------------------------------------------------------

# PARTE I -- QUESTÕES OBJETIVAS

## Questão 01 -- Consumo de API e programação assíncrona

Na implementação da função `buscarProdutos()`, utilizamos:

``` javascript
async function buscarProdutos() {
  try {
    const resposta = await fetch(URL_API);

    if (!resposta.ok) {
      throw new Error(`Erro HTTP: ${resposta.status}`);
    }

    listaProdutos = await resposta.json();
    exibirProdutos(listaProdutos);
  } catch (error) {
    console.error("Erro ao buscar produtos:", error);
  }
}
```

Considerando o funcionamento desse código, assinale a alternativa
CORRETA.

a)  O método `fetch()` retorna diretamente os dados da API, enquanto
    `json()` verifica se a requisição foi concluída com sucesso.

b)  A palavra-chave `await` interrompe a execução de toda a aplicação
    até que a resposta HTTP seja recebida pelo navegador.

c)  A propriedade `resposta.ok` verifica se a resposta HTTP indica
    sucesso, e `json()` permite converter o corpo da resposta em dados
    JavaScript.

d)  O bloco `catch` é executado exclusivamente quando a API retorna um
    código HTTP diferente de 200.

e)  A declaração `async` transforma automaticamente o resultado de
    `fetch()` em um array de objetos JavaScript.

## Questão 02 -- Manipulação do DOM e criação dinâmica de elementos

Na implementação da função `criarCardProduto(produto)`, os elementos
HTML são criados dinamicamente:

``` javascript
const titulo = document.createElement("h3");
titulo.classList.add("titulo-produto");
titulo.textContent = produto.title;
card.append(imagem, titulo, preco);
```

Assinale a alternativa que descreve CORRETAMENTE o funcionamento dessas
instruções.

a)  `createElement()` cria um elemento HTML, enquanto `append()`
    adiciona os elementos ao documento.

b)  `classList.add()` define o conteúdo textual do elemento, e
    `textContent` adiciona sua classe CSS.

c)  `append()` substitui o conteúdo de `card`, removendo os elementos
    que já estavam inseridos.

d)  `createElement()` recupera elementos existentes, enquanto
    `classList.add()` cria novos elementos no DOM.

e)  `textContent` permite inserir código HTML e executar eventos
    diretamente no elemento criado.

## Questão 03 -- Arrays e método filter()

A Loja FakeStore utiliza `listaProdutos` para armazenar os produtos
recebidos da API. Para implementar o filtro por categoria, utilizamos:

``` javascript
const produtosFiltrados = listaProdutos.filter(
  function (produto) {
    return produto.category === categoria;
  }
);
```

Considerando o comportamento do método `filter()`, assinale a
alternativa CORRETA.

a)  O método modifica o array original, eliminando os produtos que não
    atendem à condição estabelecida.

b)  O método retorna um novo array contendo os elementos que satisfazem
    a condição informada.

c)  O método interrompe a execução ao encontrar o primeiro elemento
    correspondente à categoria.

d)  O método ordena os produtos de acordo com o valor armazenado na
    propriedade `category`.

e)  O método percorre o array e altera automaticamente a categoria dos
    produtos que não correspondem ao filtro.

## Questão 04 -- Eventos e callbacks em JavaScript

Na implementação da pesquisa e do filtro por categoria, utilizamos:

``` javascript
seletorCategoria.addEventListener("change", filtrarProdutos);
campoPesquisa.addEventListener("input", filtrarProdutos);
```

Sobre o funcionamento desses eventos, assinale a alternativa CORRETA.

a)  O evento `change` ocorre a cada caractere digitado, enquanto `input`
    depende da confirmação do formulário.

b)  O método `addEventListener()` executa a função imediatamente e
    registra seu resultado para futuras chamadas.

c)  O evento `input` reage às alterações no campo de pesquisa, enquanto
    `change` detecta mudanças no valor selecionado.

d)  A função `filtrarProdutos()` deve ser executada antes do registro
    dos eventos para que eles funcionem corretamente.

e)  Os eventos `input` e `change` são equivalentes e apresentam o mesmo
    comportamento em qualquer elemento HTML.

## Questão 05 -- Manipulação de strings e operadores lógicos

Na implementação da pesquisa de produtos, utilizamos:

``` javascript
const textoPesquisa = document
  .getElementById("pesquisa")
  .value.trim()
  .toLowerCase();

const correspondeCategoria =
  categoria === "all" ||
  produto.category === categoria;

const correspondePesquisa =
  produto.title.toLowerCase().includes(textoPesquisa);

return correspondeCategoria && correspondePesquisa;
```

Considerando o funcionamento desse código, assinale a alternativa
CORRETA.

a)  `trim()` converte o texto para minúsculas, enquanto `toLowerCase()`
    elimina os espaços excedentes.

b)  `includes()` verifica se o título corresponde exatamente ao conteúdo
    digitado pelo usuário.

c)  O operador `&&` permite que o produto seja exibido quando apenas um
    dos critérios for atendido.

d)  A condição `categoria === "all"` permite ignorar o filtro de
    categoria, mas mantém a exigência de correspondência com a pesquisa.

e)  O operador `||` exige que as duas condições sejam verdadeiras para
    que o produto seja considerado válido.

------------------------------------------------------------------------

# PARTE II -- QUESTÕES DISCURSIVAS

## Questão 06 -- Consumo de APIs e tratamento de erros

Na Loja FakeStore, a função `buscarProdutos()` realiza uma requisição
HTTP para obter todos os produtos disponíveis na FakeStore API.

Considerando a implementação estudada, responda:

a)  Qual é a finalidade do método `fetch()`?

b)  Por que utilizamos `await` antes de `fetch()` e de
    `resposta.json()`?

c)  Qual é a finalidade da propriedade `resposta.ok`?

d)  Explique a importância do bloco `try/catch` no tratamento de
    possíveis falhas durante o consumo da API.

## Questão 07 -- Parâmetros de URL e página de detalhes

Na prática de 21/10, foi implementada a funcionalidade de visualização
dos detalhes de um produto. Cada card apresenta um link semelhante a:

``` javascript
botaoDetalhes.href = `detalhes.html?id=${produto.id}`;
```

Na página de detalhes, o JavaScript recupera o identificador:

``` javascript
const parametros =
  new URLSearchParams(window.location.search);

const id = parametros.get("id");
```

Responda:

a)  Qual é a finalidade de adicionar o ID do produto à URL?

b)  Explique o papel de `window.location.search`, `URLSearchParams()` e
    `get("id")`.

c)  Como esse ID é utilizado para realizar a requisição de um produto
    específico à API?

d)  Por que essa abordagem evita a necessidade de criar uma página HTML
    diferente para cada produto?

## Questão 08 -- Filtragem de produtos e manipulação de arrays

Na implementação do filtro por categoria, utilizamos `listaProdutos`
para armazenar todos os produtos recebidos da API.

Observe:

``` javascript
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

Responda:

a)  Qual é a finalidade da variável `listaProdutos`?

b)  Explique o funcionamento do operador ternário utilizado no código.

c)  O que acontece quando o usuário seleciona a opção `electronics`?

d)  Por que a aplicação utiliza novamente a função `exibirProdutos()` em
    vez de criar outra função para construir os cards dos produtos
    filtrados?

## Questão 09 -- Pesquisa textual e combinação de filtros

Na prática de 03/12, a funcionalidade de pesquisa foi integrada ao
filtro por categoria. Considere:

``` javascript
const textoPesquisa = document
  .getElementById("pesquisa")
  .value.trim()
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
```

Considere a seguinte situação: - Categoria selecionada: `electronics`. -
Texto digitado: `phone`.

Responda:

a)  Explique como a aplicação verifica se um produto atende ao critério
    de categoria.

b)  Explique como o método `includes()` é utilizado para verificar se o
    título contém o texto pesquisado.

c)  Por que utilizamos o operador lógico `&&` no retorno da função?

d)  O que aconteceria se substituíssemos `&&` por `||`? Explique como
    isso alteraria o resultado da pesquisa.

## Questão 10 -- Análise e implementação de código

Durante a implementação da pesquisa, foi necessário modificar
`exibirProdutos()` para apresentar uma mensagem quando nenhum produto
correspondesse aos critérios informados.

Observe:

``` javascript
function exibirProdutos(produtos) {
  const containerProdutos =
    document.getElementById("produtos");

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

Responda:

a)  Qual é a finalidade de `replaceChildren()` nessa função?

b)  O que a propriedade `length` permite verificar?

c)  Por que utilizamos `return` após apresentar a mensagem de ausência
    de resultados?

d)  Explique como o laço `for...of` contribui para a construção dinâmica
    da listagem de produtos.

e)  Suponha que você precise modificar essa função para apresentar a
    quantidade de produtos encontrados antes dos cards. Descreva qual
    alteração faria no código, apresentando o trecho necessário.

------------------------------------------------------------------------

## Referências

-   [Roteiros das práticas de JavaScript -- Repositório da
    disciplina](https://github.com/lucas-lfm/idw-base-2026/tree/main/atividades/JAVASCRIPT)
-   [Prática 21/10 -- Página de detalhes de um
    produto](https://github.com/lucas-lfm/idw-base-2026/blob/main/atividades/JAVASCRIPT/roteiro-pratica-21-10.md)
-   [Prática 02/12 -- Filtros por
    categoria](https://github.com/lucas-lfm/idw-base-2026/blob/main/atividades/JAVASCRIPT/roteiro-pratica-02-12.md)
-   [Prática 03/12 -- Pesquisa de
    produtos](https://github.com/lucas-lfm/idw-base-2026/blob/main/atividades/JAVASCRIPT/roteiro-pratica-03-12.md)
-   [Projeto Loja FakeStore -- Implementação
    atual](https://github.com/lucas-lfm/idw-base-2026/tree/feat/busca/Exemplos/javascript/consumo_apis/ex-10-21)
