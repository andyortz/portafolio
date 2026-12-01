<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch, watchEffect } from 'vue'

type Language = 'es' | 'en'
type Theme = 'light' | 'dark'

const language = ref<Language>('es')
const theme = ref<Theme>('light')

type Project = {
  title: string
  kicker: string
  description: string
  highlights?: string[]
  tags: string[]
  repo?: string
  demo?: string
  screenshots?: Screenshot[]
}

type Screenshot = { src: string; caption: string }

const repos = {
  leadflow: 'https://github.com/andyortz/LeadFlow-AI',
  meetmind: 'https://github.com/andyortz/MeetMind',
}

const shot = (file: string, caption: string): Screenshot => ({
  src: `/projects/${file}.webp`,
  caption,
})

const screenshots = {
  es: {
    leadflow: [
      shot('leadflow-dashboard', 'Dashboard con el embudo de ventas y los leads mejor puntuados por IA.'),
      shot('leadflow-leads', 'Listado de leads con busqueda, filtros, paginacion e importacion CSV.'),
      shot('leadflow-lead-detail', 'Detalle del lead con el puntaje y resumen generados por IA via n8n.'),
    ],
    meetmind: [
      shot('meetmind-meetings', 'Reuniones grabadas y subidas, con su estado de procesamiento.'),
      shot('meetmind-meeting-detail', 'Resumen automatico con puntos clave y decisiones.'),
      shot('meetmind-transcript', 'Transcripcion con identificacion de hablantes y marcas de tiempo.'),
      shot('meetmind-chat', 'Chat RAG sobre las reuniones, citando la reunion y el minuto de origen.'),
    ],
  },
  en: {
    leadflow: [
      shot('leadflow-dashboard', 'Dashboard with the sales funnel and the top AI-scored leads.'),
      shot('leadflow-leads', 'Lead list with search, filters, pagination and CSV import.'),
      shot('leadflow-lead-detail', 'Lead detail with the AI score and summary returned by n8n.'),
    ],
    meetmind: [
      shot('meetmind-meetings', 'Recorded and uploaded meetings with their processing status.'),
      shot('meetmind-meeting-detail', 'Automatic summary with key points and decisions.'),
      shot('meetmind-transcript', 'Transcript with speaker identification and timestamps.'),
      shot('meetmind-chat', 'RAG chat over meetings, citing the source meeting and timestamp.'),
    ],
  },
}

