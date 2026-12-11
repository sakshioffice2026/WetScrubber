# WetScrubber

An ASP.NET Core web application for **designing and evaluating wet scrubbers for gas cleaning**. It combines rigorous process-engineering models (thermodynamics, mass transfer, hydraulics, particulate collection) with a self-learning chemistry predictor, an AI-assisted design agent, and report generation with AI-drafted narratives.

- **Stack:** ASP.NET Core 8 MVC, EF Core 8 + MySQL (Pomelo), cookie + session authentication
- **AI:** local GGUF model via LLamaSharp + Semantic Kernel, optional Groq-hosted LLM for report narratives, scikit-learn predictor service
- **Reports:** QuestPDF, ClosedXML, Open XML
- **Branch:** `main`

---

## Features

| Area | Description |
|---|---|
| **Projects** | Project CRUD with status (Draft, InProgress, Completed, Archived) and metric/other unit systems. |
| **Scrubber designs** | Create, edit, run calculations, view results, create revisions and compare designs. Supported types: **Packed tower, Venturi, Spray tower, Wet cyclone, Impingement plate**. |
| **Pollutants & liquids** | Pollutant library and scrubbing-liquid library with liquid specs (including limestone slurry). |
| **Chemistry** | Chemical reaction records, Henry's-law data, reactive-absorption enhancement and reagent sufficiency checks. |
| **Flowsheets** | Build multi-unit flowsheets (add units and connections), validate them and solve them in topological order. |
| **Diagnostics** | Design diagnostics engine and chemistry validity checks that flag problems with findings. |
| **Reports** | Generate, review and approve reports; export single or batch (PDF / Excel); draft narrative text with AI. |
| **Engineering agent** | Chat-driven design assistant that extracts design inputs, runs the calculation, and optimises. |
| **Self-learning models** | Predicts chemistry for uncurated pollutant/liquid pairs and calibrates design outcomes, and retrains as curated data grows. |

### Engineering models (`WetScrubber.Business`)

- **Thermodynamics:** Henry's law, Peng–Robinson EOS, NRTL activity model, acid/base speciation, reactive absorption, heat of absorption, energy balance
- **Mass transfer:** Onda correlation, Fuller and Wilke–Chang diffusivities, flooding and pressure-drop correlations, structured-packing height, rigorous tower ODE solvers, limestone slurry hydraulics
- **Particulate:** Cunningham slip, particle-size distribution, fractional efficiency, Venturi collection model
- **Wet cyclone** and **impingement plate** hydraulics, absorption and particulate models
- **Flowsheet:** unit operations, liquid streams, design-spec solver, topological solver, validator

---

## Repository layout

```
WetScrubber.sln
├── WetScrubber/                 MVC web app (controllers, views, plugins, calculation services, report export)
├── WetScrubber.Business/        Engineering models + AI clients
│   └── GNN/                     Python FastAPI predictor service (chemistry + design outcome)
├── WetScrubber.Database/        EF Core DbContext, entities, enums, Migrations/*.sql patch scripts
├── WetScrubber.Models/          DTOs / view models
├── WetScrubber.Repositories/    Repositories and unit of work
├── EngineeringAI.Core/          Reusable agent core: LLM provider, orchestrator, prompt sanitizer, draft state
├── Abstractions/ Agent/ Llm/ Security/ State/   Standalone projects mirroring EngineeringAI.Core pieces
├── Tests/                       xUnit: engine, spray tower, wet cyclone, impingement plate, speciation, solver contracts
└── WetScrubber.Business.Tests/  xUnit: Phase 5 regression tests
```

---

## Prerequisites

- .NET 8 SDK
- MySQL 8
- Python 3.10+ (chemistry/design predictor)
- A local **GGUF** model file for the engineering agent
- (Optional) a Groq API key for AI-drafted report narratives

---

## Setup

### 1. Create `WetScrubber/appsettings.json`

This file is **git-ignored**, so create it yourself. The app refuses to start without the connection string.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=wetscrubber;User=<user>;Password=<password>;"
  },
  "ChemistryPrediction": {
    "BaseUrl": "http://localhost:8500/",
    "TimeoutSeconds": 5
  },
  "EngineeringAI": {
    "Llama": {
      "ModelPath": "<path to .gguf>",
      "ContextSize": 2048,
      "GpuLayerCount": 0,
      "MaxTokens": 256,
      "Temperature": 0.0
    }
  },
  "Groq": {
    "ApiKey": "",
    "Model": "llama-3.3-70b-versatile"
  }
}
```

| Section | Notes |
|---|---|
| `ChemistryPrediction:BaseUrl` | **Required outside Development.** In Development it falls back to `http://localhost:8500/`. |
| `EngineeringAI:Llama:ModelPath` | **Must point to an existing file outside Development.** |
| `Groq` | Optional. Prefer an environment variable (`Groq__ApiKey`) or user-secrets over a file. |
| `DesignBasis`, `FanSizing` | Optional overrides for design constants (pump heads, freeboard, void fraction, cyclone limits, fan sizing). The defaults are documented in the source as **unverified placeholders**, so have a process engineer review them. |

### 2. Database

Create the MySQL database and the schema from the EF model (the repo has no EF migrations or `EnsureCreated` call). For a database created before Phase 5, apply the patch script once:

```bash
mysql -u <user> -p wetscrubber < WetScrubber.Database/Migrations/Phase5_ValidationBreadth.sql
```

Reference data such as Henry's-law values ships as seed code in `WetScrubber.Database`.

### 3. Predictor service (Python)

```bash
cd WetScrubber.Business/GNN
pip install -r requirements.txt
export WETSCRUBBER_DB_URL="mysql+pymysql://<user>:<password>@localhost:3306/wetscrubber"
uvicorn chemistrypredictor:app --host 0.0.0.0 --port 8500
```

How it behaves:

- It reads curated data from the app's MySQL tables (`ChemicalReactions`, `DesignOutcomes`).
- It trains scikit-learn models once enough rows exist (`MIN_TRAINING_ROWS_CHEMISTRY` and `MIN_TRAINING_ROWS_DESIGN`, default 8 each).
- It retrains automatically by polling every `RETRAIN_POLL_MINUTES` (default 15).
- The .NET app can trigger an immediate retrain through `POST /retrain`.
- Below the minimum row count, `/predict` falls back to a KNN heuristic, so a fresh install still works.
- Trained models are saved in `GNN/model_store/`.

### 4. Run

```bash
cd WetScrubber
dotnet run
```

The default route is `Account/Login`. Register an account there. New users get the **Engineer** role (roles are Admin, Engineer and Viewer).

### 5. Tests

```bash
dotnet test
```

---

## Security notes

- Never commit real API keys or connection strings. `appsettings.json` is already git-ignored.
- `PromptSanitizer` (in `EngineeringAI.Core`) cleans user text before it reaches the local LLM.
- Registration creates Engineer accounts by default, so grant Admin rights only through the database or admin tooling.

---

## Known notes

- **Duplicated AI projects:** `Abstractions`, `Agent`, `Llm`, `Security` and `State` each contain files that also exist under `EngineeringAI.Core`. Check which set the web app actually references before editing either.
- **Unverified constants:** design-basis defaults, spray-tower and Venturi sizing rules and cyclone limits are marked as placeholders in the code and should be verified against standards or vendor data before real design use.
- `WetScrubber.Business` contains two `Example_Phase*` thermodynamics files, which look like usage examples rather than production code.
- Serilog setup in `Program.cs` is commented out.
