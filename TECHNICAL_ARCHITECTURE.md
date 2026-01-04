# Arquitectura Técnica: FocusPrep

## Stack Tecnológico Recomendado

### Frontend Mobile

**React Native con Expo**
- Cross-platform (iOS + Android) con codebase único
- Desarrollo rápido para MVP
- Hot reload para iteración ágil
- Acceso a APIs nativas
- Gran comunidad y librerías

**Librerías clave**:
- React Navigation (routing)
- React Native Paper / NativeBase (UI components)
- Redux Toolkit + RTK Query (state management + API calls)
- React Native MMKV (storage local ultra-rápido)
- Victory Native (gráficas de progreso)
- React Native Notifications (push notifications)
- React Native Firebase (analytics, crashlytics)

### Backend

**Node.js + Express + TypeScript**
- Ecosistema JavaScript unificado
- Alta velocidad de desarrollo
- Excelente para APIs REST
- Gran pool de desarrolladores

**Alternativa recomendada**:
**NestJS** (framework estructurado sobre Node.js)
- Arquitectura modular escalable
- TypeScript nativo
- Decorators para routing limpio
- Fácil integración con TypeORM

### Base de Datos

**PostgreSQL (primaria)**
- Relacional robusto para estructura de datos compleja
- Excelente para queries analíticas (estadísticas usuario)
- JSON support para datos flexibles
- Transacciones ACID

**Esquema principal**:
```
users (id, email, password_hash, oposicion_id, exam_date, daily_hours, created_at)
study_plans (id, user_id, date, topics, duration, status)
tests (id, oposicion_id, tema_id, difficulty, question_text, options, correct_answer)
user_tests (id, user_id, test_id, answer, correct, time_spent, created_at)
topics (id, oposicion_id, name, order, content_hash)
user_progress (id, user_id, topic_id, mastery_level, last_reviewed)
streaks (id, user_id, current_streak, longest_streak, last_study_date)
achievements (id, user_id, badge_type, unlocked_at)
```

**Redis (caché + real-time)**
- Caché de planes de estudio calculados
- Session storage
- Rate limiting
- Real-time leaderboards
- Job queues (Bull)

### Almacenamiento de Archivos

**AWS S3 / Cloudflare R2**
- PDFs de temarios premium
- Imágenes de preguntas
- Recursos descargables
- CDN integrado para velocidad global

### Infraestructura

**Opción 1 (Startup lean): Railway / Render**
- Deploy automático desde Git
- PostgreSQL + Redis incluidos
- Escalado vertical fácil
- $50-200/mes inicialmente

**Opción 2 (Escalable): AWS**
- ECS Fargate (containers sin gestión servers)
- RDS PostgreSQL
- ElastiCache Redis
- CloudFront CDN
- Más complejo pero más control

**Opción 3 (Híbrido recomendado): Vercel + Supabase**
- Vercel para APIs serverless (Next.js API routes)
- Supabase para PostgreSQL + Auth + Storage
- Muy rápido de configurar
- Generoso free tier

### Autenticación

**Supabase Auth / Firebase Auth**
- Email/password + OAuth social
- JWT tokens
- Password reset flows
- Email verification
- No reinventar la rueda

### Notificaciones Push

**OneSignal / Firebase Cloud Messaging**
- Segmentación de usuarios
- Scheduling inteligente
- A/B testing de mensajes
- Analytics incluido
- Free tier generoso

### Analytics

**Mixpanel** (producto)
- Event tracking detallado
- Funnels de conversión
- Retention cohorts
- User segmentation

**Google Analytics 4** (web/marketing)
- Tráfico y adquisición
- Complementario a Mixpanel

### Pagos

**Stripe**
- Líder en suscripciones
- Soporte perfecto para freemium
- Manejo automático de renovaciones
- Prevención de fraude
- Invoicing automático
- Webhooks fiables

### Emails Transaccionales

**SendGrid / Resend**
- Onboarding sequences
- Recordatorios de estudio
- Resúmenes semanales
- Notificaciones de pago
- Templates profesionales

---

## Arquitectura del Sistema

### Diagrama de Alto Nivel