const copy = {
  es: {
    profile: {
      name: 'Andy Ortiz',
      initials: 'AO',
      role: 'Full Stack Developer | Systems Engineering Student',
      location: 'Cochabamba, Bolivia',
      availability: 'Full stack, IA y automatizacion',
      email: 'andy.ortiz.f21@gmail.com',
      github: 'https://github.com/andyortz',
      linkedin: 'https://linkedin.com/in/andy-daniel-ortiz-flores',
      intro:
        'Desarrollador Full Stack construyendo sistemas en produccion con Angular, Spring Boot y Kafka para equipos internacionales: microservicios orientados a eventos, REST APIs, funciones en tiempo real y una libreria de componentes propia. Estudiante de Ingenieria de Sistemas en la UMSS y cinco veces clasificado a la Regional Latinoamericana del ICPC.',
    },
    nav: [
      { label: 'Inicio', href: '#inicio' },
      { label: 'Sobre mi', href: '#sobre-mi' },
      { label: 'Educacion', href: '#educacion' },
      { label: 'Experiencia', href: '#experiencia' },
      { label: 'Proyectos', href: '#proyectos' },
      { label: 'Stack', href: '#stack' },
    ],
    controls: {
      language: 'Idioma',
      theme: 'Tema',
      contact: 'Contacto',
      talk: 'Hablemos',
      project: 'Proyecto',
      view: 'Ver proyecto',
      repo: 'GitHub',
      close: 'Cerrar',
      prev: 'Anterior',
      next: 'Siguiente',
    },
    stats: [
      { value: '1+', label: 'anio como Full Stack Developer en produccion' },
      { value: '5x', label: 'clasificado a regionales ICPC Latinoamerica' },
      { value: '2', label: 'gestiones como ayudante de docencia' },
    ],
    about: {
      eyebrow: 'Sobre mi',
      title: 'Producto de punta a punta: interfaz, API, datos y automatizacion.',
      principlesTitle: 'Principios que cuido',
      notes: [
        {
          kicker: 'Perfil',
          title: 'Construyo sistemas reales con equipos internacionales.',
          text: 'Trabajo en ingles con equipos distribuidos bajo Scrum, con code reviews, pipelines de CI/CD y entornos de desarrollo, pruebas y aceptacion.',
        },
        {
          kicker: 'Enfoque',
          title: 'IA conectada a backends confiables.',
          text: 'Ultimamente me enfoco en flujos con LLMs, RAG sobre documentos, speech-to-text y automatizaciones con n8n, siempre sobre backends que siguen estables cuando dependen de APIs externas.',
        },
      ],
      principles: [
        'Arquitecturas simples antes de agregar complejidad.',
        'Comunicacion orientada a eventos y actualizaciones en tiempo real.',
        'Tests y CI/CD para que cada release sea estable.',
        'Base algoritmica para analizar problemas y ordenar soluciones.',
      ],
    },
    educationHeading: {
      eyebrow: 'Educacion',
      title: 'Formacion academica y base tecnica.',
    },
    education: [
      {
        title: 'Universidad Mayor de San Simon',
        meta: 'Ingenieria de Sistemas, Mar 2022 - Presente',
        text: 'Formacion en estructuras de datos, algoritmos, programacion orientada a objetos y bases de datos.',
      },
      {
        title: 'Cursos adicionales',
        meta: 'Ingles intermedio (2023) y Spring Boot (2024)',
        text: 'Espanol nativo e ingles intermedio, que uso a diario en el trabajo con equipos internacionales.',
      },
    ],
    experienceHeading: {
      eyebrow: 'Experiencia',
      title: 'Desarrollo en produccion, practica profesional y docencia.',
    },
    experience: [
      {
        company: 'EVOLVESOFT INNOVATIONS SRL',
        role: 'Junior Full Stack Developer',
        period: 'Abr 2025 - Presente',
        status: 'Actual',
        points: [
          'Desarrollo funcionalidades para una aplicacion web en produccion, con componentes reutilizables sobre un design system propio.',
          'Diseno e implemento microservicios con APIs RESTful, logica de negocio y persistencia en bases relacionales y NoSQL.',
          'Comunicacion orientada a eventos entre servicios y actualizaciones en tiempo real entre cliente y servidor.',
          'Integracion de autenticacion a traves del API gateway y tests para mantener releases estables.',
          'Entrega de cambios con pipelines de CI/CD en entornos de desarrollo, pruebas y aceptacion.',
          'Colaboracion en ingles con equipos internacionales bajo Scrum, con code reviews, en sistemas bajo NDA.',
        ],
      },
      {
        company: 'DEOS Corp.',
        role: 'Software Development Intern',
        period: 'Ago 2025 - Sep 2025',
        status: 'Completado',
        points: [
          'Trabajo en tareas frontend y backend dentro de un equipo de tecnologia.',
          'Implementacion de funcionalidades internas bajo acuerdo de confidencialidad.',
          'Uso de tecnologias web modernas y practicas colaborativas en un entorno real.',
        ],
      },
      {
        company: 'FCYT - UMSS',
        role: 'Teaching Assistant',
        period: 'Mar 2025 - Dic 2025',
        status: 'Completado',
        points: [
          'Apoyo en Introduccion a la Programacion, Elementos de Programacion y Estructuras de Datos, y Ciencias de la Computacion.',
          'Acompanamiento a estudiantes en resolucion de problemas y debugging de tareas de programacion.',
          'Explicacion de conceptos clave en clases, ejercicios y sesiones uno a uno.',
          'Evaluacion de tareas y proyectos con retroalimentacion para mejorar el aprendizaje.',
        ],
      },
      {
        company: 'FCYT - UMSS',
        role: 'Teaching Assistant',
        period: 'Mar 2024 - Dic 2024',
        status: 'Completado',
        points: [
          'Apoyo en Introduccion a la Programacion y Elementos de Programacion y Estructuras de Datos.',
        ],
      },
    ],
    projectsHeading: {
      eyebrow: 'Proyectos y logros',
      title: 'Productos con IA, backends en equipo y programacion competitiva.',
    },
    projects: [
      {
        kicker: 'CRM con IA (en progreso)',
        title: 'LeadFlow AI',
        description:
          'CRM de ventas full stack con gestion de leads, paginacion y filtros del lado del servidor e importacion CSV con validacion por fila.',
        highlights: [
          'Auth JWT con rotacion de refresh tokens y deteccion de reuso (cookies httpOnly, sesiones con argon2).',
          'Pipeline de enriquecimiento con BullMQ y n8n que devuelve un score y resumen con IA por webhook protegido.',
          'Actualizaciones en tiempo real con eventos tipados de Socket.IO sincronizados con TanStack Query.',
          'Tests unitarios y e2e con Vitest, Supertest y MongoDB en memoria.',
        ],
        tags: ['Next.js', 'NestJS', 'MongoDB', 'Redis', 'BullMQ', 'Socket.IO', 'n8n', 'Docker'],
        repo: repos.leadflow,
        screenshots: screenshots.es.leadflow,
      },
      {
        kicker: 'Asistente de reuniones con IA',
        title: 'MeetMind',
        description:
          'Transcripcion en vivo con identificacion de hablantes desde el microfono y el audio de la pestana (por ejemplo Google Meet), transmitida por WebSockets.',
        highlights: [
          'Resumenes, decisiones y tareas generados automaticamente con trabajos en segundo plano.',
          'Chat RAG sobre reuniones pasadas con embeddings, citando la reunion y el minuto de origen.',
          'Flujos de n8n que envian resumenes por email o Telegram y crean tareas en herramientas externas.',
        ],
        tags: ['Python', 'FastAPI', 'Celery', 'PostgreSQL + pgvector', 'LangChain', 'Whisper / Deepgram', 'Next.js', 'n8n'],
        repo: repos.meetmind,
        screenshots: screenshots.es.meetmind,
      },
      {
        kicker: 'Proyecto en equipo',
        title: 'Oh-Sansi Olympiad Backend',
        description:
          'Backend para una olimpiada: diseno del esquema de base de datos, arquitectura modular, endpoints RESTful junto al equipo frontend y despliegue a produccion.',
        tags: ['Backend', 'REST APIs', 'Database'],
      },
      {
        kicker: 'Logro',
        title: 'ICPC Latin America Regionals',
        description:
          'Clasificado a la Regional Latinoamericana en 2022, 2023, 2024, 2025 y 2026 con el equipo de la UMSS, resolviendo problemas algoritmicos contra reloj. Ademas, participante destacado en Cocha Somos Innovacion 2022, 2023 y 2024.',
        tags: ['Algorithms', 'C++', 'Teamwork'],
      },
    ] as Project[],
    stackHeading: {
      eyebrow: 'Stack',
      title: 'Tecnologias y herramientas.',
    },
    contact: {
      eyebrow: 'Contacto',
      title: 'Si tienes un producto en mente, puedo ayudarte a construirlo de punta a punta.',
    },
  },
  en: {
    profile: {
      name: 'Andy Ortiz',
      initials: 'AO',
      role: 'Full Stack Developer | Systems Engineering Student',
      location: 'Cochabamba, Bolivia',
      availability: 'Full stack, AI and automation',
      email: 'andy.ortiz.f21@gmail.com',
      github: 'https://github.com/andyortz',
      linkedin: 'https://linkedin.com/in/andy-daniel-ortiz-flores',
      intro:
        'Full Stack Developer building production systems with Angular, Spring Boot and Kafka for international teams: event-driven microservices, REST APIs, real-time features and an in-house component library. Systems Engineering student at UMSS and five-time ICPC Latin America Regional qualifier.',
    },
    nav: [
      { label: 'Home', href: '#inicio' },
      { label: 'About', href: '#sobre-mi' },
      { label: 'Education', href: '#educacion' },
      { label: 'Experience', href: '#experiencia' },
      { label: 'Projects', href: '#proyectos' },
      { label: 'Stack', href: '#stack' },
    ],
    controls: {
      language: 'Language',
      theme: 'Theme',
      contact: 'Contact',
      talk: 'Let us talk',
      project: 'Project',
      view: 'View project',
      repo: 'GitHub',
      close: 'Close',
      prev: 'Previous',
      next: 'Next',
    },
    stats: [
      { value: '1+', label: 'year as a Full Stack Developer in production' },
      { value: '5x', label: 'qualified for ICPC Latin America Regionals' },
      { value: '2', label: 'terms as a teaching assistant' },
    ],
    about: {
      eyebrow: 'About me',
      title: 'Products end to end: interface, API, data and automation.',
      principlesTitle: 'Principles I care about',
      notes: [
        {
          kicker: 'Profile',
          title: 'I build real systems with international teams.',
          text: 'I work in English with distributed teams under Scrum, with code reviews, CI/CD pipelines and development, testing and acceptance environments.',
        },
        {
          kicker: 'Focus',
          title: 'AI connected to reliable backends.',
          text: 'Lately I focus on LLM-powered workflows, RAG over documents, speech-to-text and n8n automations, always on backends that stay reliable when they depend on external APIs.',
        },
      ],
      principles: [
        'Simple architectures before adding complexity.',
        'Event-driven communication and real-time updates.',
        'Tests and CI/CD so every release stays stable.',
        'An algorithmic foundation to analyze problems and structure solutions.',
      ],
    },
    educationHeading: {
      eyebrow: 'Education',
      title: 'Academic background and technical foundation.',
    },
    education: [
      {
        title: 'Universidad Mayor de San Simon',
        meta: 'BS in Systems Engineering, Mar 2022 - Present',
        text: 'Coursework in data structures, algorithms, object-oriented programming, and databases.',
      },
      {
        title: 'Additional courses',
        meta: 'Intermediate English (2023) and Spring Boot (2024)',
        text: 'Native Spanish and intermediate English, used daily at work with international teams.',
      },
    ],
    experienceHeading: {
      eyebrow: 'Experience',
      title: 'Production development, professional practice, and teaching.',
    },
    experience: [
      {
        company: 'EVOLVESOFT INNOVATIONS SRL',
        role: 'Junior Full Stack Developer',
        period: 'Apr 2025 - Present',
        status: 'Current',
        points: [
          'Develop features for a production web application, building reusable components on top of an in-house design system.',
          'Design and implement backend microservices with RESTful APIs, business logic and persistence across relational and NoSQL databases.',
          'Build event-driven communication between services and real-time updates between client and server.',
          'Integrate authentication through the API gateway and write tests to keep releases stable.',
          'Deliver changes through CI/CD pipelines across development, testing and acceptance environments.',
          'Collaborate in English with international, distributed teams under Scrum, including code reviews, on systems covered by an NDA.',
        ],
      },
      {
        company: 'DEOS Corp.',
        role: 'Software Development Intern',
        period: 'Aug 2025 - Sep 2025',
        status: 'Completed',
        points: [
          'Worked on frontend and backend development tasks within a technology team.',
          'Contributed to internal system features under a confidentiality agreement.',
          'Applied modern web technologies and collaborative development practices in a real environment.',
        ],
      },
      {
        company: 'FCYT - UMSS',
        role: 'Teaching Assistant',
        period: 'Mar 2025 - Dec 2025',
        status: 'Completed',
        points: [
          'Supported Introduction to Programming, Programming Elements and Data Structures, and Computer Science.',
          'Helped students solve problems and debug programming assignments.',
          'Explained key concepts during lectures, exercises, and one-on-one sessions.',
          'Evaluated assignments and projects with constructive feedback to improve learning.',
        ],
      },
      {
        company: 'FCYT - UMSS',
        role: 'Teaching Assistant',
        period: 'Mar 2024 - Dec 2024',
        status: 'Completed',
        points: ['Supported Introduction to Programming and Programming Elements and Data Structures.'],
      },
    ],
    projectsHeading: {
      eyebrow: 'Projects and achievements',
      title: 'AI products, team backends, and competitive programming.',
    },
    projects: [
      {
        kicker: 'AI-powered CRM (in progress)',
        title: 'LeadFlow AI',
        description:
          'Full-stack sales CRM with lead management, server-side pagination and filtering, and CSV import with per-row validation.',
        highlights: [
          'JWT auth with refresh token rotation and reuse detection (httpOnly cookies, argon2-hashed sessions).',
          'Enrichment pipeline with BullMQ and n8n returning an AI score and summary via a secret-protected webhook.',
          'Real-time updates over typed Socket.IO events, synced with the TanStack Query cache.',
          'Unit and e2e tests with Vitest, Supertest and in-memory MongoDB.',
        ],
        tags: ['Next.js', 'NestJS', 'MongoDB', 'Redis', 'BullMQ', 'Socket.IO', 'n8n', 'Docker'],
        repo: repos.leadflow,
        screenshots: screenshots.en.leadflow,
      },
      {
        kicker: 'AI meeting assistant',
        title: 'MeetMind',
        description:
          'Live transcription with speaker identification from the microphone and browser tab audio (e.g. Google Meet), streamed over WebSockets.',
        highlights: [
          'Summaries, decisions and action items generated automatically through background jobs.',
          'RAG chat over past meetings with vector embeddings, citing the source meeting and timestamp.',
          'n8n workflows that deliver summaries by email or Telegram and create tasks in external tools.',
        ],
        tags: ['Python', 'FastAPI', 'Celery', 'PostgreSQL + pgvector', 'LangChain', 'Whisper / Deepgram', 'Next.js', 'n8n'],
        repo: repos.meetmind,
        screenshots: screenshots.en.meetmind,
      },
      {
        kicker: 'Team project',
        title: 'Oh-Sansi Olympiad Backend',
        description:
          'Backend for an olympiad platform: database schema design, modular architecture, RESTful endpoints built with the frontend team, and production deployment.',
        tags: ['Backend', 'REST APIs', 'Database'],
      },
      {
        kicker: 'Achievement',
        title: 'ICPC Latin America Regionals',
        description:
          'Qualified for the Latin America Regionals in 2022, 2023, 2024, 2025 and 2026 with the UMSS team, solving algorithmic problems under timed conditions. Also an outstanding participant in Cocha Somos Innovacion 2022, 2023 and 2024.',
        tags: ['Algorithms', 'C++', 'Teamwork'],
      },
    ] as Project[],
    stackHeading: {
      eyebrow: 'Stack',
      title: 'Technologies and tools.',
    },
    contact: {
      eyebrow: 'Contact',
      title: 'If you have a product in mind, I can help you build it end to end.',
    },
  },
}

