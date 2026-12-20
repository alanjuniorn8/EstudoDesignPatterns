# Estudo de Design Patterns

Estudo de padrões de projeto em Java, feito em 2022 durante o curso de Design Patterns da [Alura](https://www.alura.com.br/). O domínio é uma loja: orçamentos, impostos, descontos e pedidos.

Cada padrão foi implementado em um commit separado, então dá para acompanhar a evolução pelo histórico.

## Padrões

| Padrão | Onde está | O que resolve aqui |
|---|---|---|
| Strategy | [`imposto`](src/br/com/alura/loja/imposto) | Cálculo de ICMS e ISS sem `if` por tipo de imposto |
| Chain of Responsibility | [`desconto`](src/br/com/alura/loja/desconto) | Descontos aplicados em cadeia, cada um decidindo se se aplica |
| Template Method | [`desconto`](src/br/com/alura/loja/desconto) | Estrutura comum dos descontos, com os passos variáveis nas subclasses |
| State | [`orcamento/situacao`](src/br/com/alura/loja/orcamento/situacao) | Transições do orçamento: em análise, aprovado, reprovado e finalizado |
| Command | [`pedido`](src/br/com/alura/loja/pedido) | Geração de pedido separada em comando e handler |
| Observer | [`pedido/acao`](src/br/com/alura/loja/pedido/acao) | Ações após gerar o pedido, como enviar e-mail e salvar no banco |
| Adapter | [`http`](src/br/com/alura/loja/http) | Cliente HTTP isolado atrás de uma interface própria |
| Decorator | [`imposto`](src/br/com/alura/loja/imposto) | Combinação de impostos, um envolvendo o outro |

## Como rodar

Os arquivos `Testes*.java` e `TesteAdapter.java` em [`src/br/com/alura/loja`](src/br/com/alura/loja) têm métodos `main` que demonstram cada padrão. Abra a pasta em uma IDE Java e execute o que quiser ver.
