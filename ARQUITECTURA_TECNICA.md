# Arquitectura Técnica - FocusOpo

## Stack Tecnológico Recomendado

### Frontend (Mobile)
```
Framework: React Native + Expo
- Desarrollo multiplataforma (iOS + Android)
- Hot reload para desarrollo rápido
- Amplia comunidad y librerías

UI/UX:
- React Native Paper (Material Design)
- React Navigation (navegación)
- React Native Reanimated (animaciones)
- Victory Native (gráficos)

Estado:
- Redux Toolkit + RTK Query
- AsyncStorage para persistencia local
```

### Backend
```
Runtime: Node.js 20 + TypeScript
Framework: NestJS
- Arquitectura modular y escalable
- TypeScript nativo
- Decoradores y dependency injection
- Fácil testing

API: REST + GraphQL (híbrido)
- REST para operaciones CRUD simples
- GraphQL para queries complejas de dashboard
```

### Base de Datos
```
Principal: PostgreSQL 15
- Datos estructurados (usuarios, planes, sesiones)
- JSONB para flexibilidad en temarios
- Excelente rendimiento

Cache: Redis
- Sesiones de usuario
- Rankings en tiempo real
- Rate limiting

Búsqueda: Elasticsearch (opcional v2.0)
- Búsqueda de contenido en flashcards
- Búsqueda en comunidad
```

### IA y Machine Learning
```
LLM: OpenAI GPT-4 / Anthropic Claude
- Coach virtual
- Generación de preguntas
- Análisis de respuestas

Algoritmos propios:
- Spaced Repetition: SM-2 algorithm (Anki)
- Predicción de nota: Regresión lineal
- Planificación adaptativa: Algoritmo custom
```

### Infraestructura
```
Hosting: AWS / Google Cloud
- EC2/Compute Engine para backend
- RDS/Cloud SQL para PostgreSQL
- S3/Cloud Storage para archivos
- CloudFront/CDN para assets

CI/CD: GitHub Actions
- Tests automáticos
- Deploy automático a staging/production

Monitoring:
- Sentry (error tracking)
- Mixpanel (analytics)
- LogRocket (session replay)
```

### Servicios Externos
```
Autenticación: Firebase Auth
- Social login (Google, Apple)
- Email/password
- Gestión de sesiones

Notificaciones: Firebase Cloud Messaging
- Push notifications
- In-app messaging

Pagos: Stripe
- Suscripciones recurrentes
- Gestión de planes
- Webhooks para eventos

Email: SendGrid
- Emails transaccionales
- Newsletters
- Recuperación de contraseña
```

---

## Arquitectura de Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                     MOBILE APP (React Native)                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Auth    │  │  Study   │  │  Tests   │  │Community │   │
│  │  Module  │  │  Module  │  │  Module  │  │  Module  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│         │              │              │              │       │
│         └──────────────┴──────────────┴──────────────┘       │
│                          │                                    │
│                    Redux Store                                │
│                          │                                    │
└──────────────────────────┼────────────────────────────────────┘
                           │
                    API Gateway (REST/GraphQL)
                           │
┌──────────────────────────┼────────────────────────────────────┐
│                    BACKEND (NestJS)                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │  Auth    │  │  Study   │  │  AI      │  │  Payment │     │
│  │  Service │  │  Service │  │  Service │  │  Service │     │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
│       │              │              │              │          │
│       └──────────────┴──────────────┴──────────────┘          │
│                          │                                     │
└──────────────────────────┼─────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   ┌────▼────┐      ┌─────▼─────┐     ┌─────▼─────┐
   │PostgreSQL│      │   Redis   │     │  OpenAI   │
   │    DB    │      │   Cache   │     │    API    │
   └──────────┘      └───────────┘     └───────────┘
```

---

## Modelo de Datos (Simplificado)

### Entidades Principales

```typescript
// Usuario
interface User {
  id: string;
  email: string;
  name: string;
  avatar?: string;
  subscription: 'free' | 'premium' | 'pro';
  subscriptionExpiry?: Date;
  createdAt: Date;
  settings: UserSettings;
}

// Oposición
interface Opposition {
  id: string;
  name: string; // "Auxiliar Administrativo del Estado"
  category: string; // "Administración General"
  topics: Topic[];
  examDate?: Date;
  difficulty: 1 | 2 | 3 | 4 | 5;
}