const stackGroups = [
  { label: 'Languages', items: ['Java', 'TypeScript', 'JavaScript', 'Python', 'C++', 'PHP', 'SQL'] },
  { label: 'Frontend', items: ['Angular', 'Next.js', 'React', 'Vue.js', 'HTML', 'SCSS'] },
  {
    label: 'Backend',
    items: ['Spring Boot', 'NestJS', 'Node.js', 'Express.js', 'FastAPI', 'Laravel', 'Django', 'Flask'],
  },
  {
    label: 'AI & Automation',
    items: ['OpenAI API', 'LangChain', 'RAG', 'Vector embeddings', 'Whisper', 'Deepgram', 'n8n'],
  },
  {
    label: 'Databases & Messaging',
    items: ['MySQL', 'PostgreSQL', 'pgvector', 'MongoDB', 'Redis', 'Apache Kafka', 'ZooKeeper', 'BullMQ', 'Celery'],
  },
  {
    label: 'DevOps & Tools',
    items: ['Docker', 'GitLab CI/CD', 'Git', 'GitHub', 'REST APIs', 'WebSockets', 'Socket.IO', 'Vitest', 'Supertest', 'API Gateway', 'Postman', 'Scrum'],
  },
]

const content = computed(() => copy[language.value])
const profile = computed(() => content.value.profile)
const isDark = computed(() => theme.value === 'dark')
const sectionIds = ['inicio', 'sobre-mi', 'educacion', 'experiencia', 'proyectos', 'stack']
const activeSection = ref(sectionIds[0])
let scrollFrame = 0

const toggleLanguage = () => {
  language.value = language.value === 'es' ? 'en' : 'es'
}

const galleryDialog = ref<HTMLDialogElement | null>(null)
const galleryProject = ref<Project | null>(null)
const galleryIndex = ref(0)
const galleryShot = computed(() => galleryProject.value?.screenshots?.[galleryIndex.value])

const openGallery = (project: Project) => {
  galleryProject.value = project
  galleryIndex.value = 0
  galleryDialog.value?.showModal()
}

const closeGallery = () => {
  galleryDialog.value?.close()
}

const stepGallery = (delta: number) => {
  const total = galleryProject.value?.screenshots?.length ?? 0
  if (total) galleryIndex.value = (galleryIndex.value + delta + total) % total
}

const onGalleryKey = (event: KeyboardEvent) => {
  if (event.key === 'ArrowRight') stepGallery(1)
  if (event.key === 'ArrowLeft') stepGallery(-1)
}

// Keep the open gallery in sync when the language changes.
watch(language, () => {
  const title = galleryProject.value?.title
  if (title) galleryProject.value = content.value.projects.find((p) => p.title === title) ?? null
})

const toggleTheme = () => {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}

const setActiveSection = (href: string) => {
  activeSection.value = href.replace('#', '')
}

const updateActiveSection = () => {
  if (scrollFrame) {
    window.cancelAnimationFrame(scrollFrame)
  }

  scrollFrame = window.requestAnimationFrame(() => {
    const activationLine = window.innerHeight * 0.36
    let current = sectionIds[0]

    sectionIds.forEach((id) => {
      const section = document.getElementById(id)

      if (section && section.getBoundingClientRect().top <= activationLine) {
        current = id
      }
    })

    activeSection.value = current
  })
}

watch(activeSection, (section) => {
  const link = document.querySelector<HTMLAnchorElement>(`.main-nav a[href="#${section}"]`)
  const isPhone = window.matchMedia('(max-width: 620px)').matches

  if (link && isPhone) {
    link.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' })
  }
})

