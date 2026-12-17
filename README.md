# Read Me

## Sobre o projeto

Esta página é uma lista de tarefas chamada **My Space**, feita com HTML, CSS e JavaScript.

## Interface

- Um cabeçalho no topo mostra o título e os controles para adicionar tarefas.
- Três seções organizadas em colunas mostram as estatísticas, as tarefas pendentes e as finalizadas.
- A seção **marks** mostra barras percentuais de progresso para hoje e este mês, de 0 a 100, além do botão de reset e da data do último reset.
- Em telas estreitas, as seções ficam empilhadas e os controles se ajustam à largura do celular.
- No celular, a seção **marks** usa título, espaçamentos e barras menores para ocupar menos espaço.
- A página usa fundo preto, detalhes verdes, bordas arredondadas e a imagem `assets/background-floral-neon.webp` centralizada como fundo.
- Uma camada escura translúcida mantém o conteúdo legível sobre a imagem.

## Como o código funciona

Todo o projeto está no `index.html`, dividido em estrutura HTML, estilos CSS e comportamento JavaScript.

### HTML

- `<header>` contém o título e o campo para escrever uma tarefa.
- `<main>` envolve o conteúdo principal; `.columns` organiza as três `<section>` lado a lado.
- `.todo-list` contém as tarefas pendentes; `#completed-list` recebe as finalizadas.
- A seção `#sidea` contém os percentuais, as barras de progresso diária e mensal, o botão de reset e o marcador do último reset.
- A imagem de fundo é um arquivo separado na pasta `assets`.

### CSS

- A regra `*` remove margens e espaçamentos padrão, centraliza o texto e define o fundo e a fonte.
- `body::before` centraliza e amplia a imagem para preencher a tela, combinando-a com um shade translúcido sem escurecer o conteúdo.
- `main`, `.columns` e `section` definem a moldura e o layout em colunas. As regras para `h1`, `button`, `input` e `li` estilizam títulos, controles e tarefas.
- A media query em `900px` reorganiza as colunas, o cabeçalho e o fundo para telas menores.

### JavaScript

- `getElementById` busca o campo de texto e a lista de finalizadas; `querySelector` seleciona a primeira lista de tarefas.
- `add()` remove espaços extras do começo e do fim; se o campo estiver vazio, não adiciona nada.
- Para uma tarefa válida, `add()` cria um `<li>` com uma estrela e o adiciona à primeira lista de tarefas.
- Um listener em cada `.todo-list` move o item clicado para `#completed-list`.
- Um clique em um item de `#completed-list` o remove da página.
- As tarefas e as datas de criação/conclusão são salvas em `localStorage`, permitindo restaurá-las ao reabrir a página.
- `updateStats()` calcula a proporção de tarefas concluídas sobre adicionadas no dia e no mês, atualizando os percentuais e o preenchimento verde das barras.
- Apagar uma tarefa finalizada remove apenas o item da lista; o evento de conclusão continua no histórico. `resetStats()` limpa esse histórico, mantém as tarefas e atualiza o marcador do último reset.
- Após adicionar, a função limpa o campo e devolve o foco para ele.
- O evento `keypress` chama `add()` quando a tecla pressionada é Enter. O botão também chama essa função pelo atributo `onclick`.

## Como usar

1. Digite uma tarefa no campo do cabeçalho.
2. Clique em **adicionar** ou pressione **Enter**.
3. Clique em uma tarefa para movê-la para **finalizadas**.
4. Clique em uma tarefa finalizada para apagá-la da lista; a contagem continua.
5. Use **Resetar contagens** na seção **marks** para começar as estatísticas novamente sem remover as tarefas.

O campo vazio ou preenchido apenas com espaços não adiciona uma tarefa. Depois de adicionar, o campo é limpo e recebe o foco novamente.

## Observação

As contagens são salvas no navegador e consideram o dia e o mês locais. Apagar tarefas finalizadas não diminui as contagens; apenas o botão de reset limpa o histórico. As tarefas permanecem nas listas e a página mostra a data e hora do último reset.

## Executar

Abra o arquivo `index.html` em um navegador.