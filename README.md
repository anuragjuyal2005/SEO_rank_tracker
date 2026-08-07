# 🚀 Rank Pilot — AI-Powered SEO Analyzer & Google Rank Tracker

<p align="center">
  <strong>Analyze websites, discover SEO issues, get AI-powered recommendations, and track Google keyword rankings.</strong>
</p>

<p align="center">
  <a href="https://seo-rank-tracker-peach-mu.vercel.app/">🌐 Live Demo</a>
  &nbsp; • &nbsp;
  <a href="https://github.com/anuragjuyal2005/SEO_rank_tracker">📂 GitHub Repository</a>
</p>

---

## 📌 Table of Contents

* [Overview](#-overview)
* [Live Demo](#-live-demo)
* [What This Project Does](#-what-this-project-does)
* [Core Features](#-core-features)
* [How the Application Works](#-how-the-application-works)
* [SEO Analysis Workflow](#-seo-analysis-workflow)
* [Google Rank Tracking Workflow](#-google-rank-tracking-workflow)
* [Technology Stack](#-technology-stack)
* [Architecture](#-architecture)
* [Project Structure](#-project-structure)
* [Frontend](#-frontend)
* [Backend](#-backend)
* [Database](#-database)
* [Authentication](#-authentication)
* [API Documentation](#-api-documentation)
* [SEO Scraping](#-seo-scraping)
* [AI Analysis](#-ai-analysis)
* [Rank Tracking](#-rank-tracking)
* [Automated Rank Tracking](#-automated-rank-tracking)
* [Environment Variables](#-environment-variables)
* [Local Development Setup](#-local-development-setup)
* [Running the Project](#-running-the-project)
* [Deployment](#-deployment)
* [Important Production Considerations](#-important-production-considerations)
* [Security](#-security)
* [Limitations](#-current-limitations)
* [Future Improvements](#-future-improvements)
* [Development Skills Demonstrated](#-development-skills-demonstrated)
* [Contributing](#-contributing)
* [License](#-license)
* [Author](#-author)

---

# 📖 Overview

**Rank Pilot** is a full-stack AI-powered SEO analysis and Google keyword rank-tracking application.

The project allows users to enter a website URL and receive a detailed SEO report containing:

* Overall SEO score
* Category-wise scores
* Website metadata
* Heading analysis
* Link analysis
* Image/alt-text analysis
* Page load time
* Page size
* Word count
* Keyword analysis
* SEO issues
* Actionable recommendations

In addition to website SEO auditing, Rank Pilot provides a **Google keyword rank tracker** that allows users to:

* Add keywords
* Associate keywords with a target website
* Check Google ranking positions
* Find competing search results
* Store ranking history
* Calculate position changes
* Track best ranking position
* Refresh rankings manually
* Enable/disable tracking
* Automatically check active keywords through a scheduled cron job

The application combines modern full-stack development with:

* React
* TypeScript
* Vite
* Tailwind CSS
* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* bcrypt
* Browserbase
* Playwright
* Google GenAI
* Gemma AI
* node-cron
* Vercel

---

# 🌐 Live Demo

### Live Application

https://seo-rank-tracker-peach-mu.vercel.app/

### GitHub Repository

https://github.com/anuragjuyal2005/SEO_rank_tracker

---

# 🎯 What This Project Does

Rank Pilot has two major systems:

## 1. AI-Powered Website SEO Analyzer

The SEO analyzer:

1. Accepts a website URL.
2. Opens the website using a cloud browser.
3. Uses Playwright to inspect the rendered page.
4. Extracts SEO-related information.
5. Sends the collected data to the AI model.
6. Generates structured SEO scores.
7. Generates keywords.
8. Generates SEO issues.
9. Generates recommendations.
10. Saves the complete report in MongoDB.
11. Displays the report in the React frontend.

---

## 2. Google Keyword Rank Tracker

The rank tracker:

1. Accepts a keyword and target website.
2. Extracts the target domain.
3. Creates a tracking record.
4. Opens Google using Browserbase + Playwright.
5. Searches Google for the keyword.
6. Checks up to five Google result pages.
7. Extracts search results.
8. Detects the target domain.
9. Calculates the ranking position.
10. Extracts competitor results.
11. Saves the ranking history.
12. Calculates position changes.
13. Stores the best ranking position.
14. Displays the results in the dashboard.

---

# ✨ Core Features

## 🔐 Authentication

* User registration
* User login
* JWT-based authentication
* Password hashing with bcrypt
* Protected frontend routes
* Protected backend APIs
* Persistent login using local storage
* Logout functionality
* User-specific analysis data
* User-specific rank tracking data

---

## 🔎 SEO Website Analysis

Users can analyze a publicly accessible website.

The scraper extracts:

### Metadata

* Page title
* Meta description
* Canonical URL
* Robots meta tag
* Open Graph title
* Open Graph description
* Open Graph image
* Twitter card
* Viewport
* Charset

### Headings

* H1 count
* H2 count
* H3 count
* H4 count
* H5 count
* H6 count
* H1 text content

### Links

* Internal links
* External links
* Total links

### Images

* Total images
* Images with alt text
* Images missing alt text

### Page information

* HTTP status code
* Page load time
* Approximate HTML page size
* Word count
* First 3000 characters of visible page text

---

# 🤖 AI-Powered SEO Report

After scraping the website, the collected information is sent to the configured Google GenAI model.

The AI produces:

* Overall score
* SEO score
* Performance score
* Accessibility score
* Best-practices score
* Top keywords
* Keyword frequency
* Keyword density
* SEO issues
* Issue severity
* Issue category
* Recommended fixes

---

# 🚨 SEO Issue Detection

The AI categorizes issues into three severity levels:

### 🔴 Critical

Issues that may have a significant negative impact on SEO or technical quality.

### 🟠 Warning

Issues that should be improved but may not be immediately critical.

### 🔵 Info

Optimization opportunities or informational recommendations.

Every issue contains:

```text
severity
category
message
recommendation
```

---

# 🔑 Keyword Analysis

The AI extracts the top keywords from the visible page content.

Each keyword contains:

```text
word
count
density
```

Example:

```json
{
  "word": "seo",
  "count": 25,
  "density": 2.4
}
```

The application requests the top 10 keywords by frequency.

---

# 📊 SEO Scoring

The AI generates an overall score from 0–100 and four category scores:

```text
SEO
Performance
Accessibility
Best Practices
```

The frontend displays these scores using circular score gauges.

The UI categorizes scores approximately as:

```text
80–100 → Good
50–79  → Medium
0–49   → Poor
```

The score thresholds are implemented in the frontend presentation layer.

---

# 📑 Detailed SEO Report

Each completed analysis can display:

## Overview

* Overall score
* SEO score
* Performance score
* Accessibility score
* Best-practices score
* Page load time
* Page size
* Word count

## Issues

* Critical issues
* Warnings
* Informational issues
* Recommendations

## Metadata

* Title
* Description
* Canonical
* Robots
* Open Graph title
* Open Graph description
* Open Graph image
* Twitter card
* Viewport
* Charset

## Headings

* H1
* H2
* H3
* H4
* H5
* H6
* H1 text

## Links

* Internal
* External
* Total
* Broken-link field supported in the database schema

## Images

* Total
* With alt text
* Missing alt text

## Keywords

* Keyword
* Count
* Density

---

# 📚 Analysis History

Every user's completed and processing analyses are stored in MongoDB.

The History page provides:

* Previous analyses
* Search
* Status filtering
* Sorting
* Pagination
* Opening reports
* Deleting reports

Supported sorting options in the frontend include:

* Newest
* Oldest
* Highest score
* Lowest score

The backend supports pagination through:

```text
?page=1&limit=10
```

The API returns pagination information such as:

```json
{
  "page": 1,
  "limit": 10,
  "total": 25,
  "pages": 3
}
```

For history/list responses, the backend excludes the large `issues` and `keywords` arrays to keep list responses smaller.

---

# 🎯 Google Keyword Rank Tracker

Rank Pilot includes a separate rank-tracking system.

Users can enter:

```text
Keyword
Target Website URL
```

Example:

```text
Keyword: best seo tools
Website: https://example.com
```

The backend extracts the hostname and removes the `www.` prefix before storing the target domain.

---

# 🔍 Google Search Rank Detection

The rank tracker uses:

* Browserbase
* Playwright Core
* Google Search

The system searches Google with:

```text
hl=en
gl=us
```

The current implementation therefore targets English/US-style Google search results.

The tracker scans up to:

```text
5 Google result pages
```

with approximately:

```text
10 results per page
```

The application extracts:

* Position
* URL
* Domain
* Title
* Snippet

---

# 🏆 Competitor Detection

After collecting Google results, Rank Pilot identifies other ranking websites as competitors.

The target domain is excluded from the competitor list.

Up to 10 competitor results are stored.

Each competitor contains:

```text
position
url
domain
title
snippet
```

---

# 📈 Ranking History

Each successful rank check creates or updates a daily ranking-history entry.

The history stores:

```text
date
position
page
title
snippet
```

The application also tracks:

```text
Current Position
Best Position
Position Change
```

The frontend visualizes ranking history using a Canvas-based chart.

---

# 🔄 Manual Rank Refresh

Users can manually refresh a tracked keyword.

The workflow is:

```text
User clicks Refresh
        ↓
Backend changes status to checking
        ↓
Rank tracking starts
        ↓
Browserbase opens
        ↓
Google search is performed
        ↓
Ranking is calculated
        ↓
MongoDB is updated
        ↓
Frontend receives updated data
```

The frontend polls while the ranking check is running.

---

# ⏯️ Enable / Disable Tracking

Every keyword tracking document contains:

```text
active
```

Users can toggle tracking on or off.

Only active keywords are processed by the scheduled daily rank tracker.

---

# ⏰ Automated Rank Tracking

The backend uses `node-cron`.

The current cron expression is:

```text
0 6 * * *
```

This schedules the rank tracking process daily at 06:00 according to the server's configured timezone.

The cron process:

1. Finds all active tracking records.
2. Changes each record to `checking`.
3. Runs the keyword rank tracker.
4. Saves the current ranking.
5. Updates ranking history.
6. Updates competitors.
7. Updates best position.
8. Updates position change.
9. Waits between keyword checks.

A randomized delay of approximately 10–15 seconds is used between automated keyword checks.

---

# 🧠 How the Application Works

The complete application can be represented as:

```text
                         USER
                           │
                           ▼
                 ┌──────────────────┐
                 │   React Client   │
                 │ TypeScript/Vite  │
                 └────────┬─────────┘
                          │
                     Axios REST API
                          │
                          ▼
                 ┌──────────────────┐
                 │ Express Backend  │
                 │     Node.js      │
                 └────────┬─────────┘
                          │
             ┌────────────┼────────────┐
             │            │            │
             ▼            ▼            ▼
        ┌─────────┐ ┌────────────┐ ┌──────────────┐
        │ MongoDB │ │ Browserbase│ │ Google GenAI │
        │         │ │ + Playwright│ │   / Gemma   │
        └─────────┘ └──────┬─────┘ └──────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │   Websites  │
                    │ Google Search│
                    └─────────────┘
```

---

# 🔄 SEO Analysis Workflow

The website analysis workflow is:

```text
1. User enters URL
          ↓
2. React frontend sends API request
          ↓
3. Express validates the URL
          ↓
4. Analysis document is created
          ↓
5. Status becomes "processing"
          ↓
6. Backend immediately returns analysis ID
          ↓
7. Browserbase creates cloud browser session
          ↓
8. Playwright connects through CDP
          ↓
9. Target website is opened
          ↓
10. SEO information is extracted
          ↓
11. Scraped data is sent to Gemini/Gemma
          ↓
12. AI generates structured SEO results
          ↓
13. Results are saved to MongoDB
          ↓
14. Status becomes "completed"
          ↓
15. React frontend detects completion
          ↓
16. Detailed SEO report is displayed
```

---

# 🔄 Background Analysis Processing

Website analysis is intentionally processed asynchronously.

The API creates an analysis record and immediately returns:

```json
{
  "success": true,
  "message": "Analysis started",
  "analysisId": "..."
}
```

The heavy work continues after the response:

```text
Browser Scraping
       ↓
AI Processing
       ↓
MongoDB Update
```

The frontend periodically checks the analysis status until it becomes:

```text
completed
```

or:

```text
failed
```

This prevents the initial HTTP request from having to wait for the entire browser + AI operation.

---

# 🔄 Rank Tracking Workflow

```text
User enters keyword + website
              ↓
Backend validates input
              ↓
Target domain extracted
              ↓
Tracking document created
              ↓
Initial rank check starts
              ↓
Browserbase session created
              ↓
Playwright connects
              ↓
Google is opened
              ↓
Google search is performed
              ↓
Up to 5 result pages scanned
              ↓
Search results extracted
              ↓
Target domain detected
              ↓
Position calculated
              ↓
Competitors extracted
              ↓
MongoDB updated
              ↓
Ranking history updated
              ↓
Frontend displays result
```

---

# 🧰 Technology Stack

## Frontend

| Technology         | Purpose                           |
| ------------------ | --------------------------------- |
| React 19           | Component-based UI                |
| TypeScript         | Static typing                     |
| Vite               | Development server and build tool |
| React Router DOM   | Client-side routing               |
| Tailwind CSS 4     | Styling and responsive UI         |
| Axios              | HTTP requests                     |
| Lucide React       | Icons                             |
| React Simple Icons | Technology/service icons          |
| React Hot Toast    | Notifications                     |

---

## Backend

| Technology       | Purpose                   |
| ---------------- | ------------------------- |
| Node.js          | JavaScript runtime        |
| Express 5        | REST API framework        |
| MongoDB          | Database                  |
| Mongoose         | MongoDB ODM               |
| JSON Web Token   | Authentication            |
| bcrypt           | Password hashing          |
| CORS             | Cross-origin API access   |
| dotenv           | Environment configuration |
| node-cron        | Scheduled rank tracking   |
| Browserbase SDK  | Cloud browser sessions    |
| Playwright Core  | Browser automation        |
| Google GenAI SDK | AI integration            |

---

## AI

The backend uses Google's GenAI SDK:

```text
@google/genai
```

The configured model in the project is:

```text
gemma-4-31b-it
```

The AI is used to analyze the structured website data collected by the scraper.

---

## Browser Automation

The project uses:

```text
Browserbase
+
Playwright Core
```

Browserbase provides the remote browser session and Playwright connects to it through CDP.

This allows the backend to render and inspect websites in an actual browser environment rather than relying only on raw HTTP requests.

---

# 🏗️ Architecture

Rank Pilot follows a client-server architecture with a service-oriented backend.

```text
┌──────────────────────────────────────────────┐
│                 React Client                 │
│                                              │
│  Pages → Components → Context → Axios API   │
└──────────────────────┬───────────────────────┘
                       │
                       │ REST / JSON
                       ▼
┌──────────────────────────────────────────────┐
│               Express Server                 │
│                                              │
│ Routes → Middleware → Controllers → Services│
└──────────────┬──────────────┬────────────────┘
               │              │
               │              │
               ▼              ▼
        ┌────────────┐   ┌──────────────────┐
        │  MongoDB   │   │ Browserbase      │
        │ + Mongoose │   │ + Playwright     │
        └────────────┘   └────────┬─────────┘
                                  │
                                  ▼
                           ┌──────────────┐
                           │ Google Search│
                           └──────────────┘

                    ┌──────────────────────┐
                    │ Google GenAI / Gemma│
                    └──────────────────────┘
```

---

# 📂 Project Structure

```text
SEO_rank_tracker/
│
├── .gitignore
│
├── client/
│   │
│   ├── public/
│   │   └── favicon.svg
│   │
│   ├── src/
│   │   │
│   │   ├── assets/
│   │   │   └── assets.tsx
│   │   │
│   │   ├── components/
│   │   │   ├── home/
│   │   │   │   ├── Features.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   ├── Hero.tsx
│   │   │   │   ├── HowItWorks.tsx
│   │   │   │   └── Pricing.tsx
│   │   │   │
│   │   │   ├── AnalysesCard.tsx
│   │   │   ├── IssueCard.tsx
│   │   │   ├── Loading.tsx
│   │   │   ├── Navbar.tsx
│   │   │   ├── ProtectedRoute.tsx
│   │   │   └── ScoreGauge.tsx
│   │   │
│   │   ├── context/
│   │   │   ├── AppContext.tsx
│   │   │   └── ThemeContext.tsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Analyze.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── History.tsx
│   │   │   ├── Home.tsx
│   │   │   ├── Login.tsx
│   │   │   ├── RankDetail.tsx
│   │   │   ├── RankTracker.tsx
│   │   │   └── Report.tsx
│   │   │
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   │
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.ts
│   ├── vercel.json
│   ├── tsconfig.json
│   ├── tsconfig.app.json
│   ├── tsconfig.node.json
│   ├── eslint.config.js
│   ├── CONTRIBUTING.md
│   ├── CODE_OF_CONDUCT.md
│   └── LICENSE.md
│
└── server/
    │
    ├── config/
    │   └── db.js
    │
    ├── controllers/
    │   ├── analysisController.js
    │   ├── authController.js
    │   └── rankController.js
    │
    ├── cron/
    │   └── rankTrackingCron.js
    │
    ├── middleware/
    │   └── auth.js
    │
    ├── models/
    │   ├── Analysis.js
    │   ├── User.js
    │   └── keywordTracking.js
    │
    ├── routes/
    │   ├── analysisRoutes.js
    │   ├── authRoutes.js
    │   └── rankRoutes.js
    │
    ├── services/
    │   ├── geminiService.js
    │   ├── keywordTrackingSevice.js
    │   ├── rankTrackerService.js
    │   └── scraperService.js
    │
    ├── server.js
    ├── package.json
    ├── package-lock.json
    └── vercel.json
```

---

# 🎨 Frontend Architecture

The frontend is built with React and TypeScript.

The main areas are:

```text
Pages
Components
Context
Assets
Routing
Styling
```

---

# 📄 Frontend Pages

## `/`

Landing page.

Contains:

* Hero section
* Quick URL analyzer
* Features
* How it works
* Pricing
* Footer

---

## `/login`

Login page.

Allows users to:

* Enter email
* Enter password
* Authenticate
* Redirect to dashboard

---

## `/register`

Registration page.

Allows users to:

* Enter name
* Enter email
* Enter password
* Create account

---

## `/dashboard`

The main authenticated dashboard.

Displays:

* User information
* Recent analyses
* Average score
* Quick analysis input
* Navigation to reports
* Rank tracking functionality

---

## `/analyze`

Website analysis page.

Allows the user to:

* Enter a URL
* Start an SEO analysis
* See analysis progress
* Wait for background processing
* Navigate to the completed report

The page can also receive a URL from the landing-page quick analyzer through the query string.

---

## `/report/:id`

Displays the complete SEO report for a specific analysis.

---

## `/history`

Displays previous analyses.

Includes:

* Search
* Filtering
* Sorting
* Pagination
* Delete
* Report navigation

---

## `/rank-tracker`

Displays all tracked keywords.

Allows users to:

* Add keyword
* Add target website
* Refresh rankings
* Toggle tracking
* Delete tracking
* Search keywords
* Filter status
* Sort tracking records

---

## `/rank/:id`

Displays detailed ranking information.

Contains:

* Current position
* Best position
* Position change
* Ranking history
* Competitors
* Ranking chart
* Manual refresh

---

# 🧩 Reusable Components

The frontend contains reusable components such as:

```text
Navbar
ProtectedRoute
Loading
ScoreGauge
AnalysesCard
IssueCard
```

Home-page components include:

```text
Hero
Features
HowItWorks
Pricing
Footer
```

---

# 🧠 React Context

The project uses React Context API instead of Redux.

There are two primary contexts.

## AppContext

Handles:

* Current user
* Authentication token
* Loading state
* Login
* Registration
* Logout
* Axios API instance
* Automatic Authorization header

The backend URL is loaded using:

```text
VITE_BACKEND_URL
```

with a localhost fallback:

```text
http://localhost:5000
```

---

## ThemeContext

Handles:

* Light theme
* Dark theme
* System theme
* Theme persistence

The theme is stored in:

```text
localStorage
```

using:

```text
rankpilot-theme
```

---

# 🌓 Theme System

The application supports:

```text
Light
Dark
System
```

CSS variables are used to control:

* Background
* Foreground
* Card
* Border
* Muted colors
* Primary color
* Accent color
* Success
* Warning
* Danger

The application also includes:

* Custom scrollbar
* Gradient text
* Glass-style cards
* Animated wave background
* Responsive layouts

---

# 📱 Responsive Design

The interface is designed for:

* Desktop
* Laptop
* Tablet
* Mobile

Tailwind responsive utilities are used throughout the application.

The navigation changes into a mobile menu on smaller screens.

---

# 🎨 Fonts

The project imports:

```text
Outfit
DM Serif Display
```

from Google Fonts.

The main UI uses `Outfit`, while selected headings use `DM Serif Display`.

---

# 🧭 Frontend Routes

| Route           | Description      | Access    |
| --------------- | ---------------- | --------- |
| `/`             | Landing page     | Public    |
| `/login`        | Login            | Public    |
| `/register`     | Registration     | Public    |
| `/dashboard`    | User dashboard   | Protected |
| `/analyze`      | Website analyzer | Protected |
| `/report/:id`   | SEO report       | Protected |
| `/history`      | Analysis history | Protected |
| `/rank-tracker` | Keyword tracker  | Protected |
| `/rank/:id`     | Rank details     | Protected |

---

# 🛡️ Protected Routes

The project uses:

```text
ProtectedRoute.tsx
```

Protected routes check whether an authentication token exists.

If no token is available, the user is redirected to:

```text
/login
```

---

# 🔐 Authentication Architecture

The authentication system uses:

```text
React
   ↓
Axios
   ↓
Express
   ↓
JWT
   ↓
MongoDB
```

---

## Registration Flow

```text
User submits name/email/password
              ↓
POST /api/auth/register
              ↓
Backend validates fields
              ↓
Check existing email
              ↓
Generate bcrypt salt
              ↓
Hash password
              ↓
Create MongoDB user
              ↓
Generate JWT
              ↓
Return token + user
              ↓
Frontend stores token
```

---

## Login Flow

```text
User submits email/password
              ↓
POST /api/auth/login
              ↓
Find user by email
              ↓
bcrypt.compare()
              ↓
Generate JWT
              ↓
Return token + user
              ↓
Frontend stores token
```

---

# 🔑 JWT Configuration

The backend generates JWT tokens with:

```text
30-day expiration
```

The token contains the user's MongoDB ID.

Authenticated frontend requests send:

```http
Authorization: Bearer <JWT_TOKEN>
```

The backend authentication middleware verifies the token and sets:

```javascript
req.userId
```

---

# 🔒 Password Security

Passwords are never stored as plain text.

The backend uses:

```text
bcrypt
```

with a generated salt.

During login:

```text
bcrypt.compare()
```

is used to verify the supplied password against the stored hash.

---

# 🗄️ Database Architecture

MongoDB is the primary database.

Mongoose is used to define schemas and interact with MongoDB.

The project has three primary models:

```text
User
Analysis
KeywordTracking
```

---

# 👤 User Model

The User model contains:

```text
name
email
password
plan
analysisCount
lastAnalysisDate
createdAt
updatedAt
```

Important properties:

* `name` is required.
* `email` is required and unique.
* Email is stored lowercase.
* Password is required.
* `plan` supports `free` and `pro`.
* Timestamps are automatically maintained.

---

# 📊 Analysis Model

The Analysis model stores SEO audit information.

```text
Analysis
│
├── userId
├── url
├── overallScore
│
├── categories
│   ├── seo
│   ├── performance
│   ├── accessibility
│   └── bestPractices
│
├── metaData
│   ├── title
│   ├── description
│   ├── canonical
│   ├── robots
│   ├── ogTitle
│   ├── ogDescription
│   ├── ogImage
│   ├── twitterCard
│   ├── viewport
│   └── charset
│
├── headings
│   ├── h1
│   ├── h2
│   ├── h3
│   ├── h4
│   ├── h5
│   ├── h6
│   └── h1Texts
│
├── links
│   ├── internal
│   ├── external
│   ├── broken
│   └── total
│
├── images
│   ├── total
│   ├── missingAlt
│   └── withAlt
│
├── keywords
│   ├── word
│   ├── count
│   └── density
│
├── issues
│   ├── severity
│   ├── category
│   ├── message
│   └── recommendation
│
├── loadTime
├── pageSize
├── wordCount
├── status
├── createdAt
└── updatedAt
```

---

# 🔎 Analysis Status

Analysis records support:

```text
pending
processing
completed
failed
```

The current controller creates new analysis records with:

```text
processing
```

and later updates them to either:

```text
completed
```

or:

```text
failed
```

---

# 🎯 Keyword Tracking Model

The keyword tracking model stores:

```text
userId
keyword
url
domain
currentPosition
currentPage
bestPosition
positionChange
rankHistory
competitors
active
lastChecked
status
createdAt
updatedAt
```

---

## Rank History

Each history item stores:

```text
date
position
page
title
snippet
```

---

## Competitor Data

Each competitor stores:

```text
position
url
domain
title
snippet
```

---

# 🧷 Unique Keyword Tracking

The project creates a compound unique index:

```text
userId + keyword + domain
```

This prevents a user from creating duplicate tracking records for the same keyword/domain combination.

---

# 🔌 REST API

The backend exposes three API groups:

```text
/api/auth
/api/analysis
/api/rank
```

All analysis and rank-tracking endpoints require authentication.

Authentication endpoints for registration and login are public.

---

# 🔐 Authentication API

## Register

```http
POST /api/auth/register
```

### Request

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

### Response

```json
{
  "success": true,
  "token": "<JWT_TOKEN>",
  "user": {
    "...": "..."
  }
}
```

---

## Login

```http
POST /api/auth/login
```

### Request

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

### Response

```json
{
  "success": true,
  "token": "<JWT_TOKEN>",
  "user": {
    "...": "..."
  }
}
```

---

## Get Current User

```http
GET /api/auth/user
```

### Authentication

```http
Authorization: Bearer <JWT_TOKEN>
```

Returns the currently authenticated user without the password field.

---

# 🔎 Analysis API

## Start SEO Analysis

```http
POST /api/analysis/analyze
```

### Authentication

Required.

### Request

```json
{
  "url": "https://example.com"
}
```

The backend accepts URLs with or without a protocol and adds:

```text
https://
```

when necessary.

### Immediate Response

```json
{
  "success": true,
  "message": "Analysis started",
  "analysisId": "..."
}
```

The actual scraping and AI processing continues in the background.

---

## Get Analysis

```http
GET /api/analysis/:id
```

Returns the complete analysis belonging to the authenticated user.

---

## Get Analysis List

```http
GET /api/analysis/list
```

Optional query parameters:

```text
?page=1&limit=10
```

Example:

```http
GET /api/analysis/list?page=1&limit=10
```

The list response excludes:

```text
issues
keywords
```

to reduce response size.

---

## Delete Analysis

```http
DELETE /api/analysis/:id
```

Deletes the specified analysis belonging to the authenticated user.

---

# 🎯 Rank Tracking API

## Add Keyword

```http
POST /api/rank/add
```

### Request

```json
{
  "keyword": "best seo tools",
  "url": "https://example.com"
}
```

The backend:

1. Validates the keyword and URL.
2. Extracts the domain.
3. Checks for an existing tracking record.
4. Creates a tracking record.
5. Starts the initial rank check.

---

## Get All Tracked Keywords

```http
GET /api/rank/list
```

Returns tracked keywords for the authenticated user.

The `rankHistory` array is excluded from this list endpoint to keep the response smaller.

---

## Get Single Keyword

```http
GET /api/rank/:id
```

Returns the complete tracking record including:

* Ranking history
* Competitors
* Current ranking
* Best ranking
* Position change
* Status

---

## Refresh Keyword Ranking

```http
POST /api/rank/:id/refresh
```

Starts a new ranking check.

The record status changes to:

```text
checking
```

and the background ranking process updates the record afterward.

---

## Toggle Keyword Tracking

```http
PUT /api/rank/:id/toggle
```

Switches:

```text
active → false
```

or:

```text
false → true
```

---

## Delete Keyword Tracking

```http
DELETE /api/rank/:id
```

Deletes the tracking record belonging to the authenticated user.

---

# 🌐 SEO Scraping Service

The scraper is implemented in:

```text
server/services/scraperService.js
```

It uses:

```text
Browserbase
Playwright Core
```

---

## Browserbase Session

The service creates a Browserbase session with ad blocking enabled.

The browser is then connected using Playwright:

```text
chromium.connectOverCDP()
```

---

## Navigation

The target page is opened using:

```text
waitUntil: "domcontentloaded"
```

with a navigation timeout of:

```text
30 seconds
```

The service also waits approximately two additional seconds after navigation before extracting information.

---

# 🔍 Data Extracted by the Scraper

The scraper executes JavaScript inside the rendered page using:

```text
page.evaluate()
```

---

## Metadata Extraction

The following information is extracted:

```text
document.title
meta description
canonical
robots
og:title
og:description
og:image
twitter:card
viewport
charset
```

---

## Heading Extraction

The scraper counts:

```text
h1
h2
h3
h4
h5
h6
```

It also extracts all H1 text values.

---

## Link Extraction

All anchors with `href` attributes are collected.

The scraper distinguishes between:

```text
Internal links
External links
```

`mailto:` and `tel:` links are ignored for the internal/external calculation.

---

## Image Extraction

All `<img>` elements are collected.

The scraper determines:

```text
Total images
Images with alt text
Images without alt text
```

---

## Word Count

The scraper reads:

```text
document.body.innerText
```

and counts whitespace-separated words.

---

## Page Size

The application approximates page size using:

```text
document.documentElement.outerHTML.length
```

This represents the length of the rendered HTML string rather than an exact network transfer size.

---

## Page Content

The first 3000 characters of visible page text are stored and passed to the AI analyzer.

---

# 🤖 Gemini / Gemma AI Service

The AI integration is implemented in:

```text
server/services/geminiService.js
```

The project uses:

```text
@google/genai
```

and initializes the client using:

```text
GEMINI_API_KEY
```

The configured model is:

```text
gemma-4-31b-it
```

---

# 🧠 AI Prompting Strategy

The AI receives structured information including:

```text
Website URL
Load time
HTTP status
Page size
Word count

Title
Description
Canonical
Robots
Open Graph
Twitter Card
Viewport
Charset

Heading counts
H1 text

Internal links
External links
Total links

Total images
Images with alt text
Images missing alt text

Visible page content
```

---

# 📐 AI SEO Guidelines

The prompt provides guidelines such as:

```text
Title:
50–60 characters is considered optimal.

Meta Description:
150–160 characters is considered optimal.

H1:
Exactly one H1 is considered ideal.

Images:
Images should have alt text.

Load Time:
< 3 seconds → good
< 5 seconds → acceptable
> 5 seconds → poor

Page Size:
< 3 MB → good

Technical metadata:
Viewport, charset and canonical should exist.

Social metadata:
Open Graph and Twitter Card information are considered important.

Content:
More than 300 words is considered useful for content-oriented pages.

Heading hierarchy:
Heading structure should be logical.
```

These rules are **AI prompt guidelines**, not a hard-coded deterministic SEO scoring engine.

---

# 📦 Structured AI Response

The AI response uses a JSON response schema.

The expected structure is:

```json
{
  "overallScore": 85,
  "categories": {
    "seo": 88,
    "performance": 80,
    "accessibility": 90,
    "bestPractices": 82
  },
  "keywords": [
    {
      "word": "seo",
      "count": 20,
      "density": 2.4
    }
  ],
  "issues": [
    {
      "severity": "warning",
      "category": "Metadata",
      "message": "Meta description is missing.",
      "recommendation": "Add a descriptive meta description between 150 and 160 characters."
    }
  ]
}
```

The prompt asks for approximately:

```text
5–15 issues
```

and requests that they be ordered by severity.

---

# 🧹 AI Result Processing

After the AI returns its response, the backend parses the JSON response and stores:

```text
overallScore
categories
keywords
issues
```

along with the scraped information in MongoDB.

---

# 🔍 Google Rank Tracker Service

The ranking implementation is located in:

```text
server/services/rankTrackerService.js
```

It uses:

```text
Browserbase
Playwright Core
Google Search
```

---

# 🌐 Google Search Configuration

Search URLs are generated using:

```text
https://www.google.com/search
```

with parameters including:

```text
q
start
num
hl=en
gl=us
```

The system searches approximately 10 results at a time.

---

# 📄 Search Depth

The application checks up to:

```text
5 pages
```

of Google results.

At approximately 10 results per page, this means it can scan around:

```text
50 search results
```

before concluding that the target domain was not found.

---

# 🔎 Search Result Extraction

The tracker searches for Google result headings:

```text
h3
```

and attempts to identify their corresponding links.

For each result, it extracts:

```text
url
domain
title
snippet
```

The application then assigns a sequential position.

---

# 🎯 Target Domain Matching

The target domain is normalized by removing:

```text
www.
```

and converting it to lowercase.

The tracker checks whether the result domain matches or contains the target domain.

---

# 🏆 Ranking Result

If the target website is found, the tracker stores:

```text
position
page
title
snippet
```

If it is not found in the scanned results:

```text
position = null
page = null
```

---

# 🧑‍🤝‍🧑 Competitor Extraction

Competitors are generated from the collected search results after removing results associated with the target domain.

The first 10 remaining results are stored as competitors.

---

# 🔁 Rank Check Reliability

The keyword tracking service attempts the rank check up to two times.

If the first attempt does not produce usable results, the service waits before retrying.

Approximate retry delays:

```text
3 seconds when a result exists but is unusable
5 seconds when the request fails
```

---

# 📊 Ranking Statistics

The application calculates:

## Current Position

The latest Google position.

## Best Position

The lowest numerical position ever recorded.

For example:

```text
Position 12
Position 8
Position 5
```

Best position:

```text
5
```

---

## Position Change

The application calculates:

```text
previousPosition - currentPosition
```

Therefore:

```text
Positive value → improved ranking
Negative value → ranking decreased
0 → no change
```

---

# 📅 Daily Ranking History

The rank tracking service normalizes the current date to the beginning of the day.

If a history entry already exists for the current day, it is replaced rather than creating another entry.

This prevents multiple history records for the same keyword on the same date.

---

# ⏰ Cron-Based Tracking

The cron service is located at:

```text
server/cron/rankTrackingCron.js
```

The schedule is:

```text
0 6 * * *
```

At the scheduled time:

```text
Find active tracking records
        ↓
Set status = checking
        ↓
Run keywordTracking()
        ↓
Save result
        ↓
Wait 10–15 seconds
        ↓
Process next keyword
```

---

# 🧩 Backend Folder Responsibilities

## `config/`

Contains database configuration.

### `db.js`

Responsible for connecting Mongoose to MongoDB using:

```text
MONGODB_URI
```

---

## `controllers/`

Controllers handle API request/response logic.

### `authController.js`

Handles:

* Registration
* Login
* Current user

### `analysisController.js`

Handles:

* Starting analysis
* Getting analysis
* Listing analyses
* Deleting analysis

### `rankController.js`

Handles:

* Adding keyword
* Listing keywords
* Getting keyword details
* Refreshing ranking
* Deleting keyword
* Toggling tracking

---

## `middleware/`

### `auth.js`

Verifies JWT authentication.

It reads the token from:

```http
Authorization: Bearer <token>
```

and sets:

```javascript
req.userId
```

for downstream controllers.

---

## `models/`

Contains Mongoose schemas:

```text
User.js
Analysis.js
keywordTracking.js
```

---

## `routes/`

Contains Express route definitions:

```text
authRoutes.js
analysisRoutes.js
rankRoutes.js
```

---

## `services/`

Contains the main application logic:

```text
geminiService.js
scraperService.js
rankTrackerService.js
keywordTrackingSevice.js
```

---

## `cron/`

Contains scheduled jobs:

```text
rankTrackingCron.js
```

---

# ⚙️ Backend Entry Point

The backend starts from:

```text
server/server.js
```

It:

1. Loads environment variables.
2. Connects to MongoDB.
3. Creates the Express application.
4. Enables CORS.
5. Enables JSON request parsing.
6. Registers API routes.
7. Starts the rank-tracking cron job.
8. Starts the HTTP server.

---

# 🌐 Backend Base Routes

```text
/api/auth
/api/analysis
/api/rank
```

The root endpoint:

```http
GET /
```

returns:

```text
Server is running
```

---

# 📦 Frontend Dependencies

The frontend uses the following important packages:

```text
react
react-dom
react-router-dom
axios
tailwindcss
@tailwindcss/vite
lucide-react
@icons-pack/react-simple-icons
react-hot-toast
```

Development dependencies include:

```text
vite
typescript
eslint
typescript-eslint
@vitejs/plugin-react
eslint-plugin-react-hooks
eslint-plugin-react-refresh
```

---

# 📦 Backend Dependencies

The backend uses:

```text
@browserbasehq/sdk
@google/genai
bcrypt
cors
dotenv
express
jsonwebtoken
mongoose
node-cron
playwright-core
```

Development:

```text
nodemon
```

---

# 🛠️ Development Tools

The project can be developed using:

* Visual Studio Code
* Node.js
* npm
* Git
* GitHub
* MongoDB / MongoDB Atlas
* Browserbase
* Google GenAI
* Vercel
* Browser Developer Tools
* Playwright

---

# 🔐 Environment Variables

The project requires environment variables for external services and secrets.

Do not commit `.env` files to GitHub.

The repository already ignores `.env`.

---

## Client Environment Variables

Create:

```text
client/.env
```

Add:

```env
VITE_BACKEND_URL=http://localhost:5000
```

For production, use the deployed backend URL:

```env
VITE_BACKEND_URL=https://your-backend-domain.com
```

---

## Server Environment Variables

Create:

```text
server/.env
```

Add:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
BROWSERBASE_API_KEY=your_browserbase_api_key
GEMINI_API_KEY=your_gemini_api_key
```

---

## Environment Variable Explanation

| Variable              | Description                          |
| --------------------- | ------------------------------------ |
| `PORT`                | Port used by the Express server      |
| `MONGODB_URI`         | MongoDB connection string            |
| `JWT_SECRET`          | Secret used to sign JWT tokens       |
| `BROWSERBASE_API_KEY` | Browserbase API key                  |
| `GEMINI_API_KEY`      | Google GenAI API key                 |
| `VITE_BACKEND_URL`    | Backend API URL used by the frontend |

---

# ⚠️ Security Warning

Never publish values such as:

```text
MONGODB_URI
JWT_SECRET
BROWSERBASE_API_KEY
GEMINI_API_KEY
```

inside:

* GitHub
* README files
* Screenshots
* Public frontend code
* Client-side environment variables

Only variables beginning with:

```text
VITE_
```

should be exposed to the Vite frontend.

---

# 💻 Local Development Setup

## Prerequisites

Install:

* Node.js
* npm
* Git
* MongoDB or MongoDB Atlas
* Browserbase account
* Google AI/Gemini API access

---

# 1. Clone the Repository

```bash
git clone https://github.com/anuragjuyal2005/SEO_rank_tracker.git
```

Move into the project:

```bash
cd SEO_rank_tracker
```

---

# 2. Install Frontend Dependencies

```bash
cd client
npm install
```

---

# 3. Configure Frontend Environment

Create:

```text
client/.env
```

Add:

```env
VITE_BACKEND_URL=http://localhost:5000
```

---

# 4. Install Backend Dependencies

Open another terminal.

From the project root:

```bash
cd server
npm install
```

---

# 5. Configure Backend Environment

Create:

```text
server/.env
```

Add:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
BROWSERBASE_API_KEY=your_browserbase_api_key
GEMINI_API_KEY=your_gemini_api_key
```

---

# 6. Start Backend

Development mode:

```bash
npm run server
```

Normal mode:

```bash
npm start
```

The default backend URL is:

```text
http://localhost:5000
```

---

# 7. Start Frontend

Open another terminal:

```bash
cd client
npm run dev
```

Vite will display the local development URL in the terminal.

---

# 🚀 Running the Complete Project

You need two running processes during local development.

### Terminal 1 — Backend

```bash
cd server
npm run server
```

### Terminal 2 — Frontend

```bash
cd client
npm run dev
```

The frontend communicates with the backend using:

```text
VITE_BACKEND_URL
```

---

# 🧪 Frontend Scripts

## Start development server

```bash
npm run dev
```

## Build production application

```bash
npm run build
```

This runs:

```text
TypeScript build
+
Vite production build
```

## Run ESLint

```bash
npm run lint
```

## Preview production build

```bash
npm run preview
```

---

# 🖥️ Backend Scripts

## Start server

```bash
npm start
```

Runs:

```text
node server.js
```

## Development server

```bash
npm run server
```

Runs the backend with:

```text
nodemon server.js
```

---

# 🚀 Deployment

The project contains Vercel configuration for both:

```text
client/
server/
```

The frontend and backend are structured as separate deployable applications.

---

# 🌐 Frontend Deployment

The frontend is located in:

```text
client/
```

The project includes:

```text
client/vercel.json
```

The configuration rewrites incoming frontend paths to the application entry point so React Router routes can work correctly on Vercel.

---

# 🖥️ Backend Deployment

The backend is located in:

```text
server/
```

The project includes:

```text
server/vercel.json
```

The configuration uses the Vercel Node runtime for:

```text
server.js
```

---

# 🔧 Production Frontend Environment

On the frontend deployment platform, configure:

```env
VITE_BACKEND_URL=https://your-deployed-backend-url
```

Do not leave this pointing to:

```text
http://localhost:5000
```

when deploying the frontend.

---

# 🔧 Production Backend Environment

Configure:

```env
PORT=5000
MONGODB_URI=...
JWT_SECRET=...
BROWSERBASE_API_KEY=...
GEMINI_API_KEY=...
```

using the deployment platform's environment-variable settings.

---

# 🗄️ MongoDB Setup

The application expects a MongoDB connection string.

For MongoDB Atlas, the connection string generally looks like:

```text
mongodb+srv://<username>:<password>@<cluster-url>/<database>
```

Set it as:

```env
MONGODB_URI=your_connection_string
```

Make sure the deployment environment is allowed to connect to your MongoDB cluster.

---

# 🌐 Browserbase Setup

The application requires Browserbase for:

* Website rendering
* Website scraping
* Google rank tracking

Create a Browserbase account and obtain an API key.

Configure:

```env
BROWSERBASE_API_KEY=your_api_key
```

Without this variable, browser automation features will not work.

---

# 🤖 Google AI Setup

The application requires a Google GenAI API key for AI-powered SEO analysis.

Configure:

```env
GEMINI_API_KEY=your_api_key
```

The backend initializes:

```text
GoogleGenAI
```

using this key.

---

# ⚠️ Production Architecture Consideration

The current backend starts a `node-cron` job when the Node.js process starts.

This works best on a continuously running server.

Serverless environments may stop and restart processes, so relying entirely on an in-process cron scheduler is not ideal for guaranteed production scheduling.

For a larger production deployment, a dedicated scheduler or background worker system would be a better architecture.

---

# 📊 Complete Data Flow

```text
                        ┌─────────────┐
                        │    User     │
                        └──────┬──────┘
                               │
                               ▼
                     ┌──────────────────┐
                     │ React Frontend   │
                     │ TypeScript/Vite  │
                     └────────┬─────────┘
                              │
                              │ Axios
                              ▼
                     ┌──────────────────┐
                     │ Express REST API │
                     └────────┬─────────┘
                              │
             ┌────────────────┼─────────────────┐
             │                │                 │
             ▼                ▼                 ▼
       ┌───────────┐   ┌─────────────┐   ┌─────────────┐
       │   Auth    │   │ SEO Analysis│   │ Rank Tracker│
       └───────────┘   └──────┬──────┘   └──────┬──────┘
                              │                 │
                              ▼                 ▼
                       ┌────────────┐    ┌────────────┐
                       │ Browserbase│    │ Browserbase│
                       │ Playwright │    │ Playwright │
                       └─────┬──────┘    └──────┬─────┘
                             │                  │
                             ▼                  ▼
                        Target Website      Google Search
                             │                  │
                             ▼                  ▼
                       Scraped SEO Data    Ranking Results
                             │                  │
                             ▼                  │
                       Gemini/Gemma AI          │
                             │                  │
                             └────────┬─────────┘
                                      ▼
                                ┌───────────┐
                                │  MongoDB  │
                                └─────┬─────┘
                                      │
                                      ▼
                              React Dashboard
```

# 🔄 End-to-End SEO Analysis Example

Suppose a user enters:

```text
https://example.com
```

The application performs the following:

```text
User
 │
 ▼
Analyze Page
 │
 ▼
POST /api/analysis/analyze
 │
 ▼
URL validation
 │
 ▼
MongoDB Analysis document created
 │
 ▼
Status = processing
 │
 ▼
Browserbase Session
 │
 ▼
Playwright
 │
 ▼
Open https://example.com
 │
 ▼
Extract:
 ├── Title
 ├── Description
 ├── Canonical
 ├── Robots
 ├── OG tags
 ├── Twitter card
 ├── Viewport
 ├── Charset
 ├── Headings
 ├── Links
 ├── Images
 ├── Word count
 ├── Page size
 └── Load time
 │
 ▼
Send structured data to Gemini/Gemma
 │
 ▼
AI generates:
 ├── Overall score
 ├── SEO score
 ├── Performance score
 ├── Accessibility score
 ├── Best-practices score
 ├── Keywords
 └── Issues
 │
 ▼
Save results to MongoDB
 │
 ▼
Status = completed
 │
 ▼
Frontend displays report
```

---

# 🔄 End-to-End Rank Tracking Example

Suppose the user enters:

```text
Keyword:
best seo tools

Target website:
https://example.com
```

The application performs:

```text
User
 │
 ▼
Rank Tracker
 │
 ▼
POST /api/rank/add
 │
 ▼
Validate keyword + URL
 │
 ▼
Extract:
example.com
 │
 ▼
Create KeywordTracking document
 │
 ▼
Status = checking
 │
 ▼
Browserbase
 │
 ▼
Playwright
 │
 ▼
Open Google
 │
 ▼
Search:
best seo tools
 │
 ▼
Scan Google result pages
 │
 ▼
Extract:
 ├── Position
 ├── URL
 ├── Domain
 ├── Title
 └── Snippet
 │
 ▼
Find target domain
 │
 ▼
Extract competitors
 │
 ▼
Calculate:
 ├── Current position
 ├── Best position
 └── Position change
 │
 ▼
Update ranking history
 │
 ▼
Save MongoDB document
 │
 ▼
Frontend displays ranking
```

---

# 🧮 Position Change Calculation

The backend uses:

```javascript
previousPosition - currentPosition
```

Example:

```text
Previous = 15
Current  = 8

15 - 8 = +7
```

The positive value indicates an improvement.

Another example:

```text
Previous = 5
Current  = 11

5 - 11 = -6
```

The negative value indicates a ranking decrease.

---

# 🏆 Best Position Calculation

Suppose the history is:

```text
Position 20
Position 15
Position 11
Position 8
Position 12
```

The best position is:

```text
8
```

because a smaller Google ranking number represents a better position.

---

# 📅 Daily History Behavior

The application checks whether today's date already exists in `rankHistory`.

If today's entry exists:

```text
Replace today's entry
```

Otherwise:

```text
Create today's entry
```

This avoids duplicate daily records.

---

# 🧩 Backend Service Separation

The backend separates major responsibilities into services.

This makes the application easier to understand and maintain.

```text
scraperService.js
        │
        └── Website data collection

geminiService.js
        │
        └── AI SEO analysis

rankTrackerService.js
        │
        └── Google ranking extraction

keywordTrackingSevice.js
        │
        └── Ranking result persistence
```

---

# 🕷️ Scraper Service Responsibilities

`server/services/scraperService.js`

Responsible for:

* Creating Browserbase session
* Connecting Playwright
* Navigating to website
* Measuring load time
* Extracting metadata
* Extracting headings
* Extracting links
* Extracting images
* Calculating word count
* Calculating HTML size
* Extracting visible page content
* Returning structured data
* Closing browser sessions

---

# 🤖 AI Service Responsibilities

`server/services/geminiService.js`

Responsible for:

* Initializing Google GenAI
* Creating SEO analysis prompt
* Defining structured response schema
* Calling the AI model
* Parsing AI JSON
* Returning SEO analysis results
* Handling AI errors

---

# 🔍 Rank Tracker Service Responsibilities

`server/services/rankTrackerService.js`

Responsible for:

* Creating Browserbase session
* Connecting Playwright
* Opening Google
* Handling Google consent where possible
* Performing keyword searches
* Scanning result pages
* Extracting result URLs
* Extracting domains
* Extracting titles
* Extracting snippets
* Finding target domain
* Calculating ranking position
* Returning competitors

---

# 💾 Keyword Tracking Service Responsibilities

`server/services/keywordTrackingSevice.js`

Responsible for:

* Running ranking checks
* Retrying failed/unusable checks
* Updating current position
* Updating current page
* Updating competitors
* Updating last checked time
* Updating status
* Calculating position change
* Calculating best position
* Updating daily rank history
* Saving the tracking document

---

# 🧭 Controller Architecture

The controllers provide a clean separation between HTTP handling and application services.

---

## Authentication Controller

```text
authController.js
```

Functions:

```text
register()
login()
getUser()
```

---

## Analysis Controller

```text
analysisController.js
```

Functions:

```text
analyzeUrl()
getAnalysis()
getAnalyses()
deleteAnalysis()
```

---

## Rank Controller

```text
rankController.js
```

Functions:

```text
addKeyword()
getKeywords()
getKeyword()
refreshKeyword()
deleteKeyword()
toggleTracking()
```

---

# 🛡️ API Authorization

Analysis APIs always query using:

```text
userId = authenticated user's ID
```

For example, retrieving an analysis uses both:

```text
analysis ID
+
user ID
```

This prevents a logged-in user from retrieving another user's analysis by ID.

The same ownership pattern is used for keyword tracking records.

---

# 🧱 REST API Structure

```text
/api
│
├── /auth
│   ├── POST /register
│   ├── POST /login
│   └── GET  /user
│
├── /analysis
│   ├── POST   /analyze
│   ├── GET    /list
│   ├── GET    /:id
│   └── DELETE /:id
│
└── /rank
    ├── POST   /add
    ├── GET    /list
    ├── GET    /:id
    ├── POST   /:id/refresh
    ├── PUT    /:id/toggle
    └── DELETE /:id
```

---

# 📋 API Authentication Example

For protected endpoints:

```http
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json
```

Example:

```http
GET /api/analysis/list?page=1&limit=10
Authorization: Bearer eyJhbGciOiJIUzI1Ni...
```

---

# 📡 API Error Handling

The backend generally returns JSON responses in the following format:

```json
{
  "success": false,
  "message": "Error message"
}
```

Successful responses generally use:

```json
{
  "success": true
}
```

and include the requested data.

---

# ⚠️ URL Validation

The backend uses JavaScript's built-in `URL` class.

The user can enter:

```text
example.com
```

and the backend converts it to:

```text
https://example.com
```

if no protocol is supplied.

Invalid URLs return:

```json
{
  "success": false,
  "message": "Invalid URL format"
}
```

---

# 🔐 Duplicate Rank Tracking Protection

Before creating a keyword tracking record, the backend checks whether the user is already tracking the same:

```text
keyword
+
domain
```

A unique compound MongoDB index provides additional protection against duplicates.

---

# 🎨 UI Features

The frontend contains a polished SEO dashboard experience.

---

## Landing Page

The landing page includes:

* Brand identity
* Hero section
* Quick analysis input
* Feature cards
* How-it-works section
* Pricing section
* Footer
* Responsive navigation

---

# 🚀 Quick Analyze

The landing page includes a URL input.

When submitted, the frontend navigates to:

```text
/analyze?url=<encoded-url>
```

The Analyze page reads the URL from the query string and can begin analysis.

---

# 📊 Dashboard

The dashboard provides a central location for authenticated users.

It includes:

* User information
* Recent analysis information
* Average score calculation
* Quick website analysis
* Navigation to detailed reports
* Rank tracking access

---

# 📑 Report Interface

The report interface organizes SEO information into readable sections.

It uses reusable components such as:

```text
ScoreGauge
IssueCard
```

to display:

* Scores
* Issues
* Recommendations
* SEO data

---

# 📈 Ranking Detail Interface

The ranking detail page displays:

* Keyword
* Target domain
* Current ranking
* Best ranking
* Position change
* Current ranking page
* Ranking history
* Competitors

A Canvas element is used for the ranking-history visualization.

---

# 🔔 Notifications

The frontend uses:

```text
react-hot-toast
```

for user notifications such as:

* Successful actions
* Errors
* Login results
* Registration results
* Rank tracking operations
* Analysis operations

---

# 🌀 Loading States

The application provides loading states while:

* Authentication is being initialized
* Analysis is running
* Rankings are being checked
* Data is being loaded
* Reports are being fetched

---

# 📱 Mobile Navigation

The Navbar includes a mobile navigation menu.

On mobile devices:

```text
Desktop navigation
        ↓
Mobile menu
```

The menu includes:

* User information
* Navigation links
* Login/logout actions
* Theme toggle

---

# 🌓 Theme Persistence

When a user selects a theme, it is stored locally.

Storage key:

```text
rankpilot-theme
```

Supported values:

```text
light
dark
system
```

---

# 🎨 Styling System

The project uses Tailwind CSS 4 and custom CSS variables.

The CSS defines variables for:

```text
background
foreground
card
border
muted
muted-foreground
primary
primary-dark
accent
success
warning
danger
glass-bg
glass-border
```

This makes the UI theme-aware.

---

# ✨ Visual Components

The UI contains:

* Gradient text
* Glass-style cards
* Animated background wave
* Dot-pattern backgrounds
* Score gauges
* Severity badges
* Responsive cards
* Hover transitions
* Custom scrollbar
* Dark-mode support

---

# 📊 Score Gauge

The reusable `ScoreGauge` component uses SVG circles.

The gauge:

1. Calculates the circumference.
2. Converts the score into progress.
3. Calculates the stroke offset.
4. Animates the progress.
5. Displays the score in the center.

Color thresholds:

```text
80+  → Green
50+  → Orange
Below 50 → Red
```

---

# 🏠 Home Page Content

The landing page advertises features including:

* SEO Score
* Performance
* Best Practices
* Accessibility
* Keyword Analysis
* Actionable Fixes

The "How It Works" section describes:

```text
01 — Enter Your URL
02 — AI Scans Your Site
03 — Get Your Report
```

---

# 💳 Pricing UI

The current frontend displays two pricing cards:

## Free

```text
$0/month
```

Displayed features:

* 5 analyses per day
* Full SEO report
* Keyword analysis
* Issue detection
* Export results

## Pro

```text
$19/month
```

Displayed features:

* Unlimited analyses
* Priority processing
* Competitor analysis
* Historical tracking
* API access
* Email reports

The current repository does **not** contain a payment gateway or complete subscription billing implementation. The pricing section is currently a frontend presentation.

---

# ⚠️ Important Note About Marketing Claims

Some landing-page feature descriptions are broader than what is currently implemented in the backend.

For example, the UI mentions concepts such as:

```text
50+ ranking factors
Core Web Vitals
ARIA
contrast checks
API access
email reports
export results
```

The current backend implementation specifically collects and analyzes the fields documented in the scraper and AI sections of this README.

Therefore, the implemented functionality should be understood from the actual source code rather than only the landing-page marketing text.

---

# 🧪 Testing the Application

A basic manual testing workflow is recommended.

---

## Authentication Test

```text
1. Open application
2. Register
3. Confirm dashboard opens
4. Logout
5. Login again
6. Refresh browser
7. Confirm authenticated session remains
```

---

## SEO Analysis Test

```text
1. Login
2. Open Analyze
3. Enter a public URL
4. Start analysis
5. Wait for processing
6. Open report
7. Verify score
8. Verify metadata
9. Verify headings
10. Verify links
11. Verify images
12. Verify keywords
13. Verify issues
14. Open History
15. Verify saved analysis
```

---

## Rank Tracking Test

```text
1. Login
2. Open Rank Tracker
3. Add keyword
4. Add target website
5. Wait for initial rank check
6. Verify current position
7. Open keyword detail
8. Verify competitors
9. Verify ranking history
10. Manually refresh
11. Verify updated status
12. Toggle tracking
13. Delete tracking
```

---

# 🐞 Common Issues

## Backend Cannot Connect to MongoDB

Check:

```env
MONGODB_URI
```

Also verify:

* MongoDB cluster is running.
* Network access allows the deployment/server.
* Username and password are correct.
* Connection string starts with `mongodb://` or `mongodb+srv://`.

---

## Browserbase Error

If browser automation fails, verify:

```env
BROWSERBASE_API_KEY
```

Also verify the Browserbase account/API key is active.

---

## AI Analysis Error

Verify:

```env
GEMINI_API_KEY
```

and confirm that the configured model/API access is available.

---

## Frontend Cannot Reach Backend

Check:

```env
VITE_BACKEND_URL
```

For local development:

```env
VITE_BACKEND_URL=http://localhost:5000
```

For production:

```env
VITE_BACKEND_URL=https://your-backend-domain.com
```

---

## Google Ranking Not Found

A `null` ranking does not necessarily mean the website has no Google ranking.

Possible reasons include:

* Website is outside the scanned range.
* Google returned different results.
* Search location differs.
* Google changed its result structure.
* Google showed anti-bot/CAPTCHA content.
* Target domain matching did not detect the result.
* Search results changed between requests.

---

# ⚠️ Google Search Limitations

Google search results are dynamic.

Results can change because of:

* Location
* Language
* Personalization
* Search history
* Device
* Google experiments
* Algorithm updates
* SERP layout changes
* Anti-bot mechanisms

The current rank tracker should therefore be treated as an automated ranking approximation rather than a guaranteed universal ranking measurement.

---

# 🌍 Current Search Region

The rank tracker explicitly uses:

```text
hl=en
gl=us
```

Therefore, rankings are currently oriented toward:

```text
English
United States
```

A future version could support location-specific tracking.

---

# 🔄 Retry and Reliability Mechanisms

The project includes several reliability mechanisms.

### SEO scraping

* Navigation timeout
* Browser cleanup
* Error handling

### Google rank tracking

* Up to two rank-check attempts
* Result selector retries
* Page reload retries
* Navigation timeout
* Browser cleanup
* Random delays between searches

---

# 🧹 Browser Cleanup

Browser sessions are explicitly closed after processing.

The project also attempts to close the browser during errors.

This is important because browser sessions are external resources and should not remain open unnecessarily.

---

# 🧱 Code Organization

The project follows a layered backend structure:

```text
Route
  ↓
Middleware
  ↓
Controller
  ↓
Service
  ↓
Model / External API
```

Example:

```text
POST /api/analysis/analyze
        ↓
analysisRoutes.js
        ↓
auth.js
        ↓
analysisController.js
        ↓
scraperService.js
        ↓
geminiService.js
        ↓
Analysis.js
        ↓
MongoDB
```

---

# 🧠 Why Browserbase + Playwright?

Traditional HTTP requests may not fully represent a modern JavaScript website.

Many websites use:

* Client-side rendering
* JavaScript
* Dynamic content
* Browser-dependent DOM

Using Browserbase + Playwright allows the project to inspect a rendered page.

The same browser automation architecture is reused for Google ranking checks.

---

# 🧠 Why AI Is Used?

The scraper can collect objective technical information, but determining:

```text
What is wrong?
How important is it?
What should the developer fix?
```

requires interpretation.

The AI receives the structured website data and converts it into:

```text
Scores
+
Keywords
+
Issues
+
Recommendations
```

This makes the application more useful than a raw HTML scraper.

---

# 🧠 AI + Traditional Automation Architecture

One of the main technical ideas behind this project is:

```text
Traditional Browser Automation
             +
Structured Data Extraction
             +
AI Reasoning
```

Instead of sending a website URL directly to an AI model, the application first gathers concrete technical information from the website.

Then the AI evaluates the collected information.

---

# 🛡️ Security Practices

The project currently implements:

* JWT authentication
* bcrypt password hashing
* Protected API routes
* Protected frontend routes
* User ownership checks
* Environment variables for secrets
* CORS middleware
* Password exclusion from `/api/auth/user`

---

# 🔐 User Data Isolation

Analysis queries use:

```text
userId
```

to ensure users can only access their own analyses.

Rank tracking queries similarly use:

```text
userId
```

to ensure users only access their own tracking records.

---

# ⚠️ Additional Security Improvements for Production

For a more hardened production system, consider adding:

* API rate limiting
* Request validation
* Helmet/security headers
* Stricter CORS configuration
* Refresh-token architecture
* Account lockout protection
* Password policy enforcement
* Audit logging
* API usage limits
* Background job authentication
* Monitoring and alerting

---

# 📦 `.gitignore`

The repository ignores sensitive and generated files including:

```text
.env
node_modules
dist
logs
*.log
```

and common IDE/system files.

This helps prevent credentials and generated dependencies from being committed.

---

# 🚀 Deployment Architecture

A typical deployment can be structured as:

```text
                    GitHub
                      │
                      ▼
               ┌─────────────┐
               │   Vercel    │
               └──────┬──────┘
                      │
          ┌───────────┴───────────┐
          │                       │
          ▼                       ▼
    React Frontend          Express Backend
          │                       │
          │                       ├── MongoDB
          │                       │
          │                       ├── Browserbase
          │                       │
          │                       └── Google GenAI
          │
          ▼
        User
```

---

# 📁 Vercel Configuration

The repository contains:

```text
client/vercel.json
server/vercel.json
```

The frontend configuration provides SPA rewriting for React Router.

The backend configuration specifies the Node server entry point for Vercel.

---

# ⚠️ Serverless Cron Consideration

The backend currently starts:

```text
node-cron
```

inside the Node process.

On a traditional always-running server:

```text
Node process
     ↓
Cron stays active
     ↓
Daily rank tracking runs
```

On a serverless environment:

```text
Function starts
     ↓
Function may stop
     ↓
Cron process may not remain active
```

For reliable production scheduling, a dedicated scheduler such as a platform cron service or background worker is recommended.

---

# 📊 Database Relationship Overview

```text
User
 │
 ├───────────────┐
 │               │
 ▼               ▼
Analysis    KeywordTracking
 │               │
 │               ├── rankHistory
 │               │
 │               └── competitors
 │
 ├── categories
 ├── metadata
 ├── headings
 ├── links
 ├── images
 ├── keywords
 └── issues
```

---

# 📈 Analysis Data Lifecycle

```text
Created
   ↓
processing
   ↓
Scraping
   ↓
AI analysis
   ↓
MongoDB update
   ↓
completed
```

If an error occurs:

```text
processing
   ↓
failed
```

---

# 📈 Rank Tracking Data Lifecycle

```text
Created
   ↓
checking
   ↓
Google search
   ↓
Result extraction
   ↓
Database update
   ↓
completed
```

If the rank check fails:

```text
checking
   ↓
failed
```

---

# 📋 Example Analysis Record

Conceptually, a stored analysis resembles:

```json
{
  "userId": "USER_ID",
  "url": "https://example.com",
  "overallScore": 82,
  "categories": {
    "seo": 85,
    "performance": 78,
    "accessibility": 88,
    "bestPractices": 80
  },
  "metaData": {
    "title": "Example Website",
    "description": "Example description",
    "canonical": "https://example.com/",
    "robots": "",
    "ogTitle": "Example Website",
    "ogDescription": "",
    "ogImage": "",
    "twitterCard": "",
    "viewport": "width=device-width, initial-scale=1",
    "charset": "UTF-8"
  },
  "headings": {
    "h1": 1,
    "h2": 4,
    "h3": 5,
    "h4": 0,
    "h5": 0,
    "h6": 0,
    "h1Texts": [
      "Example Website"
    ]
  },
  "links": {
    "internal": 20,
    "external": 5,
    "broken": 0,
    "total": 25
  },
  "images": {
    "total": 10,
    "missingAlt": 1,
    "withAlt": 9
  },
  "keywords": [
    {
      "word": "example",
      "count": 15,
      "density": 3.2
    }
  ],
  "issues": [],
  "loadTime": 1250,
  "pageSize": 500000,
  "wordCount": 650,
  "status": "completed"
}
```

---

# 📋 Example Keyword Tracking Record

Conceptually:

```json
{
  "userId": "USER_ID",
  "keyword": "best seo tools",
  "url": "https://example.com",
  "domain": "example.com",
  "currentPosition": 8,
  "currentPage": 1,
  "bestPosition": 5,
  "positionChange": 3,
  "active": true,
  "status": "completed",
  "rankHistory": [
    {
      "date": "2026-08-07T00:00:00.000Z",
      "position": 8,
      "page": 1,
      "title": "Example Website",
      "snippet": "Example search result..."
    }
  ],
  "competitors": [
    {
      "position": 1,
      "url": "https://competitor.com",
      "domain": "competitor.com",
      "title": "Competitor Website",
      "snippet": "Competitor description..."
    }
  ]
}
```

---

# 🧠 Technical Concepts Demonstrated

This project demonstrates practical knowledge of:

## Frontend Development

* React
* TypeScript
* Component architecture
* React Router
* Context API
* Axios
* Form handling
* API polling
* Responsive UI
* Tailwind CSS
* Dark mode
* SVG visualization
* Canvas chart rendering

## Backend Development

* Node.js
* Express
* REST APIs
* Middleware
* Controllers
* Services
* Mongoose
* MongoDB
* JWT
* bcrypt
* Background tasks
* Cron scheduling

## AI Development

* GenAI SDK
* Prompt engineering
* Structured JSON responses
* Schema-based AI output
* AI-assisted SEO analysis

## Automation

* Browserbase
* Playwright
* CDP
* Browser automation
* Search result extraction
* Web scraping

## DevOps / Deployment

* Environment variables
* Git
* GitHub
* Vercel
* Frontend/backend deployment
* SPA routing configuration

---

# 💡 What Makes This Project Different

Rank Pilot is not only a CRUD application.

It combines several systems:

```text
Authentication
      +
Database
      +
REST APIs
      +
Browser Automation
      +
Web Scraping
      +
AI
      +
SEO Analysis
      +
Google Rank Tracking
      +
Background Processing
      +
Scheduled Jobs
      +
Responsive UI
```

This makes the project a practical example of integrating multiple modern web-development technologies into one full-stack application.

---

# 🚧 Current Limitations

The following limitations exist in the current implementation.

## 1. Google Search Variability

Google results are dynamic and can change based on:

* Location
* Language
* Personalization
* Search algorithm
* SERP layout
* Anti-bot systems

---

## 2. Search Depth

The rank tracker currently scans up to approximately:

```text
50 results
```

It does not provide unlimited search-depth tracking.

---

## 3. Google Region

The current implementation uses:

```text
gl=us
hl=en
```

so it is not yet a fully configurable worldwide/local rank tracker.

---

## 4. Full Website Crawling

The current SEO analyzer analyzes the submitted page.

It does not currently perform a complete multi-page website crawl.

---

## 5. Broken Link Detection

The Analysis schema contains:

```text
broken
```

under links, but the current scraper does not actively test every link to determine whether it is broken.

---

## 6. Core Web Vitals

The landing page references Core Web Vitals, but the current scraper does not implement a complete Core Web Vitals measurement system.

---

## 7. Accessibility Audit

The application has an accessibility score category, but the current scraper does not implement a full WCAG/ARIA/contrast accessibility engine.

---

## 8. Payment System

The pricing UI displays Free and Pro plans, but the repository does not contain a payment gateway or complete subscription-billing system.

---

## 9. Email Reports

Email reports are advertised in the pricing UI, but an email delivery service is not implemented in the current repository.

---

## 10. API Access

The Pro pricing card mentions API access, but a public customer-facing API-key management system is not implemented in the current repository.

---

## 11. Export

The UI mentions export functionality, but a complete production export pipeline is not present in the current backend implementation.

---

## 12. Cron on Serverless Platforms

The current cron system runs inside the Node process, which may not be reliable on purely serverless execution environments.

---

# 🚀 Future Improvements

Possible future improvements include:

## SEO Features

* Full website crawler
* Sitemap.xml analysis
* robots.txt analysis
* Broken link checking
* Redirect-chain detection
* Structured-data/schema analysis
* Canonical conflict detection
* Duplicate metadata detection
* Open Graph validation
* Twitter Card validation
* Image size analysis
* Image format analysis
* More detailed technical SEO checks

---

## Performance

* Real Core Web Vitals
* Largest Contentful Paint
* First Input Delay / Interaction to Next Paint
* Cumulative Layout Shift
* Resource waterfall analysis
* JavaScript bundle analysis
* CSS analysis
* Compression analysis

---

## Rank Tracking

* Country-specific tracking
* City-specific tracking
* Device-specific tracking
* Mobile vs desktop ranking
* Multiple search engines
* Larger ranking depth
* SERP feature detection
* Featured snippet tracking
* Local pack tracking
* Image search tracking
* Ranking alerts

---

## AI

* More advanced SEO recommendations
* Content rewriting suggestions
* SEO title generation
* Meta description generation
* Content gap analysis
* Competitor content analysis
* AI-generated optimization plans
* Natural-language SEO reports

---

## User Features

* User profile management
* Password reset
* Email verification
* Subscription billing
* Usage limits
* Team accounts
* Project/workspace support
* API key management
* Email reports
* PDF exports
* CSV exports

---

## Infrastructure

* Background job queues
* Redis
* Dedicated workers
* Scheduled cloud jobs
* Monitoring
* Logging
* Error tracking
* Automated tests
* CI/CD
* Rate limiting

---

# 🏆 Production-Ready Improvements

For a production-scale version, the following architecture would be recommended:

```text
                         React
                           │
                           ▼
                    API Gateway
                           │
                           ▼
                    Express API
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
           MongoDB       Redis       Auth
                           │
                           ▼
                       Job Queue
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
         SEO Worker    Rank Worker    AI Worker
             │             │             │
             ▼             ▼             ▼
       Browserbase     Browserbase    Google AI
```

This would separate expensive browser and AI tasks from normal API requests.

---

# 🧪 Recommended Testing Strategy

A future testing setup could include:

## Unit Tests

Test:

* URL validation
* Domain extraction
* Position-change calculations
* Score formatting
* Authentication helpers

## Integration Tests

Test:

* Auth APIs
* Analysis APIs
* Rank APIs
* MongoDB integration

## End-to-End Tests

Test:

```text
Register
   ↓
Login
   ↓
Analyze website
   ↓
View report
   ↓
Add keyword
   ↓
View ranking
```

---

# 📊 Performance Considerations

The application performs several resource-intensive operations:

```text
Browser creation
Website rendering
Google searches
AI requests
MongoDB writes
```

Therefore, scaling should consider:

* Browser session limits
* API quotas
* AI token usage
* Google search restrictions
* Concurrent requests
* Database connection limits
* Background processing

---

# 💰 External Service Dependencies

The main external services are:

| Service                 | Used For            |
| ----------------------- | ------------------- |
| MongoDB / MongoDB Atlas | Persistent database |
| Browserbase             | Cloud browsers      |
| Google GenAI            | AI SEO analysis     |
| Google Search           | Keyword ranking     |
| Vercel                  | Deployment          |

---

# 🔄 Dependency Relationship

```text
Frontend
   │
   └── Backend API
          │
          ├── MongoDB
          │
          ├── Browserbase
          │       └── Playwright
          │
          └── Google GenAI
```

Rank tracking additionally uses:

```text
Browserbase
    ↓
Playwright
    ↓
Google Search
```

---

# 🧠 Why MongoDB?

MongoDB is suitable for this project because SEO reports and ranking records contain nested structures.

For example:

```text
Analysis
 ├── categories
 ├── metadata
 ├── headings
 ├── links
 ├── images
 ├── keywords[]
 └── issues[]
```

MongoDB's document structure naturally fits this type of data.

---

# 🧠 Why Mongoose?

Mongoose provides:

* Schema definitions
* Validation
* Models
* Query helpers
* MongoDB integration
* Compound indexes
* Timestamps

The project uses Mongoose to define:

```text
User
Analysis
KeywordTracking
```

---

# 🧠 Why React?

React allows the UI to be divided into reusable components.

Examples:

```text
Navbar
ScoreGauge
IssueCard
AnalysesCard
Loading
ProtectedRoute
```

This improves maintainability and allows different pages to reuse common UI functionality.

---

# 🧠 Why TypeScript?

TypeScript is used in the frontend to provide:

* Static typing
* Better editor support
* Component prop typing
* API data typing
* Safer refactoring

The backend currently uses JavaScript.

---

# 🧠 Why Vite?

Vite provides:

* Fast development server
* Fast hot module replacement
* Production bundling
* TypeScript integration
* Modern frontend build pipeline

---

# 🧠 Why Tailwind CSS?

Tailwind provides:

* Responsive utility classes
* Rapid UI development
* Consistent spacing
* Dark-mode support
* Responsive breakpoints
* Component styling

The project additionally defines custom CSS variables for theming.

---

# 🧠 Why Express?

Express provides a lightweight REST API layer for:

* Authentication
* SEO analysis
* Rank tracking
* MongoDB communication
* Middleware
* Error handling

---

# 🧠 Why JWT?

JWT allows the frontend and backend to maintain authenticated sessions without storing server-side session state.

The token contains the user ID and is valid for:

```text
30 days
```

according to the current backend implementation.

---

# 🧠 Why bcrypt?

Passwords must not be stored in plain text.

bcrypt hashes the password before storing it and securely compares login credentials.

---

# 🧠 Why node-cron?

The project needs repeated automated ranking checks.

`node-cron` provides a simple scheduled task mechanism.

The current schedule is:

```text
Every day at 06:00
```

---

# 🧠 Why Browserbase?

Browserbase provides cloud browser infrastructure.

This avoids requiring the backend deployment environment to maintain a local browser installation.

---

# 🧠 Why Playwright?

Playwright allows the backend to:

* Navigate websites
* Wait for pages
* Execute JavaScript
* Read the DOM
* Extract search results
* Automate browser interactions

---

# 🧠 Why Google GenAI?

Google GenAI provides access to the AI model used for interpreting scraped SEO data.

The project uses structured JSON output to make AI results easier to store and display.

---

# 📌 Important Implementation Details

## URL Normalization

The application accepts URLs with or without:

```text
http://
https://
```

If a protocol is missing, it adds:

```text
https://
```

---

## Domain Normalization

For ranking:

```text
www.example.com
```

becomes:

```text
example.com
```

and is converted to lowercase.

---

## Ranking Statuses

```text
pending
checking
completed
failed
```

---

## Analysis Statuses

```text
pending
processing
completed
failed
```

---

# 🧭 Application Navigation

The normal user journey is:

```text
Landing Page
     ↓
Register / Login
     ↓
Dashboard
     ├── Analyze
     │     ↓
     │   Report
     │
     ├── History
     │
     └── Rank Tracker
           ↓
        Rank Detail
```

---

# 🔐 Authentication Navigation

Unauthenticated:

```text
/
├── /login
└── /register
```

Authenticated:

```text
/dashboard
/analyze
/report/:id
/history
/rank-tracker
/rank/:id
```

If a user attempts to open a protected route without authentication:

```text
Protected route
      ↓
No token
      ↓
Redirect to /login
```

---

# 🧑‍💻 Development Workflow

A typical development workflow is:

```text
1. Start MongoDB
2. Configure environment variables
3. Start backend
4. Start frontend
5. Register/login
6. Test SEO analyzer
7. Test rank tracker
8. Inspect MongoDB data
9. Run lint
10. Run production build
11. Deploy
```

---

# 📝 Code Quality Structure

The backend avoids putting all functionality inside one file.

Instead:

```text
Routes
Controllers
Services
Models
Middleware
Cron
Config
```

This separation makes it easier to:

* Debug
* Extend
* Test
* Maintain
* Add new features

---

# 📚 Repository Documentation

The repository also contains:

```text
client/CONTRIBUTING.md
client/CODE_OF_CONDUCT.md
client/LICENSE.md
```

These files provide project contribution, community, and licensing information.

---

# 📜 License

The repository includes:

```text
client/LICENSE.md
```

Please refer to that file for the exact license terms applicable to the project.

---

# 🤝 Contributing

Contributions are welcome.

A typical contribution workflow is:

```text
Fork repository
      ↓
Create feature branch
      ↓
Make changes
      ↓
Test changes
      ↓
Run lint/build
      ↓
Commit
      ↓
Push
      ↓
Create Pull Request
```

Please read:

```text
client/CONTRIBUTING.md
```

before contributing.

---

# 🧑‍🤝‍🧑 Code of Conduct

Please review:

```text
client/CODE_OF_CONDUCT.md
```

before participating in the project.

---

# 🐛 Reporting Issues

When reporting an issue, include:

* What you were trying to do
* What happened
* Expected behavior
* Actual behavior
* Browser/device information
* Relevant console error
* Backend error if applicable
* Steps to reproduce

Never include:

```text
API keys
Passwords
JWT secrets
MongoDB credentials
Private environment variables
```

in an issue.

---

# 📊 Project Capability Summary

| Capability                      | Status            |
| ------------------------------- | ----------------- |
| React frontend                  | ✅ Implemented     |
| TypeScript                      | ✅ Implemented     |
| Vite                            | ✅ Implemented     |
| Tailwind CSS                    | ✅ Implemented     |
| Responsive UI                   | ✅ Implemented     |
| Dark/light theme                | ✅ Implemented     |
| JWT authentication              | ✅ Implemented     |
| bcrypt password hashing         | ✅ Implemented     |
| MongoDB                         | ✅ Implemented     |
| Mongoose                        | ✅ Implemented     |
| SEO page scraping               | ✅ Implemented     |
| Browserbase                     | ✅ Implemented     |
| Playwright                      | ✅ Implemented     |
| Gemini/Gemma AI analysis        | ✅ Implemented     |
| SEO score                       | ✅ Implemented     |
| Keyword extraction              | ✅ Implemented     |
| SEO issue detection             | ✅ Implemented     |
| Analysis history                | ✅ Implemented     |
| Google rank tracking            | ✅ Implemented     |
| Competitor extraction           | ✅ Implemented     |
| Ranking history                 | ✅ Implemented     |
| Manual rank refresh             | ✅ Implemented     |
| Active/inactive tracking        | ✅ Implemented     |
| Daily cron tracking             | ✅ Implemented     |
| Payment gateway                 | ❌ Not implemented |
| Subscription billing            | ❌ Not implemented |
| Email reports                   | ❌ Not implemented |
| Full website crawler            | ❌ Not implemented |
| Full Core Web Vitals engine     | ❌ Not implemented |
| Full accessibility audit engine | ❌ Not implemented |
| Dedicated serverless scheduler  | ❌ Not implemented |
| Public API key system           | ❌ Not implemented |

---

# 🌟 Project Highlights

```text
🚀 Full-stack SEO platform
⚛️ React + TypeScript
⚡ Vite
🎨 Tailwind CSS
🟢 Node.js
🚂 Express.js
🍃 MongoDB + Mongoose
🔐 JWT Authentication
🔒 bcrypt Password Hashing
🌐 Browserbase
🎭 Playwright
🤖 Google GenAI / Gemma
🔎 Google Rank Tracking
📊 SEO Analytics
🔑 Keyword Analysis
🏆 Competitor Detection
📈 Ranking History
⏰ Automated Cron Tracking
🌓 Dark/Light/System Theme
📱 Responsive Design
☁️ Vercel Deployment
```

---

# 📌 Resume-Ready Project Description

If you want to describe this project on a resume:

> **Rank Pilot — AI-Powered SEO Analyzer & Google Rank Tracker**
> Built a full-stack SEO platform using React, TypeScript, Node.js, Express, MongoDB, Browserbase, Playwright, and Google GenAI. Implemented JWT authentication, browser-based SEO data extraction, AI-generated SEO scoring and recommendations, keyword analysis, Google ranking tracking, competitor detection, ranking history, and scheduled background rank checks.

---

# 💼 Technical Resume Keywords

```text
React
TypeScript
Node.js
Express.js
MongoDB
Mongoose
JWT
bcrypt
REST API
Tailwind CSS
Vite
Browserbase
Playwright
Web Scraping
Browser Automation
Google GenAI
Gemma
Prompt Engineering
SEO Analytics
Google Rank Tracking
Cron Jobs
Background Processing
Vercel
Git
GitHub
```

# 🚀 Quick Start

If you already have the required services configured, the fastest way to run the project is:

```bash
# Clone repository
git clone https://github.com/anuragjuyal2005/SEO_rank_tracker.git

# Enter project
cd SEO_rank_tracker
```

### Install frontend dependencies

```bash
cd client
npm install
```

### Create frontend environment file

```text
client/.env
```

```env
VITE_BACKEND_URL=http://localhost:5000
```

### Start frontend

```bash
npm run dev
```

---

### Install backend dependencies

Open another terminal:

```bash
cd SEO_rank_tracker/server
npm install
```

### Create backend environment file

```text
server/.env
```

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
BROWSERBASE_API_KEY=your_browserbase_api_key
GEMINI_API_KEY=your_gemini_api_key
```

### Start backend

```bash
npm run server
```

---

# 🗺️ Complete Project Map

```text
SEO_rank_tracker/
│
├── client/                              # React frontend
│   │
│   ├── public/
│   │   └── favicon.svg
│   │
│   ├── src/
│   │   │
│   │   ├── assets/
│   │   │   └── assets.tsx
│   │   │
│   │   ├── components/
│   │   │   ├── home/
│   │   │   │   ├── Features.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   ├── Hero.tsx
│   │   │   │   ├── HowItWorks.tsx
│   │   │   │   └── Pricing.tsx
│   │   │   │
│   │   │   ├── AnalysesCard.tsx
│   │   │   ├── IssueCard.tsx
│   │   │   ├── Loading.tsx
│   │   │   ├── Navbar.tsx
│   │   │   ├── ProtectedRoute.tsx
│   │   │   └── ScoreGauge.tsx
│   │   │
│   │   ├── context/
│   │   │   ├── AppContext.tsx
│   │   │   └── ThemeContext.tsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Analyze.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── History.tsx
│   │   │   ├── Home.tsx
│   │   │   ├── Login.tsx
│   │   │   ├── RankDetail.tsx
│   │   │   ├── RankTracker.tsx
│   │   │   └── Report.tsx
│   │   │
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   │
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.ts
│   ├── vercel.json
│   ├── tsconfig.json
│   ├── tsconfig.app.json
│   ├── tsconfig.node.json
│   ├── eslint.config.js
│   ├── CONTRIBUTING.md
│   ├── CODE_OF_CONDUCT.md
│   └── LICENSE.md
│
├── server/                              # Node/Express backend
│   │
│   ├── config/
│   │   └── db.js                       # MongoDB connection
│   │
│   ├── controllers/
│   │   ├── analysisController.js        # SEO analysis API logic
│   │   ├── authController.js            # Authentication logic
│   │   └── rankController.js            # Rank tracker API logic
│   │
│   ├── cron/
│   │   └── rankTrackingCron.js          # Daily scheduled tracking
│   │
│   ├── middleware/
│   │   └── auth.js                      # JWT authentication
│   │
│   ├── models/
│   │   ├── Analysis.js                  # SEO analysis schema
│   │   ├── User.js                      # User schema
│   │   └── keywordTracking.js           # Rank tracking schema
│   │
│   ├── routes/
│   │   ├── analysisRoutes.js            # /api/analysis
│   │   ├── authRoutes.js                # /api/auth
│   │   └── rankRoutes.js                # /api/rank
│   │
│   ├── services/
│   │   ├── geminiService.js             # AI SEO analysis
│   │   ├── keywordTrackingSevice.js     # Rank result persistence
│   │   ├── rankTrackerService.js        # Google ranking extraction
│   │   └── scraperService.js            # Website SEO scraper
│   │
│   ├── server.js                        # Backend entry point
│   ├── package.json
│   ├── package-lock.json
│   └── vercel.json
│
└── .gitignore
```

---

# 🧩 File-by-File Responsibility

## Frontend

### `client/src/main.tsx`

The main React entry point.

It initializes:

```text
BrowserRouter
ThemeProvider
AppProvider
App
```

---

### `client/src/App.tsx`

Defines:

* Application routes
* Public routes
* Protected routes
* Navbar visibility
* Loading state
* Toast notifications

---

### `client/src/index.css`

Contains:

* Tailwind import
* Theme variables
* Dark-mode variables
* Fonts
* Glass styling
* Gradients
* Animations
* Score classes
* Severity classes
* Background patterns
* Scrollbar styling

---

### `client/src/context/AppContext.tsx`

Handles:

* Authentication
* JWT token
* Current user
* Axios instance
* Login
* Register
* Logout
* User loading

---

### `client/src/context/ThemeContext.tsx`

Handles:

* Theme state
* Theme persistence
* Light mode
* Dark mode
* System mode

---

### `client/src/components/Navbar.tsx`

Handles:

* Branding
* Navigation
* User information
* Login/logout
* Theme toggle
* Mobile menu

---

### `client/src/components/ProtectedRoute.tsx`

Protects authenticated routes.

---

### `client/src/components/ScoreGauge.tsx`

Displays circular SEO scores.

---

### `client/src/components/IssueCard.tsx`

Displays individual SEO issues and recommendations.

---

### `client/src/components/AnalysesCard.tsx`

Displays analysis summary cards.

---

### `client/src/components/Loading.tsx`

Provides loading UI.

---

### `client/src/pages/Home.tsx`

Landing page.

---

### `client/src/pages/Login.tsx`

Handles both login and registration interfaces.

---

### `client/src/pages/Dashboard.tsx`

Authenticated dashboard.

---

### `client/src/pages/Analyze.tsx`

Starts SEO analysis and monitors its progress.

---

### `client/src/pages/Report.tsx`

Displays detailed SEO report.

---

### `client/src/pages/History.tsx`

Displays previous analysis records.

---

### `client/src/pages/RankTracker.tsx`

Displays and manages tracked keywords.

---

### `client/src/pages/RankDetail.tsx`

Displays detailed ranking data and history.

---

### `client/src/components/home/Hero.tsx`

Contains:

* Hero headline
* URL input
* Quick analysis navigation
* Product messaging

---

### `client/src/components/home/Features.tsx`

Displays product feature cards.

---

### `client/src/components/home/HowItWorks.tsx`

Displays the three-step product workflow.

---

### `client/src/components/home/Pricing.tsx`

Displays Free and Pro pricing UI.

---

### `client/src/components/home/Footer.tsx`

Displays footer navigation and copyright information.

---

### `client/src/assets/assets.tsx`

Contains:

* Feature data
* How-it-works data
* Footer link data
* Home wave SVG
* Dummy analysis data used by the frontend

---

# 🖥️ Backend File Responsibilities

### `server/server.js`

Main backend entry point.

Responsible for:

```text
Express
CORS
JSON parsing
MongoDB initialization
Routes
Cron startup
HTTP server
```

---

### `server/config/db.js`

Connects Mongoose to MongoDB.

---

### `server/middleware/auth.js`

Verifies JWT tokens.

---

### `server/controllers/authController.js`

Authentication controller.

---

### `server/controllers/analysisController.js`

SEO analysis controller.

---

### `server/controllers/rankController.js`

Keyword rank tracking controller.

---

### `server/services/scraperService.js`

Browser-based website scraper.

---

### `server/services/geminiService.js`

AI SEO analysis service.

---

### `server/services/rankTrackerService.js`

Google rank detection service.

---

### `server/services/keywordTrackingSevice.js`

Ranking persistence and statistics service.

---

### `server/cron/rankTrackingCron.js`

Automated daily rank tracker.

---

# 📊 Feature-to-Technology Mapping

| Feature            | Technologies                                          |
| ------------------ | ----------------------------------------------------- |
| Login/Register     | React, Express, JWT, bcrypt, MongoDB                  |
| SEO analysis       | React, Express, Browserbase, Playwright, Gemini/Gemma |
| SEO scraping       | Browserbase, Playwright                               |
| AI scoring         | Google GenAI / Gemma                                  |
| Keyword extraction | AI                                                    |
| Issue detection    | AI                                                    |
| Analysis history   | MongoDB, Mongoose                                     |
| Rank tracking      | Browserbase, Playwright, Google Search                |
| Competitors        | Playwright + Google results                           |
| Rank history       | MongoDB                                               |
| Scheduled tracking | node-cron                                             |
| Dashboard          | React, TypeScript, Tailwind                           |
| Theme              | React Context + CSS variables                         |
| API requests       | Axios                                                 |
| Routing            | React Router                                          |
| Notifications      | React Hot Toast                                       |
| Deployment         | Vercel                                                |

---

# 🔐 Security Flow

```text
User
 │
 ▼
Login/Register
 │
 ▼
Backend
 │
 ├── bcrypt password verification
 │
 └── JWT generation
          │
          ▼
      Frontend
          │
          ▼
   localStorage token
          │
          ▼
 Axios Authorization Header
          │
          ▼
   JWT Middleware
          │
          ▼
       req.userId
          │
          ▼
 Protected Controller
          │
          ▼
 User-owned MongoDB data
```

---

# 🧠 SEO Analysis Architecture

```text
                     URL
                      │
                      ▼
              URL Validation
                      │
                      ▼
             Analysis Record
                      │
                      ▼
                 Browserbase
                      │
                      ▼
                 Playwright
                      │
                      ▼
              Rendered Website
                      │
                      ▼
              DOM Extraction
                      │
          ┌───────────┼───────────┐
          │           │           │
          ▼           ▼           ▼
       Metadata    Headings     Links
          │           │           │
          └───────────┼───────────┘
                      │
          ┌───────────┼───────────┐
          │           │           │
          ▼           ▼           ▼
       Images     Word Count   Page Metrics
                      │
                      ▼
               Structured Data
                      │
                      ▼
               Gemini / Gemma
                      │
                      ▼
                SEO Analysis
                      │
                      ▼
                  MongoDB
                      │
                      ▼
                  React UI
```

---

# 🏆 Rank Tracking Architecture

```text
             Keyword + URL
                    │
                    ▼
              Domain Extraction
                    │
                    ▼
             Tracking Record
                    │
                    ▼
               Browserbase
                    │
                    ▼
                Playwright
                    │
                    ▼
                 Google
                    │
                    ▼
             Search Results
                    │
                    ▼
           Result Extraction
                    │
          ┌─────────┴─────────┐
          │                   │
          ▼                   ▼
    Target Position       Competitors
          │                   │
          └─────────┬─────────┘
                    ▼
             Tracking Service
                    │
          ┌─────────┼─────────┐
          │         │         │
          ▼         ▼         ▼
       Current    Best     Position
       Position  Position   Change
          │         │         │
          └─────────┼─────────┘
                    ▼
              Rank History
                    │
                    ▼
                 MongoDB
                    │
                    ▼
                React UI
```

---

# ⏰ Scheduled Tracking Architecture

```text
                 node-cron
                    │
                    ▼
              Every day 06:00
                    │
                    ▼
          Find active keywords
                    │
                    ▼
          Set status = checking
                    │
                    ▼
          keywordTracking()
                    │
                    ▼
             Google ranking
                    │
                    ▼
             Save new result
                    │
                    ▼
          Update rank history
                    │
                    ▼
            Wait 10–15 sec
                    │
                    ▼
           Process next keyword
```

---

# 📈 User Journey

```text
                    Visitor
                       │
                       ▼
                 Landing Page
                       │
            ┌──────────┴──────────┐
            │                     │
            ▼                     ▼
         Login                Register
            │                     │
            └──────────┬──────────┘
                       ▼
                   Dashboard
                       │
           ┌───────────┴────────────┐
           │                        │
           ▼                        ▼
       SEO Analyzer             Rank Tracker
           │                        │
           ▼                        ▼
        Analysis                 Keyword
           │                        │
           ▼                        ▼
         Report                 Ranking
           │                        │
           ▼                        ▼
        History                Rank Detail
```

---

# 🧪 Example Manual API Testing

## Register

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Test User\",\"email\":\"test@example.com\",\"password\":\"password123\"}"
```

---

## Login

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"password\":\"password123\"}"
```

Copy the returned JWT token.

---

## Get User

```bash
curl http://localhost:5000/api/auth/user \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

---

## Start SEO Analysis

```bash
curl -X POST http://localhost:5000/api/analysis/analyze \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d "{\"url\":\"https://example.com\"}"
```

---

## Get Analysis List

```bash
curl "http://localhost:5000/api/analysis/list?page=1&limit=10" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

---

## Add Keyword

```bash
curl -X POST http://localhost:5000/api/rank/add \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d "{\"keyword\":\"best seo tools\",\"url\":\"https://example.com\"}"
```

---

## Get Tracked Keywords

```bash
curl http://localhost:5000/api/rank/list \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

---

# 📌 Important Notes for Developers

## 1. Never expose server secrets

Keep these server-side:

```text
MONGODB_URI
JWT_SECRET
BROWSERBASE_API_KEY
GEMINI_API_KEY
```

---

## 2. Keep backend URL correct

The frontend uses:

```env
VITE_BACKEND_URL
```

If this points to localhost after deployment, the deployed frontend will not be able to communicate with the production backend.

---

## 3. Browser automation is resource intensive

SEO scraping and Google rank tracking create browser sessions.

Do not assume these operations are as lightweight as normal API requests.

---

## 4. Google results are not guaranteed

Google can change its HTML structure and may show CAPTCHA or different SERP layouts.

---

## 5. AI results are model-generated

SEO scores and recommendations are generated by the configured AI model based on the scraped information and prompt rules.

They should not be treated as a guaranteed search-engine ranking score.

---

# 📚 Learning Outcomes

Building this project provides practical experience with:

### Full-Stack Development

* Frontend/backend communication
* REST APIs
* Authentication
* Database design
* Deployment

### React

* Components
* Hooks
* Context API
* Routing
* Protected routes
* API polling

### Node.js

* Express
* Middleware
* Controllers
* Services
* Cron jobs

### MongoDB

* Schemas
* Models
* Queries
* Indexes
* Nested documents
* User-specific records

### AI

* API integration
* Prompt engineering
* Structured JSON
* AI result parsing

### Automation

* Browser automation
* Web scraping
* Search result extraction
* Cloud browsers

### Deployment

* Environment configuration
* Vercel
* GitHub
* Production builds

---

# 🏅 Project Complexity

The project combines several independently complex systems:

```text
                     Rank Pilot
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   Authentication    SEO Analyzer    Rank Tracker
        │                │                │
        ▼                ▼                ▼
       JWT          Browserbase       Browserbase
        │            Playwright        Playwright
        │                │                │
        ▼                ▼                ▼
     MongoDB          AI/Gemma        Google Search
        │                │                │
        └────────────────┼────────────────┘
                         ▼
                      MongoDB
                         │
                         ▼
                    React UI
```

This makes Rank Pilot a practical demonstration of integrating:

```text
Web Development
+
AI
+
Automation
+
Data Engineering
+
SEO
```

---

# 📌 Final Project Summary

**Rank Pilot** is a full-stack AI-powered SEO platform designed to help users understand website SEO health and monitor Google keyword rankings.

The project uses:

```text
React + TypeScript
        +
Tailwind CSS
        +
Node.js + Express
        +
MongoDB + Mongoose
        +
JWT + bcrypt
        +
Browserbase + Playwright
        +
Google GenAI / Gemma
        +
Google Search
        +
node-cron
```

The system demonstrates how browser automation can collect real website information, how AI can interpret that information into actionable SEO recommendations, and how automated browser-based search can be used to track keyword positions over time.

---

# 🌟 Key Highlights

```text
┌─────────────────────────────────────────────┐
│              RANK PILOT                     │
├─────────────────────────────────────────────┤
│                                             │
│  🔐 Secure Authentication                   │
│  🔎 AI SEO Analysis                         │
│  📊 SEO Scoring                             │
│  🚨 Issue Detection                         │
│  🔑 Keyword Analysis                        │
│  📚 Analysis History                        │
│  🎯 Google Rank Tracking                    │
│  🏆 Competitor Detection                    │
│  📈 Ranking History                         │
│  🔄 Manual Refresh                          │
│  ⏰ Automated Daily Tracking                │
│  🌓 Theme Support                           │
│  📱 Responsive UI                           │
│  ☁️ Cloud Deployment                        │
│                                             │
└─────────────────────────────────────────────┘
```

---

# 🔗 Project Links

### 🌐 Live Application

https://seo-rank-tracker-peach-mu.vercel.app/

### 📂 GitHub Repository

https://github.com/anuragjuyal2005/SEO_rank_tracker

---

# 👨‍💻 Author

## Anurag Juyal

Computer Science Engineering Student
AI/ML Focus

### GitHub

https://github.com/anuragjuyal2005

---

# ⭐ Support the Project

If you find this project useful or interesting:

* ⭐ Star the GitHub repository
* 🍴 Fork the repository
* 🐛 Report issues
* 💡 Suggest improvements
* 🤝 Contribute features

---

# 🙌 Acknowledgements

This project brings together several open-source technologies and external services, including:

* React
* TypeScript
* Vite
* Tailwind CSS
* Node.js
* Express
* MongoDB
* Mongoose
* Browserbase
* Playwright
* Google GenAI
* Gemma
* React Router
* Axios
* Lucide React
* React Hot Toast
* node-cron

---

# 🚀 Try Rank Pilot

<p align="center">

<strong>Analyze your website. Understand your SEO. Track your rankings.</strong>

<br><br>

<a href="https://seo-rank-tracker-peach-mu.vercel.app/">

🌐 Open Rank Pilot

</a>

</p>

---

<p align="center">
  <strong>Built with ❤️ using React, TypeScript, Node.js, MongoDB, Browserbase, Playwright and AI.</strong>
</p>

