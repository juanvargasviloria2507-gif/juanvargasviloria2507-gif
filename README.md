<!DOCTYPE html><html lang="es"><head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Juan Isaías Vargas Viloria (@juanvargasviloria2507-gif) — GitHub Profile README</title>
  <script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
  <script id="tailwind-config">/** @type {import('tailwindcss').Config} */
globalThis.tailwind = globalThis.tailwind || {};
globalThis.tailwind.config = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        'github-canvas': '#0d1117',
        'on-github-canvas': '#e6edf3',
        'github-surface': '#161b22',
        'on-github-surface': '#e6edf3',
        'github-surface-hover': '#1c2128',
        'on-github-surface-hover': '#e6edf3',
        'github-border': '#30363d',
        'github-border-muted': '#21262d',
        'github-blue': '#58a6ff',
        'on-github-blue': '#001C38',
        'github-blue-muted': '#121d33',
        'on-github-blue-muted': '#58a6ff',
        'github-green': '#238636',
        'on-github-green': '#FFFFFF',
        'github-green-muted': '#12261e',
        'on-github-green-muted': '#44A34F',
        'text-primary': '#e6edf3',
        'text-secondary': '#8b949e',
        'lang-java': '#f89820',
        'lang-javascript': '#f1e05a',
        'lang-python': '#3572A5',
      },
      borderRadius: {
        'sm': '4px',
        'DEFAULT': '6px',
        'md': '8px',
        'lg': '12px',
        'full': '9999px',
      },
      spacing: {
        'gutter-xs': '4px',
        'gutter-sm': '8px',
        'gutter-md': '12px',
        'gutter-lg': '16px',
        'gutter-xl': '24px',
        'section': '32px',
        'page-margin': '32px',
      },
      fontFamily: {
        'display': ['"Inter"', 'sans-serif'],
        'headline': ['"Inter"', 'sans-serif'],
        'title': ['"Inter"', 'sans-serif'],
        'body': ['"Inter"', 'sans-serif'],
        'label': ['"Inter"', 'sans-serif'],
        'mono': ['"Geist Mono"', 'monospace'],
      },
      fontSize: {
        'display-md': ['32px', { lineHeight: '40px', letterSpacing: '-0.5px', fontWeight: '700' }],
        'display-md-mobile': ['26px', { lineHeight: '34px', letterSpacing: '-0.25px', fontWeight: '700' }],
        'headline-md': ['20px', { lineHeight: '28px', letterSpacing: '-0.2px', fontWeight: '600' }],
        'title-sm': ['16px', { lineHeight: '24px', letterSpacing: '0px', fontWeight: '600' }],
        'body-md': ['14px', { lineHeight: '22px', letterSpacing: '0px', fontWeight: '400' }],
        'body-sm': ['12px', { lineHeight: '18px', letterSpacing: '0px', fontWeight: '400' }],
        'label-md': ['13px', { lineHeight: '18px', letterSpacing: '0px', fontWeight: '500' }],
        'mono-sm': ['12px', { lineHeight: '16px', letterSpacing: '0px', fontWeight: '500' }],
        'mono-xs': ['12px', { lineHeight: '16px', letterSpacing: '0.2px', fontWeight: '500' }],
      },
      transitionDuration: {
        'state-change': '120ms',
      },
      transitionDelay: {
        'state-change': '0ms',
      },
      transitionTimingFunction: {
        'state-change': 'ease-out',
      },
    },
  },
};
if (typeof module !== 'undefined') module.exports = globalThis.tailwind.config;
</script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Geist+Mono:wght@400;500;600&amp;display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=block" rel="stylesheet">
  <style>
    .material-symbols-outlined, .material-symbols-rounded, .material-symbols-sharp, .material-icons {
      display: inline-block;
      width: 1em;
      height: 1em;
      line-height: 1 !important;
      box-sizing: content-box;
      overflow: hidden;
      white-space: nowrap;
      direction: ltr;
      vertical-align: middle;
    }
    [hidden] { display: none !important; }

    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes waveHand {
      0%, 55%, 100% { transform: rotate(0deg); }
      10% { transform: rotate(20deg); }
      20% { transform: rotate(-12deg); }
      30% { transform: rotate(18deg); }
      40% { transform: rotate(-8deg); }
      50% { transform: rotate(12deg); }
    }

    @keyframes barReveal {
      from {
        transform: scaleX(0);
      }
      to {
        transform: scaleX(1);
      }
    }

    @keyframes techRainFall {
      0% {
        transform: translateY(-80px) translateX(0) rotate(0deg);
        opacity: 0;
      }
      10% {
        opacity: var(--rain-opacity, 0.24);
      }
      50% {
        transform: translateY(750px) translateX(14px) rotate(180deg);
        opacity: var(--rain-opacity, 0.24);
      }
      90% {
        opacity: var(--rain-opacity, 0.24);
      }
      100% {
        transform: translateY(1620px) translateX(-10px) rotate(360deg);
        opacity: 0;
      }
    }

    .tech-rain-item {
      position: absolute;
      top: 0;
      will-change: transform, opacity;
      animation: techRainFall var(--rain-duration, 12s) linear var(--rain-delay, 0s) infinite;
      user-select: none;
    }

    .animate-section {
      animation: fadeSlideUp 420ms cubic-bezier(0.2, 0, 0, 1) both;
    }
    .delay-1 { animation-delay: 60ms; }
    .delay-2 { animation-delay: 140ms; }
    .delay-3 { animation-delay: 220ms; }
    .delay-4 { animation-delay: 300ms; }

    .animate-wave {
      display: inline-block;
      transform-origin: 70% 70%;
      animation: waveHand 2.4s ease-in-out infinite;
    }
    h1:hover .animate-wave {
      animation: waveHand 1.2s ease-in-out infinite;
    }

    .animate-bar {
      transform-origin: left center;
      animation: barReveal 700ms cubic-bezier(0.2, 0, 0, 1) 360ms both;
    }

    @keyframes techIconFloat {
      0%, 100% {
        transform: translateY(0) rotate(0deg);
      }
      35% {
        transform: translateY(-2px) rotate(5deg);
      }
      70% {
        transform: translateY(1.5px) rotate(-4deg);
      }
    }

    [data-component-id="badge-tech-pill"] {
      transition: border-color 120ms ease-out, transform 120ms ease-out;
    }
    [data-component-id="badge-tech-pill"]:hover {
      border-color: #58a6ff;
      transform: translateY(-1px);
    }
    [data-component-id="badge-tech-pill"] .material-symbols-outlined {
      animation: techIconFloat 2.8s ease-in-out infinite;
      transition: transform 150ms ease-out;
    }
    [data-component-id="badge-tech-pill"]:nth-child(2n) .material-symbols-outlined {
      animation-delay: 0.4s;
      animation-duration: 3.1s;
    }
    [data-component-id="badge-tech-pill"]:nth-child(3n) .material-symbols-outlined {
      animation-delay: 0.9s;
      animation-duration: 2.6s;
    }
    [data-component-id="badge-tech-pill"]:nth-child(4n) .material-symbols-outlined {
      animation-delay: 1.3s;
      animation-duration: 3.4s;
    }
    [data-component-id="badge-tech-pill"]:hover .material-symbols-outlined {
      animation-play-state: paused;
      transform: scale(1.2) rotate(-6deg);
    }

    @media (prefers-reduced-motion: reduce) {
      .animate-section,
      .animate-wave,
      .animate-bar,
      .tech-rain-item,
      [data-component-id="badge-tech-pill"] .material-symbols-outlined {
        animation: none !important;
      }
      * {
        transition-duration: 0.01ms !important;
      }
    }
  </style>
