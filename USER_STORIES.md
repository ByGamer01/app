# User Stories - FocusOpo

## Épicas y User Stories Detalladas

---

## ÉPICA 1: ONBOARDING Y CONFIGURACIÓN INICIAL

### US-1.1: Registro de Usuario
**Como** nuevo usuario  
**Quiero** registrarme en la aplicación de forma rápida  
**Para** empezar a organizar mi estudio de oposiciones

**Criterios de Aceptación:**
- Puedo registrarme con email y contraseña
- Puedo registrarme con Google o Apple
- Recibo un email de verificación
- La contraseña debe tener mínimo 8 caracteres
- Veo mensajes de error claros si algo falla

**Prioridad:** ALTA  
**Estimación:** 5 puntos

---

### US-1.2: Selección de Oposición
**Como** usuario nuevo  
**Quiero** seleccionar la oposición que estoy preparando  
**Para** que la app se adapte a mi temario específico

**Criterios de Aceptación:**
- Veo un listado de oposiciones disponibles
- Puedo buscar mi oposición por nombre
- Puedo filtrar por categoría (Administración, Justicia, Educación, etc.)
- Veo información básica de cada oposición (temario, dificultad)
- Puedo solicitar añadir una oposición si no está

**Prioridad:** ALTA  
**Estimación:** 8 puntos

---

### US-1.3: Configuración de Plan de Estudio
**Como** usuario nuevo  
**Quiero** configurar mi plan de estudio inicial  
**Para** que la app me genere un calendario personalizado

**Criterios de Aceptación:**
- Indico la fecha de mi examen
- Indico cuántas horas puedo estudiar al día
- Indico qué días de la semana estudio
- Indico si ya he empezado a estudiar (y qué temas)
- Veo una previsualización del plan generado
- Puedo ajustar parámetros antes de confirmar

**Prioridad:** ALTA  
**Estimación:** 13 puntos

---

## ÉPICA 2: PLANIFICACIÓN Y ORGANIZACIÓN

### US-2.1: Ver Plan Diario
**Como** opositor  
**Quiero** ver qué debo estudiar hoy  
**Para** no perder tiempo decidiendo y seguir mi plan

**Criterios de Aceptación:**
- Veo los temas asignados para hoy
- Veo las horas planificadas para cada tema
- Veo mi progreso del día (horas completadas vs. objetivo)
- Puedo marcar temas como completados
- Veo notificación si me he desviado del plan

**Prioridad:** ALTA  
**Estimación:** 8 puntos

---

### US-2.2: Ver Plan Semanal/Mensual
**Como** opositor  
**Quiero** ver mi planificación a largo plazo  
**Para** tener visión global de mi preparación

**Criterios de Aceptación:**
- Veo calendario con temas asignados por día
- Puedo cambiar entre vista semanal y mensual
- Veo indicadores de progreso por semana
- Veo hitos importantes (repasos, simulacros)
- Puedo navegar entre semanas/meses

**Prioridad:** MEDIA  
**Estimación:** 8 puntos

---

### US-2.3: Adaptar Plan Automáticamente
**Como** opositor que se ha atrasado  
**Quiero** que el plan se reajuste automáticamente  
**Para** recuperar el tiempo perdido sin tener que reorganizar todo manualmente

**Criterios de Aceptación:**
- El sistema detecta cuando no cumplo el plan
- Me muestra una notificación de reajuste
- Puedo ver los cambios propuestos antes de aceptar
- El plan redistribuye temas pendientes
- Prioriza temas más importantes si no hay tiempo suficiente
- Puedo rechazar el reajuste y mantener el plan original

**Prioridad:** ALTA  
**Estimación:** 13 puntos

---

### US-2.4: Modificar Plan Manualmente
**Como** opositor  
**Quiero** poder modificar mi plan manualmente  
**Para** adaptarlo a imprevistos o cambios en mi disponibilidad

**Criterios de Aceptación:**
- Puedo cambiar la fecha del examen
- Puedo cambiar mis horas diarias disponibles
- Puedo mover temas entre días
- Puedo marcar días como no disponibles
- Veo advertencias si los cambios comprometen mi preparación

**Prioridad:** MEDIA  
**Estimación:** 8 puntos

---

## ÉPICA 3: SESIONES DE ESTUDIO

