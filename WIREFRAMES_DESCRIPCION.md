# Wireframes y Diseño UX - FocusOpo

## Descripción Detallada de Pantallas

---

## 1. ONBOARDING FLOW

### Pantalla 1.1: Splash Screen
```
┌─────────────────────────┐
│                         │
│                         │
│      [LOGO FOCUSOPO]    │
│                         │
│    "Tu oposición,       │
│     organizada"         │
│                         │
│      [Loading...]       │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Logo centrado (icono de cerebro + checklist)
- Tagline
- Indicador de carga
- Duración: 2 segundos

---

### Pantalla 1.2: Welcome Carousel
```
┌─────────────────────────┐
│  [Skip]                 │
│                         │
│    [Ilustración 1]      │
│                         │
│  "Planifica tu estudio  │
│   automáticamente"      │
│                         │
│   Descripción breve     │
│                         │
│    ● ○ ○ ○             │
│                         │
│      [Siguiente]        │
└─────────────────────────┘
```
**Elementos:**
- 4 slides con ilustraciones
- Indicadores de progreso (dots)
- Botón "Skip" arriba derecha
- Botón "Siguiente" / "Empezar" en último slide

**Contenido de slides:**
1. Planifica tu estudio automáticamente
2. Mide tu progreso en tiempo real
3. Practica con exámenes simulados
4. Únete a una comunidad de opositores

---

### Pantalla 1.3: Registro/Login
```
┌─────────────────────────┐
│      [← Atrás]          │
│                         │
│   Bienvenido a FocusOpo │
│                         │
│  ┌───────────────────┐  │
│  │ [G] Google        │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ [] Apple          │  │
│  └───────────────────┘  │
│                         │
│  ───── o ─────          │
│                         │
│  Email:                 │
│  [________________]     │
│                         │
│  Contraseña:            │
│  [________________] [👁] │
│                         │
│  [✓] Recordarme         │
│                         │
│  [    Continuar    ]    │
│                         │
│  ¿No tienes cuenta?     │
│  Regístrate             │
└─────────────────────────┘
```
**Elementos:**
- Social login (Google, Apple)
- Separador "o"
- Formulario email/password
- Toggle "Recordarme"
- Link a registro
- Link a "¿Olvidaste tu contraseña?"

---

### Pantalla 1.4: Selección de Oposición
```
┌─────────────────────────┐
│  [← Atrás]    [1/3]     │
│                         │
│  ¿Qué oposición         │
│  estás preparando?      │
│                         │
│  [🔍 Buscar...]         │
│                         │
│  Populares:             │
│  ┌───────────────────┐  │
│  │ Auxiliar Admin.   │  │
│  │ Estado            │  │
│  │ 📊 25 temas       │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Policía Nacional  │  │
│  │ 📊 35 temas       │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Maestros          │  │
│  │ 📊 28 temas       │  │
│  └───────────────────┘  │
│                         │
│  ¿No encuentras la tuya?│
│  Solicitar oposición    │
│                         │
│      [Continuar]        │
└─────────────────────────┘
```
**Elementos:**
- Indicador de progreso (1/3)
- Buscador
- Lista de oposiciones populares
- Cards con info básica (nombre, nº temas)
- Link para solicitar nueva oposición
- Botón continuar (deshabilitado hasta seleccionar)

---

### Pantalla 1.5: Configuración de Plan
```
┌─────────────────────────┐
│  [← Atrás]    [2/3]     │
│                         │
│  Configura tu plan      │
│  de estudio             │
│                         │
│  ¿Cuándo es tu examen?  │
│  [📅 15/06/2026]        │
│                         │
│  ¿Cuántas horas puedes  │
│  estudiar al día?       │
│  [━━●━━━━━━] 3h         │
│                         │
│  ¿Qué días estudias?    │
│  [L] [M] [X] [J] [V] [S] [D]│
│   ✓   ✓   ✓   ✓   ✓   ✓  ✗ │
│                         │
│  ¿Ya has empezado?      │
│  ○ Empiezo desde cero   │
│  ○ Ya he estudiado algo │
│                         │
│      [Continuar]        │
└─────────────────────────┘
```
**Elementos:**
- Date picker para fecha examen
- Slider para horas diarias (1-8h)
- Selector de días de la semana
- Radio buttons para estado inicial
- Validación: fecha debe ser futura

---

### Pantalla 1.6: Preview del Plan
```
┌─────────────────────────┐
│  [← Atrás]    [3/3]     │
│                         │
│  Tu plan está listo 🎉  │
│                         │
│  ┌───────────────────┐  │
│  │ 📅 143 días       │  │
│  │ ⏱️  429 horas     │  │
│  │ 📚 25 temas       │  │
│  │ 📈 3h/día         │  │
│  └───────────────────┘  │
│                         │
│  Hitos importantes:     │
│  • Tema 10: 15 Feb      │
│  • Primer repaso: 1 Mar │
│  • Simulacro 1: 15 Mar  │
│  • Tema 25: 1 Jun       │
│                         │
│  [Ver plan completo]    │
│                         │
│  [  Empezar a estudiar ]│
└─────────────────────────┘
```
**Elementos:**
- Resumen del plan (días, horas, temas)
- Hitos clave con fechas
- Link para ver plan detallado
- Botón CTA principal
- Confetti animation al cargar

---

## 2. HOME / DASHBOARD

### Pantalla 2.1: Dashboard Principal
```
┌─────────────────────────┐
│  ☰  FocusOpo    🔔 👤   │
├─────────────────────────┤
│                         │
│  Hola, María 👋         │
│  Día 15 de 143          │
│                         │
│  ┌───────────────────┐  │
│  │ HOY                │  │
│  │ ━━━━━●━━━━ 60%    │  │
│  │ 1.8h / 3h          │  │
│  └───────────────────┘  │
│                         │
│  📚 Plan de hoy:        │
│  ┌───────────────────┐  │
│  │ ✓ Tema 3: Const.  │  │
│  │   1h 30min         │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ ⏳ Tema 4: Admin. │  │
│  │   1h 30min         │  │
│  │   [Empezar]        │  │
│  └───────────────────┘  │
│                         │
│  🔥 Racha: 12 días      │
│                         │
│  📊 Tu progreso:        │
│  ┌─────────┬─────────┐  │
│  │ Temario │ Horas   │  │
│  │  48%    │  72h    │  │
│  └─────────┴─────────┘  │
│                         │
│  [+ Nueva sesión]       │
│                         │
├─────────────────────────┤
│ [🏠] [📚] [📝] [📊] [👤]│
└─────────────────────────┘
```
**Elementos:**
- Header con menú, notificaciones, perfil
- Saludo personalizado
- Progreso del día (circular o barra)
- Lista de tareas del día (completadas y pendientes)
- Indicador de racha
- Resumen de progreso general
- FAB para nueva sesión
- Bottom navigation

---

### Pantalla 2.2: Menú Lateral
```
┌─────────────────────────┐
│  [X]                    │
│                         │
│  [👤] María López       │
│      Premium 💎         │
│                         │
│  ────────────────       │
│                         │
│  🏠 Inicio              │
│  📅 Mi Plan             │
│  ⏱️  Sesiones           │
│  🗂️  Flashcards         │
│  📝 Exámenes            │
│  📊 Estadísticas        │
│  👥 Comunidad           │
│  🤖 Coach IA            │
│                         │
│  ────────────────       │
│                         │
│  ⚙️  Configuración      │
│  💎 Mejorar a Pro       │
│  ❓ Ayuda               │
│  🚪 Cerrar sesión       │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Avatar y nombre de usuario
- Badge de suscripción
- Navegación principal
- Acciones secundarias
- Logout

