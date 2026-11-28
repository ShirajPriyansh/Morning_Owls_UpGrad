# Web App Architecture

The diagram below reflects the current implementation in `src/`. Solid arrows
show active code paths; dashed arrows indicate configuration or scaffolding that
is not currently wired into the app.

![Morning_Owls web app architecture](./architecture.png)

```mermaid
flowchart LR
    learner["Learner / admin browser"]

    subgraph next["Next.js 15 App Router"]
        public["Public routes<br/>/ · /login · /signup"]
        onboarding["Onboarding routes<br/>/survey · /assessment"]
        appRoutes["App route group<br/>Dashboard · learning · profile/settings<br/>Circles/forums · admin"]
        shell["Root layout + app shell<br/>Header · sidebar · shared UI"]
        clientState["Browser state<br/>localStorage: survey, score,<br/>weak topics, competencies"]
        demoData["In-repo sample data<br/>src/lib/data.ts<br/>assessment fallback questions"]
        serverFlows["Next server actions<br/>Genkit flows"]
        aiFlows["Recommendation flow<br/>Assessment generation<br/>Microlearning quiz generation<br/>Video suggestion + quiz"]
        genkit["Genkit + Google AI plugin<br/>Gemini 2.5 Flash"]
    end

    gemini["Google Gemini API"]
    youtube["YouTube search links<br/>(generated suggestions)"]
    contentSites["External learning content<br/>(links in sample content)"]

    learner -->|"HTTP / rendered app"| public
    learner --> onboarding
    learner --> appRoutes
    public --> shell
    onboarding --> shell
    appRoutes --> shell

    onboarding <-->|"read / write"| clientState
    appRoutes <-->|"read / write"| clientState
    appRoutes -->|"display sample profiles, content,<br/>circles and admin records"| demoData
    onboarding -->|"fallback questions"| demoData

    onboarding -->|"generate assessment"| serverFlows
    appRoutes -->|"recommendations, video suggestion,<br/>microlearning quiz"| serverFlows
    serverFlows --> aiFlows
    aiFlows --> genkit
    genkit -->|"prompt / structured response"| gemini
    aiFlows -->|"video URL"| youtube
    appRoutes -->|"open content URLs"| contentSites

    subgraph notWired["Configured but not wired into current app flows"]
        firebaseModule["src/firebase/config.ts<br/>Exports Firebase app, Auth, Firestore"]
        firebaseServices["Firebase Auth + Firestore"]
        hostingConfig["Firebase App Hosting config<br/>region: us-central1 · maxInstances: 1"]
    end

    firebaseModule -.->|"SDK setup only; no app imports found"| firebaseServices
    hostingConfig -.->|"deployment configuration"| next
```

## What this means in the current code

- The app is a Next.js App Router application. The `(app)` route group adds the
  shared header/sidebar layout; its name does not itself enforce authentication.
- Login and signup currently simulate navigation. They do not authenticate
  against Firebase. The survey, assessment results, and topic competency levels
  are stored in browser `localStorage`.
- Dashboard, learning, community, and admin screens read sample records from
  `src/lib/data.ts`; diagnostic fallback questions are in
  `src/lib/assessment-data.ts`. No Firestore reads or writes are currently
  present.
- AI calls are implemented as server-only Genkit flow functions and invoked by
  the assessment, recommendation card, learning, and topic quiz UI. The
  video-with-quiz flow calls the microlearning question flow after generating a
  video suggestion.
- `src/firebase/config.ts` initializes Firebase SDK objects if imported, but no
  current app module imports it. Firebase Hosting/App Hosting files are
  deployment configuration, not evidence that the services are active at
  runtime.
