# User Flows y Wireframes: FocusPrep

## Flujos de Usuario Principales

---

## FLOW 1: Onboarding Inicial (Primera Experiencia)

**Objetivo**: Capturar información clave para personalización y crear compromiso inmediato

### Paso 1: Splash Screen + Propuesta de Valor
```
┌─────────────────────────┐
│                         │
│    [LOGO FOCUSPREP]     │
│                         │
│   "Tu entrenador        │
│   personal para         │
│   aprobar oposiciones"  │
│                         │
│   [Empezar] (CTA)       │
│   Ya tengo cuenta       │
│                         │
└─────────────────────────┘
```

### Paso 2: Selección de Oposición
```
┌─────────────────────────┐
│  ¿Qué oposición         │
│  estás preparando?      │
│                         │
│  [Buscador]             │
│                         │
│  Más populares:         │
│  ☐ Administrativo       │
│     Estado              │
│  ☐ Aux. Administrativo  │
│  ☐ Gestión Procesal     │
│  ☐ Educación (maestros) │
│  ☐ Policía Nacional     │
│  ☐ Correos              │
│                         │
│  [Siguiente]            │
└─────────────────────────┘
```

### Paso 3: Fecha Objetivo
```
┌─────────────────────────┐
│  ¿Cuándo es tu examen?  │
│                         │
│  [Selector de fecha]    │
│  📅 15 Junio 2026       │
│                         │
│  ⏱ Tiempo restante:     │
│     523 días            │
│                         │
│  "No lo sé aún"         │
│  (Asume 18 meses)       │
│                         │
│  [Siguiente]            │
└─────────────────────────┘
```

### Paso 4: Disponibilidad de Tiempo
```
┌─────────────────────────┐
│  ¿Cuánto tiempo puedes  │
│  estudiar a la semana?  │
│                         │
│  [Slider: 1-40h]        │
│  ────●────────────      │
│     12 horas            │
│                         │
│  💡 Recomendado: 10-15h │
│     para tu oposición   │
│                         │
│  Lunes a Viernes:       │
│  [Toggle] Por igual     │
│                         │
│  [Siguiente]            │
└─────────────────────────┘
```

### Paso 5: Evaluación Inicial Rápida
```
┌─────────────────────────┐
│  Test inicial (2 min)   │
│                         │
│  Responde 5 preguntas   │
│  para evaluar tu nivel  │
│  actual                 │
│                         │
│  Pregunta 1/5:          │
│                         │
│  ¿Qué es un acto        │
│  administrativo?        │
│                         │
│  ○ Decisión de un       │
│    órgano público       │
│  ○ Ley aprobada en      │
│    Congreso             │
│  ○ Resolución judicial  │
│  ○ No lo sé             │
│                         │
│  [Siguiente]            │
└─────────────────────────┘
```

### Paso 6: Resultado + Creación de Cuenta
```
┌─────────────────────────┐
│  ¡Listo!                │
│                         │
│  Tu nivel inicial:      │
│  ●●●○○ Intermedio       │
│                         │
│  He creado tu plan      │
│  personalizado:         │
│                         │
│  📚 40 temas totales    │
│  📅 523 días disponibles│
│  ⏱ 1.7h estudio/día     │
│  🎯 Finalización prevista│
│     Mayo 2026           │
│                         │
│  Crea tu cuenta:        │
│  [Email]                │
│  [Contraseña]           │
│                         │
│  [Empezar a estudiar]   │
└─────────────────────────┘
```

### Paso 7: Home Screen (Primera Vista)
```
┌─────────────────────────┐
│  Hola, Ana 👋           │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  Tu plan de hoy:        │
│  ⏱ 1h 45min            │
│                         │
│  ┌─────────────────┐   │
│  │ 📖 ESTUDIAR     │   │
│  │ Tema 1: Concepto│   │
│  │ de Derecho      │   │
│  │ 45 min          │   │
│  │ [Empezar] ▶     │   │
│  └─────────────────┘   │
│                         │
│  ┌─────────────────┐   │
│  │ 🔄 REPASAR      │   │
│  │ Intro a la      │   │
│  │ Constitución    │   │
│  │ 30 min          │   │
│  └─────────────────┘   │
│                         │
│  ┌─────────────────┐   │
│  │ ✓ TEST          │   │
│  │ 10 preguntas    │   │
│  │ 20 min          │   │
│  └─────────────────┘   │
│                         │
│  [Ver progreso]         │
│  🔥 Racha: 0 días       │
└─────────────────────────┘
```

