# FitConnectAll Technical Architecture

## 🏗️ System Overview

### Architecture Pattern: Modular services in a Monorepo
```
FitConnectAll/
├── packages/
│   ├── api/                 # Backend API (NestJS + Fastify)
│   ├── mobile/              # React Native App (Expo)
│   ├── web/                 # React Web App (Vite)
│   └── shared/              # Shared utilities and types
├── docs/                    # Documentation
└── scripts/                 # Build and deployment scripts
```

---

## 🗄️ Database Schema

### Core Entities

#### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  username VARCHAR(50) UNIQUE NOT NULL,
  full_name VARCHAR(100) NOT NULL,
  avatar_url TEXT,
  bio TEXT,
  fitness_level ENUM('beginner', 'intermediate', 'advanced', 'expert'),
  date_of_birth DATE,
  gender VARCHAR(20),
  height_cm INTEGER,
  weight_kg DECIMAL(5,2),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  is_verified BOOLEAN DEFAULT FALSE,
  is_premium BOOLEAN DEFAULT FALSE,
  last_active TIMESTAMP
);
```

#### User_Sports Table (Many-to-Many)
```sql
CREATE TABLE user_sports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  sport_id UUID REFERENCES sports(id) ON DELETE CASCADE,
  skill_level ENUM('beginner', 'intermediate', 'advanced', 'expert'),
  years_experience INTEGER,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, sport_id)
);
```

#### Sports Table
```sql
CREATE TABLE sports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) UNIQUE NOT NULL,
  description TEXT,
  icon_emoji VARCHAR(10),
  color_gradient VARCHAR(100),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### Communities Table
