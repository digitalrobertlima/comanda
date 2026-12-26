# comanda

Sistema de comanda para bar pequeno, de código aberto. O nome na tela, **Puxa Mesa**, é provisório.

![O bar visto de cima no computador: o balcão com duas contas e oito mesas, três delas ocupadas](telas/pc-mesas.jpg)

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

![A primeira tela no computador: uma mesa vazia e o convite para abrir a primeira conta](telas/pc-comeco.jpg)

## Cresce até as mesinhas

Na terceira conta, o Puxa Mesa oferece a visão de cima. Ele pergunta só quantas mesas o bar tem. Depois, basta tocar em uma mesa branca quando alguém sentar. Quem fica em pé aparece no balcão, e dá para voltar à lista quando quiser.

| O convite | Uma pergunta | O bar de cima |
| --- | --- | --- |
| ![Aviso de que o bar está enchendo, com o botão Ver as mesas](telas/convite-mesas.jpg) | ![Pergunta quantas mesas o bar tem](telas/quantas-mesas.jpg) | ![Balcão e mesas no celular](telas/mesas.jpg) |

No tablet:

<img src="telas/tablet-mesas.jpg" width="480" alt="Balcão e oito mesas no tablet">

## Dividir, dar o troco e fechar o dia

- **Dividir:** quando chega mais alguém na conta, dá para marcar quem paga cada pedido. Depois, cada um paga o seu, tudo junto ou em partes iguais.
- **Troco:** para dinheiro, basta dizer quanto a pessoa deu.
- **Resumo do dia:** quanto entrou, em que forma de pagamento, e o que mais saiu. Ninguém precisa cadastrar estoque: a contagem vem do que foi anotado.

| Quem vai pagar | Troco | Resumo do dia |
| --- | --- | --- |
| ![Tudo junto ou cada pessoa com o seu valor](telas/quem-paga.jpg) | ![Troco de R$ 27,91 para uma nota de R$ 50](telas/troco.jpg) | ![Total do dia, formas de pagamento e itens mais vendidos](telas/resumo.jpg) |

![Conta de três pessoas no computador](telas/pc-conta.jpg)

## Levar o resumo para uma IA

No fim do Resumo do dia, **Perguntar a uma IA** monta um texto curto para colar no ChatGPT, no Gemini, no Claude ou em outra. Serve para qualquer IA, mesmo sem conector.

| O botão | O resumo | Copiado | O texto inteiro |
| --- | --- | --- | --- |
| ![Botão Perguntar a uma IA no fim do Resumo do dia](telas/resumo-fim.jpg) | ![Escolha entre sem os nomes e com os nomes, e o botão Copiar o resumo](telas/resumo-ia.jpg) | ![Aviso de que o texto foi copiado](telas/resumo-ia-copiado.jpg) | ![O texto com o que entrou, as contas abertas e o que mais saiu](telas/resumo-ia-texto.jpg) |

- **Tem limite:** 1.500 letras, por mais que o bar cresça. Vão os totais e o que mais importa; o resto entra somado, como "Outras 12 contas: R$ 340,00".
- **Os nomes ficam de fora**, a não ser que a pessoa escolha "Com os nomes". No lugar vai "Cliente 1".
- **Nada sai sozinho.** A tela mostra exatamente o que vai, e só vai quando a pessoa cola. A partir daí, a empresa da IA recebe o texto.

No computador e no tablet:

![O resumo para a IA no computador](telas/pc-resumo-ia.jpg)

<img src="telas/tablet-resumo-ia.jpg" width="480" alt="O resumo para a IA no tablet">

### O arquivo completo

Para quem quer mais dados, **Baixar tudo em .txt** gera um arquivo com cada dia, os itens mais vendidos, as contas abertas e o cardápio. Ele se explica sozinho, com títulos e datas, para servir de fonte no NotebookLM ou de anexo em outra IA.

- **Também tem limite:** 100 mil letras. Se passar, os dias mais antigos saem da lista, mas continuam somados no resumo.
- Segue a mesma escolha de nomes da tela: sem os nomes, a não ser que a pessoa mude.

| Celular | Tablet | Computador |
| --- | --- | --- |
| <img src="telas/arquivo-ia.jpg" width="200" alt="Botão Baixar tudo em .txt no celular"> | <img src="telas/tablet-arquivo-ia.jpg" width="280" alt="O mesmo botão no tablet"> | <img src="telas/pc-arquivo-ia.jpg" width="420" alt="O mesmo botão no computador"> |

## Por que assim

- **Aprender fazendo, sem aula na entrada.** O Nielsen Norman Group diz que tutoriais iniciais são esquecidos e não melhoram o desempenho, e recomenda [ajuda na hora do uso](https://www.nngroup.com/articles/onboarding-tutorials/). Cada explicação aparece uma vez, na tela em que serve, e pode ser vista de novo.
- **Uma coisa por tela.** O governo britânico adotou [uma coisa por página](https://designnotes.blog.gov.uk/2015/07/03/one-thing-per-page/) por ser mais fácil para quem tem pouca confiança e melhor no celular.
- **Tempo para ler e chance de voltar atrás.** Guias de [design para pessoas mais velhas](https://smashingmagazine.com/2024/02/guide-designing-older-adults) pedem alvos grandes, erros gentis e mensagens que não somem sozinhas. Aqui, o "Desfazer" fica na tela até o próximo toque.

São recomendações de especialistas. Ainda falta ver uma pessoa de verdade usando.

## O exemplo de bar cheio

Em "Ver um exemplo cheio" há um bar inventado, já funcionando, com ideias para bares maiores, que têm garçom e cozinha.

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

- Funciona em um aparelho só. As contas ficam no navegador e somem se os dados dele forem limpos. Em **Mais opções** dá para guardar uma cópia em arquivo e abrir depois. A cópia não é trancada: quem tiver o arquivo lê os nomes e os valores.
- Garçom, preparo e pedido pelo celular do cliente só existem no exemplo.
- Conta o que saiu, mas não controla o que sobrou no estoque.
- Não cobra: só registra que alguém pagou.
- Não emite nota fiscal.

**Não use com contas de verdade por enquanto.**

## Como abrir

Abra [o site](https://digitalrobertlima.github.io/comanda/). Depois da primeira visita, ele abre também sem internet, e dá para colocar na tela inicial do celular. Ou baixe e abra o `index.html`: não precisa instalar nada.

## Regra para quem colaborar

Nunca coloque aqui dados reais de um bar ou de clientes.

## Licença

[AGPL-3.0](LICENSE). Pode usar, mudar e cobrar pelo serviço. Quem oferecer uma versão modificada pela internet precisa abrir o código dela também.
