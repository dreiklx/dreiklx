<div align="center">

# Derek Farley

Desarrollador full-stack — construyo software real, no solo ejercicios.

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)](#)
[![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](#)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)](#)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](#)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](#)
[![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](#)

</div>

## Quién soy

Estudiante de ingeniería de software construyendo proyectos reales en
paralelo a la carrera: una aplicación de finanzas personales en
producción, sitios web para clientes reales y varios proyectos
académicos en equipo. Aprendo escribiendo software que otras personas
usan, no solo siguiendo tutoriales.

Trabajo principalmente en el ecosistema de **TypeScript/Next.js** para
proyectos web, y en **Java** para aplicaciones de escritorio y
fundamentos de diseño orientado a objetos. También he desarrollado
sitios para clientes reales con **PHP/Laravel**.

## Stack

| Área | Tecnologías |
|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS, shadcn/ui |
| Backend / datos | Server Actions, Supabase (Postgres), Zod, Laravel |
| Lenguajes | TypeScript, Java, PHP |
| Herramientas | Git, Docker, Vite, Vitest, ESLint |

## Cómo trabajo

- Prefiero organización simple y explícita sobre abstracciones
  prematuras: capas por tipo de responsabilidad hasta que el tamaño del
  proyecto realmente justifique dividir por feature.
- En Next.js evito capas de API innecesarias — Server Actions
  directamente donde tiene sentido, sin reinventar REST por costumbre.
- En Java sigo MVC de forma consistente: separar modelo, vista y
  controlador incluso en proyectos pequeños hace que crecer el código
  no duela.
- Los detalles de seguridad (comparación de contraseñas en tiempo
  constante, sanitización de exports, límites de intentos de acceso)
  no son un extra — van desde la primera versión.

## Proyectos destacados

### [Sobres · Finanzas Familiares](https://github.com/dreiklx/Finanzas-Familiares)

App de finanzas personales para ahorro compartido, organizada en
"sobres" con saldo y movimientos propios. Nace de un problema real: dos
personas ahorrando juntas y por separado, sin cuenta bancaria conjunta
ni hoja de cálculo que alguien olvida actualizar.

- **Problema que resuelve:** llevar metas de ahorro individuales y
  compartidas con trazabilidad de quién movió qué y por qué, sin la
  fricción de un gestor de usuarios.
- **Tecnologías:** Next.js 16, React 19, TypeScript, Supabase
  (Postgres), Tailwind CSS v4, shadcn/ui sobre Base UI, Zod, Vitest.
- **Estado:** en uso activo.
- **Puntos fuertes:** autenticación por sesión firmada con throttling
  anti fuerza bruta, validación de negocio real (un retiro nunca puede
  dejar un sobre en negativo), exportación CSV con sanitización contra
  inyección de fórmulas, manejo correcto de zona horaria en todas las
  fechas mostradas al usuario, y pruebas automatizadas sobre la lógica
  más sensible a errores silenciosos.

### [Five Doors at Freddy's](https://github.com/dreiklx/five_doors_at_freddys)

Juego de terror y supervivencia en Java/Swing, inspirado en *Five
Nights at Freddy's*, desarrollado en equipo como proyecto final de
curso.

- **Problema que resuelve:** proyecto académico centrado en modelado
  de dominio, generación procedural de contenido y gestión de estado de
  juego en tiempo real con una interfaz gráfica construida a mano.
- **Tecnologías:** Java, Swing/AWT, `javax.sound.sampled`.
- **Estado:** jugable de inicio a fin (menú, noches, cámaras,
  inventario, victoria/derrota).
- **Puntos fuertes:** cada partida genera un árbol binario de puertas
  distinto (sin rutas fijas), reproductor de audio propio con más de 40
  efectos y sonido ambiental aleatorio, y arquitectura MVC consistente
  entre modelo, controladores y vistas.
- Proyecto de equipo (4 personas) — ver el historial de commits del
  repositorio para el detalle de autoría.

<details>
<summary>Otros proyectos académicos</summary>

<br>

- **[Hotel La Cricka de Martha](https://github.com/dreiklx/Hotel-La-Cricka-De-Martha_pg1)**
  — sistema de reservas hoteleras en Java/Swing. Empezó con un único
  controlador que mezclaba reservas, alimentación y reportes; lo
  refactoricé en tres controladores separados por responsabilidad.
- **[Sistema de Inventario](https://github.com/dreiklx/Sistema-De-Inventario_pg2)**
  — CRUD de inventario en Java/Swing con una lista enlazada genérica
  propia reutilizada entre controladores.

</details>

## Actualmente aprendiendo

Profundizando en el ecosistema de Next.js App Router y Server
Components, y explorando **Base UI** como alternativa a Radix dentro de
shadcn/ui.

## Objetivos

Sumar experiencia profesional en desarrollo full-stack, idealmente en
equipos donde pueda seguir aprendiendo buenas prácticas de arquitectura
y seguridad aplicadas a proyectos reales.

## GitHub

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=dreiklx&layout=compact&theme=github_dark&hide_border=true&langs_count=8" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=dreiklx&layout=compact&theme=default&hide_border=true&langs_count=8" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dreiklx&layout=compact&theme=default&hide_border=true&langs_count=8" alt="Lenguajes más usados" />
</picture>

</div>

## Contacto

[github.com/dreiklx](https://github.com/dreiklx)
