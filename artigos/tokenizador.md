# Tokenizador Nióbio · Nióbio tokenizer

[Português](#pt) · [English](#en) · [Español](#es)

<a id="pt"></a>

## Nosso primeiro tokenizador gasta 22% menos pedaços em português

*O que é um token, por que ele pesa no custo e na velocidade de uma IA, e como o nosso se saiu contra Llama, Qwen e Tucano.*

Leia no site: https://niobio.si/artigos/tokenizador.html

Antes de ler qualquer coisa, um modelo de linguagem corta o texto em pedaços, chamados tokens. Ele nunca vê letras nem palavras, só esses pedaços.

Um token pode ser uma palavra inteira, um pedaço de palavra, um número ou um sinal. Quem corta é o tokenizador, que tem uma lista fixa de pedaços montada a partir dos textos que ele viu. Palavras que aparecem muito nesses textos viram um pedaço só. As que aparecem pouco são montadas com vários.

O problema é que a maioria dos tokenizadores foi feita principalmente com textos em inglês. Um [estudo de 2023](https://arxiv.org/abs/2305.15425) mostrou que o mesmo texto, traduzido, pode gastar muito mais pedaços em outras línguas, até mesmo em tokenizadores feitos para vários idiomas.

### Como a mesma palavra é cortada

Veja como o tokenizador do Llama 3.2, da Meta, e o nosso cortam algumas palavras das áreas em que vamos atuar. Cada ponto separa um pedaço.

| Palavra | Llama 3.2 | Nióbio |
|---|---|---|
| faturamento | f · atur · amento | faturamento |
| prontuário | pr · ont · u · ário | pron · tuário |
| rescisão | resc · is · ão | rescisão |
| depreciação | de · prec · iação | depre · ciação |
| facturación | fact · ur · ación | factura · ción |
| historia clínica | historia · cl · ín · ica | historia · clínica |
| billing | billing | bill · ing |
| vulnerability | vulnerability | vulnerability |

O Llama corta “prontuário” em quatro pedaços que não querem dizer nada sozinhos. O nosso usa dois. Em inglês acontece o contrário em algumas palavras, como “billing”. Essa é a troca que escolhemos, com o inglês perdendo um pouco para o português e o espanhol ganharem bastante.

**mesma frase, dois tokenizadores**

```json
{
  "frase": "O faturamento da operadora teve glosa na internação do beneficiário."
}
```

```json
{
  "pedacos_llama_3_2": 19,
  "pedacos_niobio": 12
}
```

Em um parágrafo de 29 palavras sobre uma internação recusada pela operadora, o Llama gastou 41 pedaços e o nosso, 31.

### O que o número de tokens muda

Parece detalhe, mas quase tudo em um modelo de linguagem é medido em tokens.

- **Custo.** Serviços pagos de IA cobram por token lido e escrito. Se o português gasta mais pedaços, a mesma tarefa sai mais cara em português do que em inglês.
- **Velocidade.** O modelo escreve um token de cada vez. Uma resposta de 300 palavras em português dá cerca de 516 tokens no Llama e 402 no nosso. A 40 tokens por segundo, são 13 segundos contra 10.
- **Quanto texto cabe.** Cada modelo lê um número máximo de tokens de uma vez, a chamada janela de contexto. Em uma janela de 8 mil tokens cabem cerca de 4.650 palavras em português com o Llama e 5.970 com o nosso, 28% a mais. Isso conta muito para ler contratos e prontuários longos.
- **Memória.** Enquanto lê, o modelo guarda informação sobre cada token. Menos tokens ocupam menos memória, e isso ajuda a rodar em um computador comum.
- **Treino.** O treino também é medido em tokens. Com menos pedaços por palavra, o mesmo volume de texto custa menos para treinar, ou cabe mais texto no mesmo orçamento.
- **Qualidade.** Quando uma palavra vira pedaços sem sentido, o modelo precisa aprender a juntar tudo de novo. Um [estudo de 2023](https://arxiv.org/abs/2310.08754) treinou 24 modelos trocando só o tokenizador e viu diferença no desempenho e no custo do treino.

Os cálculos acima usam a média dos nossos testes. A velocidade real depende do computador e do modelo.

### Números e códigos

Aqui fizemos uma escolha diferente. O nosso corta todo número dígito por dígito, então “R$ 1.234,56” gasta 11 pedaços, e no Llama 3.2, que junta até três dígitos, gasta 8. Fizemos isso de propósito. Em CNPJ, CID, códigos TUSS e valores, cada dígito importa. O primeiro LLaMA e o PaLM, do Google, também cortavam assim, e um [estudo de 2024](https://arxiv.org/abs/2402.14903) mostrou que o jeito de cortar números muda o acerto em contas.

As contas continuam no motor de regras, mas o modelo precisa ler e copiar números sem errar. Mesmo com os dígitos separados, um registro FHIR de exemplo, com códigos, datas e texto, gastou 52 pedaços no nosso e 61 no Llama.

### O que fizemos

Treinamos um tokenizador só para português, inglês, espanhol e código. O português ficou com a maior parte dos textos, porque é a nossa prioridade. O espanhol entrou porque divide muitos pedaços com o português, como “ação” e “ación”.

Também entraram JSON, FHIR e XML no padrão TISS, todos criados por nós, sem dados de nenhuma pessoa. São os formatos que os modelos vão ler nas empresas.

Testamos duas versões, com 49 mil e com 64 mil pedaços. Fizemos ainda uma versão só de português, que serve de régua, porque mostra o melhor que dá para conseguir em português com esse tamanho. Tudo rodou em um computador comum, sem placa de vídeo, em menos de um minuto e meio por versão.

### O resultado

Medimos quantos pedaços cada tokenizador gasta por palavra, em textos que ficaram fora do treino. Um resultado de 1,34 quer dizer que 100 palavras viram, em média, 134 pedaços. Quanto menor o número, melhor.

| Tokenizador | Português | Espanhol | Inglês | Termos dos nichos |
|---|---|---|---|---|
| Llama 3.2 | 1,72 | 1,61 | 1,27 | 2,71 |
| Qwen 2.5 | 1,72 | 1,62 | 1,29 | 2,71 |
| Tucano | 1,31 | 1,72 | 1,86 | 1,85 |
| Nióbio, só português | 1,32 | 1,70 | 1,73 | 1,32 |
| **Nióbio, 64 mil pedaços** | **1,34** | **1,36** | **1,35** | **1,41** |

**22%** menos pedaços que o Llama em português · **15%** menos pedaços que o Llama em espanhol · **6%** a mais que o Llama em inglês

Em português, ficamos só 1,5% atrás da régua feita só para português. Colocar espanhol e inglês quase não custou nada ao português.

A coluna “Termos dos nichos” mede 34 palavras das áreas em que vamos atuar, como faturamento, glosa, rescisão e escrituração. O nosso gasta 1,41 pedaço por termo. O Llama gasta 2,71, quase o dobro.

O inglês piorou um pouco, como esperávamos, porque agora divide espaço com outros dois idiomas. O Tucano, feito para o português, fica um pouco à frente do nosso em português, mas gasta bem mais em espanhol, em inglês e em código.

### O que ainda não sabemos

- Se gastar menos pedaços vai virar um modelo melhor. O mesmo [estudo de 2023](https://arxiv.org/abs/2310.08754) mostrou que essa medida nem sempre prevê o desempenho. Só treinando o modelo vamos saber.
- Se os números se mantêm com mais texto. Esta primeira rodada usou 2 GB, e o plano prevê 10 GB.
- Se 64 mil pedaços valem o custo. A versão maior gasta menos pedaços, mas acrescenta dezenas de milhões de parâmetros ao modelo.
- Como ele se sai em documentos reais de saúde, jurídico e contabilidade, e não só em textos da internet.

Quem decide o tamanho final são os primeiros modelos de teste, com 100 milhões de parâmetros. Vamos publicar o resultado, mesmo que a versão menor ganhe.

**Fontes**

- [Language Model Tokenizers Introduce Unfairness Between Languages, 2023](https://arxiv.org/abs/2305.15425)
- [Tokenizer Choice For LLM Training: Negligible or Crucial?, 2023](https://arxiv.org/abs/2310.08754)
- [Tokenization counts: the impact of tokenization on arithmetic, 2024](https://arxiv.org/abs/2402.14903)
- [Llama 3.2, Meta](https://huggingface.co/meta-llama/Llama-3.2-1B)
- [Qwen2.5, Alibaba](https://huggingface.co/Qwen/Qwen2.5-0.5B)
- [Tucano](https://huggingface.co/TucanoBR/Tucano-1b1)

---

<a id="en"></a>

## Our first tokenizer uses 22% fewer pieces in Portuguese

*What a token is, why it affects the cost and speed of an AI, and how ours did against Llama, Qwen and Tucano.*

Read on the site: https://niobio.si/en/articles/tokenizer.html

Before reading anything, a language model cuts the text into pieces, called tokens. It never sees letters or words, only those pieces.

A token can be a whole word, part of a word, a number or a symbol. The cutting is done by the tokenizer, which has a fixed list of pieces built from the text it has seen. Words that show up often in that text become a single piece. Rare ones are assembled from several.

The problem is that most tokenizers were built mainly from English text. A [2023 study](https://arxiv.org/abs/2305.15425) showed that the same text, once translated, can take many more pieces in other languages, even with tokenizers built for many languages.

### How the same word gets cut

Here is how the Llama 3.2 tokenizer, from Meta, and ours cut some words from the areas we will work in. Each dot separates one piece.

| Word | Llama 3.2 | Nióbio |
|---|---|---|
| faturamento | f · atur · amento | faturamento |
| prontuário | pr · ont · u · ário | pron · tuário |
| rescisão | resc · is · ão | rescisão |
| depreciação | de · prec · iação | depre · ciação |
| facturación | fact · ur · ación | factura · ción |
| historia clínica | historia · cl · ín · ica | historia · clínica |
| billing | billing | bill · ing |
| vulnerability | vulnerability | vulnerability |

Llama cuts “prontuário” (medical record) into four pieces that mean nothing on their own. Ours uses two. In English, the opposite happens with some words, such as “billing”. That is the trade-off we chose, with English losing a little so that Portuguese and Spanish gain a lot.

**same sentence, two tokenizers**

```json
{
  "sentence": "O faturamento da operadora teve glosa na internação do beneficiário."
}
```

```json
{
  "llama_3_2_pieces": 19,
  "niobio_pieces": 12
}
```

In a 29-word paragraph in Portuguese about a hospital stay refused by the health insurer, Llama used 41 pieces and ours used 31.

### What the number of tokens changes

It looks like a detail, but almost everything in a language model is measured in tokens.

- **Cost.** Paid AI services charge per token read and written. If Portuguese takes more pieces, the same task costs more in Portuguese than in English.
- **Speed.** The model writes one token at a time. A 300-word answer in Portuguese comes to about 516 tokens with Llama and 402 with ours. At 40 tokens per second, that is 13 seconds versus 10.
- **How much text fits.** Each model reads a maximum number of tokens at once, known as the context window. An 8,000-token window fits about 4,650 words of Portuguese with Llama and 5,970 with ours, 28% more. That matters a lot when reading long contracts and medical records.
- **Memory.** While reading, the model stores information about every token. Fewer tokens take up less memory, which helps when running on an ordinary computer.
- **Training.** Training is measured in tokens too. With fewer pieces per word, the same amount of text costs less to train on, or more text fits in the same budget.
- **Quality.** When a word turns into meaningless pieces, the model has to learn to put it back together. A [2023 study](https://arxiv.org/abs/2310.08754) trained 24 models changing only the tokenizer and saw differences in performance and in training cost.

The calculations above use the average from our tests. Real speed depends on the computer and the model.

### Numbers and codes

Here we made a different choice. Ours cuts every number digit by digit, so “R$ 1.234,56” takes 11 pieces, while Llama 3.2, which groups up to three digits, takes 8. We did this on purpose. In company tax IDs, disease codes, billing codes and amounts, every digit matters. The original LLaMA and Google’s PaLM also cut numbers this way, and a [2024 study](https://arxiv.org/abs/2402.14903) showed that the way numbers are cut changes accuracy in arithmetic.

The math stays in the rules engine, but the model still has to read and copy numbers without mistakes. Even with digits split, a sample FHIR record, with codes, dates and text, took 52 pieces with ours and 61 with Llama.

### What we did

We trained a single tokenizer for Portuguese, English, Spanish and code. Portuguese got the largest share of the text, because it is our priority. Spanish came in because it shares many pieces with Portuguese, such as “ação” and “ación”.

We also added JSON, FHIR and XML in Brazil’s TISS health billing standard, all generated by us, with no data from any real person. These are the formats the models will read inside companies.

We tested two versions, with 49,000 and 64,000 pieces. We also built a Portuguese-only version to use as a yardstick, because it shows the best you can get in Portuguese at that size. Everything ran on an ordinary computer, with no graphics card, in under a minute and a half per version.

### The result

We measured how many pieces each tokenizer uses per word, on text that was left out of training. A score of 1.34 means that 100 words turn into 134 pieces on average. The lower the number, the better.

| Tokenizer | Portuguese | Spanish | English | Industry terms |
|---|---|---|---|---|
| Llama 3.2 | 1.72 | 1.61 | 1.27 | 2.71 |
| Qwen 2.5 | 1.72 | 1.62 | 1.29 | 2.71 |
| Tucano | 1.31 | 1.72 | 1.86 | 1.85 |
| Nióbio, Portuguese only | 1.32 | 1.70 | 1.73 | 1.32 |
| **Nióbio, 64,000 pieces** | **1.34** | **1.36** | **1.35** | **1.41** |

**22%** fewer pieces than Llama in Portuguese · **15%** fewer pieces than Llama in Spanish · **6%** more than Llama in English

In Portuguese, we came in just 1.5% behind the Portuguese-only yardstick. Adding Spanish and English cost Portuguese almost nothing.

The “Industry terms” column measures 34 Portuguese words from the areas we will work in, such as faturamento (billing), glosa (claim denial), rescisão (termination) and escrituração (bookkeeping). Ours uses 1.41 pieces per term. Llama uses 2.71, almost double.

English got slightly worse, as we expected, because it now shares space with two other languages. Tucano, built for Portuguese, is slightly ahead of ours in Portuguese, but uses many more pieces in Spanish, English and code.

### What we do not know yet

- Whether using fewer pieces will turn into a better model. The same [2023 study](https://arxiv.org/abs/2310.08754) showed that this measure does not always predict performance. Only training the model will tell.
- Whether the numbers hold up with more text. This first round used 2 GB, and the plan calls for 10 GB.
- Whether 64,000 pieces are worth the cost. The larger version uses fewer pieces, but adds tens of millions of parameters to the model.
- How it does on real healthcare, legal and accounting documents, not just on text from the internet.

The final size will be decided by the first test models, with 100 million parameters. We will publish the result, even if the smaller version wins.

**Sources**

- [Language Model Tokenizers Introduce Unfairness Between Languages, 2023](https://arxiv.org/abs/2305.15425)
- [Tokenizer Choice For LLM Training: Negligible or Crucial?, 2023](https://arxiv.org/abs/2310.08754)
- [Tokenization counts: the impact of tokenization on arithmetic, 2024](https://arxiv.org/abs/2402.14903)
- [Llama 3.2, Meta](https://huggingface.co/meta-llama/Llama-3.2-1B)
- [Qwen2.5, Alibaba](https://huggingface.co/Qwen/Qwen2.5-0.5B)
- [Tucano](https://huggingface.co/TucanoBR/Tucano-1b1)

---

<a id="es"></a>

## Nuestro primer tokenizador gasta un 22% menos de piezas en portugués

*Qué es un token, por qué pesa en el costo y la velocidad de una IA, y cómo le fue al nuestro frente a Llama, Qwen y Tucano.*

Leer en el sitio: https://niobio.si/es/articulos/tokenizador.html

Antes de leer cualquier cosa, un modelo de lenguaje corta el texto en piezas, llamadas tokens. Nunca ve letras ni palabras, solo esas piezas.

Un token puede ser una palabra entera, un trozo de palabra, un número o un signo. Quien corta es el tokenizador, que tiene una lista fija de piezas armada a partir de los textos que vio. Las palabras que aparecen mucho en esos textos se vuelven una sola pieza. Las que aparecen poco se arman con varias.

El problema es que la mayoría de los tokenizadores se hizo sobre todo con textos en inglés. Un [estudio de 2023](https://arxiv.org/abs/2305.15425) mostró que el mismo texto, traducido, puede gastar muchas más piezas en otros idiomas, incluso en tokenizadores hechos para varios idiomas.

### Cómo se corta la misma palabra

Mire cómo el tokenizador de Llama 3.2, de Meta, y el nuestro cortan algunas palabras de las áreas en las que vamos a trabajar. Cada punto separa una pieza.

| Palabra | Llama 3.2 | Nióbio |
|---|---|---|
| faturamento | f · atur · amento | faturamento |
| prontuário | pr · ont · u · ário | pron · tuário |
| rescisão | resc · is · ão | rescisão |
| depreciação | de · prec · iação | depre · ciação |
| facturación | fact · ur · ación | factura · ción |
| historia clínica | historia · cl · ín · ica | historia · clínica |
| billing | billing | bill · ing |
| vulnerability | vulnerability | vulnerability |

Llama corta “prontuário” (historia clínica) en cuatro piezas que no significan nada por sí solas. El nuestro usa dos. En inglés pasa lo contrario con algunas palabras, como “billing”. Esa es la elección que hicimos, con el inglés perdiendo un poco para que el portugués y el español ganen bastante.

**misma frase, dos tokenizadores**

```json
{
  "frase": "O faturamento da operadora teve glosa na internação do beneficiário."
}
```

```json
{
  "piezas_llama_3_2": 19,
  "piezas_niobio": 12
}
```

En un párrafo de 29 palabras en portugués sobre una internación rechazada por la aseguradora, Llama gastó 41 piezas y el nuestro, 31.

### Qué cambia el número de tokens

Parece un detalle, pero casi todo en un modelo de lenguaje se mide en tokens.

- **Costo.** Los servicios pagos de IA cobran por token leído y escrito. Si el portugués gasta más piezas, la misma tarea sale más cara en portugués que en inglés.
- **Velocidad.** El modelo escribe un token a la vez. Una respuesta de 300 palabras en portugués da unos 516 tokens con Llama y 402 con el nuestro. A 40 tokens por segundo, son 13 segundos contra 10.
- **Cuánto texto cabe.** Cada modelo lee un número máximo de tokens a la vez, la llamada ventana de contexto. En una ventana de 8 mil tokens caben unas 4.650 palabras en portugués con Llama y 5.970 con el nuestro, un 28% más. Eso pesa mucho al leer contratos e historias clínicas largas.
- **Memoria.** Mientras lee, el modelo guarda información de cada token. Menos tokens ocupan menos memoria, y eso ayuda a correr en una computadora común.
- **Entrenamiento.** El entrenamiento también se mide en tokens. Con menos piezas por palabra, el mismo volumen de texto cuesta menos de entrenar, o cabe más texto en el mismo presupuesto.
- **Calidad.** Cuando una palabra se vuelve piezas sin sentido, el modelo tiene que aprender a juntarla de nuevo. Un [estudio de 2023](https://arxiv.org/abs/2310.08754) entrenó 24 modelos cambiando solo el tokenizador y vio diferencias en el desempeño y en el costo del entrenamiento.

Los cálculos de arriba usan el promedio de nuestras pruebas. La velocidad real depende de la computadora y del modelo.

### Números y códigos

Aquí tomamos una decisión distinta. El nuestro corta todo número dígito por dígito, así que “R$ 1.234,56” gasta 11 piezas, mientras que Llama 3.2, que junta hasta tres dígitos, gasta 8. Lo hicimos a propósito. En identificadores fiscales, códigos de enfermedades, códigos de facturación y montos, cada dígito importa. El primer LLaMA y PaLM, de Google, también cortaban así, y un [estudio de 2024](https://arxiv.org/abs/2402.14903) mostró que la forma de cortar los números cambia el acierto en las cuentas.

Las cuentas siguen en el motor de reglas, pero el modelo necesita leer y copiar números sin equivocarse. Aun con los dígitos separados, un registro FHIR de ejemplo, con códigos, fechas y texto, gastó 52 piezas con el nuestro y 61 con Llama.

### Qué hicimos

Entrenamos un solo tokenizador para portugués, inglés, español y código. El portugués se quedó con la mayor parte de los textos, porque es nuestra prioridad. El español entró porque comparte muchas piezas con el portugués, como “ação” y “ación”.

También entraron JSON, FHIR y XML en el estándar TISS de facturación de salud de Brasil, todos creados por nosotros, sin datos de ninguna persona. Son los formatos que los modelos van a leer en las empresas.

Probamos dos versiones, con 49 mil y con 64 mil piezas. También hicimos una versión solo de portugués, que sirve de regla, porque muestra lo mejor que se puede lograr en portugués con ese tamaño. Todo corrió en una computadora común, sin tarjeta gráfica, en menos de un minuto y medio por versión.

### El resultado

Medimos cuántas piezas gasta cada tokenizador por palabra, en textos que quedaron fuera del entrenamiento. Un resultado de 1,34 significa que 100 palabras se vuelven, en promedio, 134 piezas. Cuanto menor el número, mejor.

| Tokenizador | Portugués | Español | Inglés | Términos de los nichos |
|---|---|---|---|---|
| Llama 3.2 | 1,72 | 1,61 | 1,27 | 2,71 |
| Qwen 2.5 | 1,72 | 1,62 | 1,29 | 2,71 |
| Tucano | 1,31 | 1,72 | 1,86 | 1,85 |
| Nióbio, solo portugués | 1,32 | 1,70 | 1,73 | 1,32 |
| **Nióbio, 64 mil piezas** | **1,34** | **1,36** | **1,35** | **1,41** |

**22%** menos piezas que Llama en portugués · **15%** menos piezas que Llama en español · **6%** más que Llama en inglés

En portugués, quedamos solo un 1,5% detrás de la regla hecha solo para portugués. Agregar español e inglés casi no le costó nada al portugués.

La columna “Términos de los nichos” mide 34 palabras en portugués de las áreas en las que vamos a trabajar, como faturamento (facturación), glosa (rechazo de cuentas), rescisão (rescisión) y escrituração (teneduría). El nuestro gasta 1,41 piezas por término. Llama gasta 2,71, casi el doble.

El inglés empeoró un poco, como esperábamos, porque ahora comparte espacio con otros dos idiomas. Tucano, hecho para el portugués, queda un poco por delante del nuestro en portugués, pero gasta bastante más en español, inglés y código.

### Lo que todavía no sabemos

- Si gastar menos piezas se va a convertir en un modelo mejor. El mismo [estudio de 2023](https://arxiv.org/abs/2310.08754) mostró que esa medida no siempre predice el desempeño. Solo entrenando el modelo lo vamos a saber.
- Si los números se mantienen con más texto. Esta primera ronda usó 2 GB, y el plan prevé 10 GB.
- Si 64 mil piezas valen el costo. La versión mayor gasta menos piezas, pero agrega decenas de millones de parámetros al modelo.
- Cómo le va con documentos reales de salud, derecho y contabilidad, y no solo con textos de internet.

El tamaño final lo deciden los primeros modelos de prueba, con 100 millones de parámetros. Vamos a publicar el resultado, aunque gane la versión menor.

**Fuentes**

- [Language Model Tokenizers Introduce Unfairness Between Languages, 2023](https://arxiv.org/abs/2305.15425)
- [Tokenizer Choice For LLM Training: Negligible or Crucial?, 2023](https://arxiv.org/abs/2310.08754)
- [Tokenization counts: the impact of tokenization on arithmetic, 2024](https://arxiv.org/abs/2402.14903)
- [Llama 3.2, Meta](https://huggingface.co/meta-llama/Llama-3.2-1B)
- [Qwen2.5, Alibaba](https://huggingface.co/Qwen/Qwen2.5-0.5B)
- [Tucano](https://huggingface.co/TucanoBR/Tucano-1b1)
