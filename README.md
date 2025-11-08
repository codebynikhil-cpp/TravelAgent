# 🧠 TravelMind AI

> An autonomous multi-agent travel planning system that transforms a single user query into a complete, optimized itinerary through intelligent agent orchestration and real-time reasoning.

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Gemini AI](https://img.shields.io/badge/Gemini_AI-8E75B2?style=flat&logo=google&logoColor=white)](https://ai.google.dev/)

## 📋 Table of Contents

- [Overview](#overview)
- [🌟 WOW Factor](#-wow-factor)
- [Multi-Agent Architecture](#multi-agent-architecture)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Agent System Details](#agent-system-details)
- [API Integration](#api-integration)
- [Development Workflow](#development-workflow)
- [Deployment](#deployment)
- [Contributing](#contributing)

## 🎯 Overview

TravelMind AI is a revolutionary travel planning platform that leverages **autonomous multi-agent orchestration** to deliver complete, optimized travel itineraries. Built during the Vibeathon hackathon, it showcases the power of AI-driven decision-making with transparent reasoning and real-time optimization.

### What Makes This Special?

Unlike traditional travel planners that require multiple steps and manual inputs, TravelMind AI uses a sophisticated multi-agent system where specialized AI agents collaborate autonomously to plan your perfect trip from a single query.

## 🌟 WOW Factor

### **Autonomous Multi-Agent Re-Planning + Real-Time Optimization**

- **🔄 Dynamic Re-Planning**: Agents continuously refine the itinerary based on constraints and feedback
- **⚡ Real-Time Optimization**: Live cost, route, and schedule optimization as you plan
- **🔍 Explainable AI Reasoning**: Watch each agent's decision-making process in real-time
- **🎭 Booking Simulation**: Interactive booking flow with agent-powered recommendations
- **🧩 Self-Organizing System**: Agents autonomously coordinate without manual intervention

## 🤖 Multi-Agent Architecture

```
                    USER QUERY
                        ↓
        ┌───────────────────────────────┐
        │  🧠 ORCHESTRATOR AGENT        │
        │  (Master Controller)          │
        └───────────────┬───────────────┘
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ↓                               ↓
┌───────────────────┐         ┌───────────────────┐
│  ANALYSIS PHASE   │         │  EXECUTION PHASE  │
└───────────────────┘         └───────────────────┘
        │                               │
        ├─→ 👤 PREFERENCES AGENT        ├─→ 📋 ITINERARY AGENT
        │   └─ Extract constraints      │   └─ Build schedule
        │   └─ Parse preferences        │
        │                               ├─→ 💰 COST AGENT
        ├─→ 🔍 SEARCH AGENT             │   └─ Budget tracking
        │   └─ Fetch flights            │   └─ Cost optimization
        │   └─ Find hotels              │
        │   └─ Discover activities      ├─→ 🗺️ ROUTE AGENT
        │                               │   └─ Map optimization
        ├─→ ⚖️ OPTIMIZATION AGENT       │   └─ Distance calc
        │   └─ Rank options             │
        │   └─ Filter by criteria       ├─→ ✨ REFINEMENT AGENT
        │   └─ Score alternatives       │   └─ User feedback loop
        │                               │   └─ Continuous improvement
        └───────────────┬───────────────┘
                        │
                        ↓
            ┌───────────────────────┐
            │   UNIFIED OUTPUTS     │
            ├───────────────────────┤
            │ ✓ Interactive Itinerary
            │ ✓ Cost Breakdown
            │ ✓ Booking Actions
            │ ✓ Route Map
            │ ✓ Reasoning Trace
            │ ✓ Weather Forecasts
            └───────────────────────┘
```

## ✨ Key Features

### 🎯 Autonomous Planning
- **Single Query Input**: Just describe your trip - agents handle the rest
- **Multi-Agent Coordination**: 7 specialized agents work together seamlessly
- **Zero Manual Steps**: From query to complete itinerary automatically
- **Intelligent Adaptation**: System learns and adapts to your preferences

### 🧠 Explainable AI
- **Reasoning Visualization**: See exactly how agents make decisions
- **Activity Logging**: Complete audit trail of all agent actions
- **Decision Trees**: Understand why specific options were chosen
- **Transparent Optimization**: View cost, time, and quality tradeoffs

### 📊 Comprehensive Outputs

#### 🗓️ Interactive Itinerary
- Day-by-day schedule with activities
- Time-optimized routing
- Activity descriptions and booking links
- Flexible modification options

#### 💵 Cost Breakdown
- Detailed expense categories (flights, hotels, activities, meals)
- Budget optimization suggestions
- Price comparison across options
- Total cost tracking with alerts

#### 🗺️ Route Visualization
- Interactive map with all locations
- Optimized travel routes
- Distance and time calculations
- Multi-destination support

#### ⚡ Booking Actions
- Direct booking integrations
- Price alerts and deals
- Availability checking
- One-click reservations

#### 🔍 Reasoning Trace
- Agent-by-agent decision log
- Constraint satisfaction tracking
- Optimization metrics
- Performance analytics

### 🌤️ Real-Time Intelligence
- **Weather Integration**: Live forecasts for all destinations
- **Dynamic Pricing**: Real-time cost updates
- **Availability Checks**: Live hotel and flight status
- **Traffic Optimization**: Route adjustments based on conditions

### 💾 Memory & Learning
- **Preference Memory**: System remembers your travel style
- **Historical Learning**: Improves with each trip planned
- **Context Retention**: Maintains conversation history
- **Personalization**: Tailored recommendations

## 🛠️ Tech Stack

### Core Framework
- **React 18.3** - Modern UI with concurrent rendering
- **TypeScript 5.5** - Type-safe development
- **Vite 5.4** - Lightning-fast build tool
- **React Router 6.26** - Client-side routing

### UI & Styling
- **Tailwind CSS 3.4** - Utility-first styling
- **shadcn-ui** - High-quality component library
- **Radix UI** - Accessible primitives
- **Lucide React 0.446** - Icon system
- **Recharts 2.12** - Data visualization
- **Sonner** - Toast notifications

### AI & Intelligence
- **Google Gemini API** - Advanced AI reasoning
- **Custom Agent Framework** - Multi-agent orchestration
- **Real-time Reasoning Engine** - Decision tracking
- **Context Management** - Conversation state

### APIs & Services
- **Weather API** - Real-time weather data
- **Maps Integration** - Route visualization
- **Booking APIs** - Reservation systems
- **Search Services** - Flight & hotel data

### Development Tools
- **ESLint** - Code quality
- **PostCSS** - CSS processing
- **Bun** - Fast package manager (optional)

## 🚀 Getting Started

### Prerequisites

```bash
Node.js >= 18.0.0
npm >= 9.0.0 (or Bun >= 1.0.0)
Git
```

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/codebynikhil-cpp/Travel-Agent-Vibeathon.git
   cd Travel-Agent-Vibeathon/travelmind-ai-view
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   bun install
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env`:
   ```env
   VITE_GEMINI_API_KEY=your_gemini_api_key_here
   VITE_WEATHER_API_KEY=your_weather_api_key_here
   ```

4. **Start development server**
   ```bash
   npm run dev
   # or
   bun run dev
   ```

5. **Open browser**
   ```
   http://localhost:5173
   ```

### Getting API Keys

#### Google Gemini API Key
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy and paste into `.env`

#### Weather API Key (Optional)
1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Generate API key
4. Add to `.env`

## ⚙️ Configuration

### Environment Variables

Create `.env` in the root directory:

```env
# Required: Gemini AI API Key
VITE_GEMINI_API_KEY=your_gemini_api_key_here

# Optional: Weather API Key
VITE_WEATHER_API_KEY=your_weather_api_key_here

# Optional: Backend URL (if using custom backend)
VITE_API_BASE_URL=http://localhost:3000

# Optional: Development Settings
VITE_DEBUG_MODE=false
VITE_ENABLE_ANALYTICS=true
```

### Agent Configuration

Customize agent behavior in `src/services/aiService.ts`:

```typescript
const AGENT_CONFIG = {
  orchestrator: { maxRetries: 3, timeout: 30000 },
  preferences: { extractionDepth: 'detailed' },
  search: { resultsPerCategory: 10 },
  optimization: { algorithm: 'weighted_score' },
  itinerary: { dayStartTime: '09:00', dayEndTime: '22:00' },
  cost: { currency: 'USD', budgetBuffer: 0.1 },
  route: { optimizationMode: 'time' },
  refinement: { feedbackLoops: 3 }
};
```

## 📁 Project Structure

```
travelmind-ai-view/
│
├── 📁 public/                      # Static assets
│   ├── favicon.ico
│   ├── placeholder.svg
│   └── robots.txt
│
├── 📁 src/
│   ├── 📁 components/              # React components
│   │   ├── 📁 agents/              # Agent-specific UI
│   │   │   └── AgentCard.tsx       # Agent status display
│   │   ├── 📁 booking/             # Booking interface
│   │   │   └── BookingModal.tsx    # Reservation modal
│   │   ├── 📁 home/                # Landing page
│   │   │   └── HeroSection.tsx     # Hero component
│   │   ├── 📁 layout/              # App layout
│   │   │   ├── ActivityLog.tsx     # Agent activity feed
│   │   │   ├── BottomBar.tsx       # Bottom navigation
│   │   │   ├── Sidebar.tsx         # Side navigation
│   │   │   └── TopNav.tsx          # Top navigation
│   │   ├── 📁 query/               # Query input
│   │   │   └── QueryInput.tsx      # Natural language input
│   │   ├── 📁 reasoning/           # AI reasoning display
│   │   │   └── ReasoningPanel.tsx  # Reasoning visualization
│   │   ├── 📁 results/             # Results display
│   │   │   ├── CostBreakdown.tsx   # Cost analysis
│   │   │   ├── ItineraryCard.tsx   # Itinerary item
│   │   │   ├── PlanTab.tsx         # Plan view
│   │   │   ├── ResultsDashboard.tsx # Main results
│   │   │   └── RouteMap.tsx        # Map visualization
│   │   ├── 📁 settings/            # App settings
│   │   │   └── ApiKeyDialog.tsx    # API key management
│   │   ├── 📁 sidebar-modules/     # Sidebar widgets
│   │   │   ├── PreferenceMemory.tsx # Saved preferences
│   │   │   ├── TripSummary.tsx     # Trip overview
│   │   │   └── WeatherCard.tsx     # Weather widget
│   │   ├── 📁 ui/                  # shadcn-ui components
│   │   │   ├── [50+ UI components]
│   │   │   └── theme-toggle.tsx    # Dark/light mode
│   │   └── NavLink.tsx             # Navigation link
│   │
│   ├── 📁 data/                    # Static data
│   │   └── mockData.ts             # Mock trip data
│   │
│   ├── 📁 hooks/                   # Custom React hooks
│   │   ├── use-mobile.tsx          # Mobile detection
│   │   └── use-toast.ts            # Toast notifications
│   │
│   ├── 📁 lib/                     # Utility functions
│   │   └── utils.ts                # Helper functions
│   │
│   ├── 📁 pages/                   # Page components
│   │   ├── Index.tsx               # Home page
│   │   ├── Login.tsx               # Auth page
│   │   └── NotFound.tsx            # 404 page
│   │
│   ├── 📁 services/                # API services
│   │   ├── aiService.ts            # ⭐ Multi-agent orchestrator
│   │   ├── tripPlanService.ts      # Trip planning logic
│   │   └── weatherService.ts       # Weather integration
│   │
│   ├── 📁 utils/                   # Utility modules
│   │   └── apiKeyStorage.ts        # Secure key storage
│   │
│   ├── App.tsx                     # Root component
│   ├── main.tsx                    # Entry point
│   ├── index.css                   # Global styles
│   └── vite-env.d.ts               # Type definitions
│
├── 📁 docs/                        # Documentation
│   ├── BACKEND_SETUP.md            # Backend setup guide
│   ├── DIAGNOSTIC.md               # Troubleshooting
│   ├── FIX_ENV.md                  # Environment fixes
│   ├── QUICK_FIX.md                # Quick solutions
│   ├── README_ENV.md               # Environment guide
│   └── START_HERE.md               # Getting started
│
├── .env.example                    # Environment template
├── .gitignore                      # Git ignore rules
├── components.json                 # shadcn-ui config
├── eslint.config.js                # ESLint configuration
├── index.html                      # HTML entry point
├── package.json                    # Dependencies
├── postcss.config.js               # PostCSS config
├── tailwind.config.ts              # Tailwind config
├── tsconfig.json                   # TypeScript config
├── vite.config.ts                  # Vite configuration
├── server.js                       # Development server
└── README.md                       # This file
```

## 🤖 Agent System Details

### 1. 🧠 Orchestrator Agent (Master Controller)

**Role**: Coordinates all agents and manages workflow

**Responsibilities**:
- Receives and parses user queries
- Delegates tasks to specialized agents
- Manages agent communication
- Ensures task completion
- Handles error recovery

**Key Functions**:
```typescript
orchestrateAgents(query: string): Promise<TravelPlan>
delegateTask(agent: Agent, task: Task): Promise<Result>
coordinatePhases(): Promise<void>
```

### 2. 👤 Preferences Agent

**Role**: Extracts and manages user constraints

**Extracts**:
- Budget constraints
- Travel dates and duration
- Number of travelers
- Accommodation preferences
- Activity interests
- Dietary restrictions
- Mobility requirements

**Output**: Structured preference object

### 3. 🔍 Search Agent

**Role**: Fetches travel options from multiple sources

**Searches**:
- Flight options (multiple airlines)
- Hotel availability (various booking sites)
- Activities and attractions
- Restaurant recommendations
- Transportation options

**Features**:
- Multi-source aggregation
- Real-time pricing
- Availability verification

### 4. ⚖️ Optimization Agent

**Role**: Ranks and filters options by criteria

**Optimization Factors**:
- Cost efficiency
- Time optimization
- Quality scores
- User preferences alignment
- Review ratings
- Distance optimization

**Algorithm**: Weighted multi-criteria decision analysis

### 5. 📋 Itinerary Agent

**Role**: Builds day-by-day schedule

**Creates**:
- Time-optimized daily plans
- Activity sequencing
- Travel time buffers
- Meal scheduling
- Rest periods
- Contingency plans

**Output**: Complete structured itinerary

### 6. 💰 Cost Agent

**Role**: Budget tracking and optimization

**Manages**:
- Category-wise budgeting
- Cost optimization suggestions
- Price alerts
- Currency conversion
- Hidden cost identification
- Budget overrun warnings

**Features**:
- Real-time cost tracking
- Budget reallocation suggestions
- Cost-benefit analysis

### 7. 🗺️ Route Agent

**Role**: Geographic and routing optimization

**Handles**:
- Distance calculations
- Route optimization
- Multi-stop planning
- Travel time estimation
- Traffic consideration
- Alternative route suggestions

**Integration**: Maps API for visualization

### 8. ✨ Refinement Agent

**Role**: Continuous improvement through feedback

**Process**:
- Collects user feedback
- Identifies improvement areas
- Triggers re-planning
- Learns from preferences
- Adapts recommendations

**Features**:
- Interactive refinement
- A/B testing of options
- Preference learning

## 🔌 API Integration

### AI Service (`aiService.ts`)

Main orchestration service for all agents:

```typescript
import { aiService } from '@/services/aiService';

// Generate complete travel plan
const plan = await aiService.generateTravelPlan({
  query: "Plan a 5-day trip to Paris for 2 people, budget $3000",
  preferences: userPreferences,
  constraints: tripConstraints
});

// Access reasoning trace
const reasoning = plan.reasoningTrace;

// Get cost breakdown
const costs = plan.costBreakdown;
```

### Trip Planning Service (`tripPlanService.ts`)

Handles trip-specific operations:

```typescript
import { tripPlanService } from '@/services/tripPlanService';

// Save trip plan
await tripPlanService.savePlan(plan);

// Load previous plans
const plans = await tripPlanService.getUserPlans();

// Update itinerary
await tripPlanService.updateItinerary(planId, updates);
```

### Weather Service (`weatherService.ts`)

Real-time weather integration:

```typescript
import { weatherService } from '@/services/weatherService';

// Get forecast for destination
const weather = await weatherService.getForecast({
  location: "Paris, France",
  dates: ["2025-11-15", "2025-11-20"]
});
```

## 💻 Available Scripts

```bash
# Development
npm run dev              # Start dev server with HMR
npm run build            # Production build
npm run preview          # Preview production build

# Testing
npm run test             # Run unit tests
npm run test:watch       # Watch mode testing
npm run test:coverage    # Generate coverage report

# Code Quality
npm run lint             # Run ESLint
npm run lint:fix         # Fix ESLint issues
npm run type-check       # TypeScript type checking
npm run format           # Format code with Prettier

# Utilities
npm run clean            # Clean build artifacts
npm run analyze          # Bundle size analysis
```

## 🔧 Development Workflow

### Local Development

1. **Create a feature branch**
   ```bash
   git checkout -b feature/agent-improvements
   ```

2. **Make changes and test**
   ```bash
   npm run dev
   # Test in browser: http://localhost:5173
   ```

3. **Run code quality checks**
   ```bash
   npm run lint
   npm run type-check
   npm run test
   ```

4. **Commit changes**
   ```bash
   git add .
   git commit -m "feat: improve optimization agent scoring"
   ```

5. **Push and create PR**
   ```bash
   git push origin feature/agent-improvements
   ```

### Lovable Integration

**Via Lovable Platform** (Recommended):
1. Visit [Lovable Project](https://lovable.dev/projects/83786cee-77b9-499f-b377-b23c199f1e3f)
2. Use natural language prompts to make changes
3. Changes auto-commit to repository

**Via GitHub Web Editor**:
1. Navigate to file in GitHub
2. Click "Edit" (pencil icon)
3. Make changes and commit

**Via GitHub Codespaces**:
1. Click "Code" → "Codespaces"
2. Launch new codespace
3. Full VSCode environment in browser

## 🌐 Deployment

### Quick Deploy with Lovable

1. Open [Lovable Project](https://lovable.dev/projects/83786cee-77b9-499f-b377-b23c199f1e3f)
2. Click **Share** → **Publish**
3. Your app is live! 🎉

### Custom Domain Setup

1. Navigate to **Project** → **Settings** → **Domains**
2. Click **Connect Domain**
3. Follow DNS configuration steps
4. [Full Guide](https://docs.lovable.dev/features/custom-domain)

### Manual Deployment

#### Vercel
```bash
npm install -g vercel
vercel --prod
```

#### Netlify
```bash
npm run build
netlify deploy --prod --dir=dist
```

#### Docker
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
EXPOSE 5173
CMD ["npm", "run", "preview"]
```

## 🔍 Troubleshooting

### Common Issues

**API Key Issues**
```bash
# Check if .env exists
ls -la .env

# Verify format (no quotes needed)
VITE_GEMINI_API_KEY=actual_key_here

# Restart dev server after .env changes
npm run dev
```

**Build Errors**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install

# Clear Vite cache
rm -rf .vite
npm run dev
```

**Agent Not Responding**
- Check browser console for errors
- Verify API key is valid
- Check network tab for failed requests
- Review agent activity log

### Debug Mode

Enable debug mode in `.env`:
```env
VITE_DEBUG_MODE=true
```

This enables:
- Detailed agent logs
- Reasoning trace console output
- Performance metrics
- Error stack traces

### Documentation

Refer to these guides for specific issues:
- [`DIAGNOSTIC.md`](./DIAGNOSTIC.md) - Comprehensive diagnostics
- [`QUICK_FIX.md`](./QUICK_FIX.md) - Quick solutions
- [`FIX_ENV.md`](./FIX_ENV.md) - Environment issues
- [`BACKEND_SETUP.md`](./BACKEND_SETUP.md) - Backend configuration

## 🤝 Contributing

We welcome contributions! Here's how to get started:

### Contribution Process

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Make your changes**
   - Follow existing code style
   - Add tests for new features
   - Update documentation

4. **Test thoroughly**
   ```bash
   npm run lint
   npm run type-check
   npm run test
   npm run build
   ```

5. **Commit with conventional commits**
   ```bash
   git commit -m "feat: add new optimization algorithm"
   git commit -m "fix: resolve route calculation bug"
   git commit -m "docs: update agent architecture"
   ```

6. **Push and create Pull Request**
   ```bash
   git push origin feature/amazing-feature
   ```

### Contribution Guidelines

- Follow TypeScript best practices
- Write clean, self-documenting code
- Add JSDoc comments for complex functions
- Include unit tests for new features
- Update README for significant changes
- Be respectful and collaborative

### Areas for Contribution

- 🤖 **Agent Improvements**: Enhance agent algorithms
- 🎨 **UI/UX**: Improve user interface
- 📚 **Documentation**: Expand guides and tutorials
- 🧪 **Testing**: Increase test coverage
- 🌍 **Localization**: Add language support
- ⚡ **Performance**: Optimize rendering and API calls
- 🔌 **Integrations**: Add new API integrations

## 📄 License

This project was created as part of the **Vibeathon** hackathon. Please refer to the repository for licensing information.

## 🙏 Acknowledgments

- **Vibeathon** - For hosting an amazing no-code hackathon
- **Lovable.dev** - For the incredible development platform
- **Google Gemini** - For powerful AI capabilities
- **shadcn-ui** - For beautiful UI components
- **Anthropic Claude** - For AI assistance during development
- **Open Source Community** - For amazing tools and libraries

## 📞 Contact & Links

**Developer**: Nikhil  
**GitHub**: [@codebynikhil-cpp](https://github.com/codebynikhil-cpp)  
**Project**: [Travel-Agent-Vibeathon](https://github.com/codebynikhil-cpp/Travel-Agent-Vibeathon)  
**Live Demo**: [TravelMind AI](https://lovable.dev/projects/83786cee-77b9-499f-b377-b23c199f1e3f)

### Useful Resources

- [Gemini API Documentation](https://ai.google.dev/docs)
- [React Documentation](https://react.dev/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Vite Guide](https://vitejs.dev/guide/)
- [shadcn-ui Components](https://ui.shadcn.com/)

---

<div align="center">

**Built with ❤️ during Vibeathon**

⭐ Star this repository if you find it helpful!

[Report Bug](https://github.com/codebynikhil-cpp/Travel-Agent-Vibeathon/issues) · [Request Feature](https://github.com/codebynikhil-cpp/Travel-Agent-Vibeathon/issues) · [Documentation](https://github.com/codebynikhil-cpp/Travel-Agent-Vibeathon/wiki)

</div>