```sql
CREATE TABLE communities (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  description TEXT,
  sport_id UUID REFERENCES sports(id),
  owner_id UUID REFERENCES users(id),
  avatar_url TEXT,
  banner_url TEXT,
  member_count INTEGER DEFAULT 0,
  post_count INTEGER DEFAULT 0,
  is_public BOOLEAN DEFAULT TRUE,
  is_verified BOOLEAN DEFAULT FALSE,
  rules TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Community_Members Table
```sql
CREATE TABLE community_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  community_id UUID REFERENCES communities(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role ENUM('member', 'moderator', 'admin') DEFAULT 'member',
  joined_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(community_id, user_id)
);
```

#### Posts Table
```sql
CREATE TABLE posts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  author_id UUID REFERENCES users(id) ON DELETE CASCADE,
  community_id UUID REFERENCES communities(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  media_urls TEXT[], -- Array of media URLs
  post_type ENUM('text', 'workout', 'achievement', 'challenge', 'question'),
  workout_data JSONB, -- For workout posts
  achievement_data JSONB, -- For achievement posts
  challenge_data JSONB, -- For challenge posts
  like_count INTEGER DEFAULT 0,
  comment_count INTEGER DEFAULT 0,
  share_count INTEGER DEFAULT 0,
  is_edited BOOLEAN DEFAULT FALSE,
  is_deleted BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Workouts Table
```sql
CREATE TABLE workouts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  description TEXT,
  sport_id UUID REFERENCES sports(id),
  difficulty_level ENUM('beginner', 'intermediate', 'advanced', 'expert'),
  estimated_duration INTEGER, -- in minutes
  is_ai_generated BOOLEAN DEFAULT FALSE,
  ai_prompt TEXT, -- Original prompt used for generation
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Workout_Exercises Table
```sql
CREATE TABLE workout_exercises (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workout_id UUID REFERENCES workouts(id) ON DELETE CASCADE,
  exercise_name VARCHAR(100) NOT NULL,
  sets INTEGER,
  reps INTEGER,
  weight_kg DECIMAL(6,2),
  duration_seconds INTEGER,
  rest_seconds INTEGER,
  notes TEXT,
  order_index INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### Workout_Logs Table
```sql
CREATE TABLE workout_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  workout_id UUID REFERENCES workouts(id),
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  duration_minutes INTEGER,
  notes TEXT,
  rating INTEGER CHECK (rating >= 1 AND rating <= 5),
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### Achievements Table
```sql
CREATE TABLE achievements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  description TEXT,
  icon_url TEXT,
  category ENUM('workout', 'community', 'streak', 'milestone'),
  criteria JSONB, -- Achievement criteria
  points_awarded INTEGER DEFAULT 0,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### User_Achievements Table
```sql
CREATE TABLE user_achievements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  achievement_id UUID REFERENCES achievements(id) ON DELETE CASCADE,
  earned_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, achievement_id)
);
```

---

## 🔌 API Architecture

### API Styles

- Primary: REST (documented via OpenAPI/Swagger)
- Optional: GraphQL (code-first via NestJS GraphQL) for complex aggregations and client flexibility

### RESTful Endpoints Structure

#### Authentication
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
GET    /api/auth/me
PUT    /api/auth/profile
```

#### Users
```
GET    /api/users/:id
PUT    /api/users/:id
GET    /api/users/:id/posts
GET    /api/users/:id/workouts
GET    /api/users/:id/achievements
POST   /api/users/:id/follow
DELETE /api/users/:id/follow
```

#### Communities
```
GET    /api/communities
POST   /api/communities
GET    /api/communities/:id
PUT    /api/communities/:id
DELETE /api/communities/:id
GET    /api/communities/:id/posts
GET    /api/communities/:id/members
POST   /api/communities/:id/join
DELETE /api/communities/:id/leave
```

#### Posts
```
GET    /api/posts
POST   /api/posts
GET    /api/posts/:id
PUT    /api/posts/:id
DELETE /api/posts/:id
POST   /api/posts/:id/like
DELETE /api/posts/:id/like
POST   /api/posts/:id/comment
GET    /api/posts/:id/comments
```

#### Workouts
```
GET    /api/workouts
POST   /api/workouts
GET    /api/workouts/:id
PUT    /api/workouts/:id
DELETE /api/workouts/:id
POST   /api/workouts/generate-ai
GET    /api/workouts/templates
```

#### AI Workout Generation
```
POST   /api/ai/generate-workout
POST   /api/ai/optimize-workout
GET    /api/ai/sport-templates/:sportId
```

#### Real-time Features (WebSocket)
```
/ws/notifications
/ws/community-chat
/ws/live-workouts
```

### GraphQL (Optional)
```
type Query {
  me: User
  user(id: ID!): User
  communities(filter: CommunityFilter): [Community!]!
  feed(communityId: ID, cursor: String): FeedPage!
}

type Mutation {
  createPost(input: CreatePostInput!): Post!
  likePost(id: ID!): Post!
  generateWorkout(input: GenerateWorkoutInput!): Workout!
}
```

---

## 📱 Mobile App Architecture

### Navigation Structure
```
App/
├── Auth/
│   ├── Login
│   ├── Register
│   └── Onboarding
├── Main/
│   ├── Feed/
│   ├── Communities/
│   ├── Workouts/
│   ├── Profile/
│   └── Notifications/
└── Modals/
    ├── CreatePost
    ├── WorkoutDetails
    └── CommunitySettings
```

### State Management (Zustand)
```typescript
// Stores
interface AppState {
  // Auth
  user: User | null;
  isAuthenticated: boolean;
  
  // UI
  isLoading: boolean;
  theme: 'light' | 'dark';
  
  // Data
  communities: Community[];
  posts: Post[];
  workouts: Workout[];
  
  // Actions
  login: (credentials: LoginCredentials) => Promise<void>;
  logout: () => void;
  fetchCommunities: () => Promise<void>;
  createPost: (post: CreatePost) => Promise<void>;
}
```

---

## 🌐 Web App Architecture

### Component Structure
```
src/
├── components/
│   ├── ui/              # shadcn/ui components
│   ├── layout/          # Layout components
│   ├── features/        # Feature-specific components
│   └── shared/          # Shared components
├── hooks/               # Custom React hooks
├── lib/                 # Utilities and configurations
├── pages/               # Page components
├── stores/              # State management
└── types/               # TypeScript type definitions
```

---

## 🔧 Development Environment

### Required Tools
- **Node.js** 20+
- **PostgreSQL** 14+
- **Redis** (for caching and sessions)
- **Docker** (for containerization)
- **Expo CLI** (for mobile development)

### Environment Variables
```bash
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/fitconnectall"

# Authentication
SUPABASE_URL="https://your-project.supabase.co"
SUPABASE_ANON_KEY="your-anon-key"
SUPABASE_SERVICE_ROLE_KEY="your-service-role-key"

# AI Services
OPENAI_API_KEY="your-openai-key"

# File Storage
AWS_S3_BUCKET="fitconnectall-media"
AWS_ACCESS_KEY_ID="your-access-key"
AWS_SECRET_ACCESS_KEY="your-secret-key"

# Real-time
SOCKET_IO_SECRET="your-socket-secret"

# Analytics
POSTHOG_API_KEY="your-posthog-key"
SENTRY_DSN="your-sentry-dsn"
```

---

## 🚀 Deployment Architecture

### Production Stack (Railway)
```
┌────────────────────────────┐
│  Railway Project           │
├────────────────────────────┤
│  Service: API (NestJS)     │  ← WebSockets enabled
│  Service: Web (Vite static)│
│  Plugin: PostgreSQL        │
│  Plugin: Redis             │
└────────────────────────────┘
          │
          ▼
Custom Domain(s) + SSL
```

### CI/CD Pipeline
```yaml
# GitHub Actions Workflow
name: Deploy FitConnectAll

on:
  push:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v4
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npm test

  deploy-api:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Railway
        run: # Railway deployment steps

  deploy-web:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Vercel
        run: # Vercel deployment steps

  mobile-eas-build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Expo EAS Build
        run: # EAS build steps
```

---

## 🔒 Security Considerations

### Authentication & Authorization
- JWT tokens with refresh mechanism
- Role-based access control (RBAC)
- API rate limiting
- Input validation and sanitization

### Data Protection
- GDPR compliance
- Data encryption at rest and in transit
- Regular security audits
- Privacy policy implementation

### API Security
- CORS configuration
- Helmet.js for security headers
- SQL injection prevention
- XSS protection
 - HSTS, rate limiting, bot protection

---

## 📊 Monitoring & Analytics

### Application Monitoring
- **Error Tracking:** Sentry
- **Performance:** New Relic or DataDog; OpenTelemetry traces
- **Logs:** Pino/Winston + ELK or OpenSearch
- **Health Checks:** Custom endpoints + readiness/liveness probes

### Business Analytics
- **User Behavior:** PostHog
- **Revenue:** Stripe Analytics
- **App Store:** App Store Connect Analytics
- **Custom Metrics:** Custom dashboard

---

## 🔄 Data Flow

### User Journey Example
1. **Registration:** User signs up → Profile creation → Sport selection
2. **Onboarding:** AI generates initial workout → User joins communities
3. **Daily Usage:** Feed browsing → Workout logging → Community engagement
4. **Progress Tracking:** Achievement unlocks → Progress analytics → Plan adjustments

### Real-time Features
- Live notifications for likes, comments, achievements
- Community chat rooms
- Live workout sessions
- Real-time leaderboards
 - Presence indicators and typing indicators

---

## Links
- Business Plan: ./BUSINESS_PLAN.md
- Development Workflow: ./DEVELOPMENT_WORKFLOW.md

---

*Last Updated: [Current Date]*  
*Architecture Version: 1.0*