```
┌─────────────────────────────────────────────────┐
│          React Native Mobile App                │
│  (iOS + Android)                                │
│  - UI Components                                │
│  - Redux Store                                  │
│  - Local Storage (MMKV)                         │
│  - Push Notifications                           │
└─────────────┬───────────────────────────────────┘
              │ HTTPS/REST API
              ▼
┌─────────────────────────────────────────────────┐
│          API Gateway / Load Balancer            │
│  (AWS ALB / Railway)                            │
└─────────────┬───────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────┐
│          Backend API (NestJS)                   │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐           │
│  │   Auth       │  │   Users      │           │
│  │   Module     │  │   Module     │           │
│  └──────────────┘  └──────────────┘           │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐           │
│  │  Study Plans │  │    Tests     │           │
│  │   Module     │  │   Module     │           │
│  └──────────────┘  └──────────────┘           │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐           │
│  │  Progress    │  │   Payment    │           │
│  │   Module     │  │   Module     │           │
│  └──────────────┘  └──────────────┘           │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐           │
│  │  Community   │  │  Notifications│          │
│  │   Module     │  │   Module     │           │
│  └──────────────┘  └──────────────┘           │
└─────────────┬───────────────────────────────────┘
              │
              ▼
┌──────────────────────────────────────────────────┐
│             Data Layer                           │
│                                                  │
│  ┌──────────────┐  ┌──────────────┐            │
│  │  PostgreSQL  │  │    Redis     │            │
│  │   (Primary)  │  │   (Cache)    │            │
│  └──────────────┘  └──────────────┘            │
│                                                  │
│  ┌──────────────┐  ┌──────────────┐            │
│  │   S3/R2      │  │  Stripe API  │            │
│  │  (Storage)   │  │  (Payments)  │            │
│  └──────────────┘  └──────────────┘            │
└──────────────────────────────────────────────────┘

         ┌──────────────────────────┐
         │   Background Workers     │
         │   (Bull Queues)          │
         │                          │
         │  - Plan Generation       │
         │  - Email Sending         │
         │  - Analytics Processing  │
         │  - Notification Dispatch │
         └──────────────────────────┘
```

---

## Algoritmo de Planificación Adaptativa

### Inputs
1. Oposición seleccionada (determina temario total)
2. Fecha objetivo de examen
3. Horas disponibles por día/semana
4. Resultados de test inicial (nivel por tema)
5. Progreso histórico (temas completados, notas en tests)
6. Tiempo real estudiado vs planificado

### Proceso de Cálculo (simplificado)

```typescript
interface StudyPlanInput {
  userId: string;
  oposicionId: string;
  examDate: Date;
  weeklyHours: number;
  topicMastery: Map<string, number>; // 0-100 per topic
  historicalPerformance: TestResult[];
}

interface DailyPlan {
  date: Date;
  studyTopics: Array<{
    topicId: string;
    duration: number; // minutes
    activity: 'NEW_CONTENT' | 'REVIEW' | 'PRACTICE';
  }>;
  tests: Array<{
    topicId: string;
    difficulty: 'EASY' | 'MEDIUM' | 'HARD';
    count: number;
  }>;
  totalMinutes: number;
}

function generateAdaptivePlan(input: StudyPlanInput): DailyPlan {
  // 1. Calcular días disponibles hasta examen
  const daysUntilExam = getDaysBetween(new Date(), input.examDate);
  const totalHoursAvailable = (input.weeklyHours / 7) * daysUntilExam;

  // 2. Identificar temas pendientes y débiles
  const pendingTopics = getTopicsBelow(input.topicMastery, 80); // <80% mastery
  const weakTopics = getTopicsBelow(input.topicMastery, 50);    // <50% mastery

  // 3. Calcular tiempo necesario por tema
  const timePerTopic = calculateTimeNeeded(pendingTopics, input.historicalPerformance);

  // 4. Priorizar temas según:
  //    - Peso en examen (más preguntas = mayor prioridad)
  //    - Nivel actual de dominio (peor = mayor prioridad)
  //    - Dificultad histórica (más gente falla = más tiempo)
  const prioritizedTopics = prioritizeTopics(pendingTopics, {
    examWeight: 0.4,
    currentMastery: 0.4,
    communityDifficulty: 0.2
  });

  // 5. Distribuir temas en calendario con repetición espaciada
  const schedule = distributeTopicsWithSpacedRepetition(
    prioritizedTopics,
    daysUntilExam,
    input.weeklyHours
  );

  // 6. Para HOY: Mezclar contenido nuevo (50%) + repaso (30%) + test (20%)
  const todaysPlan: DailyPlan = {
    date: new Date(),
    studyTopics: [
      {
        topicId: schedule.today.newTopic,
        duration: Math.floor(input.weeklyHours / 7 * 60 * 0.5),
        activity: 'NEW_CONTENT'
      },
      {
        topicId: schedule.today.reviewTopic,
        duration: Math.floor(input.weeklyHours / 7 * 60 * 0.3),
        activity: 'REVIEW'
      }
    ],
    tests: [
      {
        topicId: schedule.today.testTopic,
        difficulty: adaptDifficulty(input.topicMastery.get(schedule.today.testTopic)),
        count: 10
      }
    ],
    totalMinutes: Math.floor(input.weeklyHours / 7 * 60)
  };

  return todaysPlan;
}

// Ajuste dinámico según rendimiento
function adjustPlanBasedOnPerformance(userId: string, testResults: TestResult[]) {
  const recentPerformance = testResults.slice(-5); // últimos 5 tests
  const avgScore = average(recentPerformance.map(t => t.score));

  if (avgScore < 50) {
    // Usuario va mal: reducir velocidad, aumentar repaso
    return {
      newContentRatio: 0.3,
      reviewRatio: 0.5,
      testRatio: 0.2
    };
  } else if (avgScore > 80) {
    // Usuario va muy bien: acelerar contenido nuevo
    return {
      newContentRatio: 0.6,
      reviewRatio: 0.2,
      testRatio: 0.2
    };
  } else {
    // Ritmo normal
    return {
      newContentRatio: 0.5,
      reviewRatio: 0.3,
      testRatio: 0.2
    };
  }
}
```

