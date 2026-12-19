# SDLC, Architecture & UML – Hamda Aden Portfolio

## Tech stack
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, Zustand, TanStack Query, React Router, React Hook Form, Zod, Axios
- **Backend:** Node.js, Express, TypeScript, Zod, JWT
- **Database:** MongoDB Atlas (Mongoose)
- **Testing:** Vitest, React Testing Library, Supertest, Playwright
- **Monitoring:** Sentry
- **Hosting:** AWS EC2 (Free Tier) + Nginx + PM2, GoDaddy domain, Let's Encrypt HTTPS

## How I work (SDLC)
Every change starts as a small GitHub issue, is built on its own branch, tested locally, reviewed in a pull request, merged to `main`, deployed and then monitored.

### 1. SDLC workflow (flowchart)
```mermaid
flowchart LR
    A["Plan: GitHub ticket"] --> B["Create branch"]
    B --> C["Code"]
    C --> D["Test"]
    D --> E["Pull request & review"]
    E --> F["Merge to main"]
    F --> G["Deploy to AWS EC2"]
    G --> H["Monitor with Sentry"]
    H -->|"bugs & ideas become new tickets"| A
```

### 2. System architecture / deployment diagram
```mermaid
flowchart TB
    U["Visitor's browser"] -->|"https://yourdomain.com"| DNS["GoDaddy DNS (A records)"]
    DNS --> EIP["AWS Elastic IP"]
    subgraph EC2["AWS EC2 - Ubuntu (Free Tier)"]
        NGINX["Nginx reverse proxy + HTTPS (Let's Encrypt)"]
        STATIC["React static build (client/dist)"]
        API["Express API on Node.js (PM2, port 5000)"]
        NGINX -->|"/"| STATIC
        NGINX -->|"/api"| API
    end
    EIP --> NGINX
    API -->|"Mongoose"| DB[("MongoDB Atlas M0")]
    U -.->|"frontend errors"| SENTRY["Sentry"]
```

### 3. UML use case diagram
```mermaid
flowchart LR
    Visitor(["Actor: Visitor"])
    Admin(["Actor: Admin (Hamda)"])
    subgraph System["Portfolio system"]
        UC1(("View portfolio"))
        UC2(("View project details"))
        UC3(("Send contact message"))
        UC4(("Log in"))
        UC5(("Manage projects"))
        UC6(("Manage skills"))
        UC7(("Manage experience"))
    end
    Visitor --> UC1
    Visitor --> UC2
    Visitor --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6
    Admin --> UC7
    UC5 -.->|"include"| UC4
    UC6 -.->|"include"| UC4
    UC7 -.->|"include"| UC4
```

### 4. UML class diagram
```mermaid
classDiagram
    class Project {
        +ObjectId _id
        +String title
        +String slug
        +String summary
        +String description
        +String[] techStack
        +String githubUrl
        +String liveUrl
        +String imageUrl
        +Boolean featured
        +Number order
        +Date createdAt
    }
    class Skill {
        +ObjectId _id
        +String name
        +String category
        +Number level
        +Number order
    }
    class Experience {
        +ObjectId _id
        +String role
        +String organisation
        +String type
        +String location
        +Date startDate
        +Date endDate
        +Boolean current
        +String description
        +String[] highlights
    }
    class Message {
        +ObjectId _id
        +String name
        +String email
        +String subject
        +String message
        +Boolean read
        +Date createdAt
    }
    class AdminUser {
        +ObjectId _id
        +String email
        -String passwordHash
        +Date createdAt
    }
    AdminUser "1" --> "*" Project : manages
    AdminUser "1" --> "*" Skill : manages
    AdminUser "1" --> "*" Experience : manages
    AdminUser "1" --> "*" Message : reads
    Project "*" ..> "*" Skill : techStack uses
```

### 5. UML sequence diagram (load projects & submit the contact form)
```mermaid
sequenceDiagram
    autonumber
    actor V as Visitor
    participant R as React + TanStack Query
    participant AX as Axios client
    participant E as Express API + Zod
    participant M as Mongoose
    participant DB as MongoDB Atlas
    V->>R: Opens /projects
    R->>AX: useProjects() calls GET /api/projects
    AX->>E: HTTP GET /api/projects
    E->>M: Project.find() sorted by order
    M->>DB: query projects collection
    DB-->>M: documents
    M-->>E: Project[]
    E-->>AX: 200 OK (JSON)
    AX-->>R: data cached by TanStack Query
    R-->>V: Renders project cards
    V->>R: Submits contact form
    R->>R: React Hook Form + Zod validate
    R->>AX: useMutation calls POST /api/contact
    AX->>E: HTTP POST /api/contact (JSON)
    E->>E: Zod safeParse(body)
    alt invalid body
        E-->>AX: 400 Validation failed
    else valid body
        E->>M: Message.create(data)
        M->>DB: insert message
        DB-->>M: saved
        E-->>AX: 201 Created
    end
    AX-->>R: success or error
    R-->>V: Shows feedback message
```