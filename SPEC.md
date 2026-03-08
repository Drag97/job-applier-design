# Auto-Job Applier Tool - Design Specification

**Project:** Auto-Job Applier  
**User:** Anas  
**Target Roles:** MLOps Engineer, AI Platform Engineer, SRE, DevOps, Solutions Engineer  
**Location:** Minneapolis (Remote OK)  
**Created:** 2026-03-08

---

## Table of Contents

1. Executive Summary
2. Architecture
3. Database Schema
4. API Endpoints
5. UI Wireframes
6. Workflows
7. Milestones
8. Technical Considerations

---

## 1. Executive Summary

The Auto-Job Applier Tool is an automated system designed to help Anas efficiently find, tailor applications for, and apply to AI/ML engineering positions (MLOps, AI Platform, SRE, DevOps, Solutions Engineer). The tool automates job discovery from multiple platforms, tailors resumes using AI, handles application submission, and provides analytics on the job search progress.

### Key Objectives

- **Reduce manual effort** in job searching and application submission
- **Increase application quality** through AI-driven resume tailoring
- **Track performance** with comprehensive analytics
- **Enable proactive follow-ups** with automated reminders

---

## 2. Architecture

### High-Level Architecture

```
+---------------------------------------------------------------+
|                           FRONTEND (Next.js)                  |
|  +----------+  +----------+  +----------+  +----------+      |
|  |Dashboard |  |  Jobs    |  |Applications| |Analytics |      |
|  +----------+  +----------+  +----------+  +----------+      |
+---------------------------------------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|                        API LAYER (Next.js API)                |
|  +----------+  +----------+  +----------+  +----------+      |
|  |  /auth   |  |  /jobs   |  |/applications| |/analytics|    |
|  +----------+  +----------+  +----------+  +----------+      |
+---------------------------------------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|                         SERVICES LAYER                        |
|  +--------------+  +--------------+  +--------------+       |
|  |Job Scraper   |  |AI Resume     |  |Browser       |       |
|  |Service       |  |Tailoring     |  |Automation    |       |
|  +--------------+  +--------------+  +--------------+       |
+---------------------------------------------------------------+
                                |
                                v
+---------------------------------------------------------------+
|                      DATA LAYER (Supabase)                   |
|  +----------+  +----------+  +----------+  +----------+      |
|  |PostgreSQL|  |  Auth    |  | Storage  |  | Realtime |      |
|  +----------+  +----------+  +----------+  +----------+      |
+---------------------------------------------------------------+
```

### Component Details

#### Frontend (Next.js + React)
- **Framework:** Next.js 14+ with App Router
- **UI Library:** Tailwind CSS + shadcn/ui
- **State Management:** React Query + Zustand
- **Authentication:** Supabase Auth (OAuth + Email)

#### Backend (Next.js API Routes)
- **API Framework:** Next.js Route Handlers
- **Validation:** Zod
- **Job Processing:** Bull Queue (Redis) for background jobs

#### Database (Supabase)
- **Database:** PostgreSQL 15
- **Auth:** Supabase Auth (GitHub, Google, Email)
- **Storage:** Supabase Storage (resumes, cover letters)
- **Realtime:** Supabase Realtime (live updates)

#### External Services
- **Browser Automation:** Puppeteer/Playwright
- **AI Resume Tailoring:** OpenAI GPT-4 API
- **Email:** Resend (for follow-ups)
- **Job APIs:** LinkedIn, Wellfound, Otta APIs

### Environment Variables

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxx
SUPABASE_SERVICE_ROLE_KEY=xxx

# AI
OPENAI_API_KEY=sk-xxx

# Email
RESEND_API_KEY=re_xxx

# Job Sites (for scraping)
LINKEDIN_COOKIE=xxx
WELLFOUND_API_KEY=xxx
OTTA_API_KEY=xxx