### Repetición Espaciada (Spaced Repetition)

Implementación simplificada del algoritmo SM-2 (SuperMemo):

```typescript
interface SpacedRepetitionCard {
  topicId: string;
  easinessFactor: number; // 1.3 - 2.5
  interval: number;       // días hasta próximo repaso
  repetitions: number;    // veces repasado
  nextReviewDate: Date;
}

function updateCardAfterReview(card: SpacedRepetitionCard, quality: number): SpacedRepetitionCard {
  // quality: 0-5 (0=total olvido, 5=perfecto)

  let newEF = card.easinessFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02));

  if (newEF < 1.3) newEF = 1.3;
  if (quality < 3) {
    // Falló: reiniciar intervalo
    return {
      ...card,
      easinessFactor: newEF,
      interval: 1,
      repetitions: 0,
      nextReviewDate: addDays(new Date(), 1)
    };
  } else {
    // Éxito: aumentar intervalo
    let newInterval: number;
    if (card.repetitions === 0) {
      newInterval = 1;
    } else if (card.repetitions === 1) {
      newInterval = 6;
    } else {
      newInterval = Math.round(card.interval * newEF);
    }

    return {
      ...card,
      easinessFactor: newEF,
      interval: newInterval,
      repetitions: card.repetitions + 1,
      nextReviewDate: addDays(new Date(), newInterval)
    };
  }
}
```

---

## Sistema de Tests Adaptativos

### Implementación CAT (Computerized Adaptive Testing)

```typescript
interface Question {
  id: string;
  topicId: string;
  difficulty: number; // -3 a +3 (IRT scale)
  discrimination: number; // qué tan bien discrimina nivel del usuario
  guessing: number; // probabilidad de acertar por azar
}

interface UserAbility {
  userId: string;
  topicId: string;
  theta: number; // habilidad estimada (-3 a +3)
  standardError: number;
}

// Seleccionar próxima pregunta óptima
function selectNextQuestion(
  ability: UserAbility,
  remainingQuestions: Question[],
  answeredQuestions: Question[]
): Question {
  // Seleccionar pregunta cuya dificultad esté cerca de la habilidad estimada
  // Maximiza información ganada sobre habilidad real del usuario

  const candidates = remainingQuestions.map(q => ({
    question: q,
    information: calculateFisherInformation(q, ability.theta)
  }));

  // Ordenar por información y aleatorizar entre top 3 (evitar predictibilidad)
  const topCandidates = candidates
    .sort((a, b) => b.information - a.information)
    .slice(0, 3);

  return randomChoice(topCandidates).question;
}

// Actualizar estimación de habilidad tras respuesta
function updateAbilityEstimate(
  ability: UserAbility,
  question: Question,
  correct: boolean
): UserAbility {
  // Usar Maximum Likelihood Estimation (MLE) o Expected A Posteriori (EAP)
  // Simplificado:

  const response = correct ? 1 : 0;
  const expectedResponse = itemResponseFunction(ability.theta, question);
  const error = response - expectedResponse;

  const learningRate = 0.3; // ajustado según certainty
  const newTheta = ability.theta + learningRate * error * question.discrimination;

  // Reducir error estándar (más confianza en estimación)
  const newSE = ability.standardError * 0.95;

  return {
    ...ability,
    theta: clamp(newTheta, -3, 3),
    standardError: newSE
  };
}

// Función de respuesta al ítem (IRT 3PL model)
function itemResponseFunction(theta: number, question: Question): number {
  const { difficulty, discrimination, guessing } = question;
  const exponent = -discrimination * (theta - difficulty);
  return guessing + (1 - guessing) / (1 + Math.exp(exponent));
}

// Decidir cuándo terminar test adaptativo
function shouldEndTest(ability: UserAbility, questionsAnswered: number): boolean {
  // Terminar cuando:
  // 1. Error estándar es suficientemente bajo (alta confianza)
  if (ability.standardError < 0.3) return true;

  // 2. Se alcanzó mínimo de preguntas
  if (questionsAnswered < 10) return false;

  // 3. Se alcanzó máximo de preguntas
  if (questionsAnswered >= 30) return true;

  return false;
}
```