watchEffect(() => {
  document.documentElement.lang = language.value
  document.title = `${profile.value.name} | ${profile.value.role}`
})

onMounted(() => {
  updateActiveSection()
  window.addEventListener('scroll', updateActiveSection, { passive: true })
  window.addEventListener('resize', updateActiveSection)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', updateActiveSection)
  window.removeEventListener('resize', updateActiveSection)

  if (scrollFrame) {
    window.cancelAnimationFrame(scrollFrame)
  }
})
</script>

<template>
  <div class="portfolio-shell" :class="{ 'theme-dark': isDark }">
    <header class="site-header">
      <a class="brand" href="#inicio" :aria-label="profile.name">
        <span class="brand-mark">{{ profile.initials }}</span>
      </a>

      <nav class="main-nav" aria-label="Secciones principales">
        <a
          v-for="item in content.nav"
          :key="item.href"
          :class="{ active: activeSection === item.href.replace('#', '') }"
          :href="item.href"
          @click="setActiveSection(item.href)"
        >
          {{ item.label }}
        </a>
      </nav>

      <div class="header-controls" aria-label="Preferencias del sitio">
        <button
          class="switch-control"
          type="button"
          role="switch"
          :aria-checked="language === 'en'"
          :aria-label="content.controls.language"
          @click="toggleLanguage"
        >
          <span class="flag-icon" aria-hidden="true">{{ language === 'es' ? '🇪🇸' : '🇺🇸' }}</span>
        </button>
        <button
          class="switch-control theme-switch"
          type="button"
          role="switch"
          :aria-checked="isDark"
          :aria-label="content.controls.theme"
          @click="toggleTheme"
        >
          <span aria-hidden="true">
            <svg v-if="isDark" viewBox="0 0 24 24" role="img">
              <path
                d="M20.2 15.5A8.6 8.6 0 0 1 8.5 3.8a8.7 8.7 0 1 0 11.7 11.7Z"
                fill="currentColor"
              />
            </svg>
            <svg v-else viewBox="0 0 24 24" role="img">
              <path
                d="M12 4.2a1 1 0 0 0 1-1V2a1 1 0 1 0-2 0v1.2a1 1 0 0 0 1 1Zm0 15.6a1 1 0 0 0-1 1V22a1 1 0 1 0 2 0v-1.2a1 1 0 0 0-1-1Zm7.8-8.8H21a1 1 0 1 1 0 2h-1.2a1 1 0 1 1 0-2ZM2 11a1 1 0 1 0 0 2h1.2a1 1 0 1 0 0-2H2Zm15.7-4.7.9-.9a1 1 0 0 0-1.4-1.4l-.9.9a1 1 0 0 0 1.4 1.4Zm-12.3 12.3.9-.9a1 1 0 1 0-1.4-1.4l-.9.9a1 1 0 0 0 1.4 1.4Zm12.3-2.3a1 1 0 0 0-1.4 1.4l.9.9a1 1 0 0 0 1.4-1.4l-.9-.9ZM6.3 6.3A1 1 0 1 0 4.9 4.9L4 5.8a1 1 0 0 0 1.4 1.4l.9-.9ZM12 7a5 5 0 1 0 0 10 5 5 0 0 0 0-10Z"
                fill="currentColor"
              />
            </svg>
          </span>
        </button>
        <a class="header-action" :href="`mailto:${profile.email}`">{{ content.controls.contact }}</a>
      </div>
    </header>

    <main>
      <section id="inicio" class="hero section-pad reveal-section">
        <div class="hero-copy">
          <p class="eyebrow">{{ profile.availability }}</p>
          <h1>{{ profile.name }}</h1>
          <p class="role">{{ profile.role }}</p>
          <p class="intro">{{ profile.intro }}</p>

          <div class="hero-actions" aria-label="Acciones principales">
            <a class="button primary" :href="`mailto:${profile.email}`">{{ content.controls.talk }}</a>
            <a class="button secondary" :href="profile.github" target="_blank" rel="noreferrer">
              GitHub
            </a>
            <a class="button secondary" :href="profile.linkedin" target="_blank" rel="noreferrer">
              LinkedIn
            </a>
          </div>
        </div>

        <aside class="hero-visual" aria-label="Resumen visual del perfil">
          <img src="/portfolio-hero.png" alt="Ilustracion editorial de un desarrollador frontend" />
          <div class="availability-card">
            <span class="pulse" aria-hidden="true"></span>
            <span>{{ profile.location }}</span>
          </div>
        </aside>
      </section>

      <section class="stats-band reveal-section" aria-label="Resumen en numeros">
        <article v-for="stat in content.stats" :key="stat.label" class="stat-item">
          <strong>{{ stat.value }}</strong>
          <span>{{ stat.label }}</span>
        </article>
      </section>

      <section id="sobre-mi" class="about section-pad reveal-section">
        <div class="section-heading about-heading">
          <div>
            <p class="eyebrow">{{ content.about.eyebrow }}</p>
            <h2>{{ content.about.title }}</h2>
          </div>
        </div>

        <div class="about-grid">
          <article v-for="note in content.about.notes" :key="note.title" class="note-panel lift-card">
            <p>{{ note.kicker }}</p>
            <h3>{{ note.title }}</h3>
            <span>{{ note.text }}</span>
          </article>

          <article class="principles-panel lift-card">
            <h3>{{ content.about.principlesTitle }}</h3>
            <ul>
              <li v-for="principle in content.about.principles" :key="principle">{{ principle }}</li>
            </ul>
          </article>
        </div>
      </section>

      <section id="educacion" class="education section-pad reveal-section">
        <div class="section-heading compact">
          <p class="eyebrow">{{ content.educationHeading.eyebrow }}</p>
          <h2>{{ content.educationHeading.title }}</h2>
        </div>

        <div class="education-grid">
          <article v-for="item in content.education" :key="item.title" class="education-card lift-card">
            <p>{{ item.meta }}</p>
            <h3>{{ item.title }}</h3>
            <span>{{ item.text }}</span>
          </article>
        </div>
      </section>

      <section id="experiencia" class="experience section-pad reveal-section">
        <div class="section-heading compact">
          <p class="eyebrow">{{ content.experienceHeading.eyebrow }}</p>
          <h2>{{ content.experienceHeading.title }}</h2>
        </div>

        <div class="timeline">
          <article
            v-for="job in content.experience"
            :key="`${job.company}-${job.period}`"
            class="timeline-item lift-line"
          >
            <div class="timeline-meta">
              <span>{{ job.period }}</span>
              <strong>{{ job.status }}</strong>
            </div>
            <div class="timeline-content">
              <p>{{ job.company }}</p>
              <h3>{{ job.role }}</h3>
              <ul>
                <li v-for="point in job.points" :key="point">{{ point }}</li>
              </ul>
            </div>
          </article>
        </div>
      </section>

      <section id="proyectos" class="projects section-pad reveal-section">
        <div class="section-heading">
          <p class="eyebrow">{{ content.projectsHeading.eyebrow }}</p>
          <h2>{{ content.projectsHeading.title }}</h2>
        </div>

        <div class="project-grid">
          <article v-for="project in content.projects" :key="project.title" class="project-card lift-card">
            <button
              v-if="project.screenshots?.length"
              type="button"
              class="project-preview"
              :aria-label="`${content.controls.view} ${project.title}`"
              @click="openGallery(project)"
            >
              <img :src="project.screenshots[0]?.src" :alt="project.screenshots[0]?.caption" loading="lazy" />
            </button>
            <div>
              <p>{{ project.kicker }}</p>
              <h3>{{ project.title }}</h3>
              <span>{{ project.description }}</span>
              <ul v-if="project.highlights" class="project-highlights">
                <li v-for="point in project.highlights" :key="point">{{ point }}</li>
              </ul>
            </div>
            <div class="project-footer">
              <div class="tag-list">
                <span v-for="tag in project.tags" :key="tag">{{ tag }}</span>
              </div>
              <div v-if="project.demo || project.repo || project.screenshots" class="project-links">
                <button
                  v-if="project.screenshots?.length && !project.demo"
                  type="button"
                  class="view-button"
                  :aria-label="`${content.controls.view} ${project.title}`"
                  @click="openGallery(project)"
                >
                  {{ content.controls.view }}
                </button>
                <a
                  v-if="project.demo"
                  :href="project.demo"
                  target="_blank"
                  rel="noreferrer"
                  :aria-label="`${content.controls.view} ${project.title}`"
                >
                  {{ content.controls.view }}
                </a>
                <a
                  v-if="project.repo"
                  class="repo-link"
                  :href="project.repo"
                  target="_blank"
                  rel="noreferrer"
                  :aria-label="`${content.controls.repo} ${project.title}`"
                >
                  {{ content.controls.repo }}
                </a>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section id="stack" class="stack section-pad reveal-section">
        <div class="section-heading compact">
          <p class="eyebrow">{{ content.stackHeading.eyebrow }}</p>
          <h2>{{ content.stackHeading.title }}</h2>
        </div>

        <div class="stack-groups">
          <div v-for="group in stackGroups" :key="group.label" class="stack-group">
            <h3>{{ group.label }}</h3>
            <div class="stack-cloud">
              <span v-for="tool in group.items" :key="tool">{{ tool }}</span>
            </div>
          </div>
        </div>
      </section>

      <section class="contact-band section-pad reveal-section" aria-label="Contacto">
        <div>
          <p class="eyebrow">{{ content.contact.eyebrow }}</p>
          <h2>{{ content.contact.title }}</h2>
        </div>
        <a class="button primary" :href="`mailto:${profile.email}`">{{ profile.email }}</a>
      </section>
    </main>

    <dialog
      ref="galleryDialog"
      class="gallery"
      :aria-label="galleryProject?.title"
      @keydown="onGalleryKey"
      @click.self="closeGallery"
      @close="galleryProject = null"
    >
      <div v-if="galleryProject && galleryShot" class="gallery-inner">
        <header class="gallery-head">
          <div>
            <p>{{ galleryProject.kicker }}</p>
            <h3>{{ galleryProject.title }}</h3>
          </div>
          <div class="gallery-actions">
            <a
              v-if="galleryProject.repo"
              class="gallery-repo"
              :href="galleryProject.repo"
              target="_blank"
              rel="noreferrer"
            >
              {{ content.controls.repo }}
            </a>
            <button type="button" class="gallery-close" :aria-label="content.controls.close" @click="closeGallery">
              ×
            </button>
          </div>
        </header>

        <figure class="gallery-figure">
          <img :src="galleryShot.src" :alt="galleryShot.caption" />
          <figcaption>
            <span>{{ galleryIndex + 1 }} / {{ galleryProject.screenshots!.length }}</span>
            {{ galleryShot.caption }}
          </figcaption>
        </figure>

        <div class="gallery-nav">
          <button type="button" :aria-label="content.controls.prev" @click="stepGallery(-1)">‹</button>
          <div class="gallery-thumbs">
            <button
              v-for="(item, index) in galleryProject.screenshots"
              :key="item.src"
              type="button"
              :class="{ active: index === galleryIndex }"
              :aria-label="item.caption"
              @click="galleryIndex = index"
            >
              <img :src="item.src" alt="" loading="lazy" />
            </button>
          </div>
          <button type="button" :aria-label="content.controls.next" @click="stepGallery(1)">›</button>
        </div>
      </div>
    </dialog>
  </div>
