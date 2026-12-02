# AI Pilot / Apply Pilot

AI Pilot is a Spring Boot application and Chrome Manifest V3 extension that helps with job applications.

The project provides:

- PDF resume parsing and structured profile storage
- Resume-to-job-description matching with ATS-style scoring
- Job posting scam analysis
- AI-assisted form field mapping and browser autofill
- Support for Gemini, OpenAI, and Groq
- Local caching in the browser extension
- A small REST API for extension and external client use

> Important: Autofill suggestions should always be reviewed by the candidate before submission. Scam and resume-match results are AI-assisted estimates, not guarantees.

## Table of Contents

- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Backend Setup](#backend-setup)
- [Chrome Extension Setup](#chrome-extension-setup)
- [API Reference](#api-reference)
- [Data Storage](#data-storage)
- [Provider Configuration](#provider-configuration)
- [Testing](#testing)
- [Caching and Privacy](#caching-and-privacy)
- [Troubleshooting](#troubleshooting)

## Architecture

```text
Chrome extension popup/content script
             |
             | HTTP requests to localhost:8080
             v
Spring Boot REST controllers
             |
             v
Services -> AI provider APIs
             |
             v
JPA repository -> H2 database
```

The browser extension is responsible for page scraping, form discovery, local caching, provider settings, and autofill. The Spring Boot backend validates requests, extracts resume text, prepares AI prompts, calls provider APIs, normalizes results, and stores resume profiles.

## Technology Stack

| Area | Technology |
|---|---|
| Backend | Java 17, Spring Boot 4.2.0 |
| REST | Spring Web MVC |
| Persistence | Spring Data JPA |
| Database | H2 |
| PDF parsing | Apache PDFBox 3.0.5 |
| JSON | Jackson implementation from `tools.jackson` |
| HTTP client | Spring `RestClient` |
| Build tool | Maven Wrapper 3.3.4 |
| AI providers | Google Gemini 2.5 Flash, Groq `openai/gpt-oss-20b`, OpenAI `gpt-4o-mini` |
| Browser | Chrome/Chromium Manifest V3 extension |

## Features

### Resume upload and parsing

The `/api/resume/upload` endpoint accepts a PDF, extracts readable text with PDFBox, sends it to an AI provider with a strict JSON structure, validates the response as JSON, and saves or updates the user's profile.

### Resume matching

The extension scrapes the active job page and compares the stored resume against the job description. The backend returns a 0–100 match score, matching skills, missing skills, and resume suggestions.

### Job scam analysis

The backend performs deterministic heuristic checks and an AI semantic review. It detects or flags patterns such as:

- Free email domains used for recruiter contact
- Fees or upfront deposits
- WhatsApp or Telegram-only application instructions
- Urgent hiring pressure

The response includes a 0–100 score, one of `LEGIT`, `SUSPICIOUS`, or `SCAM`, AI reasons, and heuristic flags.

### Form mapping and autofill

The content script discovers visible `input`, `textarea`, and `select` elements, creates stable temporary field IDs, and sends field metadata to the backend. The backend maps resume values and cached missing skills to those fields, and the popup applies the returned values to the page.

### Browser caching

The extension stores provider settings, API keys, a generated local user ID, resume profiles, resume-match results, and job-analysis results in `chrome.storage.local`. Uploading a new resume clears stale resume-match cache entries for that user.

## Project Structure

```text
Apply_Pilot/
├── .mvn/
│   └── wrapper/
│       └── maven-wrapper.properties   # Maven distribution and wrapper settings
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── org/dreamers/aipilot/
│   │   │       ├── AiPilotApplication.java
│   │   │       ├── configurations/
│   │   │       │   └── RestClientConfig.java
│   │   │       ├── controllers/
│   │   │       │   ├── AiController.java
│   │   │       │   ├── FieldMappingController.java
│   │   │       │   ├── HealthController.java
│   │   │       │   ├── JobAnalysisController.java
│   │   │       │   ├── ResumeController.java
│   │   │       │   └── ResumeMatchController.java
│   │   │       ├── entities/
│   │   │       │   ├── FieldMapRequest.java
│   │   │       │   ├── JobAnalysisRequest.java
│   │   │       │   ├── ResumeMatchRequest.java
│   │   │       │   └── ResumeProfile.java
│   │   │       ├── exceptions/
│   │   │       │   ├── AiExceptionHandler.java
│   │   │       │   └── AiProviderException.java
│   │   │       ├── repositories/
│   │   │       │   └── ResumeProfileRepository.java
│   │   │       └── services/
│   │   │           ├── AiClientService.java
│   │   │           ├── FieldMappingService.java
│   │   │           ├── GeminiClient.java
│   │   │           ├── GroqClient.java
│   │   │           ├── JobScamService.java
│   │   │           ├── OpenAiClient.java
│   │   │           ├── ResumeMatchService.java
│   │   │           └── ResumeService.java
│   │   └── resources/
│   │       ├── application.yaml
│   │       └── static/extension/
│   │           ├── manifest.json
│   │           ├── background.js
│   │           ├── content.js
│   │           ├── popup.html
│   │           └── popup.js
│   └── test/
│       └── java/org/dreamers/aipilot/
│           └── AiPilotApplicationTests.java
├── .gitattributes
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

### Root files

| File | Role |
|---|---|
| `pom.xml` | Maven project metadata and dependencies: Spring Boot, JPA, H2, Web MVC, and PDFBox. |
| `mvnw` | Unix/Linux/macOS Maven Wrapper executable. It downloads and runs the configured Maven version. |
| `mvnw.cmd` | Windows Maven Wrapper command for PowerShell and Command Prompt. |
| `.mvn/wrapper/maven-wrapper.properties` | Pins Maven Wrapper and Apache Maven distribution settings. |
| `.gitignore` | Excludes IDE files, build outputs, wrapper JAR, and Spring-generated artifacts. |
| `.gitattributes` | Defines line-ending behavior for the Unix wrapper and Windows batch file. |
| `README.md` | Project documentation, setup instructions, API reference, and file guide. |

### Java application entry point

| File | Role |
|---|---|
| `AiPilotApplication.java` | Starts Spring Boot and activates component scanning under `org.dreamers.aipilot`. |

### Configuration

| File | Role |
|---|---|
| `RestClientConfig.java` | Creates a Spring-managed `RestClient.Builder` bean for HTTP clients. |

### Controllers

| File | Role |
|---|---|
| `AiController.java` | Exposes `/api/ai/generate` for generic provider-backed JSON generation. |
| `FieldMappingController.java` | Exposes `/api/map-fields`; receives form descriptors and returns field-ID-to-value JSON. |
| `HealthController.java` | Exposes `/api/health` for connectivity checks. |
| `JobAnalysisController.java` | Exposes `/api/analyze-job` for scam and fraud analysis. |
| `ResumeController.java` | Handles PDF resume upload and retrieval of stored resume profiles. |
| `ResumeMatchController.java` | Exposes `/api/match-resume` for resume and job-description analysis. |

### Request and entity classes

| File | Role |
|---|---|
| `FieldMapRequest.java` | Request DTO containing user/job context, provider, resume JSON, missing skills, and visible form-field descriptors. |
| `JobAnalysisRequest.java` | Request DTO containing job URL, title, company, recruiter contact, salary, description, provider, and API key. |
| `ResumeMatchRequest.java` | Request DTO containing user/job context and optional cached resume JSON. |
| `ResumeProfile.java` | JPA entity persisted in `resume_profiles`; stores user ID, file name, extracted PDF text, normalized parsed JSON, and update timestamp. |

### Exceptions

| File | Role |
|---|---|
| `AiProviderException.java` | Custom runtime exception carrying an HTTP status and user-facing message. |
| `AiExceptionHandler.java` | Converts provider, upload-size, and general exceptions into structured JSON error responses. |

### Repositories

| File | Role |
|---|---|
| `ResumeProfileRepository.java` | Spring Data JPA repository for resume CRUD operations and lookup by unique `userId`. |

### Services

| File | Role |
|---|---|
| `AiClientService.java` | Common interface implemented by all AI provider clients. |
| `GeminiClient.java` | Calls Gemini's `generateContent` endpoint and normalizes JSON output. |
| `GroqClient.java` | Calls Groq's OpenAI-compatible chat-completions endpoint using `openai/gpt-oss-20b`. |
| `OpenAiClient.java` | Calls OpenAI chat completions using `gpt-4o-mini`. |
| `ResumeService.java` | Extracts PDF text, builds the resume parser prompt, validates provider JSON, and saves profile data. |
| `ResumeMatchService.java` | Fetches or restores resume JSON, compares it with a job description, and normalizes match results. |
| `JobScamService.java` | Runs heuristic fraud checks and combines them with LLM semantic scoring. |
| `FieldMappingService.java` | Builds form-autofill prompts and converts provider output into a field-ID-to-string mapping. |

### Resources and browser extension

| File | Role |
|---|---|
| `application.yaml` | Spring application name and multipart limits (10 MB file/request maximum). |
| `manifest.json` | Chrome Manifest V3 metadata, permissions, backend host access, popup, service worker, and content script registration. |
| `background.js` | Extension service worker for health checks and generic AI requests. |
| `content.js` | Runs on web pages to scrape job data, detect job pages, scan form fields, apply autofill, and render the scam badge. |
| `popup.html` | Extension UI: tabs, provider/API-key settings, health test, job analysis, resume matching, upload, and autofill actions. |
| `popup.js` | Popup event handling, backend calls, browser storage/cache, page messaging, and result rendering. |

### Tests

| File | Role |
|---|---|
| `AiPilotApplicationTests.java` | Spring Boot context-load test; verifies that the application context starts successfully. |

## Backend Setup

### Requirements

- JDK 17 or later
- Internet access for Maven dependencies and AI provider APIs
- A valid API key for at least one supported provider
- Chrome or another Chromium-based browser for the extension

Verify Java:

```powershell
java -version
```

### Run on Windows

From the project directory:

```powershell
cd D:\LEARNING_HOW_TO_CODE\Apply_Pilot\Apply_Pilot
.\mvnw.cmd spring-boot:run
```

The backend starts on `http://localhost:8080` by default.

### Run tests

```powershell
.\mvnw.cmd test
```

### Build

```powershell
.\mvnw.cmd clean package
```

The packaged JAR is written under `target/`.

## Chrome Extension Setup

1. Start the Spring Boot backend.
2. Open Chrome and visit `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select:

```text
D:\LEARNING_HOW_TO_CODE\Apply_Pilot\Apply_Pilot\src\main\resources\static\extension
```

6. Open the extension popup.
7. Select a provider and enter its API key in the Settings tab.
8. Navigate to a supported or recognizable job page.

The manifest allows calls to `http://localhost:8080/*`, and content scripts are registered for all URLs.

## API Reference

All JSON examples use `http://localhost:8080`.

### Health

`GET /api/health`

Checks whether the backend is reachable.

```powershell
curl.exe http://localhost:8080/api/health
```

### Generic AI generation

`POST /api/ai/generate`

```json
{
  "provider": "gemini",
  "apiKey": "YOUR_API_KEY",
  "prompt": "Return JSON with key status set to ok"
}
```

```powershell
curl.exe -X POST http://localhost:8080/api/ai/generate `
  -H "Content-Type: application/json" `
  -d '{\"provider\":\"gemini\",\"apiKey\":\"YOUR_API_KEY\",\"prompt\":\"Return JSON with key status set to ok\"}'
```

### Upload resume

`POST /api/resume/upload`

Multipart form fields:

| Field | Required | Description |
|---|---:|---|
| `file` | Yes | PDF resume, limited to 10 MB |
| `userId` | No | Defaults to `default-user` |
| `provider` | No | `gemini`, `openai`, or `groq`; defaults to `gemini` |
| `apiKey` | No | API key for the selected provider |

```powershell
curl.exe -X POST http://localhost:8080/api/resume/upload `
  -F "file=@D:\resumes\resume.pdf" `
  -F "userId=user_123" `
  -F "provider=gemini" `
  -F "apiKey=YOUR_API_KEY"
```

Successful upload response:

```json
{
  "userId": "user_123",
  "fileName": "resume.pdf",
  "parsedJson": "{...}",
  "updatedAt": "2026-12-02T10:16:11Z"
}
```

### Get resume

`GET /api/resume?userId=user_123`

Returns file name, extracted raw text, parsed JSON, user ID, and update timestamp.

### Resume match

`POST /api/match-resume`

```json
{
  "userId": "user_123",
  "jobUrl": "https://example.com/jobs/123",
  "jobTitle": "Java Developer",
  "companyName": "Example Inc.",
  "descriptionText": "Job description text",
  "provider": "gemini",
  "resumeJson": ""
}
```

Send the API key in the `X-AI-API-Key` header. The provider can instead be supplied in the body.

Example response:

```json
{
  "matchScore": 72,
  "matchingSkills": ["Java", "Spring Boot"],
  "missingSkills": ["Docker", "Kafka"],
  "suggestions": ["Add Docker deployment experience.", "Emphasize Kafka projects."]
}
```

### Job analysis

`POST /api/analyze-job`

```json
{
  "jobUrl": "https://example.com/jobs/123",
  "jobTitle": "Remote Developer",
  "companyName": "Example Inc.",
  "recruiterContact": "hiring@example.com",
  "salary": "₹10 LPA",
  "descriptionText": "Full job description",
  "provider": "gemini",
  "apiKey": "YOUR_API_KEY"
}
```

Example response:

```json
{
  "scamScore": 30,
  "verdict": "SUSPICIOUS",
  "reasons": ["Recruitment requires further verification."],
  "heuristicFlags": []
}
```

### Autofill field mapping

`POST /api/map-fields`

Send the API key in `X-AI-API-Key`.

```json
{
  "userId": "user_123",
  "jobUrl": "https://example.com/jobs/123",
  "jobTitle": "Java Developer",
  "companyName": "Example Inc.",
  "provider": "gemini",
  "resumeJson": "",
  "missingSkills": ["Docker"],
  "fields": [
    {
      "fieldId": "field_1",
      "tag": "input",
      "type": "text",
      "id": "fullName",
      "name": "full_name",
      "placeholder": "Full name",
      "ariaLabel": "Full name",
      "labelText": "Full name",
      "options": []
    }
  ]
}
```

Example response:

```json
{
  "field_1": "Aarav Sharma"
}
```

## Data Storage

Spring Data JPA creates and uses an H2-backed `resume_profiles` table. A profile is unique by `userId`, so uploading a second PDF for the same user updates its existing profile.

This project does not define an external H2 connection or persistent file location in `application.yaml`. With the default embedded H2 setup, availability and persistence depend on Spring Boot defaults and the runtime configuration. If the application is restarted with a default in-memory database, saved profile data may be lost.

The extension separately stores:

| Storage key pattern | Data |
|---|---|
| `aiProvider` | Selected provider |
| `apiKey` | Provider API key |
| `localUserId` | Extension-generated user ID |
| `resumeProfile_<userId>` | Cached parsed resume |
| `matchCache_<userId>_<jobUrl>` | Resume-match analysis |
| `scamCache_<jobUrl>` | Job scam analysis |

## Provider Configuration

Provider selection is stored in Chrome local storage and sent with backend requests. The provider name controls which Spring service is selected:

| Name | Service bean | External model |
|---|---|---|
| `gemini` | `geminiClient` | Gemini 2.5 Flash |
| `openai` | `openaiClient` | GPT-4o mini |
| `groq` | `groqClient` | `openai/gpt-oss-20b` |

If no provider is supplied, Gemini is used by default. Unsupported providers return a `400 Bad Request` response.

Provider HTTP failures are translated into:

- `401 Unauthorized`: invalid or missing key
- `403 Forbidden`: access or billing restriction
- `429 Too Many Requests`: quota or rate limit
- `502 Bad Gateway`: provider or response parsing failure

## Testing

The current test suite contains one Spring context-load test:

```text
src/test/java/org/dreamers/aipilot/AiPilotApplicationTests.java
```

Run it with:

```powershell
.\mvnw.cmd test
```

No dedicated unit tests are included yet for PDF extraction, provider clients, scam heuristics, resume matching, or field mapping.

## Caching and Privacy

The application sends resume content and job descriptions to the selected third-party AI provider. API keys are:

- Stored in Chrome `chrome.storage.local`
- Sent to the backend for provider calls
- Not read from environment variables or `application.yaml`

Do not commit API keys to source control. The backend is intended to run locally and should not be exposed directly to the public internet without authentication, TLS, rate limiting, and secret management.

In addition:

- Resume text and parsed JSON are stored in the backend database.
- The extension caches profiles and analyses locally.
- Cached values can be used when the backend cannot find a profile.
- The application does not delete browser caches automatically unless stale match caches are removed during resume upload.

## Troubleshooting

### Backend does not start

- Confirm JDK 17 is installed.
- Run `.\mvnw.cmd clean test` to check compilation and test startup.
- Verify port `8080` is available.

### Extension health check fails

- Start the Spring Boot application first.
- Confirm `http://localhost:8080/api/health` is reachable.
- Reload the extension after editing `manifest.json`.
- Check Chrome extension console and backend logs.

### AI key or provider error

- Re-open the Settings tab and save the correct key.
- Verify that the provider account has access and available quota.
- If using Groq or OpenAI, confirm that the configured model remains available.

### Resume upload fails

- Select a PDF file smaller than 10 MB.
- Ensure the PDF contains selectable/readable text; scanned images may not produce usable text.
- Confirm the selected provider has a valid API key.

### No job can be detected

- The content script recognizes several common LinkedIn, Naukri, Indeed, and Internshala URL patterns.
- For other pages, it looks for job-description and apply-related text.
- Reopen the extension popup after loading or refreshing the page.

### No form fields found

- Use a page with visible `input`, `textarea`, or non-hidden `select` elements.
- Dynamically loaded fields may require waiting for the page to finish rendering.
- The autofill button excludes hidden, password, file, submit, and button controls.

### CORS or extension errors

- Confirm the backend allows Chrome extension origins.
- Confirm the manifest host permission contains `http://localhost:8080/*`.
- Avoid changing the backend port unless both the manifest and popup fetch URLs are updated.