---

## Seguridad y Privacidad

### Medidas Implementadas

1. **Autenticación**
   - Passwords hasheados con bcrypt (cost factor 12)
   - JWT tokens con expiración corta (15 min access, 7 días refresh)
   - Refresh token rotation
   - Rate limiting en endpoints de login (5 intentos/15min)

2. **Autorización**
   - RBAC (Role-Based Access Control): free, premium, admin
   - Middleware de verificación en cada endpoint
   - Ownership validation (usuario solo accede a sus datos)

3. **Datos Sensibles**
   - Encriptación en tránsito (HTTPS/TLS 1.3)
   - Encriptación en reposo (AWS RDS encryption)
   - PII minimizado (solo email necesario)
   - GDPR compliant: export de datos, derecho al olvido

4. **Pagos**
   - Nunca almacenar tarjetas (usar Stripe tokens)
   - PCI DSS compliance vía Stripe
   - Webhooks firmados para validar origen

5. **Rate Limiting**
   - IP-based: 100 req/min general
   - User-based: 1000 req/hour autenticado
   - Endpoint-specific: tests (50/hour), plan generation (10/hour)

6. **Input Validation**
   - Sanitización de inputs (evitar XSS, SQL injection)
   - Schema validation con Joi/Zod
   - Content Security Policy headers

---

## Escalabilidad

### Estrategias

1. **Caching Agresivo**
   - Planes de estudio: cache 24h (invalida con nuevo test)
   - Preguntas: cache indefinido (immutable)
   - Rankings: cache 1h
   - User profile: cache 5min

2. **Database Optimization**
   - Índices en columnas frecuentes (user_id, topic_id, created_at)
   - Particionamiento de tabla `user_tests` por fecha
   - Read replicas para queries analíticas
   - Connection pooling (PgBouncer)

3. **Arquitectura Stateless**
   - Todas las APIs sin estado (session en Redis)
   - Permite horizontal scaling fácil
   - Load balancer distribuye tráfico

4. **Background Jobs**
   - Plan generation asíncrono (no bloquea request)
   - Batch processing de emails
   - Analytics aggregation nocturno
   - Queue system (Bull) con workers escalables

5. **CDN para Assets**
   - Imágenes de preguntas servidas desde CloudFront/Cloudflare
   - Reduce latencia global
   - Descarga backend

6. **Monitoreo y Alertas**
   - APM: New Relic / Datadog
   - Error tracking: Sentry
   - Uptime monitoring: UptimeRobot
   - Alertas automáticas si latencia >500ms o error rate >1%

---

## Testing Strategy

### Pirámide de Testing

**Unit Tests (70%)**
- Algoritmo de planificación
- Cálculos de progreso
- Lógica de negocio
- Framework: Jest

**Integration Tests (20%)**
- Endpoints API completos
- Database operations
- Framework: Supertest + Jest

**E2E Tests (10%)**
- User flows críticos:
  - Onboarding completo
  - Tomar test y ver resultados
  - Upgrade a premium
  - Romper y recuperar racha
- Framework: Detox (React Native)

### CI/CD Pipeline

```yaml
# .github/workflows/main.yml
name: CI/CD Pipeline

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run lint
      - run: npm run test:unit
      - run: npm run test:integration

  deploy-staging:
    needs: test
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - run: npm run deploy:staging

  deploy-production:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - run: npm run deploy:production
```

---

## Monitoreo y Métricas

### Dashboards Clave

**Product Metrics (Mixpanel)**
- Daily/Monthly Active Users
- Retention cohorts
- Conversion funnel (signup → active → premium)
- Feature usage (tests taken, study sessions, community posts)
- Churn rate y razones