</template>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(html) {
  scroll-behavior: smooth;
  scroll-padding-top: 108px;
}

:global(body) {
  margin: 0;
  min-width: 320px;
  color: #17212b;
  background: #fffaf1;
  font-family:
    Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

:global(a) {
  color: inherit;
}

:global(button) {
  font: inherit;
}

.portfolio-shell {
  --page-text: #17212b;
  --heading: #111922;
  --muted: #4b5863;
  --surface: rgba(255, 255, 255, 0.7);
  --surface-strong: rgba(255, 250, 241, 0.9);
  --surface-soft: rgba(255, 255, 255, 0.56);
  --border: rgba(23, 33, 43, 0.12);
  --accent: #e85d3f;
  --accent-2: #16a39a;
  --accent-3: #ffd166;
  --ink: #17212b;
  --shadow: 0 18px 48px rgba(35, 31, 25, 0.12);
  --type-label: clamp(0.88rem, 0.82rem + 0.2vw, 1rem);
  --type-nav: clamp(0.96rem, 0.88rem + 0.22vw, 1.06rem);
  --type-body: clamp(1rem, 0.94rem + 0.22vw, 1.1rem);
  --type-card-title: clamp(1.45rem, 1.2rem + 0.7vw, 1.85rem);
  min-height: 100vh;
  overflow: hidden;
  color: var(--page-text);
  background:
    radial-gradient(circle at 12% 8%, rgba(255, 196, 87, 0.26), transparent 30%),
    radial-gradient(circle at 88% 18%, rgba(22, 163, 154, 0.18), transparent 28%),
    linear-gradient(180deg, #fffaf1 0%, #f7efe0 44%, #ecf5f3 100%);
  transition:
    color 260ms ease,
    background 260ms ease;
}

.theme-dark {
  --page-text: #d9f6ef;
  --heading: #f5fff9;
  --muted: #96bdb5;
  --surface: rgba(12, 27, 25, 0.74);
  --surface-strong: rgba(8, 20, 19, 0.88);
  --surface-soft: rgba(31, 64, 58, 0.42);
  --border: rgba(131, 255, 218, 0.16);
  --accent: #69f0ae;
  --accent-2: #4dd8ff;
  --accent-3: #d7ff63;
  --ink: #07100f;
  --shadow: 0 22px 80px rgba(0, 0, 0, 0.42);
  background:
    radial-gradient(circle at 20% 0%, rgba(105, 240, 174, 0.16), transparent 30%),
    radial-gradient(circle at 84% 18%, rgba(77, 216, 255, 0.12), transparent 28%),
    linear-gradient(180deg, #050807 0%, #071311 48%, #0c201d 100%);
}

.site-header {
  position: fixed;
  top: 0;
  left: 50%;
  z-index: 20;
  display: grid;
  grid-template-columns: auto minmax(280px, 1fr) auto;
  align-items: center;
  gap: 18px;
  width: min(1180px, calc(100% - 32px));
  margin: 16px 0 0;
  padding: 12px 14px;
  border: 1px solid var(--border);
  border-radius: 999px;
  background: var(--surface-strong);
  box-shadow: var(--shadow);
  backdrop-filter: blur(18px);
  transform: translateX(-50%);
}

.brand,
.main-nav,
.header-controls,
.hero-actions,
.project-footer,
.tag-list,
.contact-band {
  display: flex;
  align-items: center;
}

.brand {
  min-width: max-content;
  text-decoration: none;
  font-weight: 800;
}

.brand-mark {
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  border-radius: 50%;
  color: #fffaf1;
  background: var(--ink);
  font-size: 0.78rem;
}

.theme-dark .brand-mark {
  color: #07100f;
  background: var(--accent);
  box-shadow: 0 0 28px rgba(105, 240, 174, 0.34);
}

.main-nav {
  justify-content: center;
  gap: 6px;
  min-width: 0;
  padding: 0;
  overflow-x: auto;
  border-radius: 999px;
  background: transparent;
  scrollbar-width: none;
}

.main-nav::-webkit-scrollbar {
  display: none;
}

.main-nav a,
.header-action,
.switch-control {
  min-height: 38px;
  border-radius: 999px;
  text-decoration: none;
  font-size: var(--type-nav);
  font-weight: 800;
  white-space: nowrap;
}

.main-nav a {
  flex: 0 0 auto;
  padding: 10px 14px;
  color: var(--muted);
  transition:
    color 180ms ease,
    background-color 180ms ease,
    transform 180ms ease;
}

.main-nav a:hover,
.main-nav a.active {
  color: var(--accent);
  background: transparent;
  box-shadow: inset 0 -2px 0 var(--accent);
  transform: translateY(-1px);
}

.header-controls {
  justify-content: flex-end;
  gap: 8px;
}

.switch-control {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  width: 58px;
  padding: 4px;
  border: 1px solid var(--border);
  color: var(--page-text);
  background: var(--surface-soft);
  cursor: pointer;
}

.switch-control span {
  display: grid;
  min-width: 30px;
  height: 30px;
  place-items: center;
  border-radius: 999px;
  color: #fffaf1;
  background: var(--ink);
  font-size: 1rem;
  transition:
    transform 190ms ease,
    color 190ms ease,
    background-color 190ms ease;
}

.switch-control[aria-checked='true'] span {
  transform: translateX(20px);
  color: #07100f;
  background: var(--accent);
}

.switch-control svg {
  width: 17px;
  height: 17px;
}

.flag-icon {
  font-size: 1.05rem;
  line-height: 1;
}

.theme-switch {
  width: 58px;
}

.header-action {
  display: inline-flex;
  align-items: center;
  min-height: 38px;
  padding: 10px 14px;
  color: #fffaf1;
  background: var(--accent);
  transition:
    transform 180ms ease,
    box-shadow 180ms ease,
    background-color 180ms ease;
}

.theme-dark .header-action {
  color: #07100f;
  box-shadow: 0 0 26px rgba(105, 240, 174, 0.18);
}

.header-action:hover {
  transform: translateY(-2px);
}

.section-pad {
  width: min(1180px, calc(100% - 32px));
  margin: 0 auto;
  padding: 92px 0;
}

.hero {
  display: grid;
  grid-template-columns: minmax(0, 1.02fr) minmax(320px, 0.82fr);
  align-items: center;
  gap: 56px;
  min-height: calc(100vh - 72px);
  padding-top: 156px;
}

.reveal-section {
  animation: section-in 680ms ease both;
}

.eyebrow {
  width: fit-content;
  margin: 0 0 16px;
  padding: 8px 12px;
  border: 1px solid var(--border);
  border-radius: 999px;
  color: var(--accent-2);
  background: var(--surface);
  font-size: var(--type-label);
  font-weight: 900;
  text-transform: uppercase;
}

h1,
h2,
h3,
p {
  margin-top: 0;
}

h1 {
  max-width: 760px;
  margin-bottom: 10px;
  color: var(--heading);
  font-size: clamp(3.8rem, 10vw, 8.4rem);
  line-height: 0.9;
  letter-spacing: 0;
}

.role {
  margin-bottom: 24px;
  color: var(--accent);
  font-size: clamp(1.45rem, 3vw, 2.7rem);
  font-weight: 850;
}

.intro {
  max-width: 680px;
  margin-bottom: 34px;
  color: var(--muted);
  font-size: clamp(1.05rem, 2vw, 1.24rem);
  line-height: 1.72;
}

.hero-actions {
  flex-wrap: wrap;
  gap: 12px;
}

.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 48px;
  padding: 0 20px;
  border: 1px solid transparent;
  border-radius: 999px;
  text-decoration: none;
  font-weight: 850;
  transition:
    transform 180ms ease,
    box-shadow 180ms ease,
    background-color 180ms ease,
    border-color 180ms ease;
}

.button:hover {
  transform: translateY(-3px);
}

.button.primary {
  color: #fffaf1;
  background: var(--ink);
  box-shadow: 0 14px 32px rgba(23, 33, 43, 0.22);
}

.theme-dark .button.primary {
  color: #07100f;
  background: var(--accent);
  box-shadow: 0 0 32px rgba(105, 240, 174, 0.2);
}

.button.secondary {
  border-color: var(--border);
  background: var(--surface);
}

.hero-visual {
  position: relative;
  display: grid;
  min-height: 540px;
  place-items: center;
}

.hero-visual::before {
  position: absolute;
  inset: 10% -8% 4% 12%;
  border-radius: 45% 55% 42% 58%;
  background: var(--accent-3);
  content: '';
  transition: transform 240ms ease;
}

.hero-visual::after {
  position: absolute;
  inset: 18% 8% 0 -2%;
  border: 2px solid var(--border);
  border-radius: 35% 65% 42% 58%;
  content: '';
}

.hero-visual:hover::before {
  transform: scale(1.04) rotate(-2deg);
}

.hero-visual img {
  position: relative;
  z-index: 1;
  width: min(100%, 440px);
  aspect-ratio: 4 / 5;
  border: 10px solid var(--surface-strong);
  border-radius: 28px;
  object-fit: cover;
  box-shadow: 0 28px 80px rgba(23, 33, 43, 0.26);
  rotate: 2deg;
  transition:
    rotate 240ms ease,
    transform 240ms ease,
    filter 240ms ease;
}

.theme-dark .hero-visual img {
  filter: saturate(0.92) contrast(1.04);
}

.hero-visual:hover img {
  rotate: -1deg;
  transform: translateY(-8px);
}

.availability-card {
  position: absolute;
  right: 0;
  bottom: 52px;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 10px;
  max-width: min(100%, 260px);
  padding: 14px 16px;
  border: 1px solid var(--border);
  border-radius: 18px;
  background: var(--surface-strong);
  box-shadow: var(--shadow);
  font-weight: 800;
}

.pulse {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--accent-2);
  box-shadow: 0 0 0 8px color-mix(in srgb, var(--accent-2) 16%, transparent);
}

.stats-band {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  width: min(1180px, calc(100% - 32px));
  margin: 0 auto;
  overflow: hidden;
  border: 1px solid var(--border);
  border-radius: 28px;
  background: var(--ink);
  box-shadow: var(--shadow);
}

.theme-dark .stats-band {
  background: rgba(3, 8, 7, 0.78);
}

.stat-item {
  padding: 30px;
  color: #fffaf1;
  transition:
    transform 180ms ease,
    background-color 180ms ease;
}

.stat-item:hover {
  transform: translateY(-3px);
  background: rgba(255, 255, 255, 0.06);
}

.stat-item + .stat-item {
  border-left: 1px solid rgba(255, 250, 241, 0.12);
}

.stat-item strong {
  display: block;
  margin-bottom: 8px;
  color: var(--accent-3);
  font-size: clamp(2rem, 4vw, 3.6rem);
  line-height: 1;
}

.stat-item span {
  color: rgba(255, 250, 241, 0.76);
  line-height: 1.5;
}

.section-heading {
  display: grid;
  grid-template-columns: 0.74fr 1.26fr;
  gap: 36px;
  align-items: start;
  margin-bottom: 38px;
  overflow: visible;
}

.section-heading.compact {
  grid-template-columns: 1fr;
  max-width: 720px;
}

.about-heading {
  grid-template-columns: 1fr;
  max-width: 860px;
  gap: 12px;
  margin-bottom: 30px;
}

.section-heading h2,
.contact-band h2 {
  margin-bottom: 0;
  color: var(--heading);
  font-size: clamp(2rem, 4.8vw, 4.1rem);
  line-height: 1;
  letter-spacing: 0;
}

.about-grid,
.education-grid {
  display: grid;
  gap: 18px;
}

.about-grid {
  grid-template-columns: repeat(3, 1fr);
}

.education-grid {
  grid-template-columns: repeat(2, 1fr);
}

.note-panel,
.principles-panel,
.education-card,
.project-card {
  position: relative;
  overflow: hidden;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--surface);
  box-shadow: 0 18px 48px rgba(52, 45, 35, 0.08);
}