### US-3.1: Iniciar Sesión de Estudio
**Como** opositor  
**Quiero** iniciar una sesión de estudio con temporizador  
**Para** medir exactamente cuánto tiempo estudio realmente

**Criterios de Aceptación:**
- Puedo seleccionar el tema que voy a estudiar
- Puedo elegir duración de la sesión (o usar Pomodoro)
- El temporizador se muestra en pantalla grande
- Puedo pausar la sesión si necesito
- Recibo notificación cuando termina la sesión
- La pantalla no se apaga durante la sesión

**Prioridad:** ALTA  
**Estimación:** 8 puntos

---

### US-3.2: Modo Focus (Sin Distracciones)
**Como** opositor que se distrae fácilmente  
**Quiero** activar un modo focus que bloquee distracciones  
**Para** mantener la concentración durante el estudio

**Criterios de Aceptación:**
- Puedo activar modo "No molestar"
- Se bloquean notificaciones de otras apps (opcional)
- La app muestra solo el temporizador y tema actual
- Puedo añadir notas rápidas sin salir del modo
- Veo estadísticas de focus al finalizar (pausas, interrupciones)

**Prioridad:** MEDIA  
**Estimación:** 13 puntos

---

### US-3.3: Finalizar Sesión y Registrar Progreso
**Como** opositor  
**Quiero** finalizar mi sesión y registrar lo que he estudiado  
**Para** que quede reflejado en mis estadísticas

**Criterios de Aceptación:**
- Puedo finalizar la sesión manualmente
- Se registra automáticamente el tiempo real
- Puedo añadir notas sobre lo estudiado
- Puedo calificar mi nivel de concentración (1-5)
- Puedo marcar el tema como "completado" o "en progreso"
- Veo un resumen de la sesión (tiempo, tema, notas)

**Prioridad:** ALTA  
**Estimación:** 5 puntos

---

### US-3.4: Historial de Sesiones
**Como** opositor  
**Quiero** ver el historial de todas mis sesiones  
**Para** revisar mi actividad y detectar patrones

**Criterios de Aceptación:**
- Veo lista de sesiones ordenadas por fecha
- Puedo filtrar por tema o fecha
- Veo duración, tema y notas de cada sesión
- Puedo editar o eliminar sesiones
- Veo estadísticas agregadas (total horas, promedio diario)

**Prioridad:** BAJA  
**Estimación:** 5 puntos

---

## ÉPICA 4: FLASHCARDS Y REPASO

### US-4.1: Crear Flashcard
**Como** opositor  
**Quiero** crear flashcards de los conceptos importantes  
**Para** repasarlos de forma eficiente

**Criterios de Aceptación:**
- Puedo crear flashcard desde cualquier tema
- Escribo pregunta y respuesta
- Puedo añadir imágenes (opcional)
- Puedo categorizar por tema
- Puedo marcar dificultad (fácil/medio/difícil)
- Se guarda automáticamente

**Prioridad:** ALTA  
**Estimación:** 8 puntos

---

### US-4.2: Repasar Flashcards (Spaced Repetition)
**Como** opositor  
**Quiero** repasar mis flashcards siguiendo un sistema de repetición espaciada  
**Para** memorizar a largo plazo

**Criterios de Aceptación:**
- Veo cuántas flashcards tengo pendientes de repasar hoy
- Las flashcards se muestran una a una
- Puedo revelar la respuesta
- Califico qué tan bien la recordé (1-5)
- El sistema programa automáticamente el próximo repaso
- Veo progreso de la sesión de repaso (X de Y completadas)

**Prioridad:** ALTA  
**Estimación:** 13 puntos

---

### US-4.3: Gestionar Flashcards
**Como** opositor  
**Quiero** gestionar mi colección de flashcards  
**Para** mantenerlas organizadas y actualizadas

**Criterios de Aceptación:**
- Veo todas mis flashcards organizadas por tema
- Puedo buscar flashcards por texto
- Puedo editar flashcards existentes
- Puedo eliminar flashcards
- Puedo resetear el progreso de una flashcard
- Veo estadísticas (total, dominadas, pendientes)

**Prioridad:** MEDIA  
**Estimación:** 5 puntos

---

### US-4.4: Importar/Exportar Flashcards
**Como** opositor  
**Quiero** importar flashcards de otros usuarios o exportar las mías  
**Para** ahorrar tiempo y compartir conocimiento