**Duración total**: 5-7 minutos
**Tasa de conversión objetivo**: >70% (llegan a crear cuenta)

---

## FLOW 2: Sesión de Estudio Diaria

### Entrada al Modo Focus
```
┌─────────────────────────┐
│  📖 Tema 1: Concepto    │
│     de Derecho          │
│                         │
│  Duración: 45 min       │
│                         │
│  Contenido:             │
│  • Definición y fuentes │
│  • Ramas del derecho    │
│  • Jerarquía normativa  │
│                         │
│  [Modo lectura]         │
│  [Modo resumen]         │
│  [Esquema visual]       │
│                         │
│  [Iniciar timer] ▶      │
│                         │
│  💡 Tip: Toma notas     │
│     breves de conceptos │
│     clave               │
└─────────────────────────┘
```

### Timer en Ejecución
```
┌─────────────────────────┐
│  ⏱ 42:15 restantes      │
│  ━━━━━━━━━○○○○         │
│                         │
│  📖 Concepto de Derecho │
│  ─────────────────────  │
│                         │
│  [Contenido del tema]   │
│                         │
│  El derecho es el       │
│  conjunto de normas...  │
│                         │
│  ... (scroll)           │
│                         │
│                         │
│  [Pausar] ⏸            │
│  [Marcar completo] ✓    │
│                         │
│  🎵 [Sonido ambiente]   │
└─────────────────────────┘
```

### Finalización de Sesión
```
┌─────────────────────────┐
│  ✅ ¡Sesión completada! │
│                         │
│  Has estudiado:         │
│  ⏱ 45 minutos           │
│                         │
│  ¿Cómo te sentiste?     │
│  😃 Bien entendido      │
│  😐 Más o menos         │
│  😕 Confuso             │
│                         │
│  (Ajusta dificultad     │
│   del plan)             │
│                         │
│  Progreso de hoy:       │
│  ●●○○○ 2/5 completado   │
│                         │
│  [Siguiente tarea]      │
│  [Descansar]            │
└─────────────────────────┘
```

---

## FLOW 3: Tests y Evaluación

### Inicio de Test
```
┌─────────────────────────┐
│  🎯 Test: Tema 1        │
│                         │
│  10 preguntas           │
│  Tiempo: 20 minutos     │
│                         │
│  Tu mejor resultado:    │
│  8/10 (80%)             │
│                         │
│  Promedio comunidad:    │
│  6.5/10 (65%)           │
│                         │
│  Tipo:                  │
│  ☑ Adaptativo           │
│  ☐ Examen simulado      │
│                         │
│  [Comenzar test] ▶      │
└─────────────────────────┘
```

### Durante el Test
```
┌─────────────────────────┐
│  ⏱ 17:23  Pregunta 3/10 │
│  ━━━●○○○○○○○○○         │
│                         │
│  ¿Cuál es la norma      │
│  suprema del            │
│  ordenamiento jurídico  │
│  español?               │
│                         │
│  ○ Ley Orgánica         │
│  ○ Constitución         │
│  ○ Tratados             │
│     internacionales     │
│  ○ Decretos Ley         │
│                         │
│  [Marcar para revisar]  │
│  [Anterior] [Siguiente] │
│                         │
│  💡 Dudas: 1 marcada    │
└─────────────────────────┘
```

### Resultados del Test
```
┌─────────────────────────┐
│  🎉 ¡Test completado!   │
│                         │
│  ┌─────────────────┐   │
│  │   8 / 10        │   │
│  │   80%           │   │
│  │   ●●●●○         │   │
│  └─────────────────┘   │
│                         │
│  Tiempo: 15:34          │
│  Promedio: 1.5 min/preg │
│                         │
│  📊 Análisis:           │
│  ✓ Jerarquía normativa: │
│    4/4 correctas        │
│  ⚠ Fuentes del derecho: │
│    2/3 correctas        │
│  ✗ Ramas del derecho:   │
│    2/3 correctas        │
│                         │
│  [Ver respuestas]       │
│  [Siguiente test]       │
│                         │
│  +10 XP ganados         │
└─────────────────────────┘
```