.theme-dark .note-panel,
.theme-dark .principles-panel,
.theme-dark .education-card,
.theme-dark .project-card {
  box-shadow: 0 22px 70px rgba(0, 0, 0, 0.22);
}

.lift-card,
.lift-line,
.stack-cloud span {
  transition:
    transform 210ms ease,
    box-shadow 210ms ease,
    border-color 210ms ease,
    background-color 210ms ease;
}

.lift-card:hover {
  transform: translateY(-8px);
  border-color: color-mix(in srgb, var(--accent) 42%, var(--border));
  box-shadow: 0 26px 72px rgba(23, 33, 43, 0.18);
}

.theme-dark .lift-card:hover {
  box-shadow: 0 0 0 1px rgba(105, 240, 174, 0.18), 0 26px 90px rgba(0, 0, 0, 0.42);
}

.note-panel,
.principles-panel,
.education-card {
  padding: 26px;
}

.note-panel p,
.education-card p,
.timeline-content p,
.project-card p {
  margin-bottom: 10px;
  color: var(--accent-2);
  font-size: var(--type-label);
  font-weight: 900;
  text-transform: uppercase;
}

.note-panel h3,
.principles-panel h3,
.education-card h3,
.timeline-content h3,
.project-card h3 {
  margin-bottom: 12px;
  color: var(--heading);
  font-size: var(--type-card-title);
  line-height: 1.15;
}