---

## 3. SESIONES DE ESTUDIO

### Pantalla 3.1: Nueva Sesión
```
┌─────────────────────────┐
│  [X]  Nueva sesión      │
│                         │
│  ¿Qué vas a estudiar?   │
│  ┌───────────────────┐  │
│  │ Tema 4: Admin...  ▼│  │
│  └───────────────────┘  │
│                         │
│  Duración:              │
│  ┌─────┬─────┬─────┐   │
│  │ 25  │ 50  │ 90  │   │
│  │ min │ min │ min │   │
│  └─────┴─────┴─────┘   │
│  ┌───────────────────┐  │
│  │ Personalizado     │  │
│  └───────────────────┘  │
│                         │
│  Opciones:              │
│  [✓] Modo Focus         │
│  [✓] Bloquear notif.    │
│  [ ] Música de fondo    │
│                         │
│  [  Empezar sesión  ]   │
└─────────────────────────┘
```
**Elementos:**
- Selector de tema (dropdown)
- Botones de duración predefinida (Pomodoro)
- Opción de duración personalizada
- Checkboxes de opciones
- Botón CTA

---

### Pantalla 3.2: Sesión Activa
```
┌─────────────────────────┐
│  [X]  Tema 4: Admin.    │
│                         │
│                         │
│                         │
│        ┌─────┐          │
│        │     │          │
│        │     │          │
│        │ 23  │          │
│        │ :   │          │
│        │ 45  │          │
│        │     │          │
│        └─────┘          │
│                         │
│    ━━━━━━━━━━━━━━      │
│         48%             │
│                         │
│                         │
│   [⏸️ Pausar]           │
│                         │
│   [📝 Nota rápida]      │
│                         │
│                         │
│   [🛑 Finalizar]        │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Timer grande y visible
- Barra de progreso circular
- Botón pausar (grande)
- Botón nota rápida (secundario)
- Botón finalizar (destructivo)
- Pantalla mantiene activa (no se apaga)

---

### Pantalla 3.3: Finalizar Sesión
```
┌─────────────────────────┐
│  [X]  Finalizar sesión  │
│                         │
│  ¡Sesión completada! 🎉 │
│                         │
│  ┌───────────────────┐  │
│  │ ⏱️  48 minutos     │  │
│  │ 📚 Tema 4         │  │
│  │ 🎯 2 pausas       │  │
│  └───────────────────┘  │
│                         │
│  ¿Cómo fue tu           │
│  concentración?         │
│  ⭐ ⭐ ⭐ ⭐ ⭐         │
│                         │
│  Notas (opcional):      │
│  ┌───────────────────┐  │
│  │                   │  │
│  │                   │  │
│  └───────────────────┘  │
│                         │
│  ¿Completaste el tema?  │
│  [ En progreso ]        │
│  [  Completado  ]       │
│                         │
│  [    Guardar    ]      │
└─────────────────────────┘
```
**Elementos:**
- Resumen de la sesión
- Rating de concentración (estrellas)
- Campo de notas (textarea)
- Botones de estado del tema
- Botón guardar
- Animación de celebración

---

## 4. FLASHCARDS

### Pantalla 4.1: Mis Flashcards
```
┌─────────────────────────┐
│  [← Atrás]  Flashcards  │
│                         │
│  [🔍 Buscar...]  [+]    │
│                         │
│  ┌───────────────────┐  │
│  │ 📌 Pendientes hoy │  │
│  │     15 cards      │  │
│  │  [Repasar ahora]  │  │
│  └───────────────────┘  │
│                         │
│  Por tema:              │
│  ┌───────────────────┐  │
│  │ Tema 1: Const.    │  │
│  │ 23 cards │ 5 hoy  │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Tema 2: Derecho   │  │
│  │ 18 cards │ 3 hoy  │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Tema 3: Admin.    │  │
│  │ 31 cards │ 7 hoy  │  │
│  └───────────────────┘  │
│                         │
│  📊 Total: 72 cards     │
│  ✅ Dominadas: 28       │
│                         │
├─────────────────────────┤
│ [🏠] [📚] [📝] [📊] [👤]│
└─────────────────────────┘
```
**Elementos:**
- Buscador y botón crear
- Card destacada con pendientes del día
- Lista de temas con contador
- Estadísticas generales
- Bottom navigation

---

### Pantalla 4.2: Repasar Flashcards
```
┌─────────────────────────┐
│  [X]  Repaso  [5/15]    │
│                         │
│                         │
│  ┌───────────────────┐  │
│  │                   │  │
│  │  ¿Qué es el       │  │
│  │  principio de     │  │
│  │  legalidad?       │  │
│  │                   │  │
│  │                   │  │
│  │                   │  │
│  │                   │  │
│  │  [Ver respuesta]  │  │
│  │                   │  │
│  └───────────────────┘  │
│                         │
│                         │
│  ━━━━━●━━━━━━━━━       │
│       33%               │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Contador de progreso
- Card con pregunta
- Botón "Ver respuesta"
- Barra de progreso
- Animación de flip al revelar

