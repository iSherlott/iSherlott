![iSherlott, laboratório de soluções: da rotina ao código](assets/dev-lab.svg)

# Sherlott Silva

**Desenvolvedor sênior · Backend, arquitetura e automação**

Quando um problema começa a se repetir, eu presto atenção: o que está tomando tempo, gerando erro ou obrigando alguém a conferir as mesmas coisas toda vez? Gosto de transformar esse incômodo numa ferramenta que eu ou a equipe possamos usar de verdade.

Foi assim que criei meu próprio sistema para estudar japonês, uma CLI para lidar com código no trabalho e ferramentas para tirar etapas manuais da rotina.

## Trilha do laboratório

**Observar → Prototipar → Validar.** Escolha uma fase. Cada cartão abre uma missão curta, com um exemplo que dá para conferir.

<p align="center">
  <a href="#observar"><img src="assets/quest-observe.svg" width="228" alt="Fase 1: Observar"></a>
  <a href="#prototipar"><img src="assets/quest-prototype.svg" width="228" alt="Fase 2: Prototipar"></a>
  <a href="#validar"><img src="assets/quest-validate.svg" width="228" alt="Fase 3: Validar"></a>
</p>

[Como eu trabalho](#como-eu-trabalho) · [Habilidades](#habilidades-em-ação) · [Outros projetos](#outros-projetos) · [Formação e contato](#formação-e-contato) · [Currículo para IA](#currículo-para-ia)

## Do problema à solução

<p align="center">
  <a href="#japonês-no-meu-ritmo"><img src="assets/case-study.svg" width="238" alt="01: Japonês no meu ritmo"></a>
  <a href="#uma-cli-para-não-começar-do-zero"><img src="assets/case-cli.svg" width="238" alt="02: Uma CLI para não começar do zero"></a>
  <a href="#menos-etapas-manuais"><img src="assets/case-work.svg" width="238" alt="03: Menos etapas manuais na rotina"></a>
</p>

### Japonês no meu ritmo

**O problema:** estudar para o JLPT N5 pede repetição, mas kana, partículas e simulados são treinos diferentes. Eu queria poder praticar o ponto em que estava errando, sem montar a sessão toda vez.

**O que construí:** fiz ferramentas para essas três rotinas: prática de kana no [nipontraining](https://github.com/iSherlott/nipontraining), exercícios de partículas com furigana e feedback no [Sakura-Quiz](https://github.com/iSherlott/Sakura-Quiz) e simulados no [N5-Quiz](https://github.com/iSherlott/N5-Quiz).

**A decisão de produto:** não forçar a mesma experiência para tudo. Um treino rápido deve ajudar a entender o erro; o simulado precisa dar espaço para responder antes de revisar.

[Praticar partículas](https://isherlott.github.io/Sakura-Quiz/) · [Abrir os simulados](https://isherlott.github.io/N5-Quiz/)

### Uma CLI para não começar do zero

**O problema:** no trabalho, construir e organizar código envolve tarefas recorrentes. Começar copiando pastas, arquivos e convenções de outro projeto é rápido uma vez; repetir isso em toda demanda é convite para divergências.

**O que construí:** criei uma CLI para ajudar a gerenciar código no dia a dia. Meu [exemplo público de CLI](https://github.com/iSherlott/CLI-No-C_Sharp) mostra uma aplicação concreta dessa ideia: um comando em TypeScript gera o esqueleto de um projeto C# com camadas de API, domínio e infraestrutura.

**A decisão técnica:** colocar as convenções em templates, separados dos comandos. Assim, a estrutura não depende de lembrar cada passo e ainda pode ser adaptada quando o padrão muda.

[Ver a CLI pública](https://github.com/iSherlott/CLI-No-C_Sharp) · [Explorar um exemplo de arquitetura .NET](https://github.com/iSherlott/Architecture)

### Menos etapas manuais

**O problema:** copiar dados entre sistemas, preparar relatórios e acompanhar tarefas longas consome atenção. Quando algo falha no meio, o pior cenário é não saber o que já deu certo.

**O que construo para essa rotina:**

- **Geração de documentos:** ferramentas que usam dados estruturados e modelos para montar planilhas e relatórios sem repetir o preenchimento manual.
- **Migrações e integrações:** processamento em lotes, mapeamento de campos e registro de falhas, com foco em facilitar a conferência e retomar de onde parou.
- **Tarefas em segundo plano:** separar operações demoradas da resposta imediata de uma API. O [bullMQ para Go](https://github.com/iSherlott/bullMQ) é um exemplo público de publicação e consumo de jobs com Redis.

[Ver a biblioteca e os exemplos](https://github.com/iSherlott/bullMQ#readme)

## Como eu trabalho

### Observar

**Missão 01 · Encontrar o atrito.** Antes de escolher a tecnologia, quero saber em que momento uma tarefa fica mais lenta, repetitiva ou difícil de conferir.

<details>
<summary><strong>Abrir missão 01:</strong> “Quero estudar japonês, mas não sei o que revisar.”</summary>

- **Pista:** errar uma partícula pede uma revisão diferente de esquecer a leitura de um kana.
- **Minha jogada:** separar treinos e incluir feedback no momento da prática.
- **Veja em uso:** [treino de partículas com feedback](https://isherlott.github.io/Sakura-Quiz/).

</details>

### Prototipar

**Missão 02 · Criar a menor ferramenta útil.** Em vez de começar por uma plataforma inteira, começo pela parte que mais se repete.

<details>
<summary><strong>Abrir missão 02:</strong> “Todo projeto começa com as mesmas pastas.”</summary>

- **Pista:** quando a estrutura vem de copiar outro projeto, os padrões se espalham em versões diferentes.
- **Minha jogada:** colocar as convenções em templates e gerar o esqueleto por um comando.
- **Veja o código:** [CLI em TypeScript para estruturar projetos C#](https://github.com/iSherlott/CLI-No-C_Sharp).

</details>

### Validar

**Missão 03 · Conferir no uso.** Uma solução só ajuda se o resultado for claro e se alguém souber o que fazer quando ela falha.

<details>
<summary><strong>Abrir missão 03:</strong> “O job falhou. Como saber o que aconteceu?”</summary>

- **Teste de aceitação:** consigo distinguir o job bem-sucedido do que falhou e entender onde investigar?
- **Minha jogada:** tratar o trabalho em segundo plano como parte visível do fluxo, não como algo que roda no escuro.
- **Veja um ponto de partida:** [exemplos de publicação, consumo e falhas em Go com Redis](https://github.com/iSherlott/bullMQ#readme).

</details>

**Próxima volta:** [observar de novo](#observar) o que ainda pode ficar mais simples.

## Habilidades em ação

<details open>
<summary><strong>Backend e arquitetura</strong> · de uma regra de negócio a um serviço que pode evoluir</summary>

- **C# / ASP.NET Core, Go / Gin, Node.js / TypeScript:** desenho APIs, integro serviços e separo contratos, regras de negócio e infraestrutura.
- **Modernização de legado:** divido mudanças grandes em etapas, com pontos de validação para reduzir o risco de mexer em tudo de uma vez.
- **Exemplo público:** [Architecture](https://github.com/iSherlott/Architecture), com camadas, injeção de dependências e persistência separada.

</details>

<details>
<summary><strong>Dados e mensageria</strong> · saber o que rodou, o que falhou e o que falta</summary>

- **SQL Server, PostgreSQL, MongoDB e SQLite:** modelagem, consultas, persistência e migração. Uso **EF Core** ou **Dapper** conforme o controle de que a consulta precisa.
- **RabbitMQ, Redis e Bull/BullMQ:** separar trabalho síncrono de jobs, organizar consumidores e pensar em concorrência e tratamento de falhas. Também uso **Hangfire** e **Quartz** em rotinas agendadas.
- **Exemplo público:** [bullMQ para Go](https://github.com/iSherlott/bullMQ), com publicação e consumo de jobs no Redis.

</details>

<details>
<summary><strong>Ferramentas, front-end e entrega</strong> · do primeiro comando à tela em uso</summary>

- **TypeScript e templates:** transformo convenções do time em CLIs e estruturas reutilizáveis, como no [gerador de projetos C#](https://github.com/iSherlott/CLI-No-C_Sharp).
- **Angular, React e Next.js:** trabalho com interfaces e painéis, integração de APIs e fluxos pensados para desktop e celular.
- **Docker/Compose, Kubernetes, Nginx e Azure:** empacotamento, configuração e deploy, com atenção a como validar uma mudança e desfazê-la se necessário.

</details>

<details>
<summary><strong>IA aplicada</strong> · construir modelos e saber quando usar os que já existem</summary>

- **Modelos do zero e chatbots:** no MBA de Chatbot e Inteligência Artificial, o foco foi construir modelos do zero e aplicar IA a bots conversacionais, não apenas escrever prompts para modelos prontos.
- **Python, LLMs e agentes:** em projetos com modelos existentes, construo protótipos de análise, classificação e automação com critérios claros de entrada e saída.
- **Como avalio:** separo o que pode ser sugerido pela IA do que precisa ser checado por regras, dados ou alguém responsável pela decisão.

</details>

## Outros projetos

- **[AnimeHub](https://github.com/iSherlott/AnimeHub):** catálogo, calendário e acompanhamento de animes. Nasceu da vontade de reunir descoberta e acompanhamento no mesmo lugar.
- **[Randomia](https://github.com/iSherlott/Randomia)** e **[LevelG](https://github.com/iSherlott/LevelG):** experimentos com mundos procedurais em 2D, usando C# com MonoGame e Windows Forms, respectivamente.

[Repositórios atualizados recentemente](https://github.com/iSherlott?tab=repositories&sort=updated) · [Atividade pública](https://github.com/iSherlott?tab=overview)

## Formação e contato

**Tecnólogo em Análise e Desenvolvimento de Sistemas** · Universidade Cruzeiro do Sul  
Minha base para entender requisitos, organizar o código e transformar uma necessidade em um sistema que possa evoluir.

**MBA em Chatbot e Inteligência Artificial (BOT Developer & Artificial Intelligence)** · Impacta  
A formação foi voltada a criar modelos do zero e aplicar IA a chatbots. Usar e avaliar modelos existentes é uma habilidade complementar, não o foco do MBA.

[![Formação em um olhar: ADS, MBA e cursos por habilidade](assets/formation-overview.svg)](docs/formacao.md)

[Ver os 35 comprovantes em resumo](docs/formacao.md) · [Arquitetura e IA](docs/formacao.md#arquitetura-ia-e-dados) · [Web e mobile](docs/formacao.md#desenvolvimento-web-e-mobile) · [Testes e entrega](docs/formacao.md#testes-integração-e-entrega)

**Da formação ao código:** [arquitetura .NET](https://github.com/iSherlott/Architecture) · [aplicação full stack](https://github.com/iSherlott/AnimeHub) · [prática de japonês](https://github.com/iSherlott/Sakura-Quiz)

[Conversar no LinkedIn](https://www.linkedin.com/in/sherlott-silva/)

## Currículo para IA

[![Terminal do currículo: habilidades, tags e evidências](assets/profile-index.svg)](profile/README.md)

[Dados em JSON](profile/profile.json) · [Metadados Schema.org em JSON-LD](profile/person.jsonld) · [Como ler os dados](profile/README.md)

As informações separam **formação**, **prática em projetos públicos** e **exercícios didáticos**. Cada insight indica os projetos que dão contexto, sem transformar um curso em experiência de produção.

<details>
<summary><strong>English summary</strong></summary>

I'm a senior software developer focused on backend architecture and practical automation. I turn recurring problems into tools: a Japanese study system for my own practice, a CLI for repetitive code tasks, and workflows for document generation, data migrations and background jobs. My main tools are C#/.NET, Go and TypeScript. My degree is in Systems Analysis and Development, and my MBA in Chatbots and AI focused on building models from scratch, rather than only prompting existing models.

</details>