### Revisión de Respuestas
```
┌─────────────────────────┐
│  Pregunta 3 ✓ CORRECTA  │
│                         │
│  ¿Cuál es la norma      │
│  suprema del            │
│  ordenamiento jurídico  │
│  español?               │
│                         │
│  Tu respuesta:          │
│  ✓ Constitución         │
│                         │
│  Explicación:           │
│  La Constitución de 1978│
│  es la norma suprema del│
│  ordenamiento jurídico  │
│  español (art. 9.1 CE). │
│  Prevalece sobre        │
│  cualquier otra norma.  │
│                         │
│  📚 Revisar: Tema 1, §2 │
│                         │
│  [< Anterior] [Siguiente]│
└─────────────────────────┘
```

---

## FLOW 4: Dashboard de Progreso

### Vista General
```
┌─────────────────────────┐
│  ← Progreso             │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  🎯 Tu objetivo         │
│  Aprobar en Jun 2026    │
│  📅 485 días restantes  │
│                         │
│  ╔═════════════════╗   │
│  ║ Temario         ║   │
│  ║ ━━━━━○○○○○○     ║   │
│  ║ 18 / 40 temas   ║   │
│  ║ 45% completado  ║   │
│  ╚═════════════════╝   │
│                         │
│  🔥 Racha actual        │
│  ┌─┬─┬─┬─┬─┬─┬─┐      │
│  │█│█│█│█│█│ │ │      │
│  └─┴─┴─┴─┴─┴─┴─┘      │
│  5 días consecutivos    │
│  Mejor racha: 12 días   │
│                         │
│  ⏱ Tiempo total         │
│  87h 34min estudiadas   │
│                         │
│  📈 Evolución notas     │
│  [Gráfica lineal]       │
│  50% → 78% (+28%)       │
│                         │
│  [Ver detalles]         │
└─────────────────────────┘
```

### Vista Detallada por Temas
```
┌─────────────────────────┐
│  ← Progreso por Temas   │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  Filtrar:               │
│  [Todos] [Débiles]      │
│                         │
│  Tema 1: Concepto de    │
│  Derecho                │
│  ━━━━━━━━━━ 95%        │
│  ✓ 4 tests | Promedio 9.2│
│  Último: hace 2 días    │
│                         │
│  Tema 2: La Constitución│
│  ━━━━━━━○○○ 72%        │
│  ⚠ 3 tests | Promedio 7.2│
│  Último: hace 5 días    │
│  [Repasar ahora]        │
│                         │
│  Tema 3: Poderes del    │
│  Estado                 │
│  ━━━━○○○○○○ 45%        │
│  ⚠ 2 tests | Promedio 6.0│
│  [Continuar estudiando] │
│                         │
│  Tema 4: No iniciado    │
│  ○○○○○○○○○○ 0%         │
│  [Empezar]              │
│                         │
└─────────────────────────┘
```

### Comparación con Comunidad
```
┌─────────────────────────┐
│  ← Tu Posición          │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  Usuarios preparando:   │
│  Administrativo Estado  │
│  Total: 3,427           │
│                         │
│  ┌─────────────────┐   │
│  │  TOP 28%        │   │
│  │  #956 de 3,427  │   │
│  └─────────────────┘   │
│                         │
│  Comparación:           │
│                         │
│  Horas/semana           │
│  Tú:      12.5h ●       │
│  Promedio: 10.2h        │
│                         │
│  Tests/semana           │
│  Tú:       8 ●          │
│  Promedio: 6            │
│                         │
│  Nota promedio          │
│  Tú:       78% ●        │
│  Promedio: 70%          │
│                         │
│  Racha actual           │
│  Tú:       5 días       │
│  Top 10%:  14 días      │
│                         │
│  💬 "Vas muy bien!"     │
│  Mantén este ritmo y    │
│  estarás listo en Mayo  │
└─────────────────────────┘
```

---

## FLOW 5: Conversión a Premium