---

### Pantalla 4.3: Respuesta Flashcard
```
┌─────────────────────────┐
│  [X]  Repaso  [5/15]    │
│                         │
│                         │
│  ┌───────────────────┐  │
│  │ Pregunta:         │  │
│  │ ¿Qué es el prin...│  │
│  │                   │  │
│  │ Respuesta:        │  │
│  │ Es el principio   │  │
│  │ que establece que │  │
│  │ toda actuación... │  │
│  │                   │  │
│  └───────────────────┘  │
│                         │
│  ¿Qué tal lo recordaste?│
│                         │
│  [  😰  ] [  😐  ]      │
│  Difícil   Normal       │
│                         │
│  [  😊  ] [  🎉  ]      │
│  Bien     Perfecto      │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Card con pregunta y respuesta
- 4 botones de dificultad con emojis
- Feedback visual al seleccionar
- Auto-avanza a siguiente card

---

### Pantalla 4.4: Crear Flashcard
```
┌─────────────────────────┐
│  [X]  Nueva flashcard   │
│                         │
│  Tema:                  │
│  ┌───────────────────┐  │
│  │ Tema 4: Admin... ▼│  │
│  └───────────────────┘  │
│                         │
│  Pregunta:              │
│  ┌───────────────────┐  │
│  │                   │  │
│  │                   │  │
│  └───────────────────┘  │
│                         │
│  Respuesta:             │
│  ┌───────────────────┐  │
│  │                   │  │
│  │                   │  │
│  │                   │  │
│  └───────────────────┘  │
│                         │
│  Dificultad:            │
│  ○ Fácil ● Media ○ Difícil│
│                         │
│  [📷] [🎤] [📎]         │
│                         │
│  [    Crear    ]        │
└─────────────────────────┘
```
**Elementos:**
- Selector de tema
- Textarea para pregunta
- Textarea para respuesta
- Radio buttons de dificultad
- Botones para adjuntar media
- Botón crear

---

## 5. EXÁMENES

### Pantalla 5.1: Lista de Exámenes
```
┌─────────────────────────┐
│  [← Atrás]  Exámenes    │
│                         │
│  [🔍 Buscar...]         │
│  [Todos ▼] [Dificultad ▼]│
│                         │
│  Recomendado para ti:   │
│  ┌───────────────────┐  │
│  │ Simulacro 1       │  │
│  │ 📝 50 preguntas   │  │
│  │ ⏱️  60 minutos     │  │
│  │ 📊 Temas 1-5      │  │
│  │ ⭐ ⭐ ⭐ Medio    │  │
│  │                   │  │
│  │ [Empezar examen]  │  │
│  └───────────────────┘  │
│                         │
│  Todos los exámenes:    │
│  ┌───────────────────┐  │
│  │ Simulacro 2       │  │
│  │ 50 preg. │ 60 min │  │
│  │ ✓ Hecho: 7.5/10   │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ Test Tema 1       │  │
│  │ 20 preg. │ 20 min │  │
│  │ ✓ Hecho: 9/10     │  │
│  └───────────────────┘  │
│                         │
├─────────────────────────┤
│ [🏠] [📚] [📝] [📊] [👤]│
└─────────────────────────┘
```
**Elementos:**
- Buscador y filtros
- Card destacada con examen recomendado
- Lista de exámenes con info básica
- Indicador de completado
- Bottom navigation

---

### Pantalla 5.2: Instrucciones Examen
```
┌─────────────────────────┐
│  [X]  Simulacro 1       │
│                         │
│  📋 Instrucciones       │
│                         │
│  • 50 preguntas tipo    │
│    test                 │
│  • 60 minutos de tiempo │
│  • 4 opciones por       │
│    pregunta             │
│  • Solo 1 respuesta     │
│    correcta             │
│  • Puedes marcar        │
│    preguntas para       │
│    revisar              │
│  • El examen se envía   │
│    automáticamente al   │
│    terminar el tiempo   │
│                         │
│  ⚠️  No podrás pausar   │
│     el examen           │
│                         │
│  ¿Listo para empezar?   │
│                         │
│  [  Empezar examen  ]   │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Lista de instrucciones
- Advertencias importantes
- Botón CTA grande
- Confirmación antes de empezar

