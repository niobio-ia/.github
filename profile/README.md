<a href="https://niobio.si"><img src="https://niobio.si/logo.png" alt="Nióbio" width="96"></a>

# Nióbio

**[niobio.si](https://niobio.si)** · [Hugging Face](https://huggingface.co/niobio-ia) · [contato@niobio.si](mailto:contato@niobio.si)

[Português](#pt) · [English](#en) · [Español](#es)

<a id="pt"></a>

## Modelos de linguagem especialistas, treinados do zero em português, inglês e espanhol

**Primeiro resultado:** [Nosso primeiro tokenizador gasta 22% menos pedaços em português](https://niobio.si/artigos/tokenizador.html)

| Pedaços por palavra, menor é melhor | Português | Espanhol | Inglês |
|---|---|---|---|
| Llama 3.2 | 1,72 | 1,61 | 1,27 |
| **Nióbio** | **1,34** | **1,36** | **1,35** |

Artigo completo: [niobio.si](https://niobio.si/artigos/tokenizador.html) · [artigos/tokenizador.md](https://github.com/niobio-ia/.github/blob/main/artigos/tokenizador.md)

**Missão:** trazer os melhores modelos de inteligência artificial com o menor custo possível.

**Visão:** ser a melhor empresa da América Latina em modelos especialistas e IA embarcada, com o Brasil como líder e soberano.

**Por que Nióbio:** o Brasil tem a [maior reserva de nióbio do mundo](https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-niobium.pdf). O nome fala de soberania: um país que tem o metal também pode ter a própria inteligência artificial.

| Áreas | O que o modelo deve fazer |
|---|---|
| [Saúde](https://niobio.si/artigos/saude.html) | confere prontuário, conta e contrato |
| [Jurídico](https://niobio.si/artigos/juridico.html) | lê contratos e aponta o que foge da política da empresa |
| [Contábil](https://niobio.si/artigos/contabil.html) | cruza nota, pedido e entrega |
| [Agro](https://niobio.si/artigos/agro.html) | confere receita, aplicação e registro de campo |
| [Indústria](https://niobio.si/artigos/industria.html) | transforma a anotação do técnico em registro |
| [Finanças](https://niobio.si/artigos/financas.html) | confere extrato, contas a pagar e contratos de crédito |
| [Automação](https://niobio.si/artigos/automacao.html) | transforma um pedido em ações nos sistemas da empresa |
| [Cibersegurança](https://niobio.si/artigos/ciberseguranca.html) | lê alertas, junta as evidências e aponta o que é urgente |
| [Código](https://niobio.si/artigos/codigo.html) | completa, revisa e explica código no padrão da equipe |
| [IA embarcada](https://niobio.si/artigos/ia-embarcada.html) | roda no próprio aparelho, sem depender da nuvem |

**Como os modelos vão trabalhar juntos**

- A empresa escolhe as áreas que quer usar. O que fica de fora não ocupa memória nem placa de vídeo.
- Um roteador próprio lê o pedido e escolhe quem começa. Depois, um especialista passa o caso direto para outro.
- Cada empresa parte do modelo base da área e acrescenta seu ajuste fino, seus documentos e o acesso aos seus sistemas.
- O roteador e os nossos programas serão escritos em Rust.

[Entenda o roteador](https://niobio.si/artigos/roteador.html)

**Etapas da pesquisa**

1. Tokenizador próprio (estamos aqui)
2. Prova aberta, com 200 casos fictícios
3. Mistura de dados, em modelos de 100 milhões de parâmetros
4. Modelos de 250 milhões, 500 milhões e 1 bilhão
5. Versão ternária própria

Ainda não há modelos publicados. Tokenizador, testes e modelos serão publicados conforme cada etapa for concluída, inclusive o que não funcionar.

**Empresas parceiras:** procuramos empresas das nove áreas. Aplicamos a nossa técnica em um processo da empresa, e ela usa o modelo da sua área de graça, com licença restrita. [Cadastre sua empresa](https://niobio.si/curadoria.html).

**Apoie:** buscamos doadores, patrocinadores e investidores-anjo. [Fale com a gente](https://niobio.si/#apoie).

---

<a id="en"></a>

## Specialized language models, trained from scratch in Portuguese, English and Spanish

**First result:** [Our first tokenizer uses 22% fewer pieces in Portuguese](https://niobio.si/en/articles/tokenizer.html)

| Pieces per word, lower is better | Portuguese | Spanish | English |
|---|---|---|---|
| Llama 3.2 | 1.72 | 1.61 | 1.27 |
| **Nióbio** | **1.34** | **1.36** | **1.35** |

Full article: [niobio.si](https://niobio.si/en/articles/tokenizer.html) · [artigos/tokenizador.md](https://github.com/niobio-ia/.github/blob/main/artigos/tokenizador.md)

**Mission:** to deliver the best artificial intelligence models at the lowest possible cost.

**Vision:** to be the best company in Latin America in specialized models and embedded AI, with a sovereign Brazil in the lead.

**Why Nióbio:** Nióbio is Portuguese for niobium, and Brazil has the [largest niobium reserves in the world](https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-niobium.pdf). The name stands for sovereignty: a country that has the metal can also have its own artificial intelligence.

| Areas | What the model should do |
|---|---|
| [Healthcare](https://niobio.si/en/articles/healthcare.html) | checks the medical record, the bill and the contract |
| [Legal](https://niobio.si/en/articles/legal.html) | reads contracts and flags what departs from company policy |
| [Accounting](https://niobio.si/en/articles/accounting.html) | matches invoice, order and delivery |
| [Agriculture](https://niobio.si/en/articles/agriculture.html) | checks the prescription, the application and the field record |
| [Industry](https://niobio.si/en/articles/industry.html) | turns the technician’s note into a record |
| [Finance](https://niobio.si/en/articles/finance.html) | checks statements, payables and credit agreements |
| [Automation](https://niobio.si/en/articles/automation.html) | turns a request into actions in the company’s systems |
| [Cybersecurity](https://niobio.si/en/articles/cybersecurity.html) | reads alerts, gathers the evidence and points to what is urgent |
| [Code](https://niobio.si/en/articles/code.html) | completes, reviews and explains code to the team’s standard |
| [Embedded AI](https://niobio.si/en/articles/embedded-ai.html) | runs on the device itself, without depending on the cloud |

**How the models will work together**

- The company chooses which areas to use. Whatever is left out takes up no memory or graphics card.
- Our own router reads the request and chooses who starts. After that, one specialist hands the case directly to another.
- Each company starts from the base model for its area and adds its own fine-tuning, documents and access to its systems.
- The router and our programs will be written in Rust.

[Read about the router](https://niobio.si/en/articles/ai-router.html)

**Research stages**

1. Our own tokenizer (we are here)
2. Open benchmark, with 200 fictional cases
3. Data mix, on 100-million-parameter models
4. Models with 250 million, 500 million and 1 billion parameters
5. Our own ternary version

No models have been released yet. The tokenizer, tests and models will be published as each stage is completed, including what does not work.

**Partner companies:** we are looking for companies in all nine areas. We apply our technique to one of the company’s processes, and it uses the model for its area for free, under a restricted license. [Register your company](https://niobio.si/en/curation.html).

**Support:** we are looking for donors, sponsors and angel investors. [Talk to us](https://niobio.si/en/#apoie).

---

<a id="es"></a>

## Modelos de lenguaje especializados, entrenados desde cero en portugués, inglés y español

**Primer resultado:** [Nuestro primer tokenizador gasta un 22% menos de piezas en portugués](https://niobio.si/es/articulos/tokenizador.html)

| Piezas por palabra, menor es mejor | Portugués | Español | Inglés |
|---|---|---|---|
| Llama 3.2 | 1,72 | 1,61 | 1,27 |
| **Nióbio** | **1,34** | **1,36** | **1,35** |

Artículo completo: [niobio.si](https://niobio.si/es/articulos/tokenizador.html) · [artigos/tokenizador.md](https://github.com/niobio-ia/.github/blob/main/artigos/tokenizador.md)

**Misión:** ofrecer los mejores modelos de inteligencia artificial con el menor costo posible.

**Visión:** ser la mejor empresa de América Latina en modelos especializados e IA embebida, con Brasil como líder y soberano.

**Por qué Nióbio:** Nióbio es niobio en portugués, y Brasil tiene la [mayor reserva de niobio del mundo](https://pubs.usgs.gov/periodicals/mcs2026/mcs2026-niobium.pdf). El nombre habla de soberanía: un país que tiene el metal también puede tener su propia inteligencia artificial.

| Áreas | Qué debe hacer el modelo |
|---|---|
| [Salud](https://niobio.si/es/articulos/salud.html) | revisa la historia clínica, la cuenta y el contrato |
| [Derecho](https://niobio.si/es/articulos/derecho.html) | lee contratos y señala lo que se aparta de la política de la empresa |
| [Contabilidad](https://niobio.si/es/articulos/contabilidad.html) | cruza factura, pedido y entrega |
| [Agro](https://niobio.si/es/articulos/agro.html) | revisa la receta, la aplicación y el registro de campo |
| [Industria](https://niobio.si/es/articulos/industria.html) | convierte la anotación del técnico en un registro |
| [Finanzas](https://niobio.si/es/articulos/finanzas.html) | revisa extractos, cuentas por pagar y contratos de crédito |
| [Automatización](https://niobio.si/es/articulos/automatizacion.html) | convierte un pedido en acciones en los sistemas de la empresa |
| [Ciberseguridad](https://niobio.si/es/articulos/ciberseguridad.html) | lee alertas, reúne las evidencias y señala lo urgente |
| [Código](https://niobio.si/es/articulos/codigo.html) | completa, revisa y explica código según el estándar del equipo |
| [IA embebida](https://niobio.si/es/articulos/ia-embebida.html) | funciona en el propio dispositivo, sin depender de la nube |

**Cómo van a trabajar juntos los modelos**

- La empresa elige las áreas que quiere usar. Lo que queda fuera no ocupa memoria ni tarjeta gráfica.
- Un enrutador propio lee el pedido y elige quién empieza. Después, un especialista pasa el caso directo a otro.
- Cada empresa parte del modelo base del área y agrega su ajuste fino, sus documentos y el acceso a sus sistemas.
- El enrutador y nuestros programas se escribirán en Rust.

[Conozca el enrutador](https://niobio.si/es/articulos/enrutador.html)

**Etapas de la investigación**

1. Tokenizador propio (estamos aquí)
2. Prueba abierta, con 200 casos ficticios
3. Mezcla de datos, en modelos de 100 millones de parámetros
4. Modelos de 250 millones, 500 millones y 1000 millones
5. Versión ternaria propia

Todavía no hay modelos publicados. El tokenizador, las pruebas y los modelos se publicarán a medida que termine cada etapa, incluso lo que no funcione.

**Empresas aliadas:** buscamos empresas de las nueve áreas. Aplicamos nuestra técnica en un proceso de la empresa, y ella usa gratis el modelo de su área, con licencia restringida. [Registre su empresa](https://niobio.si/es/curaduria.html).

**Apoye:** buscamos donantes, patrocinadores e inversores ángeles. [Hable con nosotros](https://niobio.si/es/#apoie).
