# Roadmap: Python + TypeScript

Plano para ir do zero a desenvolvedor full stack com IA, no seu ritmo. Aqui você avança por **critério de conclusão**, não por calendário: só passa para a próxima fase quando o checkpoint estiver cumprido.

**Regra de ouro:** 30% teoria, 70% prática. Cada fase termina com um projeto. Sem projeto, a fase não acabou.

**Regra de continuidade:** estude com frequência, mesmo que pouco por dia. Constância importa mais do que sessões longas e raras.

---

## Visão geral

| Fase | Foco | Projeto final |
|---|---|---|
| 0 | Ferramentas e mentalidade | Repositório no GitHub |
| 1 | Python básico | Jogo de terminal |
| 2 | Python intermediário | Gerenciador de tarefas CLI |
| 3 | Python aplicado: APIs e automação (dados é opcional) | API REST completa |
| 4 | HTML e CSS | Página responsiva |
| 5 | JavaScript e TypeScript | App de clima / filmes |
| 6 | Front-end com React + TypeScript | Dashboard interativo |
| 7 | Full stack: unindo tudo | SaaS simples |
| 8 | IA aplicada (aprofundamento) | App com IA integrada |
| 9 | Portfólio, deploy e carreira | Portfólio publicado |

**Trilhas paralelas (do começo ao fim):**
- **Algoritmos:** a partir da Fase 2, resolva 2 a 3 problemas por semana (Exercism, NeetCode, LeetCode). Não deixe para o fim.
- **Git:** use em todo projeto, desde a Fase 0.

---

## Fase 0: Preparação

**Objetivo:** ambiente pronto e hábito criado.

- [ ] Instalar Python 3.12+ e Node.js (LTS)
- [ ] Configurar VS Code (extensões: Python, Pylance, ESLint, Prettier)
- [ ] Criar conta no GitHub e aprender o básico de Git: `init`, `add`, `commit`, `push`, `branch`, `merge`, `pull request`
- [ ] Aprender a usar ambientes virtuais (`venv`) e gerenciadores (`pip`, `npm`)
- [ ] Definir um horário recorrente de estudo

**Entregável:** primeiro repositório com um README.

---

## Fase 1: Python básico

**Conceitos**
- Variáveis, tipos (`int`, `float`, `str`, `bool`)
- Entrada e saída (`input`, `print`, f-strings)
- Condicionais (`if`, `elif`, `else`)
- Laços (`for`, `while`, `range`)
- Listas, tuplas, dicionários e sets
- Funções, parâmetros, retorno, `*args` e `**kwargs`
- Tratamento de erros (`try`, `except`, `finally`)
- Módulos e imports

**Exercícios**
- FizzBuzz, fatorial, Fibonacci
- Verificador de palíndromo
- Contador de palavras em um texto
- Calculadora de IMC e de juros

**Projetos**
1. **Jogo de adivinhação:** o computador sorteia um número, você tenta acertar.
2. **Forca ou Pedra, Papel e Tesoura** no terminal.
3. **Agenda de contatos** em memória (dicionários e listas).

**Recursos:** documentação oficial do Python, *Automate the Boring Stuff with Python* (gratuito online), Curso em Vídeo (Python, em português), Exercism e HackerRank.

**Avance quando:** conseguir escrever os três projetos sem copiar a solução.

---

## Fase 2: Python intermediário

**Conceitos**
- Programação orientada a objetos: classes, herança, polimorfismo, `@property`, dataclasses
- Leitura e escrita de arquivos: texto, CSV, JSON
- List/dict comprehensions
- Funções lambda, `map`, `filter`, `sorted` com `key`
- Geradores e iteradores
- Decoradores
- Type hints (`list[str]`, `Optional`, `dict[str, int]`)
- `pathlib`, `datetime`, `collections`
- Testes com **pytest**
- Boas práticas: PEP 8, `ruff` ou `black`, docstrings

**Algoritmos (início da trilha paralela):** listas, pilhas, filas, hash maps e noção de Big O.

**Projetos**
1. **Gerenciador de tarefas CLI:** adicionar, listar, concluir e remover tarefas, salvando em JSON. Use classes e testes com pytest.
2. **Organizador de arquivos:** script que separa uma pasta bagunçada por tipo de arquivo.
3. **Controle financeiro:** lê um CSV de gastos e mostra totais por categoria.

**Avance quando:** conseguir escrever um programa de 200 linhas dividido em módulos, com testes e type hints.

---

## Fase 3: Python aplicado

Foco principal em **APIs e back-end**. Automação é complemento. Dados só entra se você quiser seguir por IA e dados.

### 3.1 APIs e back-end (prioridade)
- Como a web funciona: HTTP, métodos, status codes, JSON
- **FastAPI**: rotas, validação com Pydantic, injeção de dependência
- Autenticação com JWT
- Persistência com **SQLAlchemy** (ORM) e migrações com Alembic
- Documentação automática (Swagger)
- Variáveis de ambiente e configuração