---

### Pantalla 5.3: Realizar Examen
```
┌─────────────────────────┐
│  [!]  ⏱️ 45:23  [1/50]  │
├─────────────────────────┤
│                         │
│  1. ¿Cuál de las        │
│  siguientes afirmaciones│
│  sobre el principio de  │
│  legalidad es correcta? │
│                         │
│  ○ A) Solo aplica a     │
│     leyes orgánicas     │
│                         │
│  ○ B) Establece que     │
│     toda actuación...   │
│                         │
│  ○ C) No es aplicable   │
│     en estado de...     │
│                         │
│  ○ D) Permite la        │
│     discrecionalidad... │
│                         │
│  [🚩 Marcar]            │
│                         │
│  [← Anterior] [Siguiente →]│
│                         │
│  [Ver todas las preguntas]│
│                         │
└─────────────────────────┘
```
**Elementos:**
- Timer en header (siempre visible)
- Contador de pregunta
- Pregunta con opciones (radio buttons)
- Botón marcar para revisar
- Navegación entre preguntas
- Botón ver grid de preguntas

---

### Pantalla 5.4: Grid de Preguntas
```
┌─────────────────────────┐
│  [X]  Navegación        │
│                         │
│  ⏱️  45:23 restantes     │
│                         │
│  ┌─┬─┬─┬─┬─┬─┬─┬─┬─┬─┐ │
│  │✓│✓│✓│✓│○│✓│✓│✓│🚩│✓│ │
│  │1│2│3│4│5│6│7│8│9│10│ │
│  └─┴─┴─┴─┴─┴─┴─┴─┴─┴─┘ │
│  ┌─┬─┬─┬─┬─┬─┬─┬─┬─┬─┐ │
│  │✓│✓│○│✓│✓│○│✓│✓│✓│🚩│ │
│  │11│12│13│...│  │  │20│ │
│  └─┴─┴─┴─┴─┴─┴─┴─┴─┴─┘ │
│  ...                    │
│                         │
│  Leyenda:               │
│  ✓ Respondida           │
│  ○ Sin responder        │
│  🚩 Marcada             │
│                         │
│  Respondidas: 45/50     │
│  Marcadas: 3            │
│                         │
│  [  Finalizar examen  ] │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Timer
- Grid de preguntas con estados
- Leyenda de iconos
- Resumen de progreso
- Botón finalizar
- Tap en número para ir a pregunta

---

### Pantalla 5.5: Resultados
```
┌─────────────────────────┐
│  [X]  Resultados        │
│                         │
│      ┌─────────┐        │
│      │         │        │
│      │   7.5   │        │
│      │         │        │
│      └─────────┘        │
│                         │
│  ¡Aprobado! 🎉          │
│                         │
│  ┌───────────────────┐  │
│  │ ✅ Correctas: 38  │  │
│  │ ❌ Incorrectas: 12│  │
│  │ ⏱️  Tiempo: 52min │  │
│  │ 📊 Percentil: 68% │  │
│  └───────────────────┘  │
│                         │
│  Rendimiento por tema:  │
│  Tema 1: ━━━━━━━━ 90%  │
│  Tema 2: ━━━━━━━━ 85%  │
│  Tema 3: ━━━━━━━━ 70%  │
│  Tema 4: ━━━━━━━━ 60%  │
│  Tema 5: ━━━━━━━━ 75%  │
│                         │
│  [Ver respuestas]       │
│  [Repetir examen]       │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Nota grande y destacada
- Mensaje de aprobado/suspenso
- Resumen de estadísticas
- Gráfico de rendimiento por tema
- Botones de acción
- Animación de celebración si aprobado