// Tema del temario
interface Topic {
  id: string;
  oppositionId: string;
  number: number;
  title: string;
  estimatedHours: number;
  weight: number; // Importancia en el examen (1-10)
  subtopics?: string[];
}

// Plan de estudio
interface StudyPlan {
  id: string;
  userId: string;
  oppositionId: string;
  examDate: Date;
  startDate: Date;
  dailyHoursGoal: number;
  schedule: StudySchedule[];
  status: 'active' | 'completed' | 'abandoned';
}

// Programación diaria
interface StudySchedule {
  id: string;
  planId: string;
  date: Date;
  topicId: string;
  plannedHours: number;
  completed: boolean;
  actualHours?: number;
}

// Sesión de estudio
interface StudySession {
  id: string;
  userId: string;
  topicId: string;
  startTime: Date;
  endTime?: Date;
  duration: number; // minutos
  focusScore: number; // 0-100 (basado en pausas)
  notes?: string;
}

// Flashcard
interface Flashcard {
  id: string;
  userId: string;
  topicId: string;
  question: string;
  answer: string;
  difficulty: 'easy' | 'medium' | 'hard';
  nextReview: Date;
  interval: number; // días hasta próxima revisión
  easeFactor: number; // Factor SM-2
  reviews: number;
  createdAt: Date;
}

// Examen simulado
interface MockExam {
  id: string;
  oppositionId: string;
  title: string;
  questions: Question[];
  duration: number; // minutos
  passingScore: number;
}

// Pregunta
interface Question {
  id: string;
  topicId: string;
  text: string;
  options: string[];
  correctAnswer: number; // índice de la respuesta correcta
  explanation: string;
  difficulty: 1 | 2 | 3 | 4 | 5;
}

// Intento de examen
interface ExamAttempt {
  id: string;
  userId: string;
  mockExamId: string;
  startTime: Date;
  endTime?: Date;
  answers: UserAnswer[];
  score?: number;
  passed?: boolean;
}

// Respuesta del usuario
interface UserAnswer {
  questionId: string;
  selectedAnswer: number;
  isCorrect: boolean;
  timeSpent: number; // segundos
}

// Estadísticas del usuario
interface UserStats {
  userId: string;
  totalHours: number;
  currentStreak: number;
  longestStreak: number;
  topicsCompleted: number;
  topicsTotal: number;
  averageFocusScore: number;
  examAverageScore: number;
  lastStudyDate: Date;
  predictedScore?: number;
}
```

---

## APIs Principales

### Authentication
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh
GET    /api/auth/me
```

### Study Plan
```
POST   /api/study-plans              # Crear plan
GET    /api/study-plans/:id          # Obtener plan
PUT    /api/study-plans/:id          # Actualizar plan
GET    /api/study-plans/:id/today    # Tareas de hoy
POST   /api/study-plans/:id/adapt    # Adaptar plan
```

### Study Sessions
```
POST   /api/sessions/start           # Iniciar sesión
PUT    /api/sessions/:id/end         # Finalizar sesión
GET    /api/sessions/history         # Historial
GET    /api/sessions/stats           # Estadísticas
```

### Flashcards
```
POST   /api/flashcards               # Crear flashcard
GET    /api/flashcards/due           # Flashcards para repasar hoy
PUT    /api/flashcards/:id/review    # Registrar repaso
DELETE /api/flashcards/:id           # Eliminar
```

### Mock Exams
```
GET    /api/exams                    # Listar exámenes
POST   /api/exams/:id/start          # Iniciar examen
PUT    /api/exams/:id/submit         # Enviar respuestas
GET    /api/exams/:id/results        # Ver resultados
```

### AI Coach
```
POST   /api/ai/chat                  # Chat con coach
POST   /api/ai/generate-questions    # Generar preguntas
POST   /api/ai/explain               # Explicar concepto
```

### Community
```
GET    /api/community/posts          # Listar posts
POST   /api/community/posts          # Crear post
GET    /api/community/leaderboard    # Ranking
```

### Payments
```
POST   /api/payments/checkout        # Crear sesión de pago
POST   /api/payments/webhook         # Webhook de Stripe
GET    /api/payments/subscription    # Estado de suscripción
POST   /api/payments/cancel          # Cancelar suscripción
```

