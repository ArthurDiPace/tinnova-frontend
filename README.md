# Tinnova Veículos - Frontend

Frontend da aplicação de gestão de veículos desenvolvida com Vue.js e Vuetify.

## Funcionalidades

### Dashboard
- **Estatísticas em tempo real** de veículos e marcas
- **Cards visuais** com contadores principais
- **Gráficos de distribuição** por década e fabricante
- **Barras de progresso** para visualização proporcional

### Gestão de Veículos
- **Listagem completa** com busca e filtros
- **Cadastro de novos veículos** com validação
- **Edição de veículos** existentes
- **Exclusão lógica** com confirmação
- **Status de venda** (vendido/não vendido)
- **Relacionamento com marcas** (dropdown de seleção)

### Gestão de Marcas
- **Listagem de marcas** com busca
- **Cadastro de novas marcas**
- **Edição de marcas** existentes
- **Ativação/desativação** de marcas
- **Exclusão lógica** com confirmação

## Tecnologias

- **Vue.js 2.x** - Framework JavaScript progressivo
- **Vuetify 2.x** - Framework de componentes Material Design
- **Vue Router** - Roteamento oficial do Vue.js
- **Axios** - Cliente HTTP para requisições à API
- **ESLint** - Linter para qualidade do código

## Estrutura do Projeto

```
src/
├── components/          # Componentes reutilizáveis
│   ├── Dashboard.vue   # Dashboard principal
│   ├── PromptDialog.vue # Diálogo de prompt
│   └── ConfirmDialog.vue # Diálogo de confirmação
├── layout/             # Componentes de layout
│   ├── SApp.vue        # Aplicação principal
│   ├── SToolbar.vue    # Barra de navegação
│   └── SPagebar.vue    # Cabeçalho de página
├── views/              # Páginas da aplicação
│   ├── Dashboard.vue   # Página do dashboard
│   ├── veiculo/        # Páginas de veículos
│   │   ├── VeiculoList.vue
│   │   ├── VeiculoCreate.vue
│   │   └── VeiculoEdit.vue
│   └── marca/          # Páginas de marcas
│       ├── MarcaList.vue
│       ├── MarcaCreate.vue
│       └── MarcaEdit.vue
├── services/           # Serviços e APIs
│   ├── base.js        # Configuração do Axios
│   └── generic.service.js # Serviço genérico CRUD
├── mixins/            # Mixins compartilhados
│   └── GenericMixin.vue # Métodos comuns
├── common/            # Configurações comuns
│   └── endpoints.js   # Endpoints da API
└── router/            # Configuração de rotas
    └── index.js       # Definição das rotas
```

## Instalação e Configuração

### Pré-requisitos
- **Node.js**: versão 14.x ou superior (recomendado: 16.x LTS)
- **npm**: versão 6.x ou superior
- **Vue CLI**: versão 4.x (para Vue 2)
- **Git**: para clonar o repositório

#### **Verificação das Versões:**
```bash
# Verifique se o Node.js está instalado
node --version

# Verifique se o npm está instalado
npm --version

# Verifique se o Vue CLI está instalado
vue --version

# Se não tiver Vue CLI, instale:
npm install -g @vue/cli@4
```

### Instalação
```bash
# Clone o repositório
git clone <url-do-repositorio>

# Entre na pasta do frontend
cd tinnova-frontend

# Instale as dependências
npm install
```

### Configuração Importante - Seleção do Vue

Durante a instalação com `npm install`, o Vue CLI pode solicitar algumas escolhas de configuração. **É fundamental selecionar as opções corretas** para este projeto:

#### **Passo a Passo da Instalação:**

1. **Execute `npm install`**
2. **Se aparecer a tela de configuração do Vue CLI, escolha:**
   - **Vue version**: `2.x` (**OBRIGATÓRIO** - não escolha Vue 3)
   - **Babel**: `Yes` (para compatibilidade)
   - **Router**: `Yes` (já está configurado no projeto)
   - **Vuex**: `No` (não estamos usando)
   - **CSS Pre-processors**: `No` (usando Vuetify)
   - **Linter / Formatter**: `Yes` (ESLint + Prettier)
   - **Unit Testing**: `No` (opcional)
   - **E2E Testing**: `No` (opcional)
   - **Config file**: `Yes` (vue.config.js)

#### **Se não aparecer a tela de configuração:**
O projeto já está configurado corretamente e você pode prosseguir normalmente.

#### **Verificação da Versão:**
Após a instalação, verifique se está usando Vue 2:
```bash
# Verifique a versão do Vue no package.json
cat package.json | grep "vue"

# Ou execute no terminal
npm list vue
```

### Configuração
1. **Configure a API Backend**: Certifique-se de que o backend Django está rodando
2. **Variáveis de Ambiente**: Configure as URLs da API criando o arquivo `.env.local`
3. **Porta**: Por padrão, o frontend roda na porta 8080

#### **Configuração das Variáveis de Ambiente:**

1. **Copie o arquivo de exemplo:**
```bash
cp .env.local.example .env.local
```

2. **Edite o arquivo `.env.local` com suas configurações:**
```bash
# Exemplo de configuração para desenvolvimento local
VUE_APP_API_URL=http://localhost:8000/
VUE_APP_VERSION=$npm_package_version
```