---

### Pantalla 5.6: Revisión de Respuestas
```
┌─────────────────────────┐
│  [← Atrás]  [1/50]      │
│                         │
│  1. ¿Cuál de las...     │
│                         │
│  ○ A) Solo aplica...    │
│  ● B) Establece que...  │
│    ✅ CORRECTO          │
│  ○ C) No es aplicable...│
│  ○ D) Permite la...     │
│                         │
│  💡 Explicación:        │
│  El principio de        │
│  legalidad establece... │
│                         │
│  📚 Tema 1: Const.      │
│  ⏱️  1:23 empleado      │
│                         │
│  [← Anterior] [Siguiente →]│
│                         │
└─────────────────────────┘
```
**Elementos:**
- Pregunta con respuesta marcada
- Indicador de correcto/incorrecto
- Explicación detallada
- Referencia al tema
- Tiempo empleado
- Navegación

---

## 6. ESTADÍSTICAS

### Pantalla 6.1: Dashboard de Estadísticas
```
┌─────────────────────────┐
│  [← Atrás]  Estadísticas│
│                         │
│  [Semana ▼] [Mes] [Todo]│
│                         │
│  ⏱️  Horas estudiadas    │
│  ┌───────────────────┐  │
│  │     [Gráfico      │  │
│  │      de línea]    │  │
│  │                   │  │
│  └───────────────────┘  │
│  Total: 18.5h           │
│  Promedio: 2.6h/día     │
│                         │
│  📚 Progreso temario    │
│  ━━━━━━━━━━━━━━ 48%    │
│  12 de 25 temas         │
│                         │
│  🎯 Concentración       │
│  ⭐⭐⭐⭐☆ 4.2/5         │
│                         │
│  📝 Exámenes            │
│  Promedio: 7.8/10       │
│  Mejor: 9.5/10          │
│                         │
│  🔥 Racha actual        │
│  12 días (Récord: 18)   │
│                         │
│  [Ver detalles]         │
│                         │
├─────────────────────────┤
│ [🏠] [📚] [📝] [📊] [👤]│
└─────────────────────────┘
```
**Elementos:**
- Selector de período
- Gráfico de horas
- Métricas clave con iconos
- Botón ver detalles
- Bottom navigation