</head>
<body class="bg-github-canvas text-text-primary font-body antialiased">
  <div class="relative overflow-hidden min-h-[1024px] w-full bg-github-canvas py-page-margin px-gutter-lg md:px-gutter-xl" data-stitch-vh="min-h-[1024px]===min-h-screen">
    <!-- Lluvia de iconos del stack tecnológico en el fondo -->
    <div class="pointer-events-none absolute inset-0 overflow-hidden z-0" aria-hidden="true">
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-lang-java" style="left: 3%; --rain-duration: 11s; --rain-delay: -2s; --rain-opacity: 0.28;">coffee</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-on-github-green-muted" style="left: 8%; --rain-duration: 14s; --rain-delay: -7s; --rain-opacity: 0.24;">eco</span>
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-github-blue" style="left: 14%; --rain-duration: 10s; --rain-delay: -4s; --rain-opacity: 0.22;">deployed_code</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-lang-javascript" style="left: 20%; --rain-duration: 15s; --rain-delay: -11s; --rain-opacity: 0.20;">javascript</span>
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-github-blue" style="left: 27%; --rain-duration: 12.5s; --rain-delay: -6s; --rain-opacity: 0.16;">code</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-lang-java" style="left: 34%; --rain-duration: 13.5s; --rain-delay: -9s; --rain-opacity: 0.16;">analytics</span>
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-github-blue" style="left: 42%; --rain-duration: 11.5s; --rain-delay: -1.5s; --rain-opacity: 0.15;">shield</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-text-secondary" style="left: 50%; --rain-duration: 14.5s; --rain-delay: -8s; --rain-opacity: 0.16;">storage</span>
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-lang-java" style="left: 58%; --rain-duration: 12s; --rain-delay: -3.5s; --rain-opacity: 0.15;">html</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-github-blue" style="left: 65%; --rain-duration: 16s; --rain-delay: -12s; --rain-opacity: 0.16;">css</span>
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-on-github-green-muted" style="left: 73%; --rain-duration: 10.5s; --rain-delay: -5s; --rain-opacity: 0.18;">sync_alt</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-lang-java" style="left: 80%; --rain-duration: 13s; --rain-delay: -9.5s; --rain-opacity: 0.24;">commit</span>
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-github-blue" style="left: 86%; --rain-duration: 11.8s; --rain-delay: -2.8s; --rain-opacity: 0.26;">view_in_ar</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-lang-java" style="left: 91%; --rain-duration: 14.2s; --rain-delay: -6.5s; --rain-opacity: 0.26;">cloud</span>
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-github-blue" style="left: 95%; --rain-duration: 9.8s; --rain-delay: -4.2s; --rain-opacity: 0.28;">code_blocks</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-text-secondary" style="left: 6%; --rain-duration: 15.5s; --rain-delay: -13s; --rain-opacity: 0.24;">hub</span>
      <span class="material-symbols-outlined tech-rain-item text-title-sm text-lang-java" style="left: 93%; --rain-duration: 12.2s; --rain-delay: -10s; --rain-opacity: 0.24;">table_view</span>
      <span class="material-symbols-outlined tech-rain-item text-headline-md text-github-blue" style="left: 11%; --rain-duration: 13.8s; --rain-delay: -8.5s; --rain-opacity: 0.22;">integration_instructions</span>
    </div>

    <main class="relative z-10 max-w-4xl mx-auto flex flex-col gap-section">

      <!-- 1. Banner Hero / Cabecera -->
      <header class="animate-section rounded-md border border-github-border bg-gradient-to-br from-github-surface via-github-canvas to-github-blue-muted p-gutter-xl flex flex-col gap-gutter-lg">
        <div class="flex flex-wrap items-center justify-between gap-gutter-sm">
          <div class="inline-flex items-center gap-gutter-xs text-text-secondary">
            <span class="material-symbols-outlined text-body-md text-github-blue" aria-hidden="true">terminal</span>
            <span class="font-mono text-mono-sm text-text-secondary" data-design-text-token="mono-sm">juanvargasviloria2507-gif / README.md</span>
          </div>
          <div class="inline-flex items-center gap-gutter-xs text-text-secondary">
            <span class="material-symbols-outlined text-body-md text-text-secondary" aria-hidden="true">location_on</span>
            <span class="font-body text-body-sm text-text-secondary" data-design-text-token="body-sm">Barranquilla, Colombia</span>
          </div>
        </div>

        <div class="flex flex-col gap-gutter-sm">
          <h1 data-component-id="typography-display" data-component-type="typography" data-component-variant="display" data-design-text-token="display-md" class="font-display text-display-md-mobile md:text-display-md text-text-primary text-balance">Hola, soy Juan Isaías Vargas <span class="material-symbols-outlined text-display-md-mobile md:text-display-md text-lang-javascript animate-wave" aria-hidden="true">waving_hand</span></h1>
          <p class="font-body text-title-sm text-github-blue text-pretty" data-design-text-token="title-sm">Full Stack Developer </p>
        </div>

        <div class="flex flex-wrap items-center gap-gutter-md pt-gutter-xs">
          <!-- COMPONENT: button-with-icon -->
          <a href="https://www.linkedin.com/in/juan-isaias-vargas-vilora-34279732b/" target="_blank" rel="noopener noreferrer" data-component-id="button-with-icon" data-component-type="button" data-component-variant="with-icon" class="inline-flex items-center justify-center gap-gutter-sm px-gutter-md py-gutter-sm rounded bg-github-surface text-on-github-surface border border-github-border hover:bg-github-surface-hover hover:border-github-blue transition-colors duration-state-change ease-state-change">
            <span class="material-symbols-outlined text-body-md text-github-blue" aria-hidden="true">work</span>
            <span class="font-label text-label-md" data-design-text-token="label-md">LinkedIn</span>
          </a>

          <!-- COMPONENT: button-with-icon -->
          <a href="mailto:juanvargasviloria2507@gmail.com" data-component-id="button-with-icon" data-component-type="button" data-component-variant="with-icon" class="inline-flex items-center justify-center gap-gutter-sm px-gutter-md py-gutter-sm rounded bg-github-surface text-on-github-surface border border-github-border hover:bg-github-surface-hover hover:border-github-blue transition-colors duration-state-change ease-state-change">
            <span class="material-symbols-outlined text-body-md text-github-blue" aria-hidden="true">mail</span>
            <span class="font-label text-label-md" data-design-text-token="label-md">Correo</span>
          </a>

          <!-- COMPONENT: button-primary -->
          <a href="#proyectos-destacados" data-component-id="button-primary" data-component-type="button" data-component-variant="primary" class="inline-flex items-center justify-center gap-gutter-sm px-gutter-lg py-gutter-sm rounded bg-github-green text-on-github-green border border-github-green hover:opacity-90 transition-opacity duration-state-change ease-state-change">
            <span class="material-symbols-outlined text-body-md text-on-github-green" aria-hidden="true">deployed_code</span>
            <span class="font-label text-label-md" data-design-text-token="label-md">Portafolio</span>
          </a>
        </div>
      </header>

      <!-- 2. Sección "Sobre mí" -->
      <section aria-labelledby="sobre-mi-heading" class="animate-section delay-1 flex flex-col gap-gutter-lg">
        <div class="flex items-center gap-gutter-sm pb-gutter-sm border-b border-github-border-muted">
          <span class="material-symbols-outlined text-headline-md text-github-blue" aria-hidden="true">person</span>
          <h2 id="sobre-mi-heading" class="font-headline text-headline-md text-text-primary" data-design-text-token="headline-md">Sobre mí</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-gutter-lg items-stretch">
          <!-- COMPONENT: card-elevated -->
          <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col gap-gutter-md">
            <div class="flex items-start gap-gutter-md">
              <span class="material-symbols-outlined text-title-sm text-github-blue mt-gutter-xs" aria-hidden="true">account_tree</span>
              <p class="font-body text-body-md text-text-secondary text-pretty" data-design-text-token="body-md">
                Desarrollador Full Stack con fuertes conocimientos aplicados en <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">Java</span>, <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">Spring Boot</span> y <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">Angular</span>.
              </p>
            </div>
            <div class="flex items-start gap-gutter-md">
              <span class="material-symbols-outlined text-title-sm text-github-blue mt-gutter-xs" aria-hidden="true">school</span>
              <p class="font-body text-body-md text-text-secondary text-pretty" data-design-text-token="body-md">
                En formación de desarrollo de software en <span class="text-text-primary font-medium" data-design-text-token="body-md">Riwi</span> y en el programa técnico <span class="text-text-primary font-medium" data-design-text-token="body-md">Programación de Software</span> del SENA en Barranquilla.
              </p>
            </div>
          </article>

          <!-- COMPONENT: card-elevated -->
          <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col gap-gutter-md">
            <div class="flex items-start gap-gutter-md">
              <span class="material-symbols-outlined text-title-sm text-on-github-green-muted mt-gutter-xs" aria-hidden="true">rocket_launch</span>
              <p class="font-body text-body-md text-text-secondary text-pretty" data-design-text-token="body-md">
                Actualmente desarrollando <span class="text-github-blue font-medium" data-design-text-token="body-md">SkillBridge-AI</span> con CI/CD, Docker Compose y autenticación JWT en cookies <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">HttpOnly</span>.
              </p>
            </div>
            <div class="flex items-start gap-gutter-md">
              <span class="material-symbols-outlined text-title-sm text-github-blue mt-gutter-xs" aria-hidden="true">cloud_queue</span>
              <p class="font-body text-body-md text-text-secondary text-pretty" data-design-text-token="body-md">
                Interés en ingeniería de datos con <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">PySpark</span> y despliegues en AWS (<span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">EC2</span>, <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">S3</span>, <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">IAM</span>).
              </p>
            </div>
          </article>
        </div>
      </section>

      <!-- 3. Sección "Stack Tecnológico" -->
      <section aria-labelledby="stack-heading" class="animate-section delay-2 flex flex-col gap-gutter-lg">
        <div class="flex items-center gap-gutter-sm pb-gutter-sm border-b border-github-border-muted">
          <span class="material-symbols-outlined text-headline-md text-github-blue" aria-hidden="true">layers</span>
          <h2 id="stack-heading" class="font-headline text-headline-md text-text-primary" data-design-text-token="headline-md">Stack Tecnológico</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-gutter-lg items-stretch">
          <!-- Backend & Core -->
          <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col gap-gutter-md">
            <header class="flex items-center gap-gutter-sm">
              <span class="material-symbols-outlined text-title-sm text-github-blue" aria-hidden="true">dns</span>
              <h3 class="font-title text-title-sm text-text-primary" data-design-text-token="title-sm">Backend &amp; Core</h3>
            </header>
            <div class="flex flex-wrap gap-gutter-sm">
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-lang-java" aria-hidden="true">coffee</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Java 17+</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-on-github-green-muted" aria-hidden="true">eco</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Spring Boot</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">code</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Python</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-lang-java" aria-hidden="true">analytics</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">PySpark</span>
              </span>
            </div>
          </article>

          <!-- Frontend -->
          <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col gap-gutter-md">
            <header class="flex items-center gap-gutter-sm">
              <span class="material-symbols-outlined text-title-sm text-github-blue" aria-hidden="true">web</span>
              <h3 class="font-title text-title-sm text-text-primary" data-design-text-token="title-sm">Frontend</h3>
            </header>
            <div class="flex flex-wrap gap-gutter-sm">
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">shield</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Angular</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-lang-javascript" aria-hidden="true">javascript</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">JavaScript</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-lang-java" aria-hidden="true">html</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">HTML5</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">css</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">CSS3</span>
              </span>
            </div>
          </article>

          <!-- Bases de Datos -->
          <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col gap-gutter-md">
            <header class="flex items-center gap-gutter-sm">
              <span class="material-symbols-outlined text-title-sm text-github-blue" aria-hidden="true">database</span>
              <h3 class="font-title text-title-sm text-text-primary" data-design-text-token="title-sm">Bases de Datos</h3>
            </header>
            <div class="flex flex-wrap gap-gutter-sm">
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">storage</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">PostgreSQL</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-lang-java" aria-hidden="true">table_view</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">MySQL</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-on-github-green-muted" aria-hidden="true">sync_alt</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Flyway</span>
              </span>
            </div>
          </article>

          <!-- DevOps, Cloud & Herramientas -->
          <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col gap-gutter-md">
            <header class="flex items-center gap-gutter-sm">
              <span class="material-symbols-outlined text-title-sm text-github-blue" aria-hidden="true">cloud_done</span>
              <h3 class="font-title text-title-sm text-text-primary" data-design-text-token="title-sm">DevOps, Cloud &amp; Herramientas</h3>
            </header>
            <div class="flex flex-wrap gap-gutter-sm">
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">deployed_code</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Docker</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">view_in_ar</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Docker Compose</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-lang-java" aria-hidden="true">commit</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Git</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-text-primary" aria-hidden="true">hub</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">GitHub</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-lang-java" aria-hidden="true">cloud</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">AWS (EC2, S3, IAM)</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-text-secondary" aria-hidden="true">train</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Railway</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">task_alt</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">Jira</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">integration_instructions</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">IntelliJ IDEA</span>
              </span>
              <span data-component-id="badge-tech-pill" data-component-type="badge" data-component-variant="status" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs rounded-full bg-github-canvas border border-github-border text-text-primary">
                <span class="material-symbols-outlined text-body-sm text-github-blue" aria-hidden="true">code_blocks</span>
                <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">VS Code</span>
              </span>
            </div>
          </article>
        </div>
      </section>

      <!-- 4. Sección "Proyectos Destacados" -->
      <section id="proyectos-destacados" aria-labelledby="proyectos-heading" class="animate-section delay-3 flex flex-col gap-gutter-lg">
        <div class="flex items-center justify-between gap-gutter-sm pb-gutter-sm border-b border-github-border-muted">
          <div class="flex items-center gap-gutter-sm">
            <span class="material-symbols-outlined text-headline-md text-github-blue" aria-hidden="true">push_pin</span>
            <h2 id="proyectos-heading" class="font-headline text-headline-md text-text-primary" data-design-text-token="headline-md">Proyectos Destacados</h2>
          </div>
          <span class="font-mono text-mono-xs text-text-secondary" data-design-text-token="mono-xs">4 pinned repositories</span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-gutter-lg items-stretch">
          <!-- Repo 1: SkillBridge-AI -->
          <a href="https://github.com/juanvargasviloria2507-gif/SkillBridge-AI" data-component-id="card-interactive" data-component-type="card" data-component-variant="interactive" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col justify-between gap-gutter-md hover:border-github-blue hover:-translate-y-0.5 transition-[transform,border-color] duration-state-change ease-state-change">
            <div class="flex flex-col gap-gutter-sm">
              <header class="flex flex-wrap items-center justify-between gap-gutter-sm">
                <div class="flex items-center gap-gutter-sm">
                  <span class="material-symbols-outlined text-title-sm text-text-secondary" aria-hidden="true">book</span>
                  <h3 class="font-title text-title-sm text-github-blue" data-design-text-token="title-sm">SkillBridge-AI</h3>
                </div>
                <span data-component-id="badge-status" data-component-type="badge" data-component-variant="success" role="status" class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs rounded-full bg-github-green-muted border border-github-green text-on-github-green-muted">
                  <span class="font-mono text-mono-xs" data-design-text-token="mono-xs">En desarrollo</span>
                </span>
              </header>
              <p class="font-body text-body-sm text-text-secondary text-pretty" data-design-text-token="body-sm">
                Plataforma con Java, Spring Boot, JWT en cookies HttpOnly, Docker Compose, Jira y pipelines CI/CD.
              </p>
            </div>
            <footer class="flex flex-wrap items-center justify-between gap-gutter-sm pt-gutter-xs">
              <div class="flex flex-wrap items-center gap-gutter-sm">
                <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-text-secondary" data-design-text-token="mono-xs">
                  <span class="w-2.5 h-2.5 rounded-full bg-lang-java inline-block" aria-hidden="true"></span>
                  Java
                </span>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Spring Boot</span>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Docker</span>
              </div>
              <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-github-blue" data-design-text-token="mono-xs">
                <span>Ver repo</span>
                <span class="material-symbols-outlined text-body-sm" aria-hidden="true">arrow_outward</span>
              </span>
            </footer>
          </a>

          <!-- Repo 2: HelpFlow -->
          <a href="https://github.com/juanvargasviloria2507-gif/HelpFlow" data-component-id="card-interactive" data-component-type="card" data-component-variant="interactive" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col justify-between gap-gutter-md hover:border-github-blue hover:-translate-y-0.5 transition-[transform,border-color] duration-state-change ease-state-change">
            <div class="flex flex-col gap-gutter-sm">
              <header class="flex flex-wrap items-center justify-between gap-gutter-sm">
                <div class="flex items-center gap-gutter-sm">
                  <span class="material-symbols-outlined text-title-sm text-text-secondary" aria-hidden="true">book</span>
                  <h3 class="font-title text-title-sm text-github-blue" data-design-text-token="title-sm">HelpFlow</h3>
                </div>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Public</span>
              </header>
              <p class="font-body text-body-sm text-text-secondary text-pretty" data-design-text-token="body-sm">
                Microservicios con arquitectura hexagonal, PostgreSQL, Flyway, Prometheus y Testcontainers.
              </p>
            </div>
            <footer class="flex flex-wrap items-center justify-between gap-gutter-sm pt-gutter-xs">
              <div class="flex flex-wrap items-center gap-gutter-sm">
                <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-text-secondary" data-design-text-token="mono-xs">
                  <span class="w-2.5 h-2.5 rounded-full bg-lang-java inline-block" aria-hidden="true"></span>
                  Java
                </span>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">PostgreSQL</span>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Prometheus</span>
              </div>
              <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-github-blue" data-design-text-token="mono-xs">
                <span>Ver repo</span>
                <span class="material-symbols-outlined text-body-sm" aria-hidden="true">arrow_outward</span>
              </span>
            </footer>
          </a>

          <!-- Repo 3: StockBridge -->
          <a href="https://github.com/juanvargasviloria2507-gif/StockBridge" data-component-id="card-interactive" data-component-type="card" data-component-variant="interactive" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col justify-between gap-gutter-md hover:border-github-blue hover:-translate-y-0.5 transition-[transform,border-color] duration-state-change ease-state-change">
            <div class="flex flex-col gap-gutter-sm">
              <header class="flex flex-wrap items-center justify-between gap-gutter-sm">
                <div class="flex items-center gap-gutter-sm">
                  <span class="material-symbols-outlined text-title-sm text-text-secondary" aria-hidden="true">book</span>
                  <h3 class="font-title text-title-sm text-github-blue" data-design-text-token="title-sm">StockBridge</h3>
                </div>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Public</span>
              </header>
              <p class="font-body text-body-sm text-text-secondary text-pretty" data-design-text-token="body-sm">
                Sistema multi-servicio de inventarios y disponibilidad con Java, Spring Boot y excepciones de dominio.
              </p>
            </div>
            <footer class="flex flex-wrap items-center justify-between gap-gutter-sm pt-gutter-xs">
              <div class="flex flex-wrap items-center gap-gutter-sm">
                <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-text-secondary" data-design-text-token="mono-xs">
                  <span class="w-2.5 h-2.5 rounded-full bg-lang-java inline-block" aria-hidden="true"></span>
                  Java
                </span>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Spring Boot</span>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Multi-Service</span>
              </div>
              <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-github-blue" data-design-text-token="mono-xs">
                <span>Ver repo</span>
                <span class="material-symbols-outlined text-body-sm" aria-hidden="true">arrow_outward</span>
              </span>
            </footer>
          </a>

          <!-- Repo 4: The Ideal Option -->
          <a href="https://github.com/juanvargasviloria2507-gif/The-Ideal-Option" data-component-id="card-interactive" data-component-type="card" data-component-variant="interactive" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col justify-between gap-gutter-md hover:border-github-blue hover:-translate-y-0.5 transition-[transform,border-color] duration-state-change ease-state-change">
            <div class="flex flex-col gap-gutter-sm">
              <header class="flex flex-wrap items-center justify-between gap-gutter-sm">
                <div class="flex items-center gap-gutter-sm">
                  <span class="material-symbols-outlined text-title-sm text-text-secondary" aria-hidden="true">book</span>
                  <h3 class="font-title text-title-sm text-github-blue" data-design-text-token="title-sm">The Ideal Option</h3>
                </div>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Public</span>
              </header>
              <p class="font-body text-body-sm text-text-secondary text-pretty" data-design-text-token="body-sm">
                Backend con Node.js, Express.js, MySQL y despliegue en Railway.
              </p>
            </div>
            <footer class="flex flex-wrap items-center justify-between gap-gutter-sm pt-gutter-xs">
              <div class="flex flex-wrap items-center gap-gutter-sm">
                <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-text-secondary" data-design-text-token="mono-xs">
                  <span class="w-2.5 h-2.5 rounded-full bg-lang-javascript inline-block" aria-hidden="true"></span>
                  JavaScript
                </span>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Express.js</span>
                <span class="font-mono text-mono-xs text-text-secondary border border-github-border rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">Railway</span>
              </div>
              <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-github-blue" data-design-text-token="mono-xs">
                <span>Ver repo</span>
                <span class="material-symbols-outlined text-body-sm" aria-hidden="true">arrow_outward</span>
              </span>
            </footer>
          </a>
        </div>
      </section>

      <!-- 5. Sección "Estadísticas de GitHub" -->
      <section aria-labelledby="stats-heading" class="animate-section delay-4 flex flex-col gap-gutter-lg">
        <div class="flex items-center gap-gutter-sm pb-gutter-sm border-b border-github-border-muted">
          <span class="material-symbols-outlined text-headline-md text-github-blue" aria-hidden="true">monitoring</span>
          <h2 id="stats-heading" class="font-headline text-headline-md text-text-primary" data-design-text-token="headline-md">Estadísticas de GitHub</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-gutter-lg items-stretch">
          <!-- Tarjeta izquierda: Resumen de actividad -->
          <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col justify-between gap-gutter-md">
            <header class="flex items-center justify-between gap-gutter-sm">
              <h3 class="font-title text-title-sm text-github-blue" data-design-text-token="title-sm">GitHub Stats</h3>
              <span class="font-mono text-mono-xs text-on-github-green-muted bg-github-green-muted border border-github-green rounded-full px-gutter-sm py-gutter-xs" data-design-text-token="mono-xs">2026</span>
            </header>

            <div class="flex items-center justify-between gap-gutter-lg">
              <dl class="flex flex-col gap-gutter-sm flex-1">
                <div class="flex items-center justify-between gap-gutter-md">
                  <dt class="inline-flex items-center gap-gutter-sm font-body text-body-sm text-text-secondary" data-design-text-token="body-sm">
                    <span class="material-symbols-outlined text-body-md text-github-blue" aria-hidden="true">commit</span>
                    <span>Contribuciones (2026)</span>
                  </dt>
                  <dd class="font-mono text-mono-sm text-text-primary tabular-nums" data-design-text-token="mono-sm">196</dd>
                </div>
                <div class="flex items-center justify-between gap-gutter-md">
                  <dt class="inline-flex items-center gap-gutter-sm font-body text-body-sm text-text-secondary" data-design-text-token="body-sm">
                    <span class="material-symbols-outlined text-body-md text-on-github-green-muted" aria-hidden="true">merge</span>
                    <span>Commits / PRs / Reviews</span>
                  </dt>
                  <dd class="font-mono text-mono-sm text-text-primary tabular-nums" data-design-text-token="mono-sm">71% · 15% · 14%</dd>
                </div>
                <div class="flex items-center justify-between gap-gutter-md">
                  <dt class="inline-flex items-center gap-gutter-sm font-body text-body-sm text-text-secondary" data-design-text-token="body-sm">
                    <span class="material-symbols-outlined text-body-md text-github-blue" aria-hidden="true">folder_code</span>
                    <span>Repositorios</span>
                  </dt>
                  <dd class="font-mono text-mono-sm text-text-primary tabular-nums" data-design-text-token="mono-sm">22</dd>
                </div>
                <div class="flex items-center justify-between gap-gutter-md">
                  <dt class="inline-flex items-center gap-gutter-sm font-body text-body-sm text-text-secondary" data-design-text-token="body-sm">
                    <span class="material-symbols-outlined text-body-md text-lang-javascript" aria-hidden="true">emoji_events</span>
                    <span>Achievements</span>
                  </dt>
                  <dd class="font-mono text-mono-sm text-text-primary tabular-nums" data-design-text-token="mono-sm">3</dd>
                </div>
              </dl>

              <div class="shrink-0 flex flex-col items-center justify-center w-20 h-20 rounded-full border-4 border-github-blue bg-github-canvas">
                <span class="font-headline text-headline-md text-github-blue tabular-nums" data-design-text-token="headline-md">196</span>
                <span class="font-mono text-mono-xs text-text-secondary" data-design-text-token="mono-xs">2026</span>
              </div>
            </div>
          </article>

          <!-- Tarjeta derecha: Lenguajes más usados -->
          <article data-component-id="card-elevated" data-component-type="card" data-component-variant="elevated" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col justify-between gap-gutter-md">
            <header class="flex items-center justify-between gap-gutter-sm">
              <h3 class="font-title text-title-sm text-github-blue" data-design-text-token="title-sm">Lenguajes Más Usados</h3>
              <span class="font-mono text-mono-xs text-text-secondary" data-design-text-token="mono-xs">Top 4</span>
            </header>

            <!-- Barra segmentada -->
            <div class="w-full h-2.5 rounded-full overflow-hidden bg-github-canvas border border-github-border-muted" role="img" aria-label="Distribución de lenguajes: Python 50.0%, Java 25.0%, JavaScript 16.7%, HTML 8.3%">
              <div class="w-full h-full flex animate-bar">
                <div class="h-full bg-lang-python" style="width: 50.0%"></div>
                <div class="h-full bg-lang-java" style="width: 25.0%"></div>
                <div class="h-full bg-lang-javascript" style="width: 16.7%"></div>
                <div class="h-full bg-github-blue" style="width: 8.3%"></div>
              </div>
            </div>

            <ul class="flex flex-col gap-gutter-sm">
              <li class="flex items-center justify-between gap-gutter-md">
                <div class="inline-flex items-center gap-gutter-sm">
                  <span class="w-2.5 h-2.5 rounded-full bg-lang-python inline-block" aria-hidden="true"></span>
                  <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">Python</span>
                </div>
                <span class="font-mono text-mono-sm text-text-secondary tabular-nums" data-design-text-token="mono-sm">50.0%</span>
              </li>
              <li class="flex items-center justify-between gap-gutter-md">
                <div class="inline-flex items-center gap-gutter-sm">
                  <span class="w-2.5 h-2.5 rounded-full bg-lang-java inline-block" aria-hidden="true"></span>
                  <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">Java</span>
                </div>
                <span class="font-mono text-mono-sm text-text-secondary tabular-nums" data-design-text-token="mono-sm">25.0%</span>
              </li>
              <li class="flex items-center justify-between gap-gutter-md">
                <div class="inline-flex items-center gap-gutter-sm">
                  <span class="w-2.5 h-2.5 rounded-full bg-lang-javascript inline-block" aria-hidden="true"></span>
                  <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">JavaScript</span>
                </div>
                <span class="font-mono text-mono-sm text-text-secondary tabular-nums" data-design-text-token="mono-sm">16.7%</span>
              </li>
              <li class="flex items-center justify-between gap-gutter-md">
                <div class="inline-flex items-center gap-gutter-sm">
                  <span class="w-2.5 h-2.5 rounded-full bg-github-blue inline-block" aria-hidden="true"></span>
                  <span class="font-mono text-mono-sm text-text-primary" data-design-text-token="mono-sm">HTML</span>
                </div>
                <span class="font-mono text-mono-sm text-text-secondary tabular-nums" data-design-text-token="mono-sm">8.3%</span>
              </li>
            </ul>
          </article>
        </div>
      </section>

      <!-- 6. Sección "Contacto" -->
      <section id="contacto" aria-labelledby="contacto-heading" class="animate-section delay-4 flex flex-col gap-gutter-lg">
        <div class="flex items-center justify-between gap-gutter-sm pb-gutter-sm border-b border-github-border-muted">
          <div class="flex items-center gap-gutter-sm">
            <span class="material-symbols-outlined text-headline-md text-github-blue" aria-hidden="true">contact_mail</span>
            <h2 id="contacto-heading" class="font-headline text-headline-md text-text-primary" data-design-text-token="headline-md">Contacto</h2>
          </div>
          <span class="font-mono text-mono-xs text-text-secondary" data-design-text-token="mono-xs">Disponible para colaborar</span>
        </div>

        <p class="font-body text-body-md text-text-secondary text-pretty" data-design-text-token="body-md">
          ¿Tienes un proyecto en mente o ganas de construir algo desde cero? <span class="text-text-primary font-medium" data-design-text-token="body-md">De la idea al código: contáctame y lo hacemos realidad.</span>
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-gutter-lg items-stretch">
          <!-- Correo -->
          <a href="mailto:juanvargasviloria2507@gmail.com" data-component-id="card-interactive" data-component-type="card" data-component-variant="interactive" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col justify-between gap-gutter-sm hover:border-github-blue hover:-translate-y-0.5 transition-[transform,border-color] duration-state-change ease-state-change">
            <header class="flex items-center justify-between gap-gutter-sm">
              <div class="flex items-center gap-gutter-sm">
                <span class="material-symbols-outlined text-title-sm text-github-blue" aria-hidden="true">mail</span>
                <h3 class="font-title text-title-sm text-text-primary" data-design-text-token="title-sm">Correo</h3>
              </div>
              <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-github-blue" data-design-text-token="mono-xs">
                <span>Escribir</span>
                <span class="material-symbols-outlined text-body-sm" aria-hidden="true">arrow_outward</span>
              </span>
            </header>
            <p class="font-mono text-mono-sm text-text-secondary" data-design-text-token="mono-sm">juanvargasviloria2507@gmail.com</p>
          </a>

          <!-- LinkedIn -->
          <a href="https://www.linkedin.com/in/juan-isaias-vargas-vilora-34279732b/" target="_blank" rel="noopener noreferrer" data-component-id="card-interactive" data-component-type="card" data-component-variant="interactive" class="h-full bg-github-surface border border-github-border rounded p-gutter-lg flex flex-col justify-between gap-gutter-sm hover:border-github-blue hover:-translate-y-0.5 transition-[transform,border-color] duration-state-change ease-state-change">
            <header class="flex items-center justify-between gap-gutter-sm">
              <div class="flex items-center gap-gutter-sm">
                <span class="material-symbols-outlined text-title-sm text-github-blue" aria-hidden="true">work</span>
                <h3 class="font-title text-title-sm text-text-primary" data-design-text-token="title-sm">LinkedIn</h3>
              </div>
              <span class="inline-flex items-center gap-gutter-xs font-mono text-mono-xs text-github-blue" data-design-text-token="mono-xs">
                <span>Conectar</span>
                <span class="material-symbols-outlined text-body-sm" aria-hidden="true">arrow_outward</span>
              </span>
            </header>
            <p class="font-mono text-mono-sm text-text-secondary" data-design-text-token="mono-sm">/in/juan-isaias-vargas-vilora-34279732b</p>
          </a>
        </div>
      </section>

    </main>
  </div>
</body></html>