**Technical Metrics (Datadog/New Relic)**
- API latency (p50, p95, p99)
- Error rate por endpoint
- Database query performance
- Cache hit rate
- Background job queue size

**Business Metrics (Custom Dashboard)**
- MRR (Monthly Recurring Revenue)
- Churn rate
- LTV (Lifetime Value)
- CAC (Customer Acquisition Cost)
- Usuarios que aprueban oposición (objetivo principal)

---

## Compliance y Legal

1. **GDPR (Europa)**
   - Consentimiento explícito para emails marketing
   - Export de datos personales
   - Derecho al olvido (delete account)
   - Privacy policy y términos claros

2. **Propiedad Intelectual**
   - Preguntas generadas por equipo o licenciadas
   - Citar fuentes de legislación oficial
   - Users retienen IP de su contenido (marketplace)

3. **Términos de Servicio**
   - Prohibición de compartir cuenta premium
   - No garantía de aprobación (disclaimer)
   - Política de reembolsos clara
   - Uso aceptable de comunidad (anti-spam, anti-abuse)

---

## Estimación de Costos (12 meses)

### Costos Iniciales (Setup)
- Desarrollo MVP: €25,000 - €40,000 (3 meses, 1-2 devs)
- Diseño UI/UX: €3,000 - €5,000
- Contenido inicial (500 preguntas × 3 oposiciones): €2,000
- Legal (T&C, Privacy Policy): €1,000
- **Total setup**: ~€35,000

### Costos Operacionales Mensuales (Mes 1-6)
- Hosting (Railway/Render): €100/mes
- Supabase Pro: €25/mes
- OneSignal (push): €0 (free tier)
- Mixpanel: €0 (free tier)
- Stripe: 1.5% + €0.25 por transacción
- Dominios + SSL: €10/mes
- Herramientas dev (GitHub, etc): €50/mes
- **Total**: ~€185/mes

### Costos Operacionales (Mes 7-12)
- Hosting escalado: €300/mes
- Supabase Pro: €25/mes
- OneSignal Pro: €100/mes (10k usuarios activos)
- Mixpanel Growth: €200/mes
- Stripe fees: ~3% de €70k = €2,100/mes
- Contenido adicional: €500/mes (freelance content creators)
- Customer support part-time: €1,000/mes
- **Total**: ~€4,225/mes

### Año 1 Total
- Setup: €35,000
- Operacional (6 meses bajo): €1,110
- Operacional (6 meses alto): €25,350
- **Total año 1**: ~€61,500

Con ingresos proyectados de €1.18M en mes 12, breakeven se alcanza ~mes 4-5.

---

## Recomendaciones Finales

### MVP Prioritization (Must-have)
1. Onboarding + selección oposición
2. Algoritmo básico de planificación diaria
3. Banco de 500 preguntas (2 oposiciones top: Administración + Justicia)
4. Sistema de tests con feedback
5. Dashboard de progreso (% completado, racha, gráfica)
6. Auth + paywall premium
7. Stripe integration

### MVP Nice-to-have (V1.1)
- Comunidad/chat
- Notificaciones push
- Tests adaptativos (CAT)
- Simulacros completos
- Accountability partners

### Métricas de Validación Pre-Scale
Antes de invertir en marketing agresivo, validar:
- Retención D7 > 30%
- NPS > 40
- Al menos 50 usuarios activos orgánicos pagando
- Testimonios de usuarios que aprobaron (aunque tarde 1 año)
- CAC < 1/3 del LTV

### Riesgos Técnicos
- **Complejidad del algoritmo**: Empezar simple (reglas básicas), iterar con ML después
- **Contenido insuficiente**: Partnership con academia o contratar opositores aprobados
- **Performance**: Cachear agresivamente desde día 1
- **Mobile app rejections**: Seguir guidelines de App Store/Play Store estrictamente

---

## Conclusión Técnica

La arquitectura propuesta balancea:
- **Velocidad de desarrollo** (stack moderno, servicios gestionados)
- **Escalabilidad** (stateless, cacheable, horizontal scaling)
- **Costos contenidos** (free tiers, serverless donde posible)
- **Mantenibilidad** (TypeScript, modular, testeado)

El stack React Native + NestJS + PostgreSQL + Redis es battle-tested, tiene abundante talento disponible, y permite pivots rápidos según feedback de usuarios.

Prioridad 1: Hacer que el algoritmo de planificación sea *percibido* como mágico por el usuario, aunque inicialmente sea simple. La confianza del usuario en que "el sistema sabe lo que hace" es la clave del engagement.