# Browser
BROWSER_AUTH_TOKEN=xxx
```

---

## 3. Database Schema

### Entity Relationship Diagram

```
+-----------+       +-----------+       +-----------+
|    users  |       |    jobs   |       |applications|
+-----------+       +-----------+       +-----------+
| id (PK)   |<------| user_id   |<------| job_id    |
| email     |       | source    |       | user_id   |
| name      |       | source_id |       | status    |
| avatar_url|       | title     |       | applied_at|
| created_at|       | company   |       | resume_id |
+-----------+       | location  |       | cover_    |
                     | remote    |       | letter_id |
                     | salary    |       | notes     |
                     | description|      +-----------+
                     | requirements|
                     | url        |
                     | posted_at  |
                     | status     |
                     +-----------+
```

### Detailed Schema

#### users
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  name TEXT,
  avatar_url TEXT,
  target_roles TEXT[] DEFAULT ARRAY['MLOps Engineer', 'AI Platform Engineer', 'SRE', 'DevOps', 'Solutions Engineer'],
  target_location TEXT DEFAULT 'Minneapolis',
  remote_only BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### jobs
```sql
CREATE TABLE jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  source TEXT NOT NULL,
  source_id TEXT NOT NULL,
  title TEXT NOT NULL,
  company TEXT NOT NULL,
  location TEXT,
  remote BOOLEAN DEFAULT false,
  salary_min INTEGER,
  salary_max INTEGER,
  salary_currency TEXT DEFAULT 'USD',
  description TEXT,
  requirements TEXT[],
  nice_to_have TEXT[],
  url TEXT NOT NULL,
  posted_at TIMESTAMPTZ,
  discovered_at TIMESTAMPTZ DEFAULT NOW(),
  status TEXT DEFAULT 'new',
  match_score INTEGER,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, source, source_id)
);
```

#### applications
```sql
CREATE TABLE applications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  job_id UUID REFERENCES jobs(id) ON DELETE SET NULL,
  status TEXT DEFAULT 'pending',
  applied_at TIMESTAMPTZ,
  response_received_at TIMESTAMPTZ,
  interview_scheduled_at TIMESTAMPTZ,
  tailored_resume_id UUID,
  cover_letter_id UUID,
  notes TEXT,
  automation_used BOOLEAN DEFAULT false,
  application_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### resumes
