# comanda

Sistema de comanda para bar pequeno, de código aberto. O nome na tela, **Puxa Mesa**, é provisório.

![A primeira tela no computador: uma mesa vazia e o convite para abrir a primeira conta](telas/pc-comeco.jpg)

Teste em [digitalrobertlima.github.io/comanda](https://digitalrobertlima.github.io/comanda/). As imagens usam nomes e preços inventados.

## Começa junto com a pessoa

O bar abre vazio. Cada tela pede uma coisa só, e a mesa do desenho vai mudando: alguém senta, o pedido chega.

| Começar | Quem chegou | O que pediu | Quanto custa |
| --- | --- | --- | --- |
| ![Convite para abrir a primeira conta](telas/comeco.jpg) | ![Pergunta quem chegou](telas/quem-chegou.jpg) | ![Pergunta o que a pessoa pediu, com sugestões](telas/o-que-pediu.jpg) | ![Pergunta o preço](telas/quanto-custa.jpg) |

| Mais alguma coisa | A conta | Como pagou | Contas abertas |
| --- | --- | --- | --- |
| ![O item anotado vira botão](telas/mais-alguma-coisa.jpg) | ![Conta com total, Pôr mais e Pagou](telas/conta.jpg) | ![Dinheiro, Pix ou cartão](telas/como-pagou.jpg) | ![Lista de quem ainda deve](telas/contas-abertas.jpg) |

O cardápio se monta sozinho: o que foi anotado uma vez vira botão, e o preço não é pedido de novo. Nome e preço podem ser mudados em **Mais opções**.

### Por que assim

- **Aprender fazendo, sem aula na entrada.** O Nielsen Norman Group diz que tutoriais iniciais são esquecidos e não melhoram o desempenho, e recomenda [ajuda na hora do uso](https://www.nngroup.com/articles/onboarding-tutorials/). Cada explicação aparece uma vez, na tela em que serve, e pode ser vista de novo.
- **Uma coisa por tela.** O governo britânico adotou [uma coisa por página](https://designnotes.blog.gov.uk/2015/07/03/one-thing-per-page/) por ser mais fácil para quem tem pouca confiança e melhor no celular.
- **Tempo para ler e chance de voltar atrás.** Guias de [design para pessoas mais velhas](https://smashingmagazine.com/2024/02/guide-designing-older-adults) pedem alvos grandes, erros gentis e mensagens que não somem sozinhas. Aqui, o "Desfazer" fica na tela até o próximo toque.

São recomendações de especialistas. Ainda falta ver uma pessoa de verdade usando.

## O exemplo com mesas

Em "Ver um exemplo cheio" há um bar inventado, já funcionando, com ideias para bares maiores.

### Salão

As mesas vistas de cima, com quanto cada uma deve.

![Salão no computador, com a comanda da mesa 4](telas/salao.jpg)

No tablet:

<img src="telas/salao-tablet.jpg" width="480" alt="Salão no tablet, com balcão e oito mesas">

### Dividir a conta

Cada um paga o que pediu, ou partes iguais. Os 10% são opcionais. Quem chega depois não paga o que veio antes.

![Conta da mesa 5 dividida por pessoa](telas/dividir-conta.jpg)

### Preparo

O que está esperando no bar e na cozinha, e há quanto tempo.

![Pedidos separados entre bar e cozinha](telas/preparo.jpg)

### Cliente

Mostra como seria pedir pelo celular. O pedido só vale depois que o garçom confirma.

![Demonstração do celular do cliente](telas/cliente.jpg)

## O que ainda não faz

É um protótipo e ainda não foi usado em um bar de verdade.

- Funciona em um aparelho só. As contas ficam guardadas de um dia para o outro no navegador, sem cópia de segurança: se os dados do navegador forem limpos, elas somem.
- Mesas, preparo e divisão da conta só existem no exemplo.
- Não cobra: só registra que alguém pagou.
- Não emite nota fiscal.

**Não use com contas de verdade por enquanto.**

## Como abrir

Baixe e abra o `index.html`. Não precisa instalar nada.

## Regra para quem colaborar

Nunca coloque aqui dados reais de um bar ou de clientes.

## Licença

[AGPL-3.0](LICENSE). Pode usar, mudar e cobrar pelo serviço. Quem oferecer uma versão modificada pela internet precisa abrir o código dela também.
