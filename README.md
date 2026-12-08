# Escrevendo as classes de um jogo

Projeto em JavaScript que representa heróis de uma aventura utilizando classes e objetos. Cada herói possui nome, idade e tipo, e realiza um ataque de acordo com sua especialidade.

## Como executar

Com o Node.js instalado, execute na pasta do projeto:

```bash
node index.js
```

Não é necessário instalar dependências.

## Classe Heroi

O construtor recebe três parâmetros:

| Propriedade | Descrição | Exemplo |
| --- | --- | --- |
| nome | Nome do herói | Arthur |
| idade | Idade do herói | 30 |
| tipo | Especialidade do herói | guerreiro |

O método `atacar()` identifica o tipo e imprime a mensagem `o {tipo} atacou usando {ataque}`.

| Tipo | Ataque |
| --- | --- |
| mago | magia |
| guerreiro | espada |
| monge | artes marciais |
| ninja | shuriken |

Os tipos devem ser informados em letras minúsculas. Um tipo diferente dos quatro previstos gera um erro com uma mensagem explicativa.

## Saída esperada

O programa cria quatro objetos e percorre a lista de heróis com um laço de repetição:

```text
o mago atacou usando magia
o guerreiro atacou usando espada
o monge atacou usando artes marciais
o ninja atacou usando shuriken
```

## Criando outro herói

```javascript
const { Heroi } = require("./index.js");

const heroi = new Heroi("Helena", 28, "guerreiro");
heroi.atacar();
// o guerreiro atacou usando espada
```

Para alterar os personagens da demonstração, edite a lista `herois` em `index.js`.

## Conceitos utilizados

- Variáveis: armazenam os heróis e o ataque escolhido.
- Operadores: concatenam os textos da mensagem.
- Laços de repetição: `for...of` percorre a lista de heróis.
- Estruturas de decisão: `switch` seleciona o ataque conforme o tipo.
- Funções: o construtor inicializa as propriedades e o método `atacar()` executa o comportamento.
- Classes e objetos: a classe `Heroi` serve de modelo para criar os personagens com `new`.