---

## Algoritmos Clave

### 1. Planificador Adaptativo

```typescript
function generateStudyPlan(
  topics: Topic[],
  examDate: Date,
  dailyHours: number,
  startDate: Date = new Date()
): StudySchedule[] {
  const daysAvailable = Math.floor(
    (examDate.getTime() - startDate.getTime()) / (1000 * 60 * 60 * 24)
  );
  
  const totalHoursAvailable = daysAvailable * dailyHours;
  const totalHoursNeeded = topics.reduce((sum, t) => sum + t.estimatedHours, 0);
  
  // Ajustar si no hay suficiente tiempo
  const adjustmentFactor = totalHoursAvailable / totalHoursNeeded;
  
  // Ordenar temas por peso (importancia)
  const sortedTopics = [...topics].sort((a, b) => b.weight - a.weight);
  
  const schedule: StudySchedule[] = [];
  let currentDate = new Date(startDate);
  let remainingDailyHours = dailyHours;
  
  for (const topic of sortedTopics) {
    let hoursForTopic = topic.estimatedHours * adjustmentFactor;
    
    while (hoursForTopic > 0) {
      const hoursToday = Math.min(hoursForTopic, remainingDailyHours);
      
      schedule.push({
        id: generateId(),
        planId: '', // Se asigna después
        date: new Date(currentDate),
        topicId: topic.id,
        plannedHours: hoursToday,
        completed: false
      });
      
      hoursForTopic -= hoursToday;
      remainingDailyHours -= hoursToday;
      
      if (remainingDailyHours <= 0) {
        currentDate.setDate(currentDate.getDate() + 1);
        remainingDailyHours = dailyHours;
      }
    }
  }
  
  // Añadir sesiones de repaso (20% del tiempo)
  addReviewSessions(schedule, 0.2);
  
  return schedule;
}

function adaptPlan(
  currentPlan: StudyPlan,
  actualProgress: StudySession[]
): StudySchedule[] {
  // Calcular desviación del plan
  const deviation = calculateDeviation(currentPlan, actualProgress);
  
  if (Math.abs(deviation) < 0.1) {
    return currentPlan.schedule; // No necesita ajuste
  }
  
  // Regenerar plan con temas pendientes
  const remainingTopics = getRemainingTopics(currentPlan, actualProgress);
  
  return generateStudyPlan(
    remainingTopics,
    currentPlan.examDate,
    currentPlan.dailyHoursGoal,
    new Date()
  );
}
```

### 2. Spaced Repetition (SM-2)

```typescript
function calculateNextReview(
  flashcard: Flashcard,
  quality: number // 0-5 (0=total olvido, 5=perfecto)
): { nextReview: Date; interval: number; easeFactor: number } {
  let { interval, easeFactor } = flashcard;
  
  // Actualizar ease factor
  easeFactor = Math.max(
    1.3,
    easeFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
  );
  
  // Calcular nuevo intervalo
  if (quality < 3) {
    interval = 1; // Repetir mañana
  } else {
    if (flashcard.reviews === 0) {
      interval = 1;
    } else if (flashcard.reviews === 1) {
      interval = 6;
    } else {
      interval = Math.round(interval * easeFactor);
    }
  }
  
  const nextReview = new Date();
  nextReview.setDate(nextReview.getDate() + interval);
  
  return { nextReview, interval, easeFactor };
}
```

### 3. Predicción de Nota

```typescript
function predictExamScore(userId: string): number {
  const stats = getUserStats(userId);
  const recentExams = getRecentExamAttempts(userId, 5);
  
  if (recentExams.length === 0) {
    return 0; // No hay datos suficientes
  }
  
  // Factores que influyen en la nota
  const factors = {
    examAverage: recentExams.reduce((sum, e) => sum + e.score, 0) / recentExams.length,
    studyHours: Math.min(stats.totalHours / 500, 1), // Normalizado a 500h
    consistency: stats.currentStreak / 30, // Normalizado a 30 días
    focusQuality: stats.averageFocusScore / 100,
    topicCompletion: stats.topicsCompleted / stats.topicsTotal
  };
  
  // Pesos de cada factor
  const weights = {
    examAverage: 0.4,
    studyHours: 0.2,
    consistency: 0.15,
    focusQuality: 0.1,
    topicCompletion: 0.15
  };
  
  const predictedScore = 
    factors.examAverage * weights.examAverage +
    factors.studyHours * 100 * weights.studyHours +
    factors.consistency * 100 * weights.consistency +
    factors.focusQuality * 100 * weights.focusQuality +
    factors.topicCompletion * 100 * weights.topicCompletion;
  
  return Math.round(Math.min(predictedScore, 100));
}
```