3. **Principais variáveis a configurar:**
   - `VUE_APP_API_URL`: URL da sua API Django (ex: http://localhost:8000/)
   - `VUE_APP_VERSION`: Versão da aplicação (pode usar $npm_package_version)
   - `NODE_ENV`: Ambiente (development, production, staging)

#### **Importante:**
- O arquivo `.env.local` **NÃO** deve ser commitado no Git
- Ele já está incluído no `.gitignore`
- Use `.env.local.example` como referência para suas configurações

#### **Como usar as variáveis no código:**
```javascript
// As variáveis são acessíveis através de process.env
const apiUrl = process.env.VUE_APP_API_URL
const appVersion = process.env.VUE_APP_VERSION

// Exemplo de uso no axios
axios.defaults.baseURL = process.env.VUE_APP_API_URL
```

#### **Estrutura de arquivos de ambiente:**
```
tinnova-frontend/
├── .env.local.example    # Arquivo de exemplo (commitado)
├── .env.local           # Suas configurações (NÃO commitado)
```

### Execução
```bash
# Desenvolvimento (com hot-reload)
npm run serve

# Build para produção
npm run build

# Lint e correção automática
npm run lint --fix
```

## Rotas da Aplicação

- **`/`** - Dashboard principal
- **`/veiculo`** - Lista de veículos
- **`/veiculo/cadastrar`** - Cadastro de veículo
- **`/veiculo/:id`** - Edição de veículo
- **`/marca`** - Lista de marcas
- **`/marca/cadastrar`** - Cadastro de marca
- **`/marca/:id`** - Edição de marca

## Componentes Principais

### Dashboard
- **Cards de estatísticas** com contadores principais
- **Gráficos de distribuição** por década e fabricante
- **Atualização automática** dos dados

### VeiculoList
- **Tabela responsiva** com dados dos veículos
- **Busca e filtros** em tempo real
- **Ações CRUD** (criar, editar, excluir)
- **Status visual** de venda

### MarcaList
- **Lista de marcas** com busca
- **Gerenciamento de status** ativo/inativo
- **Operações CRUD** completas

## Design System

### Cores
- **Azul-acinzentado**: Veículos não vendidos
- **Verde**: Registros da semana
- **Laranja**: Total de veículos
- **Roxo**: Total de marcas

### Componentes
- **Cards**: Para estatísticas principais
- **Chips**: Para indicadores e status
- **Barras de progresso**: Para distribuições
- **Ícones Material Design**: Para melhor UX

## API Integration

### Endpoints Utilizados
- `GET /api/veiculo/` - Lista de veículos
- `POST /api/veiculo/` - Criação de veículo
- `PUT /api/veiculo/{id}/` - Atualização de veículo
- `PATCH /api/veiculo/{id}/` - Atualização de veículo
- `DELETE /api/veiculo/{id}/` - Exclusão de veículo
- `GET /api/marca/` - Lista de marcas
- `POST /api/marca/` - Criação de marca
- `PUT /api/marca/{id}/` - Atualização de marca
- `PATCH /api/marca/{id}/` - Atualização de marca
- `DELETE /api/marca/{id}/` - Exclusão de marca

### Filtros Suportados
- **Veículos**: `vendido`, `excluido`, `ano`, `marca`
- **Marcas**: `nome`, `ativo`

## Deploy

### Build de Produção
```bash
npm run build
```

### Servidor Web
O build gera arquivos estáticos que podem ser servidos por qualquer servidor web:
- Nginx
- Apache
- Serviços de CDN (Vercel, Netlify, etc.)

## Troubleshooting

### Problemas Comuns
1. **Erro de CORS**: Verifique se o backend está configurado corretamente
2. **Componente não registrado**: Verifique se o componente foi importado e registrado
3. **Rota não encontrada**: Verifique a ordem das rotas no router
4. **Erro de compatibilidade Vue**: Certifique-se de que está usando Vue 2.x
5. **Problemas com Vuetify**: Verifique se a versão é compatível com Vue 2
6. **Variáveis de ambiente não carregadas**: Verifique se o arquivo `.env.local` existe
7. **API não conecta**: Verifique a URL no `.env.local` e se o backend está rodando

### Problemas de Versão do Vue

#### **Erro: "Vue 3 detected" ou incompatibilidade:**
```bash
# Remova node_modules e package-lock.json
rm -rf node_modules package-lock.json

# Limpe o cache do npm
npm cache clean --force

# Reinstale especificando Vue 2
npm install vue@^2.6.0
npm install
```

#### **Erro: "Vuetify not compatible":**
```bash
# Instale a versão correta do Vuetify para Vue 2
npm install vuetify@^2.6.0
```

#### **Verificação de Compatibilidade:**
```bash
# Verifique as versões instaladas
npm list vue
npm list vuetify
npm list vue-router

# Deve mostrar:
# ├── vue@2.6.x
# ├── vuetify@2.6.x
# └── vue-router@3.x.x

### 🔧 Problemas de Configuração de Ambiente

#### **Erro: "Variáveis de ambiente não encontradas":**
```bash
# Verifique se o arquivo .env.local existe
ls -la .env.local

# Se não existir, copie do exemplo
cp .env.local.example .env.local

# Edite com suas configurações
nano .env.local
```

#### **Erro: "API não conecta" ou "CORS":**
```bash
# Verifique se o backend está rodando
curl http://localhost:8000/api/

# Verifique a URL no .env.local
cat .env.local | grep VUE_APP_API_URL

# Reinicie o servidor de desenvolvimento após mudanças
npm run serve
```

#### **Verificação das variáveis carregadas:**
```bash
# No console do navegador, verifique:
console.log('API URL:', process.env.VUE_APP_API_URL)
console.log('Version:', process.env.VUE_APP_VERSION)

# Ou adicione no seu código para debug
console.log('Environment:', process.env.NODE_ENV)
```

### Logs de Debug
- Use `console.log()` para debug no navegador
- Verifique o console do navegador para erros
- Use Vue DevTools para inspecionar componentes

## Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