**Criterios de Aceptación:**
- Puedo exportar mis flashcards a CSV/JSON
- Puedo importar flashcards desde CSV/JSON
- Puedo descargar mazos de flashcards de la comunidad
- Veo preview antes de importar
- Puedo elegir qué flashcards importar

**Prioridad:** BAJA  
**Estimación:** 8 puntos

---

## ÉPICA 5: EXÁMENES Y EVALUACIÓN

### US-5.1: Ver Exámenes Disponibles
**Como** opositor  
**Quiero** ver qué exámenes simulados están disponibles  
**Para** elegir cuál hacer según mi progreso

**Criterios de Aceptación:**
- Veo lista de exámenes por oposición
- Veo información de cada examen (temas, nº preguntas, duración)
- Veo mi historial de intentos en cada examen
- Puedo filtrar por tema o dificultad
- Veo recomendaciones de qué examen hacer

**Prioridad:** ALTA  
**Estimación:** 5 puntos

---

### US-5.2: Realizar Examen Simulado
**Como** opositor  
**Quiero** realizar un examen simulado en condiciones reales  
**Para** practicar y evaluar mi nivel

**Criterios de Aceptación:**
- Veo instrucciones antes de empezar
- El examen tiene temporizador con cuenta regresiva
- Puedo navegar entre preguntas
- Puedo marcar preguntas para revisar
- Veo advertencia si quedan preguntas sin responder
- Puedo finalizar antes de tiempo o se envía automáticamente

**Prioridad:** ALTA  
**Estimación:** 13 puntos

---

### US-5.3: Ver Resultados de Examen
**Como** opositor  
**Quiero** ver los resultados detallados de mi examen  
**Para** identificar mis puntos débiles

**Criterios de Aceptación:**
- Veo mi nota final y si he aprobado
- Veo cada pregunta con mi respuesta y la correcta
- Veo explicación de por qué es correcta
- Veo estadísticas por tema (% acierto)
- Veo tiempo empleado por pregunta
- Puedo comparar con intentos anteriores

**Prioridad:** ALTA  
**Estimación:** 8 puntos

---

### US-5.4: Análisis de Rendimiento
**Como** opositor  
**Quiero** ver un análisis de mi rendimiento en exámenes  
**Para** enfocar mi estudio en lo que más necesito

**Criterios de Aceptación:**
- Veo evolución de mis notas en el tiempo
- Veo qué temas domino y cuáles no
- Veo tipos de preguntas donde fallo más
- Recibo recomendaciones de qué estudiar
- Puedo comparar mi rendimiento con otros usuarios (anónimo)

**Prioridad:** MEDIA  
**Estimación:** 13 puntos

---

## ÉPICA 6: ESTADÍSTICAS Y PROGRESO

### US-6.1: Dashboard Principal
**Como** opositor  
**Quiero** ver un dashboard con mi progreso general  
**Para** tener visión clara de cómo voy

**Criterios de Aceptación:**
- Veo % de temario completado
- Veo horas estudiadas (hoy, semana, total)
- Veo mi racha actual de días estudiando
- Veo próximos hitos (repasos, exámenes)
- Veo predicción de mi nota actual
- Veo días restantes hasta el examen

**Prioridad:** ALTA  
**Estimación:** 13 puntos

---

### US-6.2: Estadísticas Detalladas
**Como** opositor  
**Quiero** ver estadísticas detalladas de mi estudio  
**Para** analizar mi rendimiento en profundidad

**Criterios de Aceptación:**
- Veo gráficos de horas por día/semana/mes
- Veo distribución de tiempo por tema
- Veo evolución de mi puntuación en exámenes
- Veo mi nivel de concentración promedio
- Veo comparativa con objetivos planificados
- Puedo exportar estadísticas a PDF

**Prioridad:** MEDIA  
**Estimación:** 13 puntos

---

### US-6.3: Predicción de Nota
**Como** opositor  
**Quiero** ver una predicción de mi nota en el examen real  
**Para** saber si voy por buen camino

**Criterios de Aceptación:**
- Veo predicción de nota basada en mi progreso
- Veo factores que influyen en la predicción
- Veo qué necesito mejorar para subir la predicción
- Veo nivel de confianza de la predicción
- La predicción se actualiza automáticamente

**Prioridad:** MEDIA  
**Estimación:** 13 puntos

---

## ÉPICA 7: COACH VIRTUAL CON IA

