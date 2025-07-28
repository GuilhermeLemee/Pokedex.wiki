Marcos Evolutivos do Projeto
- Configuração Inicial
- Criar o repositório pokedex-151 e inicializar o frontend com Vite + React
- Configurar npm scripts para dev, build e test
- Garantir que BrowserRouter e Routes rodem corretamente em App.jsx
- Componente PokemonCard
- Implementar <PokemonCard id, name, image /> exibindo imagem e nome capitalizado
- Testar import/export e corrigir questões de case sensitivity (acentos, PascalCase)
- Escrever teste unitário com Vitest + Testing Library
- Página Home / Grid de Pokémons
- Criar Home.jsx que consome https://pokeapi.co/api/v2/pokemon?limit=151
- Mapear results para <PokemonCard> com id incremental e URL de sprite
- Tratar loading state e possíveis erros de requisição
- Rotas e Navegação
- No App.jsx, adicionar rota dinâmica /pokemon/:id para detalhes
- Usar <Link> em PokemonCard para navegar sem recarregar a página
- Componente Detail
- Criar Detail.jsx que usa useParams() para capturar id da URL
- Buscar https://pokeapi.co/api/v2/pokemon/${id} e exibir nome, imagem, tipos, altura e peso
- Tratar estados de “carregando” e “erro”
- Testes Automatizados
- Instalar Vitest e Testing Library
- Configurar vitest.config.js e src/setupTests.js com @testing-library/jest-dom
- Escrever testes para PokemonCard e Home
- (Próximo passo) adicionar teste para Detail.jsx e interações de clique
- Estilização e Responsividade
- Definir grid fluido para a listagem de cards (CSS Grid / Flexbox)
- Aplicar estilos à página de detalhe (container, imagem, listas de atributos)
- Garantir que funcione bem em mobile e desktop
- Funcionalidades Avançadas
- Filtrar por nome (barra de busca)
- Paginação ou carregamento “infinite scroll”
- Ordenação (por número, nome ou tipo)
- Favoritos e Persistência
- Permitir marcar/desmarcar pokémons como “favoritos”
- Armazenar no LocalStorage e exibir lista de favoritos
- Testar compromisso de estado vs. armazenamento local
- Deploy & CI/CD
- Fazer build de produção (npm run build)
- Configurar Vercel ou Netlify para deploy automático a cada push
- (Opcional) Criar pipeline de CI que rode testes em PR

Resumo de Aprendizado (Frontend & “Backend”)
1. Ambiente e Ferramentas
- Node.js & npm: gerenciador de pacotes, scripts (dev, build, test).
- Vite: bundler leve, hot-reload instantâneo.
- React: componentes, JSX, ciclo de vida via Hooks.
- Vitest: test runner inspirado no Jest, integrado ao Vite.
- Testing Library: renderização de componentes e consultas semânticas.
- @testing-library/jest-dom: matchers estendidos (toBeInTheDocument, toHaveAttribute).
- React Router: roteamento de SPAs via <BrowserRouter>, <Routes>, <Link>, useParams().
2. Estrutura de Projeto
- src/components: componentes reutilizáveis (PokemonCard.jsx).
- src/pages: vistas de rota (Home.jsx, Detail.jsx).
- src/tests: testes unitários, espelhando a pasta de produção.
- vitest.config.js + src/setupTests.js para setup global de testes.
3. React & Consumo de API
- useState para manter estado de lista, objeto único ou flags de loading.
- useEffect para disparar fetch na montagem do componente ou quando a dependência (id) muda.
- fetch API: requisição GET, res.json(), tratamento de promises.
- PokeAPI: entender endpoints (/pokemon?limit=151, /pokemon/${id}) e formato de response.
- Extração de ID: usar url.split('/').filter(Boolean).pop() ou passar id direto.
4. Componentização e Props
- Props diretas vs. objeto: decidir se o componente recebe um objeto pokemon ou props individuais.
- PascalCase & case sensitivity: nome de arquivo/componente deve bater exatamente com o import.
- Fallbacks: pokemon?.name ou const { name = '' } = pokemon para evitar undefined.
5. Testes e Debug
- Descrever contrato: cada teste deve deixar claro o esperado (imagem, link, texto).
- Queries semânticas: getByRole('img'), getByText('Bulbasaur').
- Matchers: expect(...).toHaveAttribute(), expect(...).toBeInTheDocument().
- Erros comuns: path incorreto, extensão/exact match de case, cache do Vite, matcher não registrado.
- Resolução: instalar jest-dom, configurar setupFiles, usar --clearCache.
6. Boas Práticas
- Modularização: separar lógica de UI (views) de lógica de dados (fetch, state).
- Test-Driven Development (TDD) leve: escrever testes logo após o componente.
- Gestão de estado mínima: cada componente cuida só do que precisa.
- Navegação clara: uso correto de rotas e links para SPAs.
- Deploy automatizado: manter builds verdes e testes passando antes de cada deploy.

Com esse roadmap e esse retrato do que você aprendeu, você tem um plano claro de onde veio, onde está e pra onde vai. Próximos desafios? Testar Detail.jsx, criar busca/paginação, persistir favoritos e mandar pro mundo com um deploy bonitão. 🚀