.note-panel span,
.education-card span,
.project-card span,
.timeline-content li,
.principles-panel li {
  color: var(--muted);
  font-size: var(--type-body);
  line-height: 1.66;
  overflow-wrap: anywhere;
}

.principles-panel {
  background: color-mix(in srgb, var(--accent-3) 72%, var(--surface));
}

.theme-dark .principles-panel {
  background: linear-gradient(135deg, rgba(105, 240, 174, 0.13), rgba(77, 216, 255, 0.08));
}

.principles-panel ul,
.timeline-content ul {
  display: grid;
  gap: 12px;
  margin: 0;
  padding-left: 20px;
}

.timeline {
  display: grid;
  gap: 18px;
}

.timeline-item {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 26px;
  padding: 26px 0;
  border-top: 1px solid var(--border);
}

.timeline-item:hover {
  transform: translateX(8px);
  border-color: color-mix(in srgb, var(--accent) 38%, var(--border));
}

.timeline-meta {
  display: flex;
  flex-direction: column;
  gap: 10px;
  color: var(--muted);
  font-weight: 750;
}

.timeline-meta strong {
  width: fit-content;
  padding: 7px 10px;
  border-radius: 999px;
  color: var(--accent-2);
  background: color-mix(in srgb, var(--accent-2) 12%, transparent);
  font-size: 0.82rem;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 18px;
}

.project-card {
  display: flex;
  min-height: 300px;
  flex-direction: column;
  justify-content: space-between;
  padding: 26px;
}

.project-card:nth-child(2n) {
  background: color-mix(in srgb, var(--accent-2) 10%, var(--surface));
}

.project-card:nth-child(3n) {
  background: color-mix(in srgb, var(--accent-3) 28%, var(--surface));
}

.project-card::before {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.26), transparent 44%);
  content: '';
  opacity: 0;
  transition: opacity 210ms ease;
}

.project-card:hover::before {
  opacity: 1;
}

.project-footer {
  justify-content: space-between;
  gap: 18px;
  margin-top: 34px;
}

.tag-list {
  flex-wrap: wrap;
  gap: 8px;
}

.tag-list span,
.stack-cloud span {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 34px;
  border: 1px solid var(--border);
  border-radius: 999px;
  background: var(--surface);
  color: var(--page-text);
  font-size: var(--type-label);
  font-weight: 800;
}

.tag-list span {
  padding: 0 10px;
}

.project-footer a {
  display: inline-flex;
  width: fit-content;
  min-width: 118px;
  min-height: 42px;
  height: 42px;
  flex: 0 0 auto;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 0 14px;
  border-radius: 8px;
  color: #fffaf1;
  background: var(--ink);
  text-decoration: none;
  font-size: 0.88rem;
  font-weight: 900;
  line-height: 1;
  transition:
    transform 180ms ease,
    background-color 180ms ease;
}

.project-footer a::after {
  content: '->';
  font-size: 0.95rem;
}

.theme-dark .project-footer a {
  color: #07100f;
  background: var(--accent);
}

.project-footer a:hover {
  transform: translateY(-2px);
}

.stack-cloud {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.stack-cloud span {
  min-height: 48px;
  padding: 0 18px;
  font-size: clamp(0.95rem, 1.6vw, 1.18rem);
}

.project-highlights {
  display: grid;
  gap: 8px;
  margin: 16px 0 0;
  padding-left: 20px;
  color: var(--muted);
  font-size: 0.95rem;
  line-height: 1.55;
}

.project-links {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.project-footer a.repo-link {
  color: var(--page-text);
  background: transparent;
  border: 1px solid var(--border);
}

.theme-dark .project-footer a.repo-link {
  color: var(--page-text);
  background: transparent;
}

.project-preview {
  display: block;
  width: 100%;
  margin: 0 0 22px;
  padding: 0;
  overflow: hidden;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: var(--surface-soft);
  cursor: zoom-in;
  aspect-ratio: 16 / 10;
}

.project-preview img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top left;
  transition: transform 320ms ease;
}

.project-preview:hover img {
  transform: scale(1.03);
}

.project-footer .view-button {
  display: inline-flex;
  min-width: 118px;
  height: 42px;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 0 14px;
  border: 0;
  border-radius: 8px;
  color: #fffaf1;
  background: var(--ink);
  font-size: 0.88rem;
  font-weight: 900;
  cursor: pointer;
  transition: transform 180ms ease;
}

.project-footer .view-button::after {
  content: '->';
}

.theme-dark .project-footer .view-button {
  color: #07100f;
  background: var(--accent);
}

.project-footer .view-button:hover {
  transform: translateY(-2px);
}

.gallery {
  width: min(1120px, calc(100vw - 32px));
  max-height: calc(100vh - 32px);
  padding: 0;
  border: 1px solid var(--border);
  border-radius: 12px;
  color: var(--page-text);
  background: var(--surface-strong);
  box-shadow: var(--shadow);
  backdrop-filter: blur(18px);
}

.gallery::backdrop {
  background: rgba(10, 14, 18, 0.62);
  backdrop-filter: blur(4px);
}

.gallery-inner {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 16px;
  padding: 20px;
}

.gallery-inner > * {
  min-width: 0;
}

.gallery-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.gallery-head p {
  margin: 0 0 4px;
  color: var(--accent-2);
  font-size: var(--type-label);
  font-weight: 900;
  text-transform: uppercase;
}

.gallery-head h3 {
  margin: 0;
  color: var(--heading);
  font-size: var(--type-card-title);
}

.gallery-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.gallery-repo,
.gallery-close,
.gallery-nav > button {
  display: inline-flex;
  height: 40px;
  min-width: 40px;
  align-items: center;
  justify-content: center;
  padding: 0 14px;
  border: 1px solid var(--border);
  border-radius: 8px;
  color: var(--page-text);
  background: var(--surface);
  font-weight: 900;
  text-decoration: none;
  cursor: pointer;
}

.gallery-close,
.gallery-nav > button {
  padding: 0;
  font-size: 1.5rem;
  line-height: 1;
}

.gallery-figure {
  margin: 0;
}

.gallery-figure img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  max-height: calc(100vh - 290px);
  object-fit: contain;
  border: 1px solid var(--border);
  border-radius: 8px;
  background: #fff;
}