### US-7.1: Chat con Coach
**Como** opositor con dudas  
**Quiero** chatear con un coach virtual  
**Para** resolver dudas rápidamente

**Criterios de Aceptación:**
- Puedo hacer preguntas en lenguaje natural
- El coach responde en menos de 5 segundos
- Puedo preguntar sobre conceptos del temario
- Puedo pedir consejos de estudio
- Puedo pedir explicaciones de respuestas de exámenes
- El historial de chat se guarda

**Prioridad:** MEDIA  
**Estimación:** 13 puntos

---

### US-7.2: Consejos Personalizados
**Como** opositor  
**Quiero** recibir consejos personalizados del coach  
**Para** mejorar mi estrategia de estudio

**Criterios de Aceptación:**
- Recibo consejos basados en mi progreso
- Recibo alertas si detecto patrones negativos
- Recibo sugerencias de qué estudiar hoy
- Recibo motivación en momentos de bajón
- Puedo desactivar consejos si quiero

**Prioridad:** BAJA  
**Estimación:** 8 puntos

---

### US-7.3: Generar Preguntas con IA
**Como** opositor  
**Quiero** que la IA genere preguntas sobre un tema  
**Para** practicar más allá del banco de preguntas

**Criterios de Aceptación:**
- Puedo solicitar preguntas sobre un tema específico
- Puedo elegir dificultad y cantidad
- Las preguntas son relevantes y coherentes
- Puedo reportar preguntas incorrectas
- Las preguntas se añaden a mi banco personal

**Prioridad:** BAJA  
**Estimación:** 13 puntos

---

## ÉPICA 8: COMUNIDAD

### US-8.1: Ver Foro de Comunidad
**Como** opositor  
**Quiero** ver posts de otros opositores  
**Para** aprender de su experiencia y no sentirme solo

**Criterios de Aceptación:**
- Veo posts ordenados por recientes o populares
- Puedo filtrar por mi oposición
- Puedo filtrar por categoría (dudas, recursos, motivación)
- Veo número de respuestas y likes
- Puedo buscar posts por palabra clave

**Prioridad:** MEDIA  
**Estimación:** 8 puntos

---

### US-8.2: Crear Post
**Como** opositor  
**Quiero** crear un post en la comunidad  
**Para** compartir dudas, recursos o experiencias

**Criterios de Aceptación:**
- Puedo escribir título y contenido
- Puedo añadir imágenes o archivos
- Puedo categorizar el post
- Puedo etiquetar temas relacionados
- Recibo notificación cuando alguien responde

**Prioridad:** MEDIA  
**Estimación:** 5 puntos

---

### US-8.3: Ranking de Estudio
**Como** opositor competitivo  
**Quiero** ver un ranking de horas estudiadas  
**Para** motivarme a estudiar más

**Criterios de Aceptación:**
- Veo ranking semanal de mi oposición
- Veo mi posición en el ranking
- Veo horas estudiadas de cada usuario (anónimo)
- Puedo ocultar mi perfil del ranking si quiero
- Veo badges de los top usuarios

**Prioridad:** BAJA  
**Estimación:** 8 puntos

---

### US-8.4: Grupos de Estudio
**Como** opositor  
**Quiero** unirme a grupos de estudio reducidos  
**Para** estudiar de forma más colaborativa

**Criterios de Aceptación:**
- Puedo buscar grupos de mi oposición
- Puedo crear un grupo nuevo
- Puedo invitar a otros usuarios
- Veo actividad del grupo (quién estudia, cuándo)
- Puedo chatear con el grupo
- Puedo programar sesiones de estudio conjuntas

**Prioridad:** BAJA  
**Estimación:** 13 puntos

---

## ÉPICA 9: MONETIZACIÓN Y SUSCRIPCIÓN

### US-9.1: Ver Planes de Suscripción
**Como** usuario free  
**Quiero** ver qué incluye cada plan de pago  
**Para** decidir si me interesa actualizar

**Criterios de Aceptación:**
- Veo comparativa clara de planes (Free/Premium/Pro)
- Veo precio mensual y anual (con descuento)
- Veo qué funciones se desbloquean en cada plan
- Veo testimonios de usuarios premium
- Puedo iniciar prueba gratuita de 7 días

**Prioridad:** ALTA  
**Estimación:** 5 puntos

---

### US-9.2: Suscribirse a Plan Premium
**Como** usuario free  
**Quiero** suscribirme a un plan premium  
**Para** acceder a todas las funcionalidades