---

### Pantalla 6.2: Predicción de Nota
```
┌─────────────────────────┐
│  [← Atrás]  Predicción  │
│                         │
│  Tu nota estimada:      │
│                         │
│      ┌─────────┐        │
│      │         │        │
│      │   7.2   │        │
│      │         │        │
│      └─────────┘        │
│                         │
│  Confianza: 75% 📊      │
│                         │
│  Basado en:             │
│  ✓ 72 horas estudiadas  │
│  ✓ 12 temas completados │
│  ✓ 5 exámenes realizados│
│  ✓ Promedio 7.8/10      │
│                         │
│  Para mejorar tu nota:  │
│  • Estudia 1h más/día   │
│    → +0.5 puntos        │
│  • Completa 3 temas más │
│    → +0.3 puntos        │
│  • Mejora en Tema 4     │
│    → +0.2 puntos        │
│                         │
│  [Ver análisis completo]│
│                         │
└─────────────────────────┘
```
**Elementos:**
- Nota predicha (grande)
- Nivel de confianza
- Factores considerados
- Recomendaciones accionables
- Botón análisis detallado

---

## 7. COMUNIDAD

### Pantalla 7.1: Feed de Comunidad
```
┌─────────────────────────┐
│  [← Atrás]  Comunidad   │
│                         │
│  [🔍 Buscar...]  [+]    │
│  [Recientes ▼] [Filtros]│
│                         │
│  ┌───────────────────┐  │
│  │ 👤 Ana M. · 2h    │  │
│  │ ¿Alguien tiene    │  │
│  │ resumen del tema 5?│  │
│  │ 💬 12  ❤️ 5       │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ 👤 Carlos · 5h    │  │
│  │ ¡Aprobé! 🎉       │  │
│  │ Consejos para...  │  │
│  │ 💬 28  ❤️ 45      │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ 👤 Laura · 1d     │  │
│  │ Duda sobre el     │  │
│  │ principio de...   │  │
│  │ 💬 8  ❤️ 3        │  │
│  └───────────────────┘  │
│                         │
│  [Cargar más]           │
│                         │
├─────────────────────────┤
│ [🏠] [📚] [📝] [📊] [👤]│
└─────────────────────────┘
```
**Elementos:**
- Buscador y botón crear post
- Filtros (recientes, populares, sin responder)
- Cards de posts con preview
- Contador de comentarios y likes
- Infinite scroll
- Bottom navigation

---

### Pantalla 7.2: Ranking
```
┌─────────────────────────┐
│  [← Atrás]  Ranking     │
│                         │
│  🏆 Top Estudiantes     │
│  Esta semana            │
│                         │
│  ┌───────────────────┐  │
│  │ 🥇 1. Ana M.      │  │
│  │    28.5 horas     │  │
│  │    💎 Premium     │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ 🥈 2. Carlos R.   │  │
│  │    26.0 horas     │  │
│  └───────────────────┘  │
│  ┌───────────────────┐  │
│  │ 🥉 3. Laura G.    │  │
│  │    24.5 horas     │  │
│  └───────────────────┘  │
│  ...                    │
│  ┌───────────────────┐  │
│  │ 📍 15. Tú         │  │
│  │    18.5 horas     │  │
│  │    [Ver perfil]   │  │
│  └───────────────────┘  │
│                         │
│  [Ocultar mi perfil]    │
│                         │
├─────────────────────────┤
│ [🏠] [📚] [📝] [📊] [👤]│
└─────────────────────────┘
```
**Elementos:**
- Título con período
- Top 3 destacados con medallas
- Lista de posiciones
- Tu posición destacada
- Opción de ocultar perfil
- Bottom navigation