```sql
CREATE TABLE resumes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  job_id UUID REFERENCES jobs(id) ON DELETE SET NULL,
  name TEXT NOT NULL,
  file_url TEXT,
  content TEXT,
  ats_score INTEGER,
  ats_feedback JSONB,
  keywords_matched TEXT[],
  keywords_missing TEXT[],
  is_default BOOLEAN DEFAULT false,
  version INTEGER DEFAULT 1,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### cover_letters
```sql
CREATE TABLE cover_letters (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  job_id UUID REFERENCES jobs(id) ON DELETE SET NULL,
  application_id UUID REFERENCES applications(id) ON DELETE SET NULL,
  content TEXT NOT NULL,
  file_url TEXT,
  is_template BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### follow_ups
```sql
CREATE TABLE follow_ups (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  application_id UUID REFERENCES applications(id) ON DELETE CASCADE,
  scheduled_for TIMESTAMPTZ NOT NULL,
  sent_at TIMESTAMPTZ,
  status TEXT DEFAULT 'pending',
  subject TEXT,
  content TEXT,
  method TEXT DEFAULT 'email',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### job_sources
```sql
CREATE TABLE job_sources (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT UNIQUE NOT NULL,
  display_name TEXT NOT NULL,
  base_url TEXT NOT NULL,
  api_key_encrypted TEXT,
  is_active BOOLEAN DEFAULT true,
  rate_limit_per_hour INTEGER DEFAULT 10,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### analytics_events
```sql
CREATE TABLE analytics_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  event_type TEXT NOT NULL,
  event_data JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Indexes

```sql
CREATE INDEX idx_jobs_user_status ON jobs(user_id, status);
CREATE INDEX idx_jobs_discovered ON jobs(discovered_at DESC);
CREATE INDEX idx_jobs_source ON jobs(source);
CREATE INDEX idx_applications_user_status ON applications(user_id, status);
CREATE INDEX idx_applications_job ON applications(job_id);
CREATE INDEX idx_analytics_user_type ON analytics_events(user_id, event_type);
CREATE INDEX idx_analytics_created ON analytics_events(created_at);
```

---

## 4. API Endpoints

### Authentication (/api/auth/*)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/signup | Register new user |
| POST | /api/auth/signin | Sign in with email/password |
| POST | /api/auth/signin/github | Sign in with GitHub OAuth |
| POST | /api/auth/signout | Sign out |
| GET | /api/auth/me | Get current user |
| PUT | /api/auth/profile | Update user profile |

### Jobs (/api/jobs/*)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/jobs | List jobs with filters |
| GET | /api/jobs/[id] | Get job details |
| POST | /api/jobs/discover | Trigger job discovery |
| POST | /api/jobs/[id]/save | Save job to list |
| POST | /api/jobs/[id]/analyze | Analyze job requirements |
| GET | /api/jobs/stats | Get job discovery stats |

### Applications (/api/applications/*)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/applications | List applications |
| GET | /api/applications/[id] | Get application details |
| POST | /api/applications | Create new application |
| POST | /api/applications/[id]/submit | Submit application |
| PUT | /api/applications/[id] | Update application |
| PUT | /api/applications/[id]/status | Update application status |
| DELETE | /api/applications/[id] | Delete application |

### Resumes (/api/resumes/*)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/resumes | List user's resumes |
| GET | /api/resumes/[id] | Get resume details |
| POST | /api/resumes | Upload new resume |
| POST | /api/resumes/[id]/tailor | Tailor resume for job |
| POST | /api/resumes/[id]/analyze-ats | Analyze ATS compatibility |
| PUT | /api/resumes/[id] | Update resume |
| DELETE | /api/resumes/[id] | Delete resume |

### Cover Letters (/api/cover-letters/*)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/cover-letters | List cover letters |
| GET | /api/cover-letters/[id] | Get cover letter |
| POST | /api/cover-letters | Generate cover letter |
| POST | /api/cover-letters/[id]/generate | Generate for specific job |
| PUT | /api/cover-letters/[id] | Update cover letter |
| DELETE | /api/cover-letters/[id] | Delete cover letter |

### Follow-ups (/api/follow-ups/*)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/follow-ups | List follow-ups |
| POST | /api/follow-ups | Schedule follow-up |
| POST | /api/follow-ups/[id]/send | Send follow-up |
| PUT | /api/follow-ups/[id] | Update follow-up |
| DELETE | /api/follow-ups/[id] | Cancel follow-up |

### Analytics (/api/analytics/*)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/analytics/overview | Get analytics overview |
| GET | /api/analytics/applications | Application analytics |
| GET | /api/analytics/funnel | Application funnel data |
| GET | /api/analytics/timeline | Applications over time |
| GET | /api/analytics/sources | Performance by source |

### Scraper (/api/scraper/*)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/scraper/linkedin | Scrape LinkedIn jobs |
| POST | /api/scraper/wellfound | Scrape Wellfound jobs |
| POST | /api/scraper/otta | Fetch Otta jobs |
| POST | /api/scraper/github | Fetch GitHub Jobs |
| GET | /api/scraper/status | Get scraper status |

---

## 5. UI Wireframes

### 5.1 Dashboard

```
+-----------------------------------------------------------------------+
|  +---------------------------------------------------------------+    |
|  |  [NOTIFICATIONS]                              [USER PROFILE] |    |
|  +---------------------------------------------------------------+    |
+-----------------------------------------------------------------------+
|                                                                       |
|  +----------------+  +----------------+  +----------------+            |
|  |  APPLICATIONS |  |  RESPONSES     |  |  INTERVIEW     |            |
|  |       47      |  |       8       |  |       3        |            |
|  |  +12 this week|  |  17% rate     |  |  Scheduled     |            |
|  +----------------+  +----------------+  +----------------+            |
|                                                                       |
|  +---------------------------------------------------------------+    |
|  |  RECENT APPLICATIONS                                    View All|
|  +---------------------------------------------------------------+    |
|  |  [NEW] MLOps Engineer @ Company A                  2h ago     |
|  |     Status: Applied  |  Remote                                     |
|  +---------------------------------------------------------------+    |
|  |  [NEW] AI Platform Engineer @ Company B           5h ago      |
|  |     Status: Viewed  |  Remote                                     |
|  +---------------------------------------------------------------+    |
|  |  [SUCCESS] DevOps Engineer @ Company C            1d ago       |
|  |     Status: Interview  |  Hybrid                                  |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  +---------------------------------------------------------------+    |
|  |  UPCOMING FOLLOW-UPS                                          |    |
|  +---------------------------------------------------------------+    |
|  |  [EMAIL] Follow up with Company A                 Tomorrow    |
|  |  [EMAIL] Follow up with Company B                 In 3 days   |
|  +---------------------------------------------------------------+    |
|                                                                       |
+-----------------------------------------------------------------------+
|  [HOME] [JOBS] [APPLICATIONS] [ANALYTICS] [SETTINGS]                  |
+-----------------------------------------------------------------------+
```

### 5.2 Job Discovery / Jobs Page

```
+-----------------------------------------------------------------------+
|  [SEARCH JOBS]                                [REMOTE] [FILTER]     |
+-----------------------------------------------------------------------+
|                                                                       |
|  FILTERS:  [MLOps] [AI Platform] [SRE] [DevOps] [Solutions] [+]     |
|                                                                       |
|  +---------------------------------------------------------------+    |
|  |  ALL (124)  |  NEW (45)  |  SAVED (23)  |  APPLIED (47)        |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  +---------------------------------------------------------------+    |
|  | [*] MLOps Engineer @ NeuralTech AI                  Score: 92 |
|  |    [COMPANY] NeuralTech AI  |  Remote  |  $140k-180k         |
|  |    Posted: 2h ago  |  Source: LinkedIn                          |
|  |                                                               |
|  |    Requirements: Kubernetes, ML Pipelines, Python, AWS         |
|  |                                                               |
|  |    [SAVE]  [TAILOR RESUME]  [APPLY]                            |
|  +---------------------------------------------------------------+    |
|                                                                       |
|                          [LOAD MORE JOBS...]                         |
|                                                                       |
+-----------------------------------------------------------------------+
|  [HOME] [JOBS] [APPLICATIONS] [ANALYTICS] [SETTINGS]                  |
+-----------------------------------------------------------------------+
```

### 5.3 Job Details Modal

```
+-----------------------------------------------------------------------+
|                              JOB DETAILS                      [X]    |
+-----------------------------------------------------------------------+
|                                                                       |
|  MLOps Engineer @ NeuralTech AI                                      |
|  [COMPANY] NeuralTech AI  |  [REMOTE]  |  $140k - $180k USD          |
|  LOCATION: Minneapolis area (Remote OK)                               |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  Requirements (Essential)                                              |
|  [X] 5+ years in DevOps/SRE roles                                    |
|  [X] Strong Kubernetes expertise                                    |
|  [X] Experience with ML model deployment                            |
|  [X] Python/JavaScript proficiency                                  |
|  [X] AWS/GCP cloud experience                                       |
|                                                                       |
|  Nice to Have                                                         |
|  [ ] Kubeflow or MLflow experience                                  |
|  [ ] TensorFlow/PyTorch production experience                       |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  Match Score: 92% (Based on your profile)                          |
|  [CHECK] Kubernetes, AWS, Python, DevOps (matched)                  |
|  [X] Kubeflow, GPU management (not matched)                          |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  [SAVE JOB]  [VIEW SAVED]  [TAILOR RESUME]  [APPLY NOW]             |
|                                                                       |
+-----------------------------------------------------------------------+
```

### 5.4 Application Form

```
+-----------------------------------------------------------------------+
|                              APPLY NOW                        [X]     |
+-----------------------------------------------------------------------+
|                                                                       |
|  MLOps Engineer @ NeuralTech AI                                      |
|  $140k - $180k  |  Remote                                            |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  Resume Selection                                                     |
|  +---------------------------------------------------------------+    |
|  | (o) Resume - v3 (Default)                            [PREVIEW]|    |
|  |    ATS Score: 85  |  Last updated: 2 days ago                  |    |
|  |---------------------------------------------------------------|    |
|  | ( ) Resume - MLOps Tailored                          [PREVIEW]|    |
|  |    ATS Score: 92  |  Tailored for this role                    |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  Cover Letter                                                         |
|  +---------------------------------------------------------------+    |
|  | [v] Generate AI cover letter                                  |    |
|  |                                                               |    |
|  | +---------------------------------------------------------+   |    |
|  | | Dear Hiring Manager,                                     |   |    |
|  | | I am excited to apply for the MLOps Engineer...        |   |    |
|  | +---------------------------------------------------------+   |    |
|  |                                                               |    |
|  | [v] Edit before applying                                    |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  [CANCEL]                                     [SUBMIT APPLICATION]    |
|                                                                       |
+-----------------------------------------------------------------------+
```

### 5.5 Resume Tailoring

```
+-----------------------------------------------------------------------+
|                           RESUME TAILORING                     [X]    |
+-----------------------------------------------------------------------+
|                                                                       |
|  Target Job: MLOps Engineer @ NeuralTech AI                           |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  AI Analysis                                                          |
|                                                                       |
|  Keywords Found in Job:                                               |
|  [Kubernetes] [ML Pipelines] [Python] [AWS] [CI/CD] [Docker]        |
|                                                                       |
|  Your Resume Match:                                                   |
|  +---------------------------------------------------------------+    |
|  | [CHECK] Kubernetes           -> Found in Section: Experience  |    |
|  | [CHECK] AWS                  -> Found in Section: Skills      |    |
|  | [CHECK] Python               -> Found in Section: Skills       |    |
|  | [CHECK] Docker               -> Found in Section: Skills        |    |
|  | [X] ML Pipelines         -> NOT FOUND                          |    |
|  | [X] GPU Clusters         -> NOT FOUND                           |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  Suggested Improvements                                               |
|  1. Add "ML Pipelines" to your skills or experience                   |
|  2. Include mention of "Model deployment and serving"                 |
|  3. Add specific ML tools (Kubeflow, MLflow, TensorFlow)            |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  ATS Score: 85 -> 92 (After improvements)                            |
|                                                                       |
|  ----------------------------------------------------------------     |
|                                                                       |
|  [CANCEL]                    [GENERATE TAILORED RESUME]             |
|                                                                       |
+-----------------------------------------------------------------------+
```

### 5.6 Analytics Dashboard

```
+-----------------------------------------------------------------------+
|  [ANALYTICS]                                              [USER]     |
+-----------------------------------------------------------------------+
|                                                                       |
|  TIME RANGE: [LAST 30 DAYS]  [THIS MONTH] [ALL TIME]                |
|                                                                       |
|  +---------------------------------------------------------------+    |
|  |                    APPLICATION FUNNEL                         |    |
|  |   APPLIED -------------------------------------------  47    |    |
|  |     |                                                      |    |
|  |   VIEWED -------------------------------------------  23 (49%)|    |
|  |     |                                                      |    |
|  |   RESPONDED --------------------------------------  8 (34%) |    |
|  |     |                                                      |    |
|  |   INTERVIEW --------------------------------------  3 (38%) |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  +----------------------+  +--------------------------------+       |
|  |  RESPONSE RATE       |  |  APPLICATIONS BY SOURCE         |       |
|  |  [##########      ] 17%|  |  LINKEDIN: [########] 23 (49%) |       |
|  |                      |  |  WELLFOUND: [#####] 12 (26%)    |       |
|  |  INTERVIEW RATE      |  |  OTTA: [####] 8 (17%)           |       |
|  |  [########       ] 38%|  |  GITHUB: [##] 4 (8%)            |       |
|  +----------------------+  +--------------------------------+       |
|                                                                       |
|  +---------------------------------------------------------------+    |
|  |  APPLICATIONS OVER TIME                                       |    |
|  |   10 |    #        Week 4: 12 applications                     |    |
|  |    8 |  # #  #                                                |    |
|  |    6 | # #  #  #                                              |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
+-----------------------------------------------------------------------+
|  [HOME] [JOBS] [APPLICATIONS] [ANALYTICS] [SETTINGS]                  |
+-----------------------------------------------------------------------+
```

### 5.7 Settings

```
+-----------------------------------------------------------------------+
|  [SETTINGS]                                              [USER]      |
+-----------------------------------------------------------------------+
|                                                                       |
|  Profile                                                               |
|  +---------------------------------------------------------------+    |
|  | NAME:                      [Anas                          ]   |    |
|  | EMAIL:                     [anas@email.com                ]   |    |
|  | TARGET ROLES:              [MLOps Engineer            v]     |    |
|  | LOCATION:                  [Minneapolis                  ]   |    |
|  | [v] Remote only                                          |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  Job Search Preferences                                               |
|  +---------------------------------------------------------------+    |
|  | JOB SOURCES:                                                  |    |
|  |   [v] LinkedIn    [v] Wellfound    [v] Otta    [v] GitHub  |    |
|  |                                                                |    |
|  | SEARCH FREQUENCY:      [Every 6 hours               v]       |    |
|  | MIN MATCH SCORE:       [70%                         v]       |    |
|  | SALARY RANGE:          [$120k - $180k              v]        |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  Application Settings                                                 |
|  +---------------------------------------------------------------+    |
|  | DEFAULT RESUME:         [Resume - v3                    v]   |    |
|  | AUTO-GENERATE COVER:    [Yes - with review            v]     |    |
|  | FOLLOW-UP REMINDER:     [7 days after apply         v]      |    |
|  +---------------------------------------------------------------+    |
|                                                                       |
|  [SAVE SETTINGS]                                                      |
|                                                                       |
+-----------------------------------------------------------------------+
|  [HOME] [JOBS] [APPLICATIONS] [ANALYTICS] [SETTINGS]                  |
+-----------------------------------------------------------------------+
```

---

## 6. Workflows

### 6.1 Job Discovery Workflow

```
                    JOB DISCOVERY WORKFLOW

    +----------+     +----------+     +----------+
    | SCHEDULED| --> | TRIGGER  | --> | FETCH    |
    | (Cron)   |     | SCRAPERS |     | JOBS     |
    +----------+     +----------+     +----------+
                                          |
                                          v
                                   +----------+
                                   | PARSE    |
                                   | JOB DATA |
                                   +----------+
                                          |
                      +-------------------+-------------------+
                      |                                       |
                      v                                       v
               +----------+                             +----------+
               | NEW JOBS |                             |DUPLICATE |
               | SAVE TO  |                             | SKIP     |
               | DATABASE |                             |          |
               +----------+                             +----------+
                      |
                      v
               +----------+
               | CALCULATE|
               | MATCH    |
               | SCORE    |
               +----------+
                      |
                      v
               +----------+
               | NOTIFY   |
               | USER     |
               +----------+
```

**Implementation Notes:**
- Use Bull Queue for background processing
- Rate limit scraping to respect API limits
- Store raw job data before parsing

### 6.2 Resume Tailoring Workflow

```
                    RESUME TAILORING WORKFLOW

    +----------+     +----------+     +----------+
    | USER     | --> | EXTRACT  | --> | ANALYZE  |
    | SELECTS  |     | JOB      |     | JOB      |
    | JOB      |     | REQUIREMS|     | REQUIREMS|
    +----------+     +----------+     +----------+
                                          |
                                          v
                                   +----------+
                                   | PARSE    |
                                   | RESUME   |
                                   +----------+
                                          |
                                          v
                                   +----------+
                                   | MATCH    |
                                   | KEYWORDS |
                                   +----------+
                                          |
                      +-------------------+-------------------+
                      |                                       |
                      v                                       v
               +----------+                             +----------+
               | MATCHED  |                             | MISSING  |
               | KEYWORDS |                             | KEYWORDS |
               +----------+                             +----------+
                      |                                       |
                      +-------------------+-------------------+
                                          |
                                          v
                                   +----------+
                                   | GENERATE |
                                   | SUGGESTNS|
                                   +----------+
                                          |
                                          v
                                   +----------+
                                   | CREATE   |
                                   | TAILORED |
                                   | RESUME   |
                                   +----------+
```

### 6.3 Application Workflow

```
                    APPLICATION WORKFLOW

    +----------+     +----------+     +----------+
    | USER     | --> | SELECT   | --> | SELECT   |
    | OPENS    |     | RESUME   |     | COVER    |
    | APPLY    |     |          |     | LETTER   |
    +----------+     +----------+     +----------+
                                      |
                                      v
                               +----------+
                               | GENERATE |
                               | COVER    |
                               | LETTER   |
                               +----------+
                                      |
                                      v
                               +----------+
                               | USER     |
                               | REVIEWS  |
                               +----------+
                                      |
                      +---------------+---------------+
                      |                               |
                      v                               v
               +----------+                   +----------+
               | USER     |                   | USER     |
               | EDITS    |                   | APPROVES |
               +----------+                   +----------+
                      |                               |
                      +---------------+---------------+
                                      |
                                      v
                               +----------+
                               | SUBMIT   |
                               | APPLY    |
                               +----------+
                                      |
                                      v
                               +----------+
                               | TRACK    |
                               | STATUS   |
                               +----------+
```

### 6.4 Follow-up Workflow

```
                    FOLLOW-UP WORKFLOW

    +----------+     +----------+     +----------+
    | APPLY    | --> | SYSTEM   | --> | SCHEDULE |
    | APPROVED |     | CREATES  |     | FOLLOW-UP|
    +----------+     | REMINDER |     +----------+
                     +----------+
                            |
                            v
                     +----------+
                     | CRON     |
                     | TRIGGERS |
                     +----------+
                            |
                            v
                     +----------+
                     | GENERATE |
                     | FOLLOW-UP|
                     | TEMPLATE |
                     +----------+
```

---

## 7. Milestones

### Phase 1: Core Infrastructure (Week 1-2)
- [ ] Set up Next.js project with TypeScript
- [ ] Configure Supabase project
- [ ] Implement authentication (GitHub, Google, Email)
- [ ] Create database schema and migrations
- [ ] Set up API routes structure
- [ ] Configure Tailwind CSS and shadcn/ui
- [ ] Build responsive layout components

### Phase 2: Job Discovery (Week 3-4)
- [ ] Implement LinkedIn scraper integration
- [ ] Implement Wellfound API integration
- [ ] Implement Otta API integration
- [ ] Implement GitHub Jobs API integration
- [ ] Build job search and filtering UI
- [ ] Implement job match scoring algorithm
- [ ] Create job discovery scheduling (cron)

### Phase 3: Resume Tailoring (Week 5-6)
- [ ] Build resume upload functionality
- [ ] Implement resume parsing (PDF/DOCX)
- [ ] Integrate OpenAI for job requirement analysis
- [ ] Build keyword matching system
- [ ] Implement ATS score calculation
- [ ] Create AI-powered resume tailoring
- [ ] Build cover letter generation

### Phase 4: Application Automation (Week 7-8)
- [ ] Build application form UI
- [ ] Implement browser automation (Playwright)
- [ ] Support Easy Apply platforms
- [ ] Implement direct URL application
- [ ] Build application tracking
- [ ] Add email notifications

### Phase 5: Analytics & Notifications (Week 9-10)
- [ ] Build analytics dashboard
- [ ] Implement application funnel tracking
- [ ] Create timeline visualizations
- [ ] Build follow-up scheduling system
- [ ] Implement email follow-up automation
- [ ] Add webhook integrations for status updates

### Phase 6: Refinement (Week 11-12)
- [ ] Performance optimization
- [ ] UI/UX improvements
- [ ] Error handling and logging
- [ ] Security audit
- [ ] Testing and bug fixes
- [ ] Documentation

---

## 8. Technical Considerations

### Rate Limiting
- Respect API limits for all job sources
- Implement exponential backoff for retries
- Queue jobs for processing during off-peak hours

### Data Privacy
- Encrypt sensitive data (API keys, cookies)
- Implement RLS policies for all tables
- Regular data cleanup and rotation

### Error Handling
- Graceful degradation when APIs are unavailable
- User-friendly error messages
- Comprehensive logging for debugging

### Scalability
- Use background jobs for long-running tasks
- Implement caching for frequently accessed data
- Database indexing for query optimization

---

## 9. Next Steps

1. **Review this design** with Anas
2. **Approve architecture and schema**
3. **Set up GitHub repository**
4. **Begin Phase 1 implementation**
5. **Weekly progress check-ins**

---

*Design Version: 1.0*  
*Last Updated: 2026-03-08*