### 3.2 Automação e scraping
- `requests` e `httpx` para consumir APIs
- `BeautifulSoup` e `Playwright` para raspar sites (respeite os termos de uso e o `robots.txt`)
- Agendamento de tarefas
- Envio de e-mails e mensagens (Telegram, Discord)

### 3.3 Dados (opcional)
- **pandas** e **numpy**: limpeza, filtros, agrupamentos
- **matplotlib** ou **plotly** para gráficos
- Jupyter Notebook

**Projetos**
1. **API REST de uma biblioteca ou loja** com cadastro, login, CRUD e documentação.
2. **Bot de monitoramento** que avisa no Telegram quando algo muda (preço, vaga, cotação).
3. **Mini-projeto com IA:** um script que chama uma API de LLM para resumir textos ou classificar mensagens. É simples e motiva muito. O aprofundamento vem na Fase 8.
4. *(Opcional)* **Análise de um dataset real** (Kaggle) com gráficos e conclusões.

**Avance quando:** a API estiver no GitHub, com README, testes e instruções de uso.

---

## Fase 4: HTML e CSS

Esta fase tem peso próprio porque o front-end depende dela.

- HTML semântico, formulários e acessibilidade básica
- CSS: seletores, box model, cores, tipografia
- Flexbox e Grid
- Responsividade (media queries, mobile first)
- Ferramentas de desenvolvedor do navegador

**Projetos**
1. **Página pessoal** responsiva, sem frameworks.
2. **Clone estático** de uma página simples (landing page, cardápio, blog).

**Avance quando:** sua página se adaptar bem ao celular e ao desktop.

---

## Fase 5: JavaScript e TypeScript

### 5.1 JavaScript moderno
- Variáveis (`let`, `const`), tipos, operadores
- Funções, arrow functions, escopo, closures
- Arrays e objetos: `map`, `filter`, `reduce`, destructuring, spread
- Módulos (`import` / `export`)
- **Assincronismo:** callbacks, Promises, `async/await`, `fetch`
- DOM: seleção, eventos, manipulação de elementos

### 5.2 TypeScript
- Tipos básicos, `interface`, `type`, unions, intersections
- Generics
- Narrowing e type guards
- Utility types: `Partial`, `Pick`, `Omit`, `Record`
- Configuração do `tsconfig.json`
- Tipagem de funções assíncronas e respostas de API
- Validação de dados com **Zod**

**Projetos**
1. **App de clima ou filmes:** consome uma API pública, com busca e tratamento de erros.
2. **Lista de tarefas** em TypeScript puro com DOM.
3. **Calculadora e conversor de moedas** tipados.

**Dica:** escreva o mesmo programa em Python e em TypeScript para fixar as diferenças.

**Recursos:** javascript.info, documentação do TypeScript, *Total TypeScript* (Matt Pocock, conteúdo gratuito), freeCodeCamp.

**Avance quando:** conseguir fazer uma chamada de API tipada, validada com Zod, com tratamento de erro.

---

## Fase 6: Front-end com React + TypeScript

**Conceitos**
- Componentes, props, estado (`useState`), efeitos (`useEffect`)
- Hooks essenciais: `useRef`, `useMemo`, `useCallback`, hooks customizados
- Rotas com **React Router**
- Formulários com **React Hook Form** + Zod
- Busca de dados com **TanStack Query**
- Estilização com **Tailwind CSS**
- Gerenciamento de estado (Context API, Zustand)
- Vite como ferramenta de build
- Introdução ao **Next.js** (rotas, SSR, server components)
- Testes com Vitest e Testing Library

**Projetos**
1. **Dashboard interativo** com gráficos, filtros e tema claro/escuro.
2. **Clone simplificado** de uma interface conhecida (Trello, Notion, Spotify).
3. **Site de portfólio pessoal** em Next.js.

**Avance quando:** tiver uma aplicação responsiva, tipada, sem erros de TypeScript e publicada online.

---

## Fase 7: Full stack, unindo tudo

Agora Python e TypeScript trabalham juntos. Esta é a fase mais densa: divida em etapas e não tenha pressa.

**Arquitetura sugerida**
- **Front-end:** Next.js ou React + TypeScript + Tailwind
- **Back-end:** FastAPI (Python)
- **Banco de dados:** relacional, com ORM
- **Auth:** JWT ou OAuth (login com Google/GitHub)
- **Deploy:** front na Vercel, back em Render, Railway ou Fly.io

**Etapas sugeridas**
1. Comunicação front ↔ back: CORS, tokens, tratamento de erros, tipos TypeScript gerados a partir do OpenAPI do FastAPI
2. Docker e Docker Compose
3. CI/CD com GitHub Actions, variáveis de ambiente e segredos
4. Logs, monitoramento básico e tratamento de falhas
5. Cache e filas (conceito, Redis)
6. Segurança: XSS, CSRF, hash de senhas, rate limiting

