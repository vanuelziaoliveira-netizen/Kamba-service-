# Kamba-service-
Kamba, é uma site que ajuda as pessoas a localizarem e contratarem os melhores profissionais de diversas áreas de maneira simples e rápida 
<!DOCTYPE html>
<html lang="pt-AO">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kamba — Curadoria de Serviços | Luanda</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Tipografia Editorial: Cormorant Garamond & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            royal: {
              DEFAULT: '#133829',
              deep: '#0C261B',
              light: '#1E4F3B',
              soft: '#E7EFEA'
            },
            bridal: '#FAF7F2',
            beige: {
              DEFAULT: '#EFE8DC',
              deep: '#E1D6C4',
              soft: '#F5F0E6'
            },
            nude: {
              DEFAULT: '#8C6249',
              light: '#A87B60',
              dark: '#6E4B36'
            },
            obsidian: '#111111'
          },
          fontFamily: {
            serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
            sans: ['"Plus Jakarta Sans"', 'system-ui', '-apple-system', 'sans-serif']
          },
          boxShadow: {
            'atelier': '0 24px 60px -20px rgba(19, 56, 41, 0.16)',
            'card': '0 12px 32px -14px rgba(17, 17, 17, 0.08)',
            'drawer': '-24px 0 60px -15px rgba(17, 17, 17, 0.25)',
            'obsidian': '0 24px 60px -20px rgba(17, 17, 17, 0.4)'
          }
        }
      }
    }
  </script>

  <style>
    html { scroll-behavior: smooth; }
    body {
      background-color: #FAF7F2;
      color: #111111;
      font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
      -webkit-font-smoothing: antialiased;
    }
    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-editorial {
      animation: fadeSlideUp 0.38s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    .architectural-grid {
      background-image:
        linear-gradient(to right, rgba(140, 98, 73, 0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(140, 98, 73, 0.06) 1px, transparent 1px);
      background-size: 32px 32px;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-bridal text-obsidian selection:bg-royal selection:text-bridal">

  <!-- ===================================================================== -->
  <!-- CABEÇALHO EDITORIAL MULTI-SALAS (SEM ACESSO PÚBLICO À GESTORA)        -->
  <!-- ===================================================================== -->
  <header class="sticky top-0 z-40 bg-bridal/95 backdrop-blur-xl border-b border-beige-deep/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-10">
      <div class="flex items-center justify-between h-20">
        <!-- Logótipo Kamba (5 cliques rápidos abrem a Área Privada da Gestora) -->
        <div class="flex items-center gap-3.5">
          <button type="button" onclick="handleSecretLogoTap()" aria-label="Kamba"
            class="w-11 h-11 rounded-2xl bg-royal text-bridal flex items-center justify-center font-serif text-2xl font-semibold italic tracking-tight shadow-sm hover:bg-royal-deep transition-colors select-none cursor-pointer">
            K
          </button>
          <button type="button" onclick="enterRoom('portal')" class="leading-none text-left focus:outline-none">
            <div class="flex items-center gap-2">
              <span class="font-serif text-2xl sm:text-[28px] font-semibold tracking-tight text-royal">Kamba</span>
              <span class="hidden sm:inline-block text-[10px] uppercase tracking-[0.22em] text-nude font-semibold border-l border-beige-deep pl-2">
                Luanda
              </span>
            </div>
            <p class="text-[11px] text-neutral-500 mt-1 hidden sm:block">Curadoria de Serviços • Plataforma Multi-Salas</p>
          </button>
        </div>

        <!-- Seletor de Salas Públicas -->
        <nav class="hidden md:flex items-center gap-1.5 bg-beige/70 p-1.5 rounded-full border border-beige-deep/70">
          <button type="button" data-room-nav="portal" onclick="enterRoom('portal')"
            class="room-nav-pill px-4 py-2 rounded-full text-xs font-semibold tracking-wide transition-all flex items-center gap-2">
            <i data-lucide="compass" class="w-3.5 h-3.5"></i>
            Portal de Entrada
          </button>
          <button type="button" data-room-nav="client" onclick="enterRoom('client')"
            class="room-nav-pill px-4 py-2 rounded-full text-xs font-semibold tracking-wide transition-all flex items-center gap-2">
            <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
            Sala dos Clientes
          </button>
          <button type="button" data-room-nav="professional" onclick="enterRoom('professional')"
            class="room-nav-pill px-4 py-2 rounded-full text-xs font-semibold tracking-wide transition-all flex items-center gap-2">
            <i data-lucide="briefcase" class="w-3.5 h-3.5"></i>
            Sala dos Profissionais
          </button>
        </nav>

        <!-- Indicador de Moeda Oficial -->
        <div class="flex items-center gap-2 text-[11px] font-semibold text-nude-dark">
          <span class="px-3 py-1.5 rounded-full bg-beige/80 border border-beige-deep flex items-center gap-1.5">
            <span class="w-1.5 h-1.5 rounded-full bg-royal"></span>
            AOA • Luanda
          </span>
        </div>
      </div>

      <!-- Navegação Mobile -->
      <div class="flex md:hidden items-center gap-1.5 pb-3 overflow-x-auto">
        <button type="button" data-room-nav="portal" onclick="enterRoom('portal')"
          class="room-nav-pill flex-1 py-2 px-3 rounded-full text-xs font-semibold text-center whitespace-nowrap">
          Entrada
        </button>
        <button type="button" data-room-nav="client" onclick="enterRoom('client')"
          class="room-nav-pill flex-1 py-2 px-3 rounded-full text-xs font-semibold text-center whitespace-nowrap">
          Clientes
        </button>
        <button type="button" data-room-nav="professional" onclick="enterRoom('professional')"
          class="room-nav-pill flex-1 py-2 px-3 rounded-full text-xs font-semibold text-center whitespace-nowrap">
          Profissionais
        </button>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- CONTEÚDO PRINCIPAL (ARQUITETURA DE SALAS)                             -->
  <!-- ===================================================================== -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-10 py-8 sm:py-12">

    <!-- =================================================================== -->
    <!-- SALA 0: PORTAL DE ENTRADA (DIVISÃO CLARA CLIENTES vs PROFISSIONAIS) -->
    <!-- =================================================================== -->
    <section id="room-portal" class="room-view animate-editorial space-y-12">
      <!-- Cabeçalho Editorial -->
      <div class="text-center max-w-3xl mx-auto space-y-4 pt-2">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-beige border border-beige-deep text-[11px] uppercase tracking-[0.22em] text-nude-dark font-semibold">
          <span class="w-1.5 h-1.5 rounded-full bg-royal"></span>
          Plataforma Oficial • Luanda, Angola
        </div>
        <h1 class="font-serif text-4xl sm:text-6xl lg:text-[64px] font-medium text-royal leading-[1.04] tracking-tight">
          Excelência verificada, <span class="italic text-nude">em cada serviço contratado.</span>
        </h1>
        <p class="text-sm sm:text-base text-neutral-600 leading-relaxed max-w-2xl mx-auto">
          Selecione o seu perfil de acesso. A Kamba opera em ambiente de produção com verificação documental rigorosa, liquidação segura em Kwanzas (AOA) na conta oficial da empresa e repasse direto aos especialistas aprovados.
        </p>
      </div>

      <!-- Dois Grandes Cartões Arquitetónicos de Divisão -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-stretch">
        <!-- Cartão 1: Sala dos Clientes -->
        <div class="relative overflow-hidden rounded-[2.25rem] bg-royal text-bridal p-8 sm:p-12 shadow-atelier flex flex-col justify-between group">
          <div class="absolute -right-20 -top-20 w-72 h-72 rounded-full bg-royal-light/40 blur-3xl pointer-events-none"></div>
          <div class="relative z-10 space-y-6">
            <div class="flex items-center justify-between">
              <span class="px-3.5 py-1 rounded-full bg-bridal/10 border border-bridal/15 text-[11px] uppercase tracking-[0.2em] text-beige font-semibold">
                Sala 01 • Contratação
              </span>
              <div class="w-12 h-12 rounded-2xl bg-bridal/10 border border-bridal/15 flex items-center justify-center text-beige">
                <i data-lucide="sparkles" class="w-6 h-6"></i>
              </div>
            </div>

            <div class="space-y-3">
              <h2 class="font-serif text-3xl sm:text-5xl font-medium leading-tight">
                Sala dos Clientes
              </h2>
              <p class="text-sm text-beige/85 leading-relaxed">
                Explore o catálogo curado de especialistas aprovados em Luanda, consulte preços transparentes em Kwanzas (AOA), efetue o pagamento diretamente para a conta oficial da Kamba e acompanhe as suas reservas em tempo real.
              </p>
            </div>

            <ul class="space-y-2.5 text-xs text-beige/90 pt-2 border-t border-bridal/15">
              <li class="flex items-center gap-2.5">
                <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-300 shrink-0"></i>
                <span>Apenas profissionais auditados (BI, NIF e Currículo .PDF)</span>
              </li>
              <li class="flex items-center gap-2.5">
                <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-300 shrink-0"></i>
                <span>Multicaixa Express, IBAN AO06, Conta Bancária e Referência</span>
              </li>
              <li class="flex items-center gap-2.5">
                <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-300 shrink-0"></i>
                <span>Rastreamento imediato por código de reserva</span>
              </li>
            </ul>
          </div>

          <div class="relative z-10 pt-8 mt-8 border-t border-bridal/15 flex items-center justify-between gap-4">
            <div class="text-xs text-beige/75">
              <span id="portal-approved-count" class="font-bold text-bridal">0</span> especialistas ativos no catálogo
            </div>
            <button type="button" onclick="enterRoom('client')"
              class="px-7 py-4 rounded-2xl bg-bridal hover:bg-beige text-royal text-xs font-bold uppercase tracking-wider transition-all flex items-center gap-2 shadow-sm">
              Entrar como Cliente
              <i data-lucide="arrow-right" class="w-4 h-4"></i>
            </button>
          </div>
        </div>

        <!-- Cartão 2: Sala dos Profissionais -->
        <div class="relative overflow-hidden rounded-[2.25rem] bg-beige/80 architectural-grid border border-beige-deep text-obsidian p-8 sm:p-12 shadow-card flex flex-col justify-between group">
          <div class="relative z-10 space-y-6">
            <div class="flex items-center justify-between">
              <span class="px-3.5 py-1 rounded-full bg-bridal border border-beige-deep text-[11px] uppercase tracking-[0.2em] text-nude-dark font-semibold">
                Sala 02 • Especialistas
              </span>
              <div class="w-12 h-12 rounded-2xl bg-royal text-bridal flex items-center justify-center shadow-xs">
                <i data-lucide="briefcase" class="w-6 h-6"></i>
              </div>
            </div>

            <div class="space-y-3">
              <h2 class="font-serif text-3xl sm:text-5xl font-medium text-royal leading-tight">
                Sala dos Profissionais
              </h2>
              <p class="text-sm text-neutral-700 leading-relaxed">
                Crie a sua conta profissional, submeta o seu dossiê documental (Fotografia, BI e Currículo estritamente em .PDF) para aprovação da gestora e acompanhe os seus serviços contratados e repasses líquidos em Kwanzas.
              </p>
            </div>

            <ul class="space-y-2.5 text-xs text-neutral-700 pt-2 border-t border-beige-deep">
              <li class="flex items-center gap-2.5">
                <i data-lucide="file-check-2" class="w-4 h-4 text-royal shrink-0"></i>
                <span>Registo individual com senha própria e dossiê codificado</span>
              </li>
              <li class="flex items-center gap-2.5">
                <i data-lucide="wallet" class="w-4 h-4 text-royal shrink-0"></i>
                <span>Definição do seu valor líquido por serviço e conta de repasse</span>
              </li>
              <li class="flex items-center gap-2.5">
                <i data-lucide="activity" class="w-4 h-4 text-royal shrink-0"></i>
                <span>Painel interno com parecer da gestora e extrato de repasses</span>
              </li>
            </ul>
          </div>

          <div class="relative z-10 pt-8 mt-8 border-t border-beige-deep flex flex-wrap items-center justify-between gap-3">
            <button type="button" onclick="enterProfessionalSubtab('login')"
              class="px-5 py-3.5 rounded-2xl bg-bridal hover:bg-white border border-beige-deep text-obsidian text-xs font-bold uppercase tracking-wider transition-all">
              Fazer Login
            </button>
            <button type="button" onclick="enterProfessionalSubtab('register')"
              class="px-7 py-4 rounded-2xl bg-obsidian hover:bg-neutral-800 text-bridal text-xs font-bold uppercase tracking-wider transition-all flex items-center gap-2 shadow-sm">
              Criar Conta & Dossiê
              <i data-lucide="arrow-right" class="w-4 h-4 text-nude-light"></i>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SALA 1: SALA DOS CLIENTES (CATÁLOGO + MINHAS RESERVAS)              -->
    <!-- =================================================================== -->
    <section id="room-client" class="room-view hidden animate-editorial space-y-10">
      <!-- Barra Superior da Sala do Cliente -->
      <div class="rounded-[2rem] bg-royal text-bridal p-6 sm:p-10 shadow-atelier space-y-6">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
          <div class="space-y-2">
            <div class="inline-flex items-center gap-2 text-[11px] uppercase tracking-[0.2em] text-beige/80 font-semibold">
              <i data-lucide="sparkles" class="w-3.5 h-3.5 text-emerald-300"></i>
              Sala dos Clientes • Curadoria Luanda
            </div>
            <h2 class="font-serif text-3xl sm:text-5xl font-medium">Especialistas Verificados</h2>
            <p class="text-xs sm:text-sm text-beige/85 max-w-2xl">
              Contrate profissionais aprovados pela nossa curadoria. Todos os pagamentos são liquidados diretamente na conta oficial da Kamba em Kwanzas (AOA).
            </p>
          </div>

          <!-- Sub-salas do Cliente -->
          <div class="flex items-center gap-2 bg-bridal/10 p-1.5 rounded-2xl border border-bridal/15 self-start">
            <button type="button" data-client-tab="catalog" onclick="switchClientSubtab('catalog')"
              class="client-subtab px-5 py-2.5 rounded-xl text-xs font-semibold transition-all">
              Catálogo de Serviços
            </button>
            <button type="button" data-client-tab="bookings" onclick="switchClientSubtab('bookings')"
              class="client-subtab px-5 py-2.5 rounded-xl text-xs font-semibold transition-all flex items-center gap-2">
              Minhas Reservas
              <span id="client-bookings-badge" class="hidden px-1.5 py-0.5 rounded-full bg-nude text-bridal text-[10px] font-bold">0</span>
            </button>
          </div>
        </div>

        <!-- Pesquisa (visível na sub-sala Catálogo) -->
        <div id="client-search-bar" class="pt-4 border-t border-bridal/15 flex flex-col sm:flex-row gap-3">
          <div class="relative flex-1">
            <i data-lucide="search" class="w-4 h-4 text-nude absolute left-4 top-1/2 -translate-y-1/2"></i>
            <input id="catalog-search" type="text" oninput="renderClientCatalog()"
              placeholder="Procurar por zona de Luanda (Talatona, Miramar, Maianga...), especialidade ou nome..."
              class="w-full pl-11 pr-4 py-3.5 rounded-2xl bg-bridal text-obsidian placeholder:text-neutral-400 text-sm focus:outline-none" />
          </div>
          <button type="button" onclick="clearClientFilters()"
            class="px-6 py-3.5 rounded-2xl bg-nude hover:bg-nude-dark text-bridal text-xs font-semibold uppercase tracking-wider transition-colors">
            Limpar Filtros
          </button>
        </div>
      </div>

      <!-- SUB-SALA 1A: CATÁLOGO DE SERVIÇOS -->
      <div id="client-panel-catalog" class="space-y-8">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 border-b border-beige-deep pb-5">
          <div id="category-pills-container" class="flex items-center gap-2 overflow-x-auto pb-1 lg:pb-0"></div>
          <div class="text-xs text-nude-dark flex items-center gap-2 shrink-0">
            <i data-lucide="shield-check" class="w-4 h-4 text-royal"></i>
            <span>Valores em Kwanzas (AOA) • Pagamento na Conta da Empresa</span>
          </div>
        </div>

        <div id="catalog-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-7"></div>

        <!-- Estado Vazio Realista (Modo Produção: 0 profissionais aprovados ainda) -->
        <div id="catalog-empty" class="hidden rounded-[2rem] bg-beige/65 border border-beige-deep p-10 sm:p-16 text-center space-y-5">
          <div class="w-14 h-14 rounded-2xl bg-bridal border border-beige-deep mx-auto flex items-center justify-center text-royal shadow-xs">
            <i data-lucide="hourglass" class="w-6 h-6"></i>
          </div>
          <div class="max-w-lg mx-auto space-y-2">
            <h3 class="font-serif text-3xl sm:text-4xl font-medium text-royal">Nenhum especialista aprovado publicado ainda</h3>
            <p class="text-xs sm:text-sm text-neutral-600 leading-relaxed">
              A plataforma encontra-se em operação real sem registos fictícios. Assim que um profissional criar conta na <strong>Sala dos Profissionais</strong> e tiver o seu dossiê aprovado pela gestora, aparecerá automaticamente aqui.
            </p>
          </div>
          <div class="pt-2">
            <button type="button" onclick="enterProfessionalSubtab('register')"
              class="px-6 py-3.5 rounded-2xl bg-royal hover:bg-royal-deep text-bridal text-xs font-semibold uppercase tracking-wider transition-colors">
              Ir para a Sala dos Profissionais
            </button>
          </div>
        </div>
      </div>

      <!-- SUB-SALA 1B: MINHAS RESERVAS & RASTREAMENTO POR CÓDIGO -->
      <div id="client-panel-bookings" class="hidden space-y-8">
        <div class="rounded-[2rem] bg-beige/65 border border-beige-deep p-6 sm:p-8 flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <span class="text-[10px] uppercase tracking-[0.2em] text-nude font-bold">Consulta em Tempo Real</span>
            <h3 class="font-serif text-2xl sm:text-3xl font-medium text-obsidian mt-0.5">Acompanhar Reserva por Código</h3>
            <p class="text-xs text-neutral-600 mt-0.5">Introduza o código da reserva (ex: KMB-R-501) para verificar a validação do comprovativo.</p>
          </div>
          <div class="flex items-center gap-2">
            <input type="text" id="client-lookup-code" placeholder="KMB-R-..."
              class="px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-xs font-mono uppercase focus:outline-none focus:border-royal" />
            <button type="button" onclick="searchBookingByCode()"
              class="px-5 py-3 rounded-xl bg-royal hover:bg-royal-deep text-bridal text-xs font-semibold uppercase tracking-wider">
              Pesquisar
            </button>
          </div>
        </div>

        <div id="client-bookings-list" class="grid grid-cols-1 md:grid-cols-2 gap-6"></div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SALA 2: SALA DOS PROFISSIONAIS (LOGIN, CADASTRO E PAINEL INTERNO)   -->
    <!-- =================================================================== -->
    <section id="room-professional" class="room-view hidden animate-editorial space-y-8">
      <!-- Estado Não Autenticado: Login ou Criar Conta & Dossiê -->
      <div id="pro-auth-container" class="max-w-4xl mx-auto space-y-8">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-beige-deep pb-6">
          <div>
            <span class="text-[11px] uppercase tracking-[0.22em] text-nude font-semibold">Sala dos Profissionais • Luanda</span>
            <h2 class="font-serif text-3xl sm:text-5xl font-medium text-royal mt-1">Portal do Especialista</h2>
          </div>

          <div class="flex items-center gap-1.5 bg-beige/80 p-1.5 rounded-2xl border border-beige-deep self-start">
            <button type="button" data-pro-tab="login" onclick="switchProAuthTab('login')"
              class="pro-auth-tab px-5 py-2.5 rounded-xl text-xs font-semibold transition-all">
              Fazer Login
            </button>
            <button type="button" data-pro-tab="register" onclick="switchProAuthTab('register')"
              class="pro-auth-tab px-5 py-2.5 rounded-xl text-xs font-semibold transition-all">
              Criar Conta & Dossiê
            </button>
          </div>
        </div>

        <!-- ABA LOGIN DO PROFISSIONAL -->
        <div id="pro-form-login" class="max-w-md mx-auto rounded-[2rem] bg-beige/65 architectural-grid border border-beige-deep p-8 sm:p-10 shadow-card space-y-6">
          <div class="w-12 h-12 rounded-2xl bg-royal text-bridal flex items-center justify-center">
            <i data-lucide="user-check" class="w-5 h-5"></i>
          </div>
          <div class="space-y-1">
            <h3 class="font-serif text-3xl font-medium text-obsidian">Aceder à Minha Conta</h3>
            <p class="text-xs text-neutral-600">Entre com o seu NIF ou Telefone (+244) e a senha definida na candidatura.</p>
          </div>

          <form onsubmit="handleProfessionalLogin(event)" class="space-y-4">
            <div>
              <label class="block text-xs font-semibold text-neutral-700 mb-1.5">NIF ou Telefone (+244) *</label>
              <input type="text" id="pro-login-identifier" required placeholder="Ex: 004918273LA044 ou +244 923..."
                class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Senha *</label>
              <input type="password" id="pro-login-password" required placeholder="A sua senha"
                class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
            </div>
            <button type="submit" class="w-full py-3.5 rounded-xl bg-royal hover:bg-royal-deep text-bridal text-xs font-semibold uppercase tracking-wider transition-colors">
              Entrar no Meu Painel
            </button>
          </form>

          <div class="pt-4 border-t border-beige-deep text-center text-xs text-neutral-600">
            Ainda não tem conta?
            <button type="button" onclick="switchProAuthTab('register')" class="font-bold text-royal underline ml-1">
              Criar Conta & Submeter Dossiê
            </button>
          </div>
        </div>

        <!-- ABA CRIAR CONTA & DOSSIÊ DOCUMENTAL -->
        <div id="pro-form-register" class="hidden rounded-[2rem] bg-beige/60 architectural-grid border border-beige-deep p-6 sm:p-12 shadow-card">
          <form id="professional-register-form" onsubmit="handleProfessionalRegister(event)" class="space-y-9" novalidate>
            <!-- Bloco 1: Identificação & Credenciais -->
            <div class="space-y-5">
              <div class="flex items-center gap-3">
                <span class="w-7 h-7 rounded-full bg-royal text-bridal text-xs font-semibold flex items-center justify-center">01</span>
                <h3 class="font-serif text-2xl font-semibold text-obsidian">Identificação, Zona & Credenciais de Acesso</h3>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Nome Completo *</label>
                  <input type="text" id="pro-reg-name" required placeholder="Ex: Beatriz Fernandes Neto"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Telefone / WhatsApp (+244) *</label>
                  <input type="tel" id="pro-reg-phone" required placeholder="+244 923 456 789"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">NIF (Identificação Fiscal) *</label>
                  <input type="text" id="pro-reg-nif" required placeholder="Ex: 004918273LA044"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-mono uppercase focus:outline-none focus:border-royal" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Zona de Atendimento em Luanda *</label>
                  <input type="text" id="pro-reg-zone" required placeholder="Ex: Talatona, Miramar, Maianga, Kilamba"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Criar Senha de Acesso (mín. 4 caracteres) *</label>
                  <input type="password" id="pro-reg-password" required minlength="4" placeholder="Senha para entrar no seu painel"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Confirmar Senha *</label>
                  <input type="password" id="pro-reg-password-confirm" required minlength="4" placeholder="Repita a senha"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
                </div>
              </div>
            </div>

            <!-- Bloco 2: Especialidade & Valor Líquido Desejado -->
            <div class="space-y-5 pt-7 border-t border-beige-deep">
              <div class="flex items-center gap-3">
                <span class="w-7 h-7 rounded-full bg-royal text-bridal text-xs font-semibold flex items-center justify-center">02</span>
                <h3 class="font-serif text-2xl font-semibold text-obsidian">Especialidade & Valor Líquido (AOA)</h3>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-3 gap-5">
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Categoria *</label>
                  <select id="pro-reg-category" required onchange="syncProSuggestedPriceNote()"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal"></select>
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Especialidade *</label>
                  <input type="text" id="pro-reg-specialty" required placeholder="Ex: Maquilhagem Editorial & Noivas"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Valor Líquido Desejado (AOA / Kz) *</label>
                  <input type="number" id="pro-reg-base-price" required min="1000" step="500" placeholder="Ex: 45000"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-semibold focus:outline-none focus:border-royal" />
                  <p id="pro-reg-suggested-note" class="text-[11px] text-nude mt-1">Referência da categoria: --</p>
                </div>
              </div>

              <div>
                <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Apresentação Profissional *</label>
                <textarea id="pro-reg-bio" rows="3" required placeholder="Descreva a sua experiência, certificações e qualidade de atendimento em Luanda..."
                  class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal"></textarea>
              </div>
            </div>

            <!-- Bloco 3: Dados da Conta para Receber Repasses -->
            <div class="space-y-5 pt-7 border-t border-beige-deep">
              <div class="flex items-center gap-3">
                <span class="w-7 h-7 rounded-full bg-royal text-bridal text-xs font-semibold flex items-center justify-center">03</span>
                <h3 class="font-serif text-2xl font-semibold text-obsidian">Conta Bancária / MCX para Receber Repasses</h3>
              </div>
              <p class="text-xs text-neutral-600">Os clientes pagam para a conta oficial da Kamba e a gestora transfere o seu valor líquido para esta conta.</p>

              <div class="grid grid-cols-1 sm:grid-cols-3 gap-5">
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Canal de Recebimento *</label>
                  <select id="pro-reg-payout-method" class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm">
                    <option value="IBAN (AO06)">IBAN (AO06)</option>
                    <option value="Multicaixa Express">Multicaixa Express</option>
                    <option value="Conta Bancária">Conta Bancária</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">IBAN / Conta / Telefone MCX *</label>
                  <input type="text" id="pro-reg-payout-details" required placeholder="AO06 0040... ou +244 923..."
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-mono focus:outline-none focus:border-royal" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-neutral-700 mb-1.5">Titular da Conta *</label>
                  <input type="text" id="pro-reg-payout-holder" required placeholder="Nome exato do titular"
                    class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm focus:outline-none focus:border-royal" />
                </div>
              </div>
            </div>

            <!-- Bloco 4: Upload Obrigatório de Documentos (CV estritamente em .PDF) -->
            <div class="space-y-5 pt-7 border-t border-beige-deep">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                <div class="flex items-center gap-3">
                  <span class="w-7 h-7 rounded-full bg-royal text-bridal text-xs font-semibold flex items-center justify-center">04</span>
                  <h3 class="font-serif text-2xl font-semibold text-obsidian">Dossiê Documental Obrigatório</h3>
                </div>
                <span class="text-[11px] text-nude-dark font-medium">Currículo estritamente em .PDF</span>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                <div class="rounded-2xl bg-bridal border border-beige-deep p-5 space-y-2.5">
                  <div class="flex items-center justify-between">
                    <label class="text-xs font-bold text-obsidian">1. Fotografia de Perfil *</label>
                    <span class="text-[10px] uppercase px-2 py-0.5 rounded-full bg-beige text-nude-dark font-semibold">Imagem</span>
                  </div>
                  <input type="file" id="pro-upload-photo" accept="image/jpeg,image/png,image/webp" required
                    onchange="handleProDocUpload(this, 'photo')"
                    class="block w-full text-xs text-neutral-600 file:mr-2 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-royal file:text-bridal cursor-pointer" />
                  <div id="pro-fb-photo" class="text-[11px] text-neutral-500">A aguardar imagem...</div>
                </div>

                <div class="rounded-2xl bg-bridal border border-beige-deep p-5 space-y-2.5">
                  <div class="flex items-center justify-between">
                    <label class="text-xs font-bold text-obsidian">2. Bilhete de Identidade *</label>
                    <span class="text-[10px] uppercase px-2 py-0.5 rounded-full bg-beige text-nude-dark font-semibold">PDF / Img</span>
                  </div>
                  <input type="file" id="pro-upload-bi" accept=".pdf,image/jpeg,image/png" required
                    onchange="handleProDocUpload(this, 'bi')"
                    class="block w-full text-xs text-neutral-600 file:mr-2 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-royal file:text-bridal cursor-pointer" />
                  <div id="pro-fb-bi" class="text-[11px] text-neutral-500">A aguardar BI...</div>
                </div>

                <div class="rounded-2xl bg-bridal border-2 border-royal/40 p-5 space-y-2.5">
                  <div class="flex items-center justify-between">
                    <label class="text-xs font-bold text-royal">3. Currículo (.PDF) *</label>
                    <span class="text-[10px] uppercase px-2 py-0.5 rounded-full bg-royal text-bridal font-bold">Apenas .PDF</span>
                  </div>
                  <input type="file" id="pro-upload-cv" accept=".pdf,application/pdf" required
                    onchange="handleProDocUpload(this, 'cv')"
                    class="block w-full text-xs text-neutral-600 file:mr-2 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-royal file:text-bridal cursor-pointer" />
                  <div id="pro-fb-cv" class="text-[11px] text-neutral-500">Obrigatório ficheiro .PDF</div>
                </div>
              </div>
            </div>

            <div class="pt-6 border-t border-beige-deep flex flex-col sm:flex-row sm:items-center justify-between gap-4">
              <p class="text-xs text-neutral-600">Ao submeter, a sua conta é criada imediatamente e o dossiê segue para revisão da gestora.</p>
              <button type="submit" class="px-8 py-4 rounded-2xl bg-royal hover:bg-royal-deep text-bridal text-xs font-bold uppercase tracking-wider shadow-sm transition-all shrink-0">
                Criar Conta & Enviar Dossiê
              </button>
            </div>
          </form>
        </div>
      </div>

      <!-- PAINEL INTERNO DO PROFISSIONAL (APÓS LOGIN) -->
      <div id="pro-dashboard-container" class="hidden space-y-8">
        <!-- Cabeçalho do Painel do Profissional -->
        <div class="rounded-[2rem] bg-royal text-bridal p-6 sm:p-10 shadow-atelier flex flex-col lg:flex-row lg:items-center justify-between gap-6">
          <div class="flex items-center gap-5">
            <img id="pro-dash-photo" src="" alt="Foto" class="w-20 h-20 rounded-2xl object-cover border-2 border-bridal/20 bg-royal-deep shrink-0" />
            <div class="space-y-1">
              <div class="flex flex-wrap items-center gap-2">
                <span id="pro-dash-code" class="font-mono text-xs font-bold px-2.5 py-0.5 rounded-md bg-bridal/15 text-beige">KMB-2026-000</span>
                <span id="pro-dash-status-badge" class="px-3 py-0.5 rounded-full text-[11px] font-bold">Em Análise</span>
              </div>
              <h2 id="pro-dash-name" class="font-serif text-3xl sm:text-4xl font-medium">Nome do Profissional</h2>
              <p id="pro-dash-meta" class="text-xs text-beige/80">Categoria • Especialidade • Zona</p>
            </div>
          </div>

          <button type="button" onclick="logoutProfessional()"
            class="px-5 py-3 rounded-2xl bg-bridal/10 hover:bg-bridal/20 border border-bridal/20 text-bridal text-xs font-semibold uppercase tracking-wider self-start lg:self-auto">
            Terminar Sessão
          </button>
        </div>

        <!-- Parecer da Gestora & Resumo Financeiro -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <div class="lg:col-span-2 rounded-[1.75rem] bg-beige/65 border border-beige-deep p-6 space-y-3">
            <div class="text-[11px] uppercase tracking-[0.18em] text-nude font-bold">Estado do Dossiê & Parecer da Gestora</div>
            <p id="pro-dash-notes" class="text-sm text-obsidian leading-relaxed">A aguardar análise documental.</p>
            <div class="pt-3 border-t border-beige-deep flex flex-wrap gap-6 text-xs text-neutral-600">
              <span>NIF: <strong id="pro-dash-nif" class="font-mono text-obsidian">--</strong></span>
              <span>Valor Líquido Base: <strong id="pro-dash-base-price" class="text-royal">--</strong></span>
              <span>Conta de Repasse: <strong id="pro-dash-payout" class="font-mono text-obsidian">--</strong></span>
            </div>
          </div>

          <div class="rounded-[1.75rem] bg-bridal border border-beige-deep p-6 flex flex-col justify-between space-y-4">
            <div>
              <span class="text-[11px] uppercase tracking-[0.18em] text-nude font-bold">Total Líquido a Receber / Recebido</span>
              <div id="pro-dash-earnings" class="font-serif text-4xl font-semibold text-royal mt-2">0 Kz</div>
            </div>
            <p class="text-[11px] text-neutral-500">Calculado com base nos serviços validados e repassados pela Kamba.</p>
          </div>
        </div>

        <!-- Serviços Contratados pelos Clientes -->
        <div class="space-y-4">
          <h3 class="font-serif text-3xl font-medium text-obsidian">Meus Serviços Contratados & Repasses</h3>
          <div id="pro-dash-bookings-list" class="grid grid-cols-1 md:grid-cols-2 gap-6"></div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- SALA 3: ÁREA PRIVADA DA GESTORA (OCULTA AO PÚBLICO)                 -->
    <!-- =================================================================== -->
    <section id="room-admin" class="room-view hidden animate-editorial">
      <!-- Tela de Bloqueio -->
      <div id="admin-lock-screen" class="max-w-md mx-auto my-6 rounded-[2rem] bg-obsidian text-bridal p-8 sm:p-10 shadow-obsidian border border-neutral-800 space-y-6">
        <div class="w-12 h-12 rounded-2xl bg-royal text-bridal flex items-center justify-center">
          <i data-lucide="lock" class="w-5 h-5"></i>
        </div>
        <div class="space-y-1.5">
          <span class="text-[10px] uppercase tracking-[0.22em] text-nude-light font-semibold">Acesso Restrito • Direção Kamba</span>
          <h2 class="font-serif text-3xl sm:text-4xl font-medium">Área Privada da Gestora</h2>
          <p class="text-xs text-neutral-400">Introduza a senha privada para auditar dossiês, validar entradas na conta da empresa e processar repasses.</p>
        </div>

        <form onsubmit="handleManagerLogin(event)" class="space-y-4">
          <div>
            <label class="block text-xs font-medium text-neutral-300 mb-1.5">Senha Privada</label>
            <input type="password" id="admin-password-input" required placeholder="••••••••"
              class="w-full px-4 py-3.5 rounded-xl bg-neutral-900 border border-neutral-700 text-bridal text-sm focus:outline-none focus:border-nude-light" />
            <p id="admin-login-error" class="hidden text-xs text-rose-400 mt-2">Senha incorreta.</p>
          </div>
          <button type="submit" class="w-full py-3.5 rounded-xl bg-royal hover:bg-royal-light text-bridal text-xs font-semibold uppercase tracking-wider transition-colors">
            Desbloquear Painel
          </button>
        </form>
      </div>

      <!-- Painel Executivo da Gestora -->
      <div id="admin-console" class="hidden space-y-8">
        <div class="rounded-[2rem] bg-obsidian text-bridal p-6 sm:p-10 shadow-obsidian border border-neutral-800 space-y-8">
          <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
            <div>
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-royal/60 border border-royal-light/30 text-[10px] uppercase tracking-[0.2em] text-emerald-200 font-semibold">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
                Modo Produção Ativo • Kamba Luanda
              </div>
              <h2 class="font-serif text-3xl sm:text-5xl font-medium mt-3">Gestão, Custódia & Repasses</h2>
            </div>

            <div class="flex flex-wrap items-center gap-2.5">
              <button type="button" onclick="lockManagerArea()"
                class="px-5 py-3 rounded-xl bg-nude hover:bg-nude-dark text-bridal text-xs font-semibold flex items-center gap-2 transition-colors">
                <i data-lucide="log-out" class="w-4 h-4"></i>
                Bloquear & Sair
              </button>
            </div>
          </div>

          <!-- KPIs Financeiros Reais -->
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 pt-6 border-t border-neutral-800">
            <div class="rounded-2xl bg-neutral-900 border border-neutral-800 p-4">
              <span class="text-[11px] uppercase tracking-wider text-neutral-400">Dossiês Pendentes</span>
              <div id="adm-kpi-dossiers" class="font-serif text-3xl font-semibold text-amber-300 mt-1">0</div>
            </div>
            <div class="rounded-2xl bg-neutral-900 border border-neutral-800 p-4">
              <span class="text-[11px] uppercase tracking-wider text-neutral-400">Total na Conta Empresa</span>
              <div id="adm-kpi-received" class="font-serif text-2xl sm:text-3xl font-semibold text-emerald-300 mt-1">0 Kz</div>
            </div>
            <div class="rounded-2xl bg-neutral-900 border border-neutral-800 p-4">
              <span class="text-[11px] uppercase tracking-wider text-neutral-400">Retenção Kamba</span>
              <div id="adm-kpi-retention" class="font-serif text-2xl sm:text-3xl font-semibold text-nude-light mt-1">0 Kz</div>
            </div>
            <div class="rounded-2xl bg-neutral-900 border border-neutral-800 p-4">
              <span class="text-[11px] uppercase tracking-wider text-neutral-400">Repasse Líquido Pendente</span>
              <div id="adm-kpi-payout" class="font-serif text-2xl sm:text-3xl font-semibold text-bridal mt-1">0 Kz</div>
            </div>
          </div>
        </div>

        <!-- Sub-abas da Gestora -->
        <div class="flex items-center gap-2 overflow-x-auto pb-1">
          <button type="button" data-adm-tab="dossiers" onclick="switchAdminSubtab('dossiers')"
            class="adm-subtab px-5 py-3 rounded-2xl text-xs font-semibold uppercase tracking-wider whitespace-nowrap">
            Dossiês de Profissionais
          </button>
          <button type="button" data-adm-tab="custody" onclick="switchAdminSubtab('custody')"
            class="adm-subtab px-5 py-3 rounded-2xl text-xs font-semibold uppercase tracking-wider whitespace-nowrap">
            Custódia & Repasses
          </button>
          <button type="button" data-adm-tab="accounts" onclick="switchAdminSubtab('accounts')"
            class="adm-subtab px-5 py-3 rounded-2xl text-xs font-semibold uppercase tracking-wider whitespace-nowrap">
            Contas da Empresa (Angola)
          </button>
          <button type="button" data-adm-tab="settings" onclick="switchAdminSubtab('settings')"
            class="adm-subtab px-5 py-3 rounded-2xl text-xs font-semibold uppercase tracking-wider whitespace-nowrap">
            Tarifas & Senha Privada
          </button>
        </div>

        <!-- SUB-ABA 1: DOSSIÊS -->
        <div id="adm-panel-dossiers" class="adm-panel space-y-6">
          <div id="adm-dossiers-list" class="grid grid-cols-1 lg:grid-cols-2 gap-6"></div>
        </div>

        <!-- SUB-ABA 2: CUSTÓDIA & REPASSES -->
        <div id="adm-panel-custody" class="adm-panel hidden space-y-6">
          <div id="adm-bookings-list" class="grid grid-cols-1 lg:grid-cols-2 gap-6"></div>
        </div>

        <!-- SUB-ABA 3: CONTAS OFICIAIS DA EMPRESA EM ANGOLA -->
        <div id="adm-panel-accounts" class="adm-panel hidden">
          <div class="rounded-[2rem] bg-beige/65 border border-beige-deep p-6 sm:p-10 space-y-6">
            <div>
              <span class="text-[10px] uppercase tracking-[0.2em] text-nude font-bold">Recebimento de Clientes</span>
              <h3 class="font-serif text-3xl font-medium text-obsidian mt-0.5">Contas Oficiais da Kamba em Angola</h3>
            </div>

            <form onsubmit="saveCompanyAccounts(event)" class="grid grid-cols-1 md:grid-cols-2 gap-5">
              <div>
                <label class="block text-xs font-semibold mb-1">Multicaixa Express (+244)</label>
                <input type="text" id="cfg-acc-mcx-phone" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-mono" />
              </div>
              <div>
                <label class="block text-xs font-semibold mb-1">Titular Multicaixa Express</label>
                <input type="text" id="cfg-acc-mcx-holder" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold mb-1">IBAN Oficial (AO06)</label>
                <input type="text" id="cfg-acc-iban" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-mono" />
              </div>
              <div>
                <label class="block text-xs font-semibold mb-1">Banco & Titular IBAN</label>
                <input type="text" id="cfg-acc-iban-holder" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold mb-1">Conta Bancária</label>
                <input type="text" id="cfg-acc-bank" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-mono" />
              </div>
              <div>
                <label class="block text-xs font-semibold mb-1">Banco & Titular Conta</label>
                <input type="text" id="cfg-acc-bank-holder" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold mb-1">Entidade (Pagamento por Referência)</label>
                <input type="text" id="cfg-acc-ref-entity" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-mono" />
              </div>
              <div>
                <label class="block text-xs font-semibold mb-1">Designação da Entidade</label>
                <input type="text" id="cfg-acc-ref-label" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm" />
              </div>
              <div class="md:col-span-2 flex justify-end">
                <button type="submit" class="px-7 py-3.5 rounded-2xl bg-obsidian text-bridal text-xs font-semibold uppercase tracking-wider">
                  Guardar Contas Oficiais
                </button>
              </div>
            </form>
          </div>
        </div>

        <!-- SUB-ABA 4: TARIFAS & SENHA PRIVADA -->
        <div id="adm-panel-settings" class="adm-panel hidden grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="rounded-[2rem] bg-beige/65 border border-beige-deep p-6 sm:p-8 space-y-5">
            <h3 class="font-serif text-3xl font-medium text-obsidian">Comissão & Taxa Fixa da Empresa</h3>
            <form onsubmit="savePricingSettings(event)" class="space-y-4">
              <div>
                <label class="block text-xs font-semibold mb-1">Comissão sobre o Serviço (%)</label>
                <input type="number" id="cfg-commission-pct" min="0" max="70" step="0.5" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-bold" />
              </div>
              <div>
                <label class="block text-xs font-semibold mb-1">Taxa Fixa de Plataforma (AOA / Kz)</label>
                <input type="number" id="cfg-fixed-fee" min="0" step="500" required class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm font-bold" />
              </div>
              <button type="submit" class="px-6 py-3.5 rounded-xl bg-royal text-bridal text-xs font-semibold uppercase tracking-wider">
                Atualizar Tarifas
              </button>
            </form>
          </div>

          <div class="rounded-[2rem] bg-beige/65 border border-beige-deep p-6 sm:p-8 space-y-5">
            <h3 class="font-serif text-3xl font-medium text-obsidian">Alterar Senha da Gestora</h3>
            <form onsubmit="saveManagerNewPassword(event)" class="space-y-4">
              <div>
                <label class="block text-xs font-semibold mb-1">Nova Senha Privada (mín. 4 caracteres)</label>
                <input type="password" id="cfg-new-manager-pw" required minlength="4" class="w-full px-4 py-3 rounded-xl bg-bridal border border-beige-deep text-sm" />
              </div>
              <button type="submit" class="px-6 py-3.5 rounded-xl bg-obsidian text-bridal text-xs font-semibold uppercase tracking-wider">
                Guardar Nova Senha
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- GAVETA LATERAL: RESERVA & PAGAMENTO NA CONTA OFICIAL DA EMPRESA       -->
  <!-- ===================================================================== -->
  <div id="booking-drawer-backdrop" onclick="closeBookingDrawer()" class="fixed inset-0 z-50 hidden bg-obsidian/65 backdrop-blur-xs"></div>
  <aside id="booking-drawer" class="fixed top-0 right-0 z-50 h-full w-full max-w-xl bg-bridal border-l border-beige-deep shadow-drawer translate-x-full transition-transform duration-300 flex flex-col">
    <div class="px-6 py-5 bg-royal text-bridal flex items-center justify-between shrink-0">
      <div>
        <span class="text-[10px] uppercase tracking-[0.2em] text-beige/80 font-semibold">Pagamento na Conta Oficial Kamba • AOA</span>
        <h3 id="drawer-pro-name" class="font-serif text-2xl sm:text-3xl font-medium mt-0.5">Profissional</h3>
      </div>
      <button type="button" onclick="closeBookingDrawer()" class="w-10 h-10 rounded-full bg-bridal/10 hover:bg-bridal/20 flex items-center justify-center text-bridal">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>
    </div>

    <form id="booking-drawer-form" onsubmit="submitClientBooking(event)" class="flex-1 overflow-y-auto p-6 space-y-5">
      <input type="hidden" id="drawer-pro-id" />

      <div class="rounded-2xl bg-beige/70 border border-beige-deep p-4 space-y-2 text-xs">
        <div class="flex justify-between">
          <span>Serviço (<span id="drawer-pro-specialty" class="font-semibold">--</span>)</span>
          <strong id="drawer-base-price">0 Kz</strong>
        </div>
        <div class="flex justify-between text-neutral-600">
          <span>Comissão & Taxa de Curadoria Kamba</span>
          <strong id="drawer-fee-price">0 Kz</strong>
        </div>
        <div class="pt-2 border-t border-beige-deep flex justify-between text-sm font-bold text-royal">
          <span>Total a Liquidar para a Kamba</span>
          <span id="drawer-total-price" class="font-serif text-xl">0 Kz</span>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
        <div>
          <label class="block text-xs font-semibold mb-1">Seu Nome Completo *</label>
          <input type="text" id="drawer-client-name" required class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-beige-deep text-sm" />
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1">Telefone (+244) *</label>
          <input type="tel" id="drawer-client-phone" required class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-beige-deep text-sm" />
        </div>
        <div class="sm:col-span-2">
          <label class="block text-xs font-semibold mb-1">Data Pretendida do Serviço *</label>
          <input type="date" id="drawer-service-date" required class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-beige-deep text-sm" />
        </div>
      </div>

      <div class="space-y-2.5">
        <label class="block text-[11px] font-bold uppercase tracking-wider text-nude">Canal de Pagamento (Conta da Empresa) *</label>
        <div class="grid grid-cols-2 gap-2">
          <button type="button" data-pm="mcx" onclick="selectDrawerPayment('mcx')" class="pm-pill p-3 rounded-xl border text-xs font-bold text-left">Multicaixa Express</button>
          <button type="button" data-pm="iban" onclick="selectDrawerPayment('iban')" class="pm-pill p-3 rounded-xl border text-xs font-bold text-left">Transferência IBAN</button>
          <button type="button" data-pm="account" onclick="selectDrawerPayment('account')" class="pm-pill p-3 rounded-xl border text-xs font-bold text-left">Conta Bancária</button>
          <button type="button" data-pm="reference" onclick="selectDrawerPayment('reference')" class="pm-pill p-3 rounded-xl border text-xs font-bold text-left">Por Referência</button>
        </div>
        <div id="drawer-account-details" class="rounded-2xl bg-beige/70 border border-beige-deep p-4 text-xs space-y-1.5"></div>
      </div>

      <div class="rounded-2xl bg-white border border-dashed border-nude/60 p-4 space-y-2">
        <label class="block text-xs font-bold text-royal">Upload do Comprovativo de Pagamento *</label>
        <p class="text-[11px] text-neutral-500">Anexe o comprovativo em imagem ou PDF para validação na conta da empresa.</p>
        <input type="file" id="drawer-receipt-file" accept="image/*,.pdf,application/pdf" required
          onchange="handleReceiptUpload(this)"
          class="block w-full text-xs text-neutral-600 file:mr-3 file:py-2 file:px-3.5 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-nude file:text-bridal cursor-pointer" />
      </div>

      <button type="submit" class="w-full py-4 rounded-2xl bg-royal hover:bg-royal-deep text-bridal text-xs font-bold uppercase tracking-wider">
        Submeter Reserva & Comprovativo
      </button>
    </form>
  </aside>

  <!-- MODAL DE INSPEÇÃO DE DOSSIÊ (GESTORA) -->
  <div id="dossier-modal" class="fixed inset-0 z-50 hidden bg-obsidian/75 backdrop-blur-xs flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-bridal w-full max-w-3xl rounded-[2rem] border border-beige-deep shadow-obsidian overflow-hidden my-auto animate-editorial">
      <div class="bg-obsidian text-bridal px-6 py-5 flex items-center justify-between">
        <div>
          <span id="modal-dossier-code" class="text-[11px] font-mono uppercase tracking-[0.2em] text-nude-light">KMB-2026-000</span>
          <h3 id="modal-dossier-title" class="font-serif text-2xl sm:text-3xl font-medium mt-0.5">Dossiê Documental</h3>
        </div>
        <button type="button" onclick="closeDossierModal()" class="w-10 h-10 rounded-full bg-bridal/10 flex items-center justify-center text-bridal">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>
      <div id="modal-dossier-body" class="p-6 sm:p-8 space-y-6 max-h-[82vh] overflow-y-auto"></div>
    </div>
  </div>

  <!-- NOTIFICAÇÕES -->
  <div id="toast-stack" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- RODAPÉ -->
  <footer class="mt-20 border-t border-beige-deep bg-beige/45 py-10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-10 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-neutral-600">
      <div class="flex items-center gap-3">
        <span class="w-8 h-8 rounded-xl bg-royal text-bridal font-serif italic font-semibold flex items-center justify-center">K</span>
        <span><strong class="text-obsidian font-semibold">Kamba Luanda</strong> — Curadoria de Serviços & Gestão Privada</span>
      </div>
      <div class="text-nude-dark font-medium">Kwanzas (AOA) • Luanda, Angola</div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- MOTOR DE ESTADO & SINCRONIZAÇÃO EM TEMPO REAL (PRODUÇÃO REAL)         -->
  <!-- ===================================================================== -->
  <script>
    const DB_STORAGE_KEY = 'kamba_luanda_production_v1';

    const CATEGORIES = [
      'Beleza & Estética',
      'Arquitetura & Interiores',
      'Eventos & Cerimonial',
      'Catering & Gastronomia',
      'Fotografia & Produção',
      'Consultoria & Gestão'
    ];

    // Estado inicial de PRODUÇÃO REAL: ZERO funcionários pré-cadastrados
    const PRODUCTION_INITIAL_STATE = {
      managerPassword: 'kamba2026',
      managerAuthenticated: false,
      activeProfessionalId: null,
      pricing: {
        commissionPct: 15,
        fixedFeeKz: 2500,
        categorySuggested: {
          'Beleza & Estética': 40000,
          'Arquitetura & Interiores': 150000,
          'Eventos & Cerimonial': 200000,
          'Catering & Gastronomia': 130000,
          'Fotografia & Produção': 95000,
          'Consultoria & Gestão': 85000
        }
      },
      receivingAccounts: {
        mcxPhone: '+244 923 510 890',
        mcxHolder: 'KAMBA SERVICOS & CURADORIA LDA',
        iban: 'AO06 0040 0000 7721 9045 1018 4',
        ibanHolder: 'BAI — Kamba Serviços & Curadoria Lda',
        bankAccount: '177219045 10 001',
        bankHolder: 'BFA — Kamba Serviços & Curadoria Lda',
        refEntity: '10184',
        refLabel: 'KAMBA LUANDA SERVICOS'
      },
      providers: [],
      bookings: []
    };

    let db = loadDatabase();
    let activeRoom = 'portal';
    let clientSubtab = 'catalog';
    let clientCategoryFilter = 'Todas';
    let proAuthTab = 'login';
    let adminSubtab = 'dossiers';
    let drawerPaymentMethod = 'mcx';
    let drawerGeneratedRef = '';
    let tempProDocs = { photo: null, bi: null, cv: null };
    let tempReceiptDoc = null;
    let secretLogoClicks = [];

    function loadDatabase() {
      try {
        const raw = localStorage.getItem(DB_STORAGE_KEY);
        if (!raw) return structuredClone(PRODUCTION_INITIAL_STATE);
        const parsed = JSON.parse(raw);
        return {
          ...structuredClone(PRODUCTION_INITIAL_STATE),
          ...parsed,
          pricing: {
            ...structuredClone(PRODUCTION_INITIAL_STATE.pricing),
            ...(parsed.pricing || {})
          },
          receivingAccounts: {
            ...structuredClone(PRODUCTION_INITIAL_STATE.receivingAccounts),
            ...(parsed.receivingAccounts || {})
          },
          providers: Array.isArray(parsed.providers) ? parsed.providers : [],
          bookings: Array.isArray(parsed.bookings) ? parsed.bookings : []
        };
      } catch (e) {
        return structuredClone(PRODUCTION_INITIAL_STATE);
      }
    }

    function saveDatabase() {
      try {
        localStorage.setItem(DB_STORAGE_KEY, JSON.stringify(db));
      } catch (e) {
        showToast('Aviso: limite de armazenamento local atingido para ficheiros pesados.', 'warning');
      }
      updatePortalCounts();
    }

    // Sincronização em tempo real entre separadores/abas do navegador
    window.addEventListener('storage', (e) => {
      if (e.key === DB_STORAGE_KEY) {
        db = loadDatabase();
        refreshCurrentRoom();
      }
    });

    function formatAOA(amount) {
      return (Number(amount) || 0).toLocaleString('pt-AO') + ' Kz';
    }

    function showToast(message, variant = 'info') {
      const stack = document.getElementById('toast-stack');
      const item = document.createElement('div');
      const colors = {
        success: 'bg-royal text-bridal border-emerald-400/30',
        error: 'bg-rose-950 text-bridal border-rose-500/40',
        warning: 'bg-amber-950 text-amber-100 border-amber-500/40',
        info: 'bg-obsidian text-bridal border-neutral-700'
      };
      item.className = `pointer-events-auto rounded-2xl border px-4 py-3.5 text-xs font-medium shadow-card flex items-center justify-between gap-3 animate-editorial ${colors[variant] || colors.info}`;
      item.innerHTML = `<span>${message}</span><button type="button" onclick="this.parentElement.remove()" class="opacity-70 hover:opacity-100 font-bold">✕</button>`;
      stack.appendChild(item);
      setTimeout(() => item.remove(), 4200);
    }

    // =====================================================================
    // ACESSO SECRETO DA GESTORA (5 CLIQUES NO "K" OU CTRL/CMD + SHIFT + G)
    // =====================================================================
    function handleSecretLogoTap() {
      const now = Date.now();
      secretLogoClicks = secretLogoClicks.filter(t => now - t < 2500);
      secretLogoClicks.push(now);
      if (secretLogoClicks.length >= 5) {
        secretLogoClicks = [];
        enterRoom('admin');
      }
    }

    document.addEventListener('keydown', (e) => {
      if ((e.ctrlKey || e.metaKey) && e.shiftKey && (e.key === 'G' || e.key === 'g')) {
        e.preventDefault();
        enterRoom('admin');
      }
    });

    // =====================================================================
    // NAVEGAÇÃO ENTRE SALAS
    // =====================================================================
    function enterRoom(roomName) {
      activeRoom = roomName;
      document.querySelectorAll('.room-view').forEach(el => el.classList.add('hidden'));
      document.getElementById(`room-${roomName}`)?.classList.remove('hidden');

      document.querySelectorAll('.room-nav-pill').forEach(btn => {
        const active = btn.dataset.roomNav === roomName;
        btn.classList.toggle('bg-royal', active);
        btn.classList.toggle('text-bridal', active);
        btn.classList.toggle('text-neutral-700', !active);
      });

      refreshCurrentRoom();
      window.scrollTo({ top: 0, behavior: 'smooth' });
      lucide.createIcons();
    }

    function refreshCurrentRoom() {
      updatePortalCounts();
      if (activeRoom === 'client') renderClientRoom();
      if (activeRoom === 'professional') renderProfessionalRoom();
      if (activeRoom === 'admin') renderAdminRoom();
    }

    function updatePortalCounts() {
      const approvedCount = db.providers.filter(p => p.status === 'approved').length;
      const el = document.getElementById('portal-approved-count');
      if (el) el.textContent = approvedCount;

      const bBadge = document.getElementById('client-bookings-badge');
      if (bBadge) {
        bBadge.textContent = db.bookings.length;
        bBadge.classList.toggle('hidden', db.bookings.length === 0);
      }
    }

    // =====================================================================
    // SALA 1: SALA DOS CLIENTES
    // =====================================================================
    function switchClientSubtab(subtab) {
      clientSubtab = subtab;
      document.querySelectorAll('.client-subtab').forEach(btn => {
        const active = btn.dataset.clientTab === subtab;
        btn.classList.toggle('bg-bridal', active);
        btn.classList.toggle('text-royal', active);
        btn.classList.toggle('text-beige', !active);
      });

      document.getElementById('client-search-bar').classList.toggle('hidden', subtab !== 'catalog');
      document.getElementById('client-panel-catalog').classList.toggle('hidden', subtab !== 'catalog');
      document.getElementById('client-panel-bookings').classList.toggle('hidden', subtab !== 'bookings');

      if (subtab === 'catalog') {
        renderClientCategoryPills();
        renderClientCatalog();
      } else {
        renderClientBookings();
      }
      lucide.createIcons();
    }

    function renderClientRoom() {
      switchClientSubtab(clientSubtab);
    }

    function renderClientCategoryPills() {
      const container = document.getElementById('category-pills-container');
      const items = ['Todas', ...CATEGORIES];
      container.innerHTML = items.map(cat => {
        const active = clientCategoryFilter === cat;
        return `
          <button type="button" onclick="selectClientCategory('${cat}')"
            class="px-4 py-2 rounded-full text-xs font-semibold whitespace-nowrap border transition-all ${
              active ? 'bg-royal text-bridal border-royal' : 'bg-beige/70 text-neutral-700 border-beige-deep hover:border-nude'
            }">
            ${cat}
          </button>
        `;
      }).join('');
    }

    function selectClientCategory(cat) {
      clientCategoryFilter = cat;
      renderClientCategoryPills();
      renderClientCatalog();
    }

    function clearClientFilters() {
      clientCategoryFilter = 'Todas';
      const search = document.getElementById('catalog-search');
      if (search) search.value = '';
      renderClientCategoryPills();
      renderClientCatalog();
    }

    function renderClientCatalog() {
      const grid = document.getElementById('catalog-grid');
      const empty = document.getElementById('catalog-empty');
      const term = (document.getElementById('catalog-search')?.value || '').toLowerCase().trim();

      const approved = db.providers.filter(p => {
        if (p.status !== 'approved') return false;
        const matchCat = clientCategoryFilter === 'Todas' || p.category === clientCategoryFilter;
        const matchTerm = !term ||
          p.name.toLowerCase().includes(term) ||
          p.specialty.toLowerCase().includes(term) ||
          p.zone.toLowerCase().includes(term) ||
          p.category.toLowerCase().includes(term);
        return matchCat && matchTerm;
      });

      if (approved.length === 0) {
        grid.innerHTML = '';
        empty.classList.remove('hidden');
        lucide.createIcons();
        return;
      }

      empty.classList.add('hidden');
      grid.innerHTML = approved.map(p => {
        const fallbackImg = `https://placehold.co/600x450/133829/FAF7F2?text=${encodeURIComponent(p.name.split(' ')[0])}`;
        return `
          <article class="rounded-[1.75rem] bg-beige/60 border border-beige-deep overflow-hidden shadow-card hover:shadow-atelier transition-all flex flex-col justify-between">
            <div>
              <div class="relative h-56 overflow-hidden bg-beige">
                <img src="${p.photoUrl || fallbackImg}" onerror="this.src='${fallbackImg}'" alt="${p.name}" class="w-full h-full object-cover" />
                <span class="absolute top-4 left-4 px-3 py-1 rounded-full bg-bridal/95 text-obsidian text-[11px] font-semibold">${p.category}</span>
                <span class="absolute bottom-4 right-4 px-3 py-1 rounded-full bg-royal text-bridal text-[10px] uppercase tracking-wider font-semibold flex items-center gap-1">
                  <i data-lucide="badge-check" class="w-3.5 h-3.5 text-emerald-300"></i> Verificado
                </span>
              </div>
              <div class="p-6 space-y-2.5">
                <div class="flex items-center justify-between text-[11px] text-nude font-medium">
                  <span>${p.zone}</span>
                  <span class="font-mono text-neutral-400">${p.dossierCode}</span>
                </div>
                <h3 class="font-serif text-2xl font-semibold text-royal leading-snug">${p.name}</h3>
                <p class="text-xs font-semibold text-nude-dark">${p.specialty}</p>
                <p class="text-xs text-neutral-600 leading-relaxed line-clamp-3">${p.bio}</p>
              </div>
            </div>
            <div class="px-6 pb-6 pt-4 border-t border-beige-deep flex items-center justify-between gap-3">
              <div>
                <span class="block text-[10px] uppercase tracking-wider text-neutral-500">Valor do Serviço</span>
                <div class="font-serif text-2xl font-semibold text-obsidian">${formatAOA(p.basePrice)}</div>
              </div>
              <button type="button" onclick="openBookingDrawer('${p.id}')"
                class="px-5 py-3 rounded-2xl bg-royal hover:bg-royal-deep text-bridal text-xs font-semibold uppercase tracking-wider transition-colors flex items-center gap-1.5">
                Reservar
                <i data-lucide="arrow-up-right" class="w-4 h-4"></i>
              </button>
            </div>
          </article>
        `;
      }).join('');
      lucide.createIcons();
    }

    // Gaveta de Reserva & Pagamento na Conta da Empresa
    function openBookingDrawer(providerId) {
      const pro = db.providers.find(p => p.id === providerId);
      if (!pro) return;

      const base = Number(pro.basePrice);
      const fee = Math.round(base * (Number(db.pricing.commissionPct) / 100)) + Number(db.pricing.fixedFeeKz);
      const total = base + fee;

      document.getElementById('drawer-pro-id').value = pro.id;
      document.getElementById('drawer-pro-name').textContent = pro.name;
      document.getElementById('drawer-pro-specialty').textContent = pro.specialty;
      document.getElementById('drawer-base-price').textContent = formatAOA(base);
      document.getElementById('drawer-fee-price').textContent = formatAOA(fee);
      document.getElementById('drawer-total-price').textContent = formatAOA(total);

      const dateEl = document.getElementById('drawer-service-date');
      const today = new Date().toISOString().split('T')[0];
      dateEl.min = today;
      if (!dateEl.value) dateEl.value = today;

      drawerGeneratedRef = `${Math.floor(100 + Math.random() * 899)} ${Math.floor(100 + Math.random() * 899)} ${Math.floor(100 + Math.random() * 899)}`;
      tempReceiptDoc = null;
      document.getElementById('drawer-receipt-file').value = '';
      selectDrawerPayment('mcx');

      document.getElementById('booking-drawer-backdrop').classList.remove('hidden');
      requestAnimationFrame(() => document.getElementById('booking-drawer').classList.remove('translate-x-full'));
      lucide.createIcons();
    }

    function closeBookingDrawer() {
      document.getElementById('booking-drawer').classList.add('translate-x-full');
      setTimeout(() => document.getElementById('booking-drawer-backdrop').classList.add('hidden'), 260);
    }

    function selectDrawerPayment(method) {
      drawerPaymentMethod = method;
      document.querySelectorAll('.pm-pill').forEach(btn => {
        const active = btn.dataset.pm === method;
        btn.classList.toggle('bg-royal', active);
        btn.classList.toggle('text-bridal', active);
        btn.classList.toggle('border-royal', active);
        btn.classList.toggle('bg-white', !active);
        btn.classList.toggle('border-beige-deep', !active);
      });

      const acc = db.receivingAccounts;
      const totalStr = document.getElementById('drawer-total-price').textContent;
      const box = document.getElementById('drawer-account-details');

      if (method === 'mcx') {
        box.innerHTML = `
          <div class="font-bold text-royal">Multicaixa Express — Conta Oficial Kamba</div>
          <p class="text-neutral-600">Transfira <strong>${totalStr}</strong> para o número:</p>
          <div class="flex items-center justify-between bg-bridal border border-beige-deep rounded-xl p-3">
            <div><strong class="font-mono text-sm">${acc.mcxPhone}</strong><div class="text-[11px] text-neutral-500">${acc.mcxHolder}</div></div>
            <button type="button" onclick="copyText('${acc.mcxPhone}')" class="px-3 py-1.5 rounded-lg bg-beige text-royal font-semibold">Copiar</button>
          </div>
        `;
      } else if (method === 'iban') {
        box.innerHTML = `
          <div class="font-bold text-royal">Transferência IBAN (AO06) — Conta Oficial Kamba</div>
          <p class="text-neutral-600">Transfira <strong>${totalStr}</strong> para o IBAN:</p>
          <div class="flex items-center justify-between gap-2 bg-bridal border border-beige-deep rounded-xl p-3">
            <div class="min-w-0"><strong class="font-mono text-xs sm:text-sm block truncate">${acc.iban}</strong><div class="text-[11px] text-neutral-500 truncate">${acc.ibanHolder}</div></div>
            <button type="button" onclick="copyText('${acc.iban}')" class="px-3 py-1.5 rounded-lg bg-beige text-royal font-semibold shrink-0">Copiar</button>
          </div>
        `;
      } else if (method === 'account') {
        box.innerHTML = `
          <div class="font-bold text-royal">Conta Bancária — Conta Oficial Kamba</div>
          <p class="text-neutral-600">Liquide <strong>${totalStr}</strong> na conta:</p>
          <div class="flex items-center justify-between gap-2 bg-bridal border border-beige-deep rounded-xl p-3">
            <div><strong class="font-mono text-sm">Conta: ${acc.bankAccount}</strong><div class="text-[11px] text-neutral-500">${acc.bankHolder}</div></div>
            <button type="button" onclick="copyText('${acc.bankAccount}')" class="px-3 py-1.5 rounded-lg bg-beige text-royal font-semibold shrink-0">Copiar</button>
          </div>
        `;
      } else {
        box.innerHTML = `
          <div class="font-bold text-royal">Pagamento por Referência — ${acc.refLabel}</div>
          <div class="grid grid-cols-3 gap-2 bg-bridal border border-beige-deep rounded-xl p-3 text-center">
            <div><span class="block text-[10px] text-neutral-400">Entidade</span><strong class="font-mono">${acc.refEntity}</strong></div>
            <div><span class="block text-[10px] text-neutral-400">Referência</span><strong class="font-mono text-royal">${drawerGeneratedRef}</strong></div>
            <div><span class="block text-[10px] text-neutral-400">Valor</span><strong>${totalStr}</strong></div>
          </div>
        `;
      }
    }

    function copyText(val) {
      const inp = document.createElement('input');
      inp.value = val;
      document.body.appendChild(inp);
      inp.select();
      document.execCommand('copy');
      document.body.removeChild(inp);
      showToast(`Copiado: ${val}`, 'success');
    }

    function handleReceiptUpload(input) {
      const file = input.files?.[0];
      if (!file) { tempReceiptDoc = null; return; }
      const sizeStr = Math.max(1, Math.round(file.size / 1024)) + ' KB';
      if (file.type.startsWith('image/')) {
        const reader = new FileReader();
        reader.onload = ev => {
          tempReceiptDoc = { name: file.name, size: sizeStr, type: file.type, previewUrl: ev.target.result };
        };
        reader.readAsDataURL(file);
      } else {
        tempReceiptDoc = { name: file.name, size: sizeStr, type: file.type || 'application/pdf', previewUrl: null };
      }
    }

    function submitClientBooking(e) {
      e.preventDefault();
      const proId = document.getElementById('drawer-pro-id').value;
      const pro = db.providers.find(p => p.id === proId);
      if (!pro) return;

      const clientName = document.getElementById('drawer-client-name').value.trim();
      const clientPhone = document.getElementById('drawer-client-phone').value.trim();
      const serviceDate = document.getElementById('drawer-service-date').value;

      if (!clientName || !clientPhone || !serviceDate || !tempReceiptDoc) {
        showToast('Preencha todos os dados e anexe o comprovativo de pagamento.', 'error');
        return;
      }

      const base = Number(pro.basePrice);
      const retention = Math.round(base * (Number(db.pricing.commissionPct) / 100)) + Number(db.pricing.fixedFeeKz);
      const total = base + retention;

      const pmLabels = {
        mcx: 'Multicaixa Express',
        iban: 'Transferência IBAN',
        account: 'Conta Bancária',
        reference: 'Pagamento por Referência'
      };

      const booking = {
        id: 'KMB-R-' + Math.floor(500 + Math.random() * 499),
        providerId: pro.id,
        providerName: pro.name,
        specialty: pro.specialty,
        clientName,
        clientPhone,
        serviceDate,
        netPayoutAmount: base,
        retentionAmount: retention,
        totalPaidToCompany: total,
        paymentMethod: drawerPaymentMethod,
        paymentMethodLabel: pmLabels[drawerPaymentMethod],
        referenceCode: drawerPaymentMethod === 'reference'
          ? drawerGeneratedRef
          : `${drawerPaymentMethod.toUpperCase()}-${Math.floor(100000 + Math.random() * 899999)}`,
        paymentStatus: 'pending_validation',
        payoutStatus: 'pending_payout',
        payoutReference: '',
        payoutDate: '',
        createdAt: new Date().toLocaleString('pt-AO'),
        receipt: tempReceiptDoc
      };

      db.bookings.unshift(booking);
      saveDatabase();
      closeBookingDrawer();
      document.getElementById('booking-drawer-form').reset();
      switchClientSubtab('bookings');
      showToast(`Reserva ${booking.id} criada! Comprovativo enviado para a conta oficial da Kamba.`, 'success');
    }

    function searchBookingByCode() {
      renderClientBookings();
    }

    function renderClientBookings() {
      const listEl = document.getElementById('client-bookings-list');
      const codeFilter = (document.getElementById('client-lookup-code')?.value || '').trim().toUpperCase();
      const items = db.bookings.filter(b => !codeFilter || b.id.toUpperCase().includes(codeFilter));

      if (items.length === 0) {
        listEl.innerHTML = `
          <div class="md:col-span-2 rounded-3xl bg-beige/60 border border-beige-deep p-12 text-center space-y-2">
            <h4 class="font-serif text-2xl font-medium text-royal">Nenhuma reserva encontrada</h4>
            <p class="text-xs text-neutral-600">Quando efetuar uma reserva no catálogo, o estado da validação aparecerá aqui.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = items.map(b => {
        const validated = b.paymentStatus === 'validated';
        const rejected = b.paymentStatus === 'rejected';
        const badgeCls = validated
          ? 'bg-emerald-100 text-emerald-900 border-emerald-300'
          : (rejected ? 'bg-rose-100 text-rose-900 border-rose-300' : 'bg-amber-100 text-amber-900 border-amber-300');
        const badgeText = validated
          ? 'Pagamento Validado na Empresa'
          : (rejected ? 'Comprovativo Recusado' : 'Em Validação na Empresa');

        return `
          <div class="rounded-[1.75rem] bg-beige/60 border border-beige-deep p-6 space-y-4 shadow-card">
            <div class="flex items-start justify-between gap-2">
              <div>
                <span class="font-mono text-xs font-bold text-nude">${b.id}</span>
                <h4 class="font-serif text-2xl font-semibold text-royal mt-0.5">${b.providerName}</h4>
                <p class="text-xs text-neutral-600">${b.specialty}</p>
              </div>
              <span class="px-3 py-1 rounded-full border text-[11px] font-semibold shrink-0 ${badgeCls}">${badgeText}</span>
            </div>
            <div class="grid grid-cols-2 gap-3 rounded-2xl bg-bridal border border-beige-deep p-4 text-xs">
              <div><span class="block text-[10px] uppercase text-neutral-400">Data</span><strong>${b.serviceDate}</strong></div>
              <div><span class="block text-[10px] uppercase text-neutral-400">Canal</span><strong>${b.paymentMethodLabel}</strong></div>
              <div><span class="block text-[10px] uppercase text-neutral-400">Referência</span><strong class="font-mono text-royal">${b.referenceCode}</strong></div>
              <div><span class="block text-[10px] uppercase text-neutral-400">Total Liquidado</span><strong>${formatAOA(b.totalPaidToCompany)}</strong></div>
            </div>
            <div class="text-[11px] text-neutral-500 flex justify-between">
              <span>Comprovativo: <strong>${b.receipt?.name || 'Anexado'}</strong></span>
              <span>${b.createdAt}</span>
            </div>
          </div>
        `;
      }).join('');
    }

    // =====================================================================
    // SALA 2: SALA DOS PROFISSIONAIS (LOGIN, CADASTRO E PAINEL INTERNO)
    // =====================================================================
    function enterProfessionalSubtab(subtab) {
      proAuthTab = subtab;
      enterRoom('professional');
    }

    function switchProAuthTab(tab) {
      proAuthTab = tab;
      document.querySelectorAll('.pro-auth-tab').forEach(btn => {
        const active = btn.dataset.proTab === tab;
        btn.classList.toggle('bg-royal', active);
        btn.classList.toggle('text-bridal', active);
        btn.classList.toggle('text-neutral-700', !active);
      });

      document.getElementById('pro-form-login').classList.toggle('hidden', tab !== 'login');
      document.getElementById('pro-form-register').classList.toggle('hidden', tab !== 'register');

      if (tab === 'register') {
        const sel = document.getElementById('pro-reg-category');
        sel.innerHTML = CATEGORIES.map(c => `<option value="${c}">${c}</option>`).join('');
        syncProSuggestedPriceNote();
      }
      lucide.createIcons();
    }

    function syncProSuggestedPriceNote() {
      const cat = document.getElementById('pro-reg-category')?.value;
      const note = document.getElementById('pro-reg-suggested-note');
      if (cat && note) {
        note.textContent = `Referência da categoria: ${formatAOA(db.pricing.categorySuggested[cat] || 40000)}`;
      }
    }

    function handleProDocUpload(input, key) {
      const fb = document.getElementById(`pro-fb-${key}`);
      const file = input.files?.[0];
      if (!file) {
        tempProDocs[key] = null;
        fb.textContent = 'Nenhum ficheiro selecionado.';
        return;
      }

      if (key === 'cv') {
        const isPdf = file.type === 'application/pdf' || file.name.toLowerCase().endsWith('.pdf');
        if (!isPdf) {
          input.value = '';
          tempProDocs.cv = null;
          fb.innerHTML = `<span class="text-rose-700 font-bold">Formato rejeitado: o currículo deve ser estritamente .PDF.</span>`;
          showToast('O Currículo Profissional exige obrigatoriamente o formato .PDF.', 'error');
          return;
        }
      }

      if (file.size > 5 * 1024 * 1024) {
        input.value = '';
        tempProDocs[key] = null;
        fb.innerHTML = `<span class="text-rose-700 font-bold">Ficheiro acima de 5 MB.</span>`;
        showToast('O ficheiro excede o limite de 5 MB.', 'error');
        return;
      }

      const sizeStr = Math.max(1, Math.round(file.size / 1024)) + ' KB';
      if (file.type.startsWith('image/')) {
        const reader = new FileReader();
        reader.onload = ev => {
          tempProDocs[key] = { name: file.name, size: sizeStr, type: file.type, previewUrl: ev.target.result };
          fb.innerHTML = `<span class="text-royal font-semibold">✓ ${file.name} (${sizeStr})</span>`;
        };
        reader.readAsDataURL(file);
      } else {
        tempProDocs[key] = { name: file.name, size: sizeStr, type: file.type || 'application/pdf', previewUrl: null };
        fb.innerHTML = `<span class="text-royal font-semibold">✓ PDF validado: ${file.name} (${sizeStr})</span>`;
      }
    }

    function handleProfessionalRegister(e) {
      e.preventDefault();
      const name = document.getElementById('pro-reg-name').value.trim();
      const phone = document.getElementById('pro-reg-phone').value.trim();
      const nif = document.getElementById('pro-reg-nif').value.trim().toUpperCase();
      const zone = document.getElementById('pro-reg-zone').value.trim();
      const password = document.getElementById('pro-reg-password').value;
      const passwordConfirm = document.getElementById('pro-reg-password-confirm').value;
      const category = document.getElementById('pro-reg-category').value;
      const specialty = document.getElementById('pro-reg-specialty').value.trim();
      const basePrice = Number(document.getElementById('pro-reg-base-price').value);
      const bio = document.getElementById('pro-reg-bio').value.trim();
      const payoutMethod = document.getElementById('pro-reg-payout-method').value;
      const payoutDetails = document.getElementById('pro-reg-payout-details').value.trim();
      const payoutHolder = document.getElementById('pro-reg-payout-holder').value.trim();

      if (!name || !phone || !nif || !zone || !password || !specialty || !basePrice || !bio || !payoutDetails || !payoutHolder) {
        showToast('Preencha todos os campos obrigatórios.', 'error');
        return;
      }

      if (password.length < 4 || password !== passwordConfirm) {
        showToast('As senhas não coincidem ou têm menos de 4 caracteres.', 'error');
        return;
      }

      if (!tempProDocs.photo || !tempProDocs.bi || !tempProDocs.cv) {
        showToast('Anexe obrigatoriamente a Fotografia, o BI e o Currículo em .PDF.', 'error');
        return;
      }

      const duplicate = db.providers.find(p => p.nif === nif || p.phone === phone);
      if (duplicate) {
        showToast('Já existe uma conta registada com este NIF ou Telefone.', 'error');
        return;
      }

      const newPro = {
        id: 'kmb-pro-' + Date.now(),
        dossierCode: 'KMB-2026-' + Math.floor(100 + Math.random() * 899),
        name,
        phone,
        nif,
        zone,
        password,
        category,
        specialty,
        basePrice,
        bio,
        payoutAccount: {
          method: payoutMethod,
          details: payoutDetails,
          holder: payoutHolder
        },
        status: 'pending',
        submittedAt: new Date().toISOString().split('T')[0],
        managerNotes: 'Dossiê submetido com sucesso. Aguarda auditoria documental da gestora.',
        photoUrl: tempProDocs.photo.previewUrl || `https://placehold.co/600x450/133829/FAF7F2?text=${encodeURIComponent(name.charAt(0))}`,
        documents: { ...tempProDocs }
      };

      db.providers.unshift(newPro);
      db.activeProfessionalId = newPro.id;
      saveDatabase();

      document.getElementById('professional-register-form').reset();
      tempProDocs = { photo: null, bi: null, cv: null };
      renderProfessionalRoom();
      showToast(`Conta criada! Dossiê ${newPro.dossierCode} enviado para análise.`, 'success');
    }

    function handleProfessionalLogin(e) {
      e.preventDefault();
      const iden = document.getElementById('pro-login-identifier').value.trim().toUpperCase();
      const pw = document.getElementById('pro-login-password').value;

      const found = db.providers.find(p =>
        (p.nif.toUpperCase() === iden || p.phone.replace(/\s+/g, '') === iden.replace(/\s+/g, '')) &&
        p.password === pw
      );

      if (!found) {
        showToast('Credenciais inválidas. Verifique o NIF/Telefone e a senha.', 'error');
        return;
      }

      db.activeProfessionalId = found.id;
      saveDatabase();
      document.getElementById('pro-login-identifier').value = '';
      document.getElementById('pro-login-password').value = '';
      renderProfessionalRoom();
      showToast(`Bem-vindo(a), ${found.name}.`, 'success');
    }

    function logoutProfessional() {
      db.activeProfessionalId = null;
      saveDatabase();
      renderProfessionalRoom();
      showToast('Sessão terminada.', 'info');
    }

    function renderProfessionalRoom() {
      const authBox = document.getElementById('pro-auth-container');
      const dashBox = document.getElementById('pro-dashboard-container');
      const pro = db.providers.find(p => p.id === db.activeProfessionalId);

      if (!pro) {
        authBox.classList.remove('hidden');
        dashBox.classList.add('hidden');
        switchProAuthTab(proAuthTab);
        return;
      }

      authBox.classList.add('hidden');
      dashBox.classList.remove('hidden');

      const fallbackImg = `https://placehold.co/200x200/133829/FAF7F2?text=${encodeURIComponent(pro.name.charAt(0))}`;
      const photoEl = document.getElementById('pro-dash-photo');
      photoEl.src = pro.photoUrl || fallbackImg;
      photoEl.onerror = () => { photoEl.src = fallbackImg; };

      document.getElementById('pro-dash-code').textContent = pro.dossierCode;
      document.getElementById('pro-dash-name').textContent = pro.name;
      document.getElementById('pro-dash-meta').textContent = `${pro.category} • ${pro.specialty} • ${pro.zone}`;
      document.getElementById('pro-dash-notes').textContent = pro.managerNotes || 'Em análise documental.';
      document.getElementById('pro-dash-nif').textContent = pro.nif;
      document.getElementById('pro-dash-base-price').textContent = formatAOA(pro.basePrice);
      document.getElementById('pro-dash-payout').textContent = `${pro.payoutAccount.method}: ${pro.payoutAccount.details}`;

      const statusMeta = {
        pending: { label: 'Em Análise pela Gestora', cls: 'bg-amber-300 text-obsidian' },
        approved: { label: 'Aprovado & Publicado no Catálogo', cls: 'bg-emerald-300 text-obsidian' },
        correction: { label: 'Correção Solicitada', cls: 'bg-orange-300 text-obsidian' },
        rejected: { label: 'Rejeitado', cls: 'bg-rose-400 text-obsidian' }
      };
      const sm = statusMeta[pro.status] || statusMeta.pending;
      const badge = document.getElementById('pro-dash-status-badge');
      badge.textContent = sm.label;
      badge.className = `px-3 py-0.5 rounded-full text-[11px] font-bold ${sm.cls}`;

      const myBookings = db.bookings.filter(b => b.providerId === pro.id && b.paymentStatus !== 'rejected');
      const totalEarnings = myBookings
        .filter(b => b.paymentStatus === 'validated')
        .reduce((s, b) => s + Number(b.netPayoutAmount || 0), 0);
      document.getElementById('pro-dash-earnings').textContent = formatAOA(totalEarnings);

      const listEl = document.getElementById('pro-dash-bookings-list');
      if (myBookings.length === 0) {
        listEl.innerHTML = `
          <div class="md:col-span-2 rounded-3xl bg-beige/60 border border-beige-deep p-10 text-center text-xs text-neutral-600">
            Ainda não existem serviços contratados para o seu perfil. Assim que o seu dossiê estiver aprovado e um cliente reservar, aparecerá aqui.
          </div>
        `;
      } else {
        listEl.innerHTML = myBookings.map(b => `
          <div class="rounded-[1.75rem] bg-beige/60 border border-beige-deep p-6 space-y-3 shadow-card">
            <div class="flex items-center justify-between">
              <span class="font-mono text-xs font-bold text-nude">${b.id}</span>
              <span class="px-3 py-1 rounded-full text-[11px] font-semibold ${
                b.payoutStatus === 'paid_out'
                  ? 'bg-emerald-100 text-emerald-900'
                  : (b.paymentStatus === 'validated' ? 'bg-royal-soft text-royal' : 'bg-amber-100 text-amber-900')
              }">
                ${b.payoutStatus === 'paid_out'
                  ? `Repasse Concluído (${b.payoutReference})`
                  : (b.paymentStatus === 'validated' ? 'Pago na Empresa • Aguarda Repasse' : 'Pagamento do Cliente em Validação')}
              </span>
            </div>
            <h4 class="font-serif text-2xl font-semibold text-obsidian">Cliente: ${b.clientName}</h4>
            <div class="text-xs text-neutral-600">Data do Serviço: <strong>${b.serviceDate}</strong> • Contacto: ${b.clientPhone}</div>
            <div class="pt-2 border-t border-beige-deep flex items-center justify-between text-xs">
              <span>Seu Valor Líquido:</span>
              <strong class="font-serif text-xl text-royal">${formatAOA(b.netPayoutAmount)}</strong>
            </div>
          </div>
        `).join('');
      }
      lucide.createIcons();
    }

    // =====================================================================
    // SALA 3: ÁREA PRIVADA DA GESTORA (OCULTA AO PÚBLICO)
    // =====================================================================
    function handleManagerLogin(e) {
      e.preventDefault();
      const input = document.getElementById('admin-password-input');
      const err = document.getElementById('admin-login-error');
      if (input.value === db.managerPassword) {
        db.managerAuthenticated = true;
        input.value = '';
        err.classList.add('hidden');
        saveDatabase();
        renderAdminRoom();
        showToast('Área Privada da Gestora desbloqueada.', 'success');
      } else {
        err.classList.remove('hidden');
        showToast('Senha incorreta.', 'error');
      }
    }

    function lockManagerArea() {
      db.managerAuthenticated = false;
      saveDatabase();
      enterRoom('portal');
      showToast('Área Privada bloqueada.', 'info');
    }

    function renderAdminRoom() {
      const lock = document.getElementById('admin-lock-screen');
      const consoleEl = document.getElementById('admin-console');

      if (!db.managerAuthenticated) {
        lock.classList.remove('hidden');
        consoleEl.classList.add('hidden');
        lucide.createIcons();
        return;
      }

      lock.classList.add('hidden');
      consoleEl.classList.remove('hidden');

      const pendingDossiers = db.providers.filter(p => p.status === 'pending').length;
      const validatedBookings = db.bookings.filter(b => b.paymentStatus === 'validated');
      const receivedTotal = validatedBookings.reduce((s, b) => s + Number(b.totalPaidToCompany || 0), 0);
      const retentionTotal = validatedBookings.reduce((s, b) => s + Number(b.retentionAmount || 0), 0);
      const pendingPayoutTotal = validatedBookings
        .filter(b => b.payoutStatus !== 'paid_out')
        .reduce((s, b) => s + Number(b.netPayoutAmount || 0), 0);

      document.getElementById('adm-kpi-dossiers').textContent = pendingDossiers;
      document.getElementById('adm-kpi-received').textContent = formatAOA(receivedTotal);
      document.getElementById('adm-kpi-retention').textContent = formatAOA(retentionTotal);
      document.getElementById('adm-kpi-payout').textContent = formatAOA(pendingPayoutTotal);

      switchAdminSubtab(adminSubtab);
      lucide.createIcons();
    }

    function switchAdminSubtab(subtab) {
      adminSubtab = subtab;
      document.querySelectorAll('.adm-panel').forEach(p => p.classList.add('hidden'));
      document.getElementById(`adm-panel-${subtab}`)?.classList.remove('hidden');

      document.querySelectorAll('.adm-subtab').forEach(btn => {
        const active = btn.dataset.admTab === subtab;
        btn.classList.toggle('bg-obsidian', active);
        btn.classList.toggle('text-bridal', active);
        btn.classList.toggle('bg-beige/70', !active);
      });

      if (subtab === 'dossiers') renderAdminDossiers();
      if (subtab === 'custody') renderAdminBookings();
      if (subtab === 'accounts') loadCompanyAccountsForm();
      if (subtab === 'settings') loadPricingSettingsForm();
    }

    function renderAdminDossiers() {
      const listEl = document.getElementById('adm-dossiers-list');
      if (db.providers.length === 0) {
        listEl.innerHTML = `
          <div class="lg:col-span-2 rounded-3xl bg-beige/60 border border-beige-deep p-12 text-center space-y-2">
            <h4 class="font-serif text-2xl font-medium text-obsidian">Nenhum dossiê submetido ainda</h4>
            <p class="text-xs text-neutral-600">Quando um profissional criar conta na Sala dos Profissionais, o dossiê completo aparecerá aqui para aprovação.</p>
          </div>
        `;
        return;
      }

      const statusLabels = {
        pending: { text: 'Pendente', cls: 'bg-amber-100 text-amber-900' },
        approved: { text: 'Aprovado', cls: 'bg-emerald-100 text-emerald-900' },
        correction: { text: 'Correção', cls: 'bg-orange-100 text-orange-900' },
        rejected: { text: 'Rejeitado', cls: 'bg-rose-100 text-rose-900' }
      };

      listEl.innerHTML = db.providers.map(p => {
        const st = statusLabels[p.status] || statusLabels.pending;
        return `
          <div class="rounded-[1.75rem] bg-bridal border border-beige-deep p-6 shadow-card space-y-4">
            <div class="flex items-start justify-between gap-3">
              <div class="flex items-center gap-3.5">
                <img src="${p.photoUrl}" onerror="this.src='https://placehold.co/120x120/111111/FAF7F2?text=K'"
                  class="w-14 h-14 rounded-2xl object-cover border border-beige-deep" />
                <div>
                  <span class="font-mono text-xs font-bold text-nude">${p.dossierCode} • ${p.submittedAt}</span>
                  <h4 class="font-serif text-2xl font-semibold text-obsidian">${p.name}</h4>
                  <p class="text-xs text-neutral-600">${p.category} — ${p.specialty} (${p.zone})</p>
                </div>
              </div>
              <span class="px-3 py-1 rounded-full text-[11px] font-semibold ${st.cls}">${st.text}</span>
            </div>

            <div class="rounded-2xl bg-beige/60 border border-beige-deep p-3.5 text-xs space-y-1">
              <div><strong>NIF:</strong> <span class="font-mono">${p.nif}</span> • <strong>Tel:</strong> ${p.phone} • <strong>Líquido:</strong> <span class="text-royal font-bold">${formatAOA(p.basePrice)}</span></div>
              <div><strong>Conta de Repasse:</strong> ${p.payoutAccount.method} — <span class="font-mono">${p.payoutAccount.details}</span> (${p.payoutAccount.holder})</div>
              <div><strong>Documentos:</strong> Foto (${p.documents?.photo?.size || 'OK'}), BI (${p.documents?.bi?.name || 'BI'}), CV (${p.documents?.cv?.name || 'CV.pdf'})</div>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-beige-deep">
              <button type="button" onclick="openDossierModal('${p.id}')"
                class="px-4 py-2.5 rounded-xl bg-obsidian text-bridal text-xs font-semibold">
                Inspecionar & Parecer
              </button>
              <div class="flex gap-1.5">
                <button type="button" onclick="setDossierDecision('${p.id}', 'approved')"
                  class="px-3.5 py-2.5 rounded-xl bg-royal text-bridal text-xs font-semibold">
                  Aprovar
                </button>
                <button type="button" onclick="setDossierDecision('${p.id}', 'correction')"
                  class="px-3.5 py-2.5 rounded-xl bg-amber-100 text-amber-950 text-xs font-semibold">
                  Correção
                </button>
                <button type="button" onclick="setDossierDecision('${p.id}', 'rejected')"
                  class="px-3.5 py-2.5 rounded-xl bg-rose-100 text-rose-950 text-xs font-semibold">
                  Rejeitar
                </button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function openDossierModal(proId) {
      const p = db.providers.find(item => item.id === proId);
      if (!p) return;
      document.getElementById('modal-dossier-code').textContent = `DOSSIÊ • ${p.dossierCode}`;
      document.getElementById('modal-dossier-title').textContent = p.name;

      document.getElementById('modal-dossier-body').innerHTML = `
        <div class="flex flex-col sm:flex-row items-center gap-5 rounded-2xl bg-beige/60 border border-beige-deep p-5">
          <img src="${p.photoUrl}" class="w-24 h-24 rounded-2xl object-cover border border-beige-deep shrink-0" />
          <div class="text-xs space-y-1.5">
            <div class="font-bold text-nude uppercase">${p.category} • ${p.zone}</div>
            <h4 class="font-serif text-2xl font-semibold">${p.specialty}</h4>
            <p class="text-neutral-600">${p.bio}</p>
            <div class="font-mono text-[11px] pt-1">NIF: <strong>${p.nif}</strong> | Tel: <strong>${p.phone}</strong> | Valor Base: <strong>${formatAOA(p.basePrice)}</strong></div>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs">
          <div class="rounded-xl bg-white border border-beige-deep p-3.5"><strong>1. Fotografia</strong><div class="text-neutral-500 mt-0.5">${p.documents?.photo?.name || 'Anexada'}</div></div>
          <div class="rounded-xl bg-white border border-beige-deep p-3.5"><strong>2. Bilhete de Identidade</strong><div class="text-neutral-500 mt-0.5">${p.documents?.bi?.name || 'BI'}</div></div>
          <div class="rounded-xl bg-royal-soft border border-royal/30 p-3.5"><strong class="text-royal">3. Currículo (.PDF)</strong><div class="text-neutral-700 mt-0.5">${p.documents?.cv?.name || 'CV.pdf'}</div></div>
        </div>

        <div class="space-y-2">
          <label class="block text-xs font-bold">Parecer / Nota para o Profissional</label>
          <textarea id="modal-manager-notes" rows="2" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-beige-deep text-xs">${p.managerNotes || ''}</textarea>
        </div>

        <div class="flex justify-end gap-2">
          <button type="button" onclick="saveModalDossierDecision('${p.id}', 'rejected')" class="px-4 py-2.5 rounded-xl bg-rose-100 text-rose-950 text-xs font-semibold">Rejeitar</button>
          <button type="button" onclick="saveModalDossierDecision('${p.id}', 'correction')" class="px-4 py-2.5 rounded-xl bg-amber-100 text-amber-950 text-xs font-semibold">Pedir Correção</button>
          <button type="button" onclick="saveModalDossierDecision('${p.id}', 'approved')" class="px-5 py-2.5 rounded-xl bg-royal text-bridal text-xs font-semibold">Aprovar & Publicar</button>
        </div>
      `;
      document.getElementById('dossier-modal').classList.remove('hidden');
    }

    function closeDossierModal() {
      document.getElementById('dossier-modal').classList.add('hidden');
    }

    function saveModalDossierDecision(proId, status) {
      const p = db.providers.find(item => item.id === proId);
      if (p) {
        p.managerNotes = document.getElementById('modal-manager-notes').value.trim();
      }
      setDossierDecision(proId, status);
      closeDossierModal();
    }

    function setDossierDecision(proId, status) {
      const p = db.providers.find(item => item.id === proId);
      if (!p) return;
      p.status = status;
      if (status === 'approved' && (!p.managerNotes || p.managerNotes.includes('Aguarda auditoria'))) {
        p.managerNotes = 'Dossiê aprovado pela gestora. Perfil publicado no catálogo de clientes.';
      }
      saveDatabase();
      renderAdminRoom();
      showToast(`Dossiê ${p.dossierCode} atualizado para "${status}".`, 'success');
    }

    function renderAdminBookings() {
      const listEl = document.getElementById('adm-bookings-list');
      if (db.bookings.length === 0) {
        listEl.innerHTML = `
          <div class="lg:col-span-2 rounded-3xl bg-beige/60 border border-beige-deep p-12 text-center text-xs text-neutral-600">
            Nenhum pagamento ou reserva registada ainda.
          </div>
        `;
        return;
      }

      listEl.innerHTML = db.bookings.map(b => {
        const pro = db.providers.find(p => p.id === b.providerId);
        const payoutStr = pro ? `${pro.payoutAccount.method}: ${pro.payoutAccount.details} (${pro.payoutAccount.holder})` : 'Conta não localizada';
        const isValidated = b.paymentStatus === 'validated';
        const isPaidOut = b.payoutStatus === 'paid_out';

        return `
          <div class="rounded-[1.75rem] bg-bridal border border-beige-deep p-6 shadow-card space-y-4">
            <div class="flex items-start justify-between gap-2">
              <div>
                <span class="font-mono text-xs font-bold text-nude">${b.id} • ${b.paymentMethodLabel}</span>
                <h4 class="font-serif text-2xl font-semibold text-obsidian">${b.clientName} → ${b.providerName}</h4>
                <p class="text-xs text-neutral-600">Data: ${b.serviceDate} • Ref: <span class="font-mono">${b.referenceCode}</span></p>
              </div>
              <span class="px-3 py-1 rounded-full text-[11px] font-semibold ${
                isValidated ? 'bg-emerald-100 text-emerald-900' : 'bg-amber-100 text-amber-900'
              }">
                ${isValidated ? (isPaidOut ? 'Liquidado & Repassado' : 'Na Conta Empresa') : 'Pendente'}
              </span>
            </div>

            <div class="grid grid-cols-3 gap-2 rounded-xl bg-beige/60 p-3.5 text-xs">
              <div><span class="block text-[10px] text-neutral-500">Pago à Empresa</span><strong>${formatAOA(b.totalPaidToCompany)}</strong></div>
              <div><span class="block text-[10px] text-neutral-500">Retenção Kamba</span><strong class="text-nude-dark">${formatAOA(b.retentionAmount)}</strong></div>
              <div><span class="block text-[10px] text-neutral-500">Repasse Líquido</span><strong class="text-royal">${formatAOA(b.netPayoutAmount)}</strong></div>
            </div>

            <div class="rounded-xl bg-beige-soft border border-beige-deep p-3.5 text-xs space-y-1">
              <div><strong>Comprovativo Cliente:</strong> ${b.receipt?.name || 'Anexado'} (${b.receipt?.size || ''})</div>
              <div><strong>Conta do Profissional:</strong> <span class="font-mono">${payoutStr}</span></div>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-beige-deep">
              ${!isValidated ? `
                <div class="flex gap-2">
                  <button type="button" onclick="reviewClientPayment('${b.id}', 'validated')" class="px-4 py-2 rounded-xl bg-royal text-bridal text-xs font-semibold">Validar Entrada</button>
                  <button type="button" onclick="reviewClientPayment('${b.id}', 'rejected')" class="px-4 py-2 rounded-xl bg-rose-100 text-rose-950 text-xs font-semibold">Recusar</button>
                </div>
              ` : `<span class="text-xs font-semibold text-emerald-800">✓ Confirmado na conta da empresa</span>`}

              ${isValidated && !isPaidOut ? `
                <div class="flex items-center gap-2">
                  <input type="text" id="adm-payout-ref-${b.id}" placeholder="Ref. transferência"
                    class="px-3 py-2 rounded-xl bg-white border border-beige-deep text-xs font-mono w-36" />
                  <button type="button" onclick="executeProviderPayout('${b.id}')"
                    class="px-4 py-2 rounded-xl bg-obsidian text-bridal text-xs font-semibold">
                    Confirmar Repasse (${formatAOA(b.netPayoutAmount)})
                  </button>
                </div>
              ` : (isPaidOut ? `<span class="text-xs font-bold text-royal">Repassado (${b.payoutReference})</span>` : '')}
            </div>
          </div>
        `;
      }).join('');
    }

    function reviewClientPayment(bookingId, status) {
      const b = db.bookings.find(item => item.id === bookingId);
      if (!b) return;
      b.paymentStatus = status;
      saveDatabase();
      renderAdminRoom();
      showToast(status === 'validated' ? 'Entrada validada na conta da empresa.' : 'Comprovativo recusado.', 'success');
    }

    function executeProviderPayout(bookingId) {
      const b = db.bookings.find(item => item.id === bookingId);
      if (!b) return;
      const refVal = document.getElementById(`adm-payout-ref-${bookingId}`)?.value.trim();
      b.payoutStatus = 'paid_out';
      b.payoutReference = refVal || ('REP-' + Date.now().toString().slice(-6));
      b.payoutDate = new Date().toLocaleString('pt-AO');
      saveDatabase();
      renderAdminRoom();
      showToast(`Repasse de ${formatAOA(b.netPayoutAmount)} registado para ${b.providerName}.`, 'success');
    }

    function loadCompanyAccountsForm() {
      const a = db.receivingAccounts;
      document.getElementById('cfg-acc-mcx-phone').value = a.mcxPhone;
      document.getElementById('cfg-acc-mcx-holder').value = a.mcxHolder;
      document.getElementById('cfg-acc-iban').value = a.iban;
      document.getElementById('cfg-acc-iban-holder').value = a.ibanHolder;
      document.getElementById('cfg-acc-bank').value = a.bankAccount;
      document.getElementById('cfg-acc-bank-holder').value = a.bankHolder;
      document.getElementById('cfg-acc-ref-entity').value = a.refEntity;
      document.getElementById('cfg-acc-ref-label').value = a.refLabel;
    }

    function saveCompanyAccounts(e) {
      e.preventDefault();
      db.receivingAccounts = {
        mcxPhone: document.getElementById('cfg-acc-mcx-phone').value.trim(),
        mcxHolder: document.getElementById('cfg-acc-mcx-holder').value.trim(),
        iban: document.getElementById('cfg-acc-iban').value.trim(),
        ibanHolder: document.getElementById('cfg-acc-iban-holder').value.trim(),
        bankAccount: document.getElementById('cfg-acc-bank').value.trim(),
        bankHolder: document.getElementById('cfg-acc-bank-holder').value.trim(),
        refEntity: document.getElementById('cfg-acc-ref-entity').value.trim(),
        refLabel: document.getElementById('cfg-acc-ref-label').value.trim()
      };
      saveDatabase();
      showToast('Contas oficiais da empresa atualizadas.', 'success');
    }

    function loadPricingSettingsForm() {
      document.getElementById('cfg-commission-pct').value = db.pricing.commissionPct;
      document.getElementById('cfg-fixed-fee').value = db.pricing.fixedFeeKz;
    }

    function savePricingSettings(e) {
      e.preventDefault();
      db.pricing.commissionPct = Number(document.getElementById('cfg-commission-pct').value);
      db.pricing.fixedFeeKz = Number(document.getElementById('cfg-fixed-fee').value);
      saveDatabase();
      showToast('Comissão e taxa fixa atualizadas.', 'success');
    }

    function saveManagerNewPassword(e) {
      e.preventDefault();
      const pw = document.getElementById('cfg-new-manager-pw').value.trim();
      if (pw.length < 4) {
        showToast('A senha deve ter pelo menos 4 caracteres.', 'error');
        return;
      }
      db.managerPassword = pw;
      document.getElementById('cfg-new-manager-pw').value = '';
      saveDatabase();
      showToast('Senha privada da gestora atualizada.', 'success');
    }

    // =====================================================================
    // INICIALIZAÇÃO
    // =====================================================================
    window.addEventListener('DOMContentLoaded', () => {
      updatePortalCounts();
      if (window.location.hash === '#gestora') {
        enterRoom('admin');
      } else {
        enterRoom('portal');
      }
      lucide.createIcons();
    });
  </script>
</body>
</html>