.gallery-figure figcaption {
  margin-top: 12px;
  color: var(--muted);
  font-size: 0.98rem;
  line-height: 1.5;
}

.gallery-figure figcaption span {
  margin-right: 8px;
  color: var(--accent-2);
  font-weight: 900;
}

.gallery-nav {
  display: flex;
  align-items: center;
  gap: 12px;
}

.gallery-thumbs {
  display: flex;
  flex: 1;
  min-width: 0;
  gap: 10px;
  overflow-x: auto;
  padding: 2px;
}

.gallery-thumbs button {
  flex: 0 0 120px;
  padding: 0;
  overflow: hidden;
  border: 2px solid transparent;
  border-radius: 6px;
  background: none;
  opacity: 0.6;
  cursor: pointer;
  aspect-ratio: 16 / 10;
}

.gallery-thumbs button.active {
  border-color: var(--accent);
  opacity: 1;
}

.gallery-thumbs img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top left;
}

@media (max-width: 620px) {
  .gallery-inner {
    padding: 14px;
  }

  .gallery-thumbs button {
    flex-basis: 84px;
  }

  .project-footer .view-button {
    width: 100%;
    max-width: 210px;
  }
}

.stack-groups {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 320px), 1fr));
  gap: 26px 32px;
}

.stack-group h3 {
  margin: 0 0 12px;
  color: var(--accent-2);
  font-size: var(--type-label);
  font-weight: 900;
  text-transform: uppercase;
}

.stack-group .stack-cloud {
  gap: 10px;
}

.stack-group .stack-cloud span {
  min-height: 40px;
  padding: 0 14px;
  font-size: 0.95rem;
}

.stack-cloud span:hover {
  transform: translateY(-5px) rotate(-1deg);
  border-color: color-mix(in srgb, var(--accent) 40%, var(--border));
  background: color-mix(in srgb, var(--accent) 16%, var(--surface));
}

.contact-band {
  justify-content: space-between;
  gap: 28px;
  margin-bottom: 40px;
  padding: 42px;
  border-radius: 28px;
  color: #fffaf1;
  background: var(--ink);
}

.theme-dark .contact-band {
  color: var(--page-text);
  background: rgba(3, 8, 7, 0.78);
  border: 1px solid var(--border);
  box-shadow: var(--shadow);
}

.contact-band .eyebrow {
  color: var(--accent-3);
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(255, 255, 255, 0.12);
}

.contact-band h2 {
  max-width: 760px;
  color: #fffaf1;
  font-size: clamp(1.8rem, 4vw, 3.4rem);
  overflow-wrap: anywhere;
}

.theme-dark .contact-band h2 {
  color: var(--heading);
}

.contact-band .button.primary {
  flex: 0 0 auto;
  color: #17212b;
  background: var(--accent-3);
  box-shadow: none;
  max-width: 100%;
  overflow-wrap: anywhere;
  text-align: center;
}

@keyframes section-in {
  from {
    opacity: 0;
    transform: translateY(18px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  :global(html) {
    scroll-behavior: auto;
  }

  *,
  *::before,
  *::after {
    animation: none !important;
    transition: none !important;
  }
}

@media (max-width: 1040px) {
  .site-header {
    grid-template-columns: auto minmax(0, 1fr) auto;
    border-radius: 28px;
  }

  .main-nav {
    justify-content: flex-start;
  }
}

@media (max-width: 920px) {
  .hero,
  .section-heading,
  .about-grid,
  .education-grid,
  .project-grid,
  .timeline-item,
  .contact-band {
    grid-template-columns: 1fr;
  }

  .hero {
    min-height: auto;
    padding-top: 156px;
  }

  .hero-visual {
    min-height: 460px;
  }

  .stats-band {
    grid-template-columns: 1fr;
  }

  .stat-item + .stat-item {
    border-top: 1px solid rgba(255, 250, 241, 0.12);
    border-left: 0;
  }

  .contact-band {
    display: grid;
    padding: 30px;
  }

  .contact-band .button.primary {
    width: fit-content;
  }
}

@media (max-width: 620px) {
  :global(html) {
    scroll-padding-top: 160px;
  }

  .site-header {
    width: min(100% - 20px, 1180px);
    margin-top: 10px;
    gap: 10px;
    padding: 10px;
  }

  .main-nav {
    order: 3;
    grid-column: 1 / -1;
    width: 100%;
    scroll-snap-type: x proximity;
  }

  .main-nav a {
    min-height: 34px;
    padding: 8px 11px;
    scroll-snap-align: center;
    font-size: 0.9rem;
  }

  .header-controls {
    grid-column: auto;
    justify-content: flex-end;
  }

  .header-action {
    display: none;
  }

  .switch-control {
    width: 52px;
    min-height: 34px;
  }

  .switch-control span {
    min-width: 26px;
    height: 26px;
    font-size: 0.9rem;
  }

  .switch-control[aria-checked='true'] span {
    transform: translateX(18px);
  }

  .section-pad,
  .stats-band {
    width: min(100% - 20px, 1180px);
  }

  .section-pad {
    padding: 68px 0;
  }

  .hero {
    padding-top: 184px;
  }

  h1 {
    font-size: clamp(3.1rem, 20vw, 5.8rem);
  }

  .hero-actions .button {
    width: 100%;
  }

  .hero-visual {
    min-height: 380px;
  }

  .hero-visual::before {
    inset: 8% 0 5% 5%;
  }

  .hero-visual img {
    width: min(94%, 360px);
    border-width: 7px;
    border-radius: 22px;
  }

  .availability-card {
    right: 8px;
    bottom: 20px;
    max-width: calc(100% - 16px);
  }

  .stat-item,
  .note-panel,
  .principles-panel,
  .education-card,
  .project-card {
    padding: 22px;
  }

  .project-footer {
    align-items: flex-start;
    flex-direction: column;
    gap: 16px;
  }

  .project-footer a {
    min-width: 0;
    width: 100%;
    max-width: 210px;
  }

  .contact-band .button.primary {
    width: 100%;
    font-size: 0.95rem;
  }

  .contact-band {
    border-radius: 22px;
  }
}
</style>