### Trigger 1: Límite de Tests Alcanzado
```
┌─────────────────────────┐
│  ⚠ Límite alcanzado     │
│                         │
│  Has completado 10 tests│
│  esta semana (máximo    │
│  plan gratuito)         │
│                         │
│  ¿Quieres continuar     │
│  practicando?           │
│                         │
│  Con Premium tendrás:   │
│  ✓ Tests ilimitados     │
│  ✓ Simulacros completos │
│  ✓ Análisis detallado   │
│  ✓ Sin anuncios         │
│                         │
│  [Probar 7 días gratis] │
│  [Tal vez después]      │
│                         │
│  Solo €19.99/mes        │
│  Cancela cuando quieras │
└─────────────────────────┘
```

### Trigger 2: Comparación con Premium
```
┌─────────────────────────┐
│  🚀 Acelera tu progreso │
│                         │
│  Usuarios premium       │
│  aprueban 2.3x más      │
│  rápido                 │
│                         │
│  Con tu ritmo actual:   │
│  Aprobarás en: Jun 2026 │
│                         │
│  Con Premium:           │
│  Aprobarás en: Feb 2026 │
│  (4 meses antes! 🎉)    │
│                         │
│  ¿Qué incluye?          │
│  ✓ Plan ultra-optimizado│
│  ✓ Tests adaptativos IA │
│  ✓ Simulacros oficiales │
│  ✓ Stats avanzadas      │
│  ✓ Mentoría grupal      │
│                         │
│  [Probar 7 días gratis] │
│                         │
│  €149/año (ahorra 38%)  │
│  €19.99/mes             │
└─────────────────────────┘
```

### Pantalla de Suscripción
```
┌─────────────────────────┐
│  Elige tu plan          │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  ┌─────────────────┐   │
│  │ 🏆 ANUAL        │   │
│  │ €149 / año      │   │
│  │ (€12.41/mes)    │   │
│  │                 │   │
│  │ Ahorra €90      │   │
│  │ [MÁS POPULAR]   │   │
│  └─────────────────┘   │
│                         │
│  ┌─────────────────┐   │
│  │ MENSUAL         │   │
│  │ €19.99 / mes    │   │
│  │                 │   │
│  │ Sin compromiso  │   │
│  └─────────────────┘   │
│                         │
│  ✓ 7 días gratis        │
│  ✓ Cancela cuando       │
│    quieras              │
│  ✓ Garantía 30 días     │
│                         │
│  [Continuar al pago]    │
│                         │
│  💳 Pago seguro vía     │
│     Stripe              │
└─────────────────────────┘
```

### Confirmación Post-Pago
```
┌─────────────────────────┐
│  🎉 ¡Bienvenido a       │
│     Premium!            │
│                         │
│  Ahora tienes acceso a: │
│                         │
│  ✅ Tests ilimitados    │
│  ✅ Simulacros completos│
│  ✅ Plan optimizado IA  │
│  ✅ Stats comparativas  │
│  ✅ Mentoría mensual    │
│                         │
│  Tu próximo cobro:      │
│  4 Feb 2026 (€149)      │
│                         │
│  [Gestionar suscripción]│
│                         │
│  [Empezar a estudiar]   │
│                         │
│  💡 Tip: Completa un    │
│     simulacro completo  │
│     esta semana         │
└─────────────────────────┘
```

---

## FLOW 6: Comunidad y Social

### Vista de Comunidad
```
┌─────────────────────────┐
│  👥 Comunidad           │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  [Mis grupos] [Explorar]│
│                         │
│  🏛 Administrativo Estado│
│  2,341 miembros         │
│  📊 15 mensajes hoy     │
│                         │
│  Último mensaje:        │
│  @Carlos_94:            │
│  "Alguien tiene un buen │
│   resumen del Tema 8?"  │
│  hace 5 min             │
│  [Responder]            │
│                         │
│  📌 Fijado:             │
│  Convocatoria 2026      │
│  confirmada para Junio  │
│                         │
│  ─────────────────────  │
│                         │
│  🤝 Tu Accountability   │
│     Partner             │
│  Laura M. (Premium)     │
│  Racha: 8 días          │
│  [Enviar mensaje]       │
│  [Check-in semanal]     │
│                         │
│  [Publicar algo]        │
└─────────────────────────┘
```