**Criterios de Aceptación:**
- Puedo elegir plan mensual o anual
- Puedo pagar con tarjeta o PayPal
- El proceso de pago es seguro (Stripe)
- Recibo confirmación por email
- Las funciones premium se activan inmediatamente
- Puedo descargar factura

**Prioridad:** ALTA  
**Estimación:** 8 puntos

---

### US-9.3: Gestionar Suscripción
**Como** usuario premium  
**Quiero** gestionar mi suscripción  
**Para** cambiar de plan o cancelar si lo necesito

**Criterios de Aceptación:**
- Veo estado de mi suscripción actual
- Veo fecha de próximo cobro
- Puedo cambiar de plan (upgrade/downgrade)
- Puedo cancelar suscripción
- Puedo actualizar método de pago
- Veo historial de pagos

**Prioridad:** MEDIA  
**Estimación:** 8 puntos

---

## ÉPICA 10: CONFIGURACIÓN Y PERFIL

### US-10.1: Editar Perfil
**Como** usuario  
**Quiero** editar mi perfil  
**Para** personalizar mi experiencia

**Criterios de Aceptación:**
- Puedo cambiar mi nombre
- Puedo subir foto de perfil
- Puedo cambiar mi email
- Puedo cambiar mi contraseña
- Puedo añadir biografía (opcional)
- Puedo hacer mi perfil privado

**Prioridad:** BAJA  
**Estimación:** 5 puntos

---

### US-10.2: Configurar Notificaciones
**Como** usuario  
**Quiero** configurar qué notificaciones recibo  
**Para** no ser molestado innecesariamente

**Criterios de Aceptación:**
- Puedo activar/desactivar notificaciones push
- Puedo elegir qué tipo de notificaciones recibir
- Puedo configurar horario de notificaciones
- Puedo activar/desactivar emails
- Los cambios se aplican inmediatamente

**Prioridad:** MEDIA  
**Estimación:** 5 puntos

---

### US-10.3: Configurar Preferencias de Estudio
**Como** usuario  
**Quiero** configurar mis preferencias de estudio  
**Para** adaptar la app a mi forma de trabajar

**Criterios de Aceptación:**
- Puedo cambiar duración de Pomodoro
- Puedo activar/desactivar sonidos
- Puedo elegir tema claro/oscuro
- Puedo configurar recordatorios diarios
- Puedo cambiar idioma de la app

**Prioridad:** BAJA  
**Estimación:** 5 puntos

---

## ÉPICA 11: SOPORTE Y AYUDA

### US-11.1: Ver Tutoriales
**Como** usuario nuevo  
**Quiero** ver tutoriales de cómo usar la app  
**Para** aprovecharla al máximo

**Criterios de Aceptación:**
- Veo tutorial interactivo al primer uso
- Puedo acceder a tutoriales desde configuración
- Veo videos cortos de cada funcionalidad
- Puedo saltar tutoriales si ya sé usarla

**Prioridad:** MEDIA  
**Estimación:** 8 puntos

---

### US-11.2: Contactar Soporte
**Como** usuario con problemas  
**Quiero** contactar con soporte  
**Para** resolver mis dudas o reportar bugs

**Criterios de Aceptación:**
- Puedo enviar mensaje desde la app
- Puedo adjuntar capturas de pantalla
- Recibo confirmación de que se recibió mi mensaje
- Recibo respuesta en menos de 24h (premium) o 48h (free)
- Puedo ver historial de mis tickets

**Prioridad:** MEDIA  
**Estimación:** 5 puntos

---

## Resumen de Prioridades

### ALTA (MVP - 3 meses)
- Registro y onboarding
- Planificación de estudio
- Sesiones de estudio con tracker
- Flashcards con spaced repetition
- Exámenes simulados
- Dashboard de progreso
- Monetización básica

### MEDIA (V1.0 - 6 meses)
- Coach con IA
- Comunidad básica
- Estadísticas avanzadas
- Gestión de suscripción

### BAJA (V2.0 - 12 meses)
- Grupos de estudio
- Marketplace
- Funciones sociales avanzadas
- Gamificación completa

---

**Total User Stories:** 43  
**Estimación Total:** ~350 puntos  
**Sprints estimados (2 semanas, 20 puntos/sprint):** ~18 sprints (9 meses)