---

## Seguridad

### Autenticación y Autorización
```
- JWT tokens con refresh tokens
- Expiración: Access token 15min, Refresh token 7 días
- Rate limiting: 100 req/min por IP
- CORS configurado para dominios específicos
```

### Protección de Datos
```
- Encriptación en tránsito (HTTPS/TLS 1.3)
- Encriptación en reposo (AWS KMS)
- Passwords hasheados con bcrypt (cost 12)
- Datos sensibles en variables de entorno
- GDPR compliance (derecho al olvido)
```

### Validación
```
- Input validation con class-validator
- SQL injection prevention (ORM con prepared statements)
- XSS prevention (sanitización de inputs)
- CSRF tokens en formularios
```

---

## Performance

### Optimizaciones Frontend
```
- Code splitting por rutas
- Lazy loading de componentes
- Memoización con React.memo
- Virtual scrolling para listas largas
- Imágenes optimizadas (WebP)
- Caché de assets con Service Workers
```

### Optimizaciones Backend
```
- Query optimization (índices en DB)
- Caching con Redis (TTL 5-60min)
- Pagination en listados
- Compression (gzip/brotli)
- CDN para assets estáticos
- Database connection pooling
```

### Métricas Objetivo
```
- Time to Interactive (TTI): < 3s
- First Contentful Paint (FCP): < 1.5s
- API response time (p95): < 200ms
- Database query time (p95): < 50ms
- Uptime: 99.9%
```

---

## Testing

### Estrategia de Testing
```
Unit Tests: 80% coverage
- Jest para backend
- Jest + React Native Testing Library para frontend

Integration Tests:
- Supertest para APIs
- Testcontainers para DB

E2E Tests:
- Detox para mobile
- Escenarios críticos (registro, pago, estudio)

Performance Tests:
- k6 para load testing
- Objetivo: 1000 usuarios concurrentes
```

---

## Deployment

### Ambientes
```
Development: Local
Staging: AWS/GCP (auto-deploy desde main)
Production: AWS/GCP (deploy manual con aprobación)
```

### CI/CD Pipeline
```
1. Push a GitHub
2. Run linter + tests
3. Build app
4. Deploy to staging (si es main branch)
5. Run E2E tests en staging
6. Manual approval para production
7. Deploy to production
8. Smoke tests
9. Notificación a Slack
```

### Rollback Strategy
```
- Mantener 3 últimas versiones
- Rollback automático si health check falla
- Feature flags para desactivar funcionalidades
```

---

## Costes Estimados (Mensual)

```
Infraestructura:
- AWS EC2 (t3.medium): $30
- RDS PostgreSQL (db.t3.small): $25
- Redis (cache.t3.micro): $15
- S3 + CloudFront: $20
- Total: ~$90/mes (escala con usuarios)

Servicios:
- OpenAI API: $200-500 (según uso)
- Firebase: $25
- Stripe: 2.9% + $0.30 por transacción
- SendGrid: $15
- Sentry: $26
- Total: ~$266-566/mes

Desarrollo:
- 1 Full-stack developer: $4,000
- 1 Designer (part-time): $1,500
- Total: $5,500/mes

TOTAL MENSUAL: ~$5,856-6,156
```

---

## Próximos Pasos Técnicos

1. **Semana 1-2**: Setup de proyecto
   - Inicializar repos (frontend + backend)
   - Configurar CI/CD
   - Setup de ambientes

2. **Semana 3-6**: MVP Core
   - Autenticación
   - Planificador básico
   - Tracker de sesiones
   - Dashboard

3. **Semana 7-10**: Features Avanzadas
   - Flashcards + spaced repetition
   - Simulador de exámenes
   - Integración con IA

4. **Semana 11-12**: Testing y Launch
   - Beta testing
   - Fixes y optimizaciones
   - Launch público