---

## 8. COACH IA

### Pantalla 8.1: Chat con Coach
```
┌─────────────────────────┐
│  [← Atrás]  Coach IA 🤖 │
│                         │
│  ┌───────────────────┐  │
│  │ 🤖 Hola María,    │  │
│  │ ¿en qué puedo     │  │
│  │ ayudarte hoy?     │  │
│  └───────────────────┘  │
│                         │
│      ┌───────────────┐  │
│      │ Tengo dudas   │  │
│      │ sobre el tema │  │
│      │ 4             │  │
│      └───────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │ 🤖 Claro, el tema │  │
│  │ 4 trata sobre...  │  │
│  │ ¿Qué parte te     │  │
│  │ genera dudas?     │  │
│  └───────────────────┘  │
│                         │
│      ┌───────────────┐  │
│      │ El principio  │  │
│      │ de legalidad  │  │
│      └───────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │ 🤖 [Escribiendo...]│  │
│  └───────────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │ Escribe mensaje...│  │
│  │              [📎][➤]│
│  └───────────────────┘  │
└─────────────────────────┘
```
**Elementos:**
- Mensajes del coach (izquierda)
- Mensajes del usuario (derecha)
- Indicador de "escribiendo"
- Input de mensaje
- Botón adjuntar
- Botón enviar
- Auto-scroll a último mensaje

---

### Pantalla 8.2: Sugerencias del Coach
```
┌─────────────────────────┐
│  [X]  Consejo del día   │
│                         │
│  🤖 Coach IA            │
│                         │
│  Hola María,            │
│                         │
│  He notado que llevas   │
│  3 días sin estudiar.   │
│                         │
│  💡 Consejo:            │
│  Retoma con una sesión  │
│  corta de 25 minutos    │
│  para recuperar el      │
│  hábito.                │
│                         │
│  Te sugiero repasar el  │
│  Tema 3 que estudiaste  │
│  hace 5 días.           │
│                         │
│  ¿Quieres que ajuste    │
│  tu plan de estudio?    │
│                         │
│  [Sí, ajustar]          │
│  [No, gracias]          │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Avatar del coach
- Mensaje personalizado
- Consejo accionable
- Botones de acción
- Tono motivacional

---

## 9. PERFIL Y CONFIGURACIÓN

### Pantalla 9.1: Mi Perfil
```
┌─────────────────────────┐
│  [← Atrás]  Mi Perfil   │
│                         │
│      [👤 Avatar]        │
│      María López        │
│      Premium 💎         │
│                         │
│  ┌───────────────────┐  │
│  │ 🔥 Racha: 12 días │  │
│  │ ⏱️  Total: 72h    │  │
│  │ 📚 Temas: 12/25   │  │
│  │ 🏆 Ranking: #15   │  │
│  └───────────────────┘  │
│                         │
│  Badges:                │
│  🎖️ 🎖️ 🎖️ 🎖️ 🎖️      │
│                         │
│  Oposición:             │
│  Auxiliar Admin. Estado │
│  Examen: 15/06/2026     │
│                         │
│  [Editar perfil]        │
│  [Ver estadísticas]     │
│                         │
│  ⚙️  Configuración      │
│  💎 Mejorar a Pro       │
│  ❓ Ayuda y soporte     │
│  🚪 Cerrar sesión       │
│                         │
├─────────────────────────┤
│ [🏠] [📚] [📝] [📊] [👤]│
└─────────────────────────┘
```
**Elementos:**
- Avatar y nombre
- Badge de suscripción
- Estadísticas resumidas
- Badges conseguidos
- Info de oposición
- Botones de acción
- Links a configuración
- Bottom navigation

---

### Pantalla 9.2: Configuración
```
┌─────────────────────────┐
│  [← Atrás]  Configuración│
│                         │
│  👤 Cuenta              │
│  • Editar perfil        │
│  • Cambiar contraseña   │
│  • Cambiar oposición    │
│                         │
│  🔔 Notificaciones      │
│  • Push notifications   │
│  • Emails               │
│  • Recordatorios        │
│                         │
│  📚 Estudio             │
│  • Duración Pomodoro    │
│  • Modo Focus           │
│  • Sonidos              │
│                         │
│  🎨 Apariencia          │
│  • Tema (Claro/Oscuro)  │
│  • Idioma               │
│                         │
│  💎 Suscripción         │
│  • Ver plan actual      │
│  • Gestionar suscripción│
│                         │
│  ℹ️  Información        │
│  • Términos y condiciones│
│  • Política de privacidad│
│  • Versión 1.0.0        │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Secciones agrupadas
- Lista de opciones
- Iconos descriptivos
- Navegación a subpantallas