### Chat de Grupo
```
┌─────────────────────────┐
│  ← 🏛 Administrativo     │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  @Maria_88:             │
│  Qué tal el tema 12? Me │
│  está costando mucho 😓 │
│  hace 20 min            │
│                         │
│  @Pedro_opo:            │
│  A mí también! Los      │
│  procedimientos son un  │
│  lío. Te recomiendo el  │
│  esquema del PDF que    │
│  subió Ana hace 2 días  │
│  hace 15 min            │
│                         │
│  @Ana_Estudia:          │
│  Sí! Lo tengo en la app │
│  en Recursos → Tema 12  │
│  Os puedo ayudar si     │
│  queréis 😊             │
│  hace 10 min            │
│                         │
│  Tú:                    │
│  [Escribir mensaje...]  │
│  📎 📷 📊               │
│                         │
└─────────────────────────┘
```

---

## FLOW 7: Notificaciones Inteligentes

### Notificación Push: Recordatorio de Estudio
```
┌─────────────────────────┐
│  📚 FocusPrep           │
│  ━━━━━━━━━━━━━━━        │
│  Tu plan de hoy te      │
│  espera! 💪             │
│                         │
│  1h 30min de estudio    │
│  Tema 5 + Test          │
│                         │
│  [Empezar ahora]        │
│  [Recordar en 1h]       │
└─────────────────────────┘
```

### Notificación: Racha en Peligro
```
┌─────────────────────────┐
│  🔥 FocusPrep           │
│  ━━━━━━━━━━━━━━━        │
│  ¡No pierdas tu racha   │
│  de 7 días!             │
│                         │
│  Estudia al menos 15    │
│  minutos hoy            │
│                         │
│  [Sesión rápida]        │
└─────────────────────────┘
```

### Notificación: Logro Desbloqueado
```
┌─────────────────────────┐
│  🏆 FocusPrep           │
│  ━━━━━━━━━━━━━━━        │
│  ¡Logro desbloqueado!   │
│                         │
│  🎖 "Maratoniano"       │
│  Has completado 50 tests│
│                         │
│  +100 XP                │
│                         │
│  [Ver logros]           │
└─────────────────────────┘
```

### Notificación: Ritmo por Debajo del Objetivo
```
┌─────────────────────────┐
│  ⚠ FocusPrep            │
│  ━━━━━━━━━━━━━━━        │
│  Tu ritmo está por      │
│  debajo del necesario   │
│                         │
│  Objetivo: 12h/semana   │
│  Esta semana: 7h        │
│                         │
│  Recupera el ritmo este │
│  fin de semana 🚀       │
│                         │
│  [Ver plan ajustado]    │
└─────────────────────────┘
```

---

## FLOW 8: Pantallas Secundarias

### Configuración
```
┌─────────────────────────┐
│  ← Configuración        │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  CUENTA                 │
│  Email: ana@email.com   │
│  Contraseña             │
│  [Cambiar]              │
│                         │
│  OPOSICIÓN              │
│  Administrativo Estado  │
│  [Cambiar oposición]    │
│  Fecha examen: Jun 2026 │
│  [Modificar]            │
│                         │
│  NOTIFICACIONES         │
│  Recordatorios estudio  │
│  [Toggle ON]            │
│  Hora preferida: 18:00  │
│                         │
│  Avisos de comunidad    │
│  [Toggle OFF]           │
│                         │
│  SUSCRIPCIÓN            │
│  Plan: Premium Anual    │
│  Renovación: 4 Feb 2026 │
│  [Gestionar]            │
│                         │
│  OTROS                  │
│  Modo oscuro [Toggle]   │
│  Idioma: Español        │
│  Ayuda y soporte        │
│  Términos y privacidad  │
│  Cerrar sesión          │
└─────────────────────────┘
```

