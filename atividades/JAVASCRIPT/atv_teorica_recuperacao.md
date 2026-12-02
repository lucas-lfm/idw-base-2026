<table style="width: 100%; margin: 0 auto;">
    <tr>
        <td rowspan="2"><img src="./../logo_taua_simples.png" style="width: 100px;"></td>
        <td colspan="2" align="center"><b>INSTITUTO FEDERAL DO CEARÁ - CAMPUS TAUÁ<br>
                        REDES DE COMPUTADORES</b>
        </td>
    </tr>
    <tr>
        <td><b>Professor:</b> Me. Lucas Mendes</td>
        <td><b>Disciplina:</b> Introdução ao Desenvolvimento Web<br>
            <b>Turma:</b> Redes 3
        </td>
    </tr>
    <tr>
        <td colspan="3" align="center"><strong>Atividade de Recuperação de Nota</strong></td>
    </tr>
    <tr>
        <td colspan="3"><strong>Aluno(a):</strong> ____________________________________________ &nbsp;&nbsp;&nbsp;&nbsp; <strong>Matrícula:</strong> ________________________</td>
    </tr>
</table>

## Orientações

- Esta atividade é baseada no projeto prático sendo desenvolvido em nossas aulas, através de roteiros e atividades práticas relativas ao projeto Web Store. Vocês podem e devem consultar as práticas realizadas em sala de aula, bem como os materiais disponibilizados, para fundamentar suas respostas.
- Leia atentamente cada questão antes de responder.
- Nas questões de Certo ou Errado, marque a alternativa correspondente e justifique sua resposta. As questões sem justificativa não serão consideradas completas.
- Nas questões discursivas, apresente respostas claras, utilizando os conceitos e termos técnicos estudados nas aulas práticas.
- Quando necessário, utilize exemplos para fundamentar suas respostas.

---

## PARTE I – QUESTÕES DE CERTO OU ERRADO

**Questões 1 a 4 –** Analise cada afirmação, marque C (Certo) ou E (Errado) e justifique sua resposta.

**1.** Na implementação da página de detalhes, foi utilizado o parâmetro `id` na URL para identificar qual produto deveria ser consultado na FakeStore API. Para recuperar esse valor, foi utilizado o objeto `URLSearchParams`, associado à propriedade `window.location.search`.

(   ) Certo     (   ) Errado

**2.** Ao implementar o filtro por categoria, utilizamos o método `filter()` para selecionar os produtos desejados. Esse método modifica diretamente o array original, removendo permanentemente os produtos que não correspondem à categoria selecionada.

(   ) Certo     (   ) Errado

**3.** Na implementação da página de detalhes, a utilização de `async/await` permite trabalhar com operações assíncronas de maneira mais organizada. Entretanto, o uso de `await` elimina a necessidade de utilizar `try/catch`, pois qualquer erro na requisição HTTP será tratado automaticamente.

(   ) Certo     (   ) Errado

**4.** Na implementação do filtro por categoria, utilizamos o método `addEventListener("change", filtrarProdutos)` para executar a função `filtrarProdutos()` quando o usuário altera a opção selecionada no elemento `<select>`. Dessa forma, não é necessário criar um botão específico para aplicar o filtro.

(   ) Certo     (   ) Errado

---

## PARTE II – QUESTÕES DISCURSIVAS

**Questões 5 a 10 –** Responda utilizando seus conhecimentos sobre a implementação da Loja FakeStore.

**5.** Na implementação da página de detalhes, cada produto passou a apresentar um link "Ver detalhes", cujo endereço é construído utilizando o ID do produto.

Observe o seguinte trecho:

```javascript
const botaoDetalhes = document.createElement("a");

botaoDetalhes.href = `./pages/detalhes.html?id=${produto.id}`;

botaoDetalhes.textContent = "Ver detalhes";
```

Explique:

a) Qual é a finalidade de utilizar o ID do produto no endereço da página?

b) Como esse valor é recuperado na página de detalhes?

c) Por que essa abordagem permite utilizar uma única página HTML para apresentar os detalhes de diferentes produtos?

**6.** Na página de detalhes, a aplicação realiza uma requisição HTTP para consultar um produto específico, utilizando seu ID.

Explique o funcionamento do seguinte trecho de código, descrevendo a finalidade de cada uma das instruções:

```javascript
const resposta = await fetch(`${URL_API}/${id}`);

if (!resposta.ok) {
  throw new Error(`Erro HTTP: ${resposta.status}`);
}

const produto = await resposta.json();

exibirDetalhesProduto(produto);
```

Em sua resposta, explique também a diferença entre realizar uma requisição com `fetch()` e converter o conteúdo da resposta utilizando `json()`.

**7.** Na implementação do filtro por categoria, foi criada uma variável chamada `listaProdutos`, responsável por armazenar os produtos retornados pela API.

Explique por que foi necessário armazenar os produtos nessa variável, em vez de realizar uma nova requisição à API sempre que o usuário selecionasse uma categoria.

Em seguida, explique qual é a vantagem de utilizar essa estratégia para o funcionamento da aplicação.

**8.** Observe o seguinte trecho de código, utilizado na implementação do filtro por categoria:

```javascript
const produtosFiltrados =
  categoria === "all"
    ? listaProdutos
    : listaProdutos.filter(function (produto) {
        return produto.category === categoria;
      });

exibirProdutos(produtosFiltrados);
```

Responda:

a) Qual é a finalidade da condição `categoria === "all"`?

b) O que acontece quando a categoria selecionada não é `"all"`?

c) Qual é a função da expressão `produto.category === categoria` dentro do método `filter()`?

d) Por que o resultado da filtragem é encaminhado para a função `exibirProdutos()`?

**9.** Considere que um usuário selecionou a categoria `electronics` no filtro da Loja FakeStore.

O seguinte array simplificado representa alguns dos produtos armazenados na variável `listaProdutos`:

```javascript
const listaProdutos = [
  { id: 1, title: "Notebook", category: "electronics" },
  { id: 2, title: "Anel", category: "jewelery" },
  { id: 3, title: "Smartphone", category: "electronics" },
  { id: 4, title: "Camisa", category: "men's clothing" },
  { id: 5, title: "Relógio", category: "jewelery" }
];
```

Responda:

a) Quantos produtos deverão aparecer na listagem após a aplicação do filtro?

b) Quais são os produtos que deverão ser apresentados?

c) Escreva o trecho de código JavaScript utilizando o método `filter()` para obter somente os produtos da categoria `electronics`.

d) Se o usuário selecionar novamente a opção `"all"`, o que deverá acontecer com a listagem?

**10.** A Loja FakeStore utiliza a função `exibirProdutos()` para construir dinamicamente os cards dos produtos, tanto na listagem completa quanto na listagem filtrada.

Explique por que reutilizar essa função é uma boa decisão durante o desenvolvimento da aplicação.

Em sua resposta, considere:

a) A responsabilidade da função `exibirProdutos()`.

b) A relação entre a filtragem dos produtos e a construção dos cards.

c) Os problemas que poderiam surgir caso fosse criada uma segunda função para construir os cards dos produtos filtrados, repetindo o código da função existente.