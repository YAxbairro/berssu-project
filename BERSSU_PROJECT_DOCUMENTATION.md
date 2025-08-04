# Berssu - Super App de Turismo de Cabo Verde

## Visão Geral do Projeto

O **Berssu** é um super aplicativo de turismo desenvolvido especificamente para Cabo Verde, projetado para conectar turistas com experiências autênticas e negócios locais. O aplicativo segue a proposta de valor única: *"A forma mais autêntica e conectada de viver e reservar Cabo Verde, através dos olhos de quem lá vive."*

## Identidade Visual e Marca

### Paleta de Cores
- **Cores Primárias:**
  - Azul Oceano: `#0077B6` - Representa o oceano que cerca as ilhas
  - Amarelo Sol: `#FFC300` - Evoca o sol tropical e a energia vibrante

- **Cores Secundárias:**
  - Verde Natureza: `#4C956C` - Simboliza a vegetação e natureza das ilhas
  - Preto Vulcânico: `#2C3E50` - Representa as origens vulcânicas das ilhas
  - Bege Areia: `#F4E8D8` - Evoca as praias de areia dourada

### Personalidade da Marca
- **Autêntica:** Celebra o verdadeiro Cabo Verde
- **Vibrante:** Captura a energia contagiante das ilhas
- **Conectada:** Ponte entre viajantes e anfitriões locais
- **Confiável:** Guia seguro e credível
- **Inspiradora:** Desperta o desejo de descoberta

## Público-Alvo

### Persona 1: Sofia, a Exploradora Cultural
- 32 anos, designer gráfica de Berlim
- Procura imersão cultural e experiências autênticas
- Viaja de forma independente, valoriza a autenticidade

### Persona 2: Miguel e Família, os Amantes do Sol e Mar
- 45 anos, gestor de projetos de Lisboa
- Viaja com família, procura segurança e conveniência
- Interessado em explorar cultura local de forma organizada

## Funcionalidades MVP Implementadas

### 1. Feed Social Visual
- **Propósito:** Motor de descoberta e inspiração
- **Características:**
  - Posts visuais de usuários e negócios
  - Sistema de likes e comentários
  - Filtros por localização e interesses
  - Integração com mapa interativo

### 2. Perfis de Negócios Verificados
- **Propósito:** Construir confiança entre turistas e negócios locais
- **Características:**
  - Perfis detalhados com fotos e informações
  - Sistema de avaliações e reviews
  - Processo de verificação
  - Canal de comunicação direta

### 3. Mapa Interativo
- **Propósito:** Ferramenta essencial para descoberta local
- **Características:**
  - Pontos de interesse categorizados
  - Filtros por tipo de estabelecimento
  - Localização de posts do feed social
  - Navegação e direções

### 4. Reservas de Experiências/Excursões
- **Propósito:** Funcionalidade transacional principal
- **Características:**
  - Catálogo de experiências autênticas
  - Sistema de reservas integrado
  - Avaliações e classificações
  - Gestão de disponibilidade

### 5. Sistema de Mensagens Diretas
- **Propósito:** Facilitar comunicação pré-reserva
- **Características:**
  - Chat direto entre usuários e negócios
  - Notificações em tempo real
  - Histórico de conversas

## Arquitetura Técnica

### Frontend
- **Tecnologia:** React com TypeScript
- **Styling:** Tailwind CSS + shadcn/ui
- **Características:**
  - Design responsivo (desktop e mobile)
  - Interface intuitiva baseada na identidade visual
  - Componentes reutilizáveis
  - Estado gerenciado com React hooks

### Backend
- **Tecnologia:** Flask (Python)
- **Banco de Dados:** SQLite (desenvolvimento) / PostgreSQL (produção)
- **Características:**
  - APIs RESTful
  - Autenticação JWT
  - CORS habilitado
  - Modelos de dados relacionais

### Modelos de Dados
- **User:** Informações básicas dos usuários
- **Business:** Perfis de negócios locais
- **Experience:** Catálogo de experiências
- **Booking:** Sistema de reservas
- **Post:** Conteúdo do feed social
- **Message:** Sistema de mensagens
- **Review:** Avaliações e comentários

## Estrutura de Arquivos

```
berssu-app/                 # Frontend React
├── src/
│   ├── assets/            # Logo e recursos visuais
│   ├── components/        # Componentes React
│   ├── App.jsx           # Componente principal
│   └── App.css           # Estilos customizados
└── package.json

berssu-backend/            # Backend Flask
├── src/
│   ├── models/           # Modelos de dados
│   ├── routes/           # Endpoints da API
│   ├── static/           # Arquivos estáticos
│   └── main.py          # Aplicação principal
└── requirements.txt
```

## Funcionalidades Demonstradas

### Interface do Usuário
- ✅ Design responsivo com navegação intuitiva
- ✅ Paleta de cores da marca implementada
- ✅ Logo Berssu integrado
- ✅ Navegação por abas (Feed, Explore, Bookings, Messages, Profile)

### Feed Social
- ✅ Posts visuais com imagens de alta qualidade
- ✅ Informações de localização
- ✅ Sistema de interação (likes, comentários)
- ✅ Perfis de usuários com avatares

### Catálogo de Experiências
- ✅ Cards visuais com informações detalhadas
- ✅ Preços, avaliações e duração
- ✅ Botões de reserva integrados
- ✅ Filtros por localização e categoria

### Backend API
- ✅ Endpoints para todas as funcionalidades MVP
- ✅ Banco de dados estruturado
- ✅ Sistema de relacionamentos entre entidades
- ✅ CORS configurado para integração frontend-backend

## Próximos Passos (Pós-MVP)

### Funcionalidades Futuras
1. **Reservas de Alojamento e Voos** - Integração com APIs externas
2. **Tradução por Voz em Tempo Real** - Quebrar barreiras linguísticas
3. **Criação de Roteiros Personalizados** - Ferramenta de planejamento
4. **Sistema de Pagamentos Avançado** - Múltiplas opções de pagamento

### Melhorias Técnicas
1. **Autenticação Completa** - Sistema de login/registro
2. **Upload de Imagens** - Para posts e perfis
3. **Notificações Push** - Engajamento em tempo real
4. **Otimização de Performance** - Cache e lazy loading

## Modelo de Negócio

### Fontes de Receita
1. **Comissão sobre Reservas** (10-15%)
2. **Planos Premium para Negócios** (subscrição mensal/anual)
3. **Publicidade Segmentada** (anúncios nativos)

### Vantagens Competitivas
- Foco exclusivo em Cabo Verde
- Conteúdo autêntico gerado por locais
- Interface visual atrativa
- Funcionalidades sociais integradas
- Suporte a múltiplas ilhas

## Conclusão

O Berssu representa uma solução completa e inovadora para o turismo em Cabo Verde, combinando tecnologia moderna com autenticidade local. O MVP implementado demonstra todas as funcionalidades essenciais e estabelece uma base sólida para crescimento futuro.

A aplicação está pronta para testes com usuários reais e pode ser facilmente expandida com as funcionalidades planejadas para as próximas fases de desenvolvimento.