### Perfil de Usuario
```
┌─────────────────────────┐
│  ← Mi Perfil            │
│  ━━━━━━━━━━━━━━━        │
│                         │
│      [Avatar]           │
│      Ana M.             │
│      @ana_estudia       │
│                         │
│  🎯 Administrativo      │
│     Estado              │
│  📅 Examen: Jun 2026    │
│  🔥 Racha: 5 días       │
│  ⏱ 87h estudiadas       │
│                         │
│  LOGROS                 │
│  🏆 Maratoniano         │
│  ⚡ Velocista           │
│  🎯 Precisión           │
│  🔥 Constante           │
│  +6 más                 │
│                         │
│  ESTADÍSTICAS           │
│  Tests completados: 52  │
│  Nota promedio: 78%     │
│  Mejor racha: 12 días   │
│  Ranking: Top 28%       │
│                         │
│  [Compartir progreso]   │
└─────────────────────────┘
```

### Logros y Badges
```
┌─────────────────────────┐
│  ← Logros               │
│  ━━━━━━━━━━━━━━━        │
│                         │
│  Tu colección: 8/24     │
│                         │
│  DESBLOQUEADOS          │
│                         │
│  🏆 Maratoniano         │
│  Completa 50 tests      │
│  Desbloqueado hace 2d   │
│                         │
│  ⚡ Velocista           │
│  Estudia 3 días seguidos│
│  Desbloqueado hace 5d   │
│                         │
│  🎯 Precisión           │
│  Saca 10/10 en un test  │
│  Desbloqueado hace 8d   │
│                         │
│  BLOQUEADOS             │
│                         │
│  🔒 Centurión           │
│  Completa 100 tests     │
│  Progreso: 52/100       │
│                         │
│  🔒 Incombustible       │
│  Racha de 30 días       │
│  Progreso: 5/30         │
│                         │
│  [Ver todos]            │
└─────────────────────────┘
```

---

## Consideraciones de UX

### Principios de Diseño

1. **Claridad ante todo**
   - Una acción principal clara por pantalla
   - Jerga mínima, lenguaje cercano
   - Jerarquía visual fuerte

2. **Feedback inmediato**
   - Confirmaciones visuales de acciones
   - Progreso visible en tiempo real
   - Estados de loading claros

3. **Motivación constante**
   - Mensajes positivos, nunca punitivos
   - Celebrar pequeños logros
   - Visualizar progreso de forma tangible

4. **Reducción de fricción**
   - Menos pasos = más completitud
   - Defaults inteligentes
   - Autoguardado constante

5. **Accesibilidad**
   - Contraste WCAG AA mínimo
   - Tamaños de fuente ajustables
   - Navegación por teclado en web

### Colores y Branding

**Paleta Principal**:
- **Primary**: Azul oscuro (#1E3A8A) - Confianza, profesionalismo
- **Accent**: Verde (#10B981) - Éxito, progreso
- **Warning**: Amarillo (#F59E0B) - Atención sin alarma
- **Error**: Rojo suave (#EF4444) - Errores claros
- **Background**: Blanco/Gris claro (#F9FAFB)

**Tipografía**:
- Headings: Inter Bold
- Body: Inter Regular
- Mono: JetBrains Mono (para código/stats)

**Iconografía**:
- Lucide Icons (consistencia, moderno)
- Emojis usados estratégicamente para personalidad

---

## Métricas de UX a Trackear

1. **Time to First Study Session**: Desde signup hasta primera sesión de estudio (objetivo: <10 min)
2. **Onboarding Completion Rate**: % que completa onboarding (objetivo: >70%)
3. **Daily Active Screen Time**: Tiempo promedio en app por sesión (objetivo: 35-45 min)
4. **Feature Discovery Rate**: % usuarios que descubren cada feature en primera semana
5. **Conversion to Premium Flow**: Dónde dropean usuarios en funnel de pago

---

## Próximos Pasos de Diseño

1. **Wireframes de alta fidelidad**: Herramienta recomendada: Figma
2. **Prototipo interactivo**: Para user testing
3. **User testing con 5-8 opositores reales**: Validar flujos críticos
4. **Design system**: Componentes reutilizables documentados
5. **Iteración basada en feedback**: Ajustar antes de desarrollo

El objetivo: Que el usuario sienta que la app "lo entiende" y que cada sesión lo acerca tangiblemente a su objetivo. La UX debe eliminar decisiones innecesarias y amplificar sensación de progreso.
