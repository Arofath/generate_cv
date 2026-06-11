```mermaid
sequenceDiagram
    actor User
    participant Flutter as Flutter App (Frontend)
    participant API as FastAPI (Backend)
    participant AI as AI (OpenAI/Gemini)
    participant Engine as WeasyPrint (PDF Engine)

    User->>Flutter: ១. បញ្ចូលទិន្នន័យឆៅ & ជ្រើសរើស Template
    Flutter->>API: ២. POST /generate-cv (JSON)
    API->>AI: ៣. ផ្ញើ Prompt និង ទិន្នន័យ
    AI-->>API: ៤. Return សាច់រឿង CV ដែលសរសេររួច (JSON)
    API->>API: ៥. ចាក់បញ្ចូល JSON ទៅក្នុង HTML+Tailwind (Jinja2)
    API->>Engine: ៦. បញ្ជូន HTML ទៅបំប្លែង
    Engine-->>API: ៧. Return ឯកសារ PDF
    API-->>Flutter: ៨. Return File PDF ឬ URL
    Flutter-->>User: ៩. បង្ហាញ CV (Preview) & ទាញយក