**Projeto principal: SaaS simples (escolha um)**
- Gerenciador de projetos e tarefas com equipes
- Plataforma de agendamento (barbearia, clínica)
- Controle financeiro pessoal com gráficos
- Encurtador de links com estatísticas de acesso

Requisitos mínimos: cadastro e login, CRUD completo, dashboard, testes, Docker, deploy e README profissional.

**Avance quando:** o SaaS estiver no ar, com login funcionando e README claro.

---

## Fase 8: IA aplicada (aprofundamento)

Você já fez um mini-projeto na Fase 3. Agora vai além.

**Conceitos**
- Como funcionam LLMs: tokens, contexto, temperatura
- Prompt engineering
- Consumir APIs de IA em Python e TypeScript
- Respostas em streaming no front-end
- Saídas estruturadas (JSON validado com Pydantic e Zod)
- Tool use (chamada de funções)
- **RAG:** embeddings, busca semântica, base vetorial
- Agentes simples e fluxos com múltiplos passos
- Custos, limites de uso e boas práticas de segurança (incluindo prompt injection)

**Projetos**
1. **Chatbot com streaming** e histórico de conversa.
2. **Assistente de documentos:** o usuário envia PDFs e faz perguntas sobre eles (RAG).
3. **Automação inteligente:** resume e-mails, classifica tickets ou extrai dados de notas fiscais.

**Dica:** adicione uma funcionalidade de IA ao SaaS da Fase 7. Isso destaca muito o portfólio.

---

## Fase 9: Portfólio, deploy e carreira

**Portfólio**
- 3 a 5 projetos bem apresentados, cada um com:
  - README com capturas de tela, tecnologias e como rodar
  - Link do projeto no ar
  - Explicação do problema que resolve
- Site pessoal com bio, projetos e contatos
- GitHub ativo e organizado (commits claros, branches, PRs)

**Fundamentos que entrevistas cobram** (você já vem praticando na trilha paralela)
- Estruturas de dados: listas, pilhas, filas, hash maps, árvores, grafos
- Algoritmos: busca, ordenação, recursão, complexidade (Big O)
- Design básico de sistemas (escalabilidade, cache, filas)
- Padrões de projeto mais comuns e princípios SOLID

**Carreira**
- LinkedIn otimizado e currículo de uma página
- Contribuir para projetos open source (comece por documentação e *good first issues*)
- Participar de comunidades, meetups e hackathons
- Treinar entrevistas técnicas e comportamentais
- Candidatar-se mesmo sem se sentir 100% pronto

---

## Rotina flexível

Não há grade fixa. Uma estrutura simples que funciona:

- **Dias de estudo:** teoria curta + exercícios
- **Dia de revisão:** corrigir erros e refazer o que travou
- **Dia de projeto:** bloco mais longo no projeto da fase
- **Algoritmos:** 2 a 3 problemas por semana, a partir da Fase 2
- **Descanso:** pelo menos um dia sem estudar

---

## Erros comuns a evitar

- **Tutorial hell:** assistir sem construir. Pare o vídeo e escreva o código sozinho.
- **Pular fundamentos** e ir direto para frameworks.
- **Mudar de linguagem ou curso toda semana.**
- **Copiar e colar sem entender.** Explique cada linha em voz alta.
- **Não usar Git** desde o começo.
- **Perfeccionismo:** publique primeiro, melhore depois.
- **Estudar sozinho demais:** mostre seu código, peça revisão, ajude outros.
- **Avançar de fase sem cumprir o checkpoint.**

---

## Checklist final

- [ ] Escrevo Python com classes, testes e type hints
- [ ] Construo APIs com FastAPI e banco de dados
- [ ] Escrevo HTML e CSS responsivos
- [ ] Escrevo TypeScript sem recorrer a `any`
- [ ] Faço interfaces em React com Next.js e Tailwind
- [ ] Integro front e back com autenticação
- [ ] Faço deploy com Docker e CI/CD
- [ ] Integro IA em aplicações reais
- [ ] Tenho 3+ projetos publicados e documentados
- [ ] Resolvo problemas básicos de algoritmos com regularidade
- [ ] Meu GitHub e LinkedIn estão atualizados

---

## Depois deste roadmap

Escolha um caminho para se aprofundar:

- **Full stack:** Next.js avançado, arquitetura de back-end, filas e mensageria
- **IA e dados:** machine learning, PyTorch, MLOps, agentes
- **Back-end e cloud:** adicionar Go, Kubernetes, observabilidade, AWS ou GCP
- **Produto próprio:** transformar seu SaaS em um negócio real

Bons estudos! Consistência vence talento.