---

### Pantalla 9.3: Planes de Suscripción
```
┌─────────────────────────┐
│  [X]  Mejorar Plan      │
│                         │
│  ┌───────────────────┐  │
│  │ FREE              │  │
│  │ 0€/mes            │  │
│  │                   │  │
│  │ ✓ Plan básico     │  │
│  │ ✓ 2h/día tracking │  │
│  │ ✓ 50 flashcards   │  │
│  │ ✗ Coach IA        │  │
│  │                   │  │
│  │ [Plan actual]     │  │
│  └───────────────────┘  │
│                         │
│  ┌───────────────────┐  │
│  │ PREMIUM 💎        │  │
│  │ 9.99€/mes         │  │
│  │ 89€/año (26% off) │  │
│  │                   │  │
│  │ ✓ Todo de Free    │  │
│  │ ✓ Tracking ilimitado│
│  │ ✓ Flashcards ilim.│  │
│  │ ✓ Coach IA        │  │
│  │ ✓ Sin anuncios    │  │
│  │                   │  │
│  │ [Prueba 7 días]   │  │
│  └───────────────────┘  │
│                         │
│  [Ver plan Pro]         │
│                         │
└─────────────────────────┘
```
**Elementos:**
- Cards de planes
- Precio destacado
- Lista de features
- Indicador de plan actual
- Botón CTA por plan
- Descuento anual visible

---

## PRINCIPIOS DE DISEÑO

### 1. Jerarquía Visual
- Información más importante: Tamaño grande, colores destacados
- Acciones primarias: Botones grandes, colores brand
- Acciones secundarias: Botones outline o texto

### 2. Consistencia
- Mismos componentes en toda la app
- Mismos iconos para mismas acciones
- Mismo lenguaje (tono amigable pero profesional)

### 3. Feedback
- Loading states en todas las acciones
- Confirmaciones de acciones importantes
- Mensajes de error claros y accionables
- Animaciones sutiles para transiciones

### 4. Accesibilidad
- Contraste mínimo 4.5:1
- Tamaño de texto mínimo 16px
- Áreas táctiles mínimo 44x44px
- Soporte para lectores de pantalla

### 5. Performance
- Lazy loading de imágenes
- Skeleton screens mientras carga
- Optimistic UI updates
- Caché de datos frecuentes

---

## PALETA DE COLORES SUGERIDA

```
Primary: #4F46E5 (Indigo)
Secondary: #10B981 (Green)
Accent: #F59E0B (Amber)
Error: #EF4444 (Red)
Success: #10B981 (Green)
Warning: #F59E0B (Amber)

Background: #FFFFFF (Light) / #1F2937 (Dark)
Surface: #F9FAFB (Light) / #111827 (Dark)
Text Primary: #111827 (Light) / #F9FAFB (Dark)
Text Secondary: #6B7280 (Light) / #9CA3AF (Dark)
```

---

## TIPOGRAFÍA SUGERIDA

```
Headings: Inter Bold (24-32px)
Body: Inter Regular (16px)
Captions: Inter Regular (14px)
Buttons: Inter SemiBold (16px)
```

---

## ICONOGRAFÍA

Usar librería: **Lucide Icons** o **Heroicons**
- Consistentes
- Escalables
- Bien diseñados
- Open source

---

Esta documentación de wireframes proporciona una guía visual completa para el desarrollo de la interfaz de FocusOpo, asegurando una experiencia de usuario coherente y optimizada para el objetivo principal: ayudar a los opositores a estudiar de forma más efectiva.
