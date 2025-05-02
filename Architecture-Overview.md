### Architecture Overview

#### Related Files:

app/main.pyapp/core/config.pyREADME.md

Architecture Overview
---------------------

This document provides an overview of the architecture of the Grant Watchers API, focusing on the core components defined in `app/main.py`, `app/core/config.py`, and the information presented in `README.md`.

### 1\. Purpose and Functionality

The Grant Watchers API is designed to aggregate and manage grant opportunities from Grants.gov. It provides functionalities such as:

*   Fetching grant opportunities based on keywords
*   Storing grant data in a Supabase database
*   Generating summaries of grant opportunities using AI
*   Matching organizations with relevant grant opportunities
*   Sending email notifications about matching grants

### 2\. Core Components

The main components of the architecture are described below, with code snippets and explanations.

#### 2.1. `app/main.py`

This file serves as the entry point for the FastAPI application. It defines the API endpoints and integrates various modules to handle requests.

`1from fastapi import FastAPI 2from app.api.v1 import grants, keywords, webhooks, organizations, email 3from fastapi.middleware.cors import CORSMiddleware 4 5app = FastAPI() 6 7# CORS setup 8origins = [ 9    "http://localhost", 10    "http://localhost:8080", 11    "*", 12] 13 14app.add_middleware( 15    CORSMiddleware, 16    allow_origins=origins, 17    allow_credentials=True, 18    allow_methods=["*"], 19    allow_headers=["*"], 20) 21 22# Include routers 23app.include_router(grants.router) 24app.include_router(keywords.router) 25app.include_router(webhooks.router) 26app.include_router(organizations.router) 27app.include_router(email.router)`

**Explanation:**

*   The code initializes a FastAPI application.
*   CORS middleware is configured to allow requests from specified origins.
*   API routers for `grants`, `keywords`, `webhooks`, `organizations`, and `email` are included, which define the API endpoints.

#### 2.2. `app/core/config.py`

This file manages the application's configuration using environment variables.

`1import os 2from dotenv import load_dotenv 3 4load_dotenv() 5 6class Settings: 7    SECRET_KEY: str = os.getenv("SECRET_KEY") 8    WEBHOOK_SECRET: str = os.getenv("WEBHOOK_SECRET") 9    SUPABASE_URL: str = os.getenv("SUPABASE_URL") 10    SUPABASE_KEY: str = os.getenv("SUPABASE_KEY") 11    OPENAI_API_KEY: str = os.getenv("OPENAI_API_KEY") 12    OLLAMA_API_URL: str = os.getenv("OLLAMA_API_URL", "http://localhost:11434") 13    API_BASE_URL: str = os.getenv("API_BASE_URL", "http://localhost:8020/api/v1") 14 15settings = Settings()`

**Explanation:**

*   The code loads environment variables from a `.env` file.
*   A `Settings` class is defined to hold the configuration values, such as API keys and URLs.
*   Default values are provided for some variables (e.g., `OLLAMA_API_URL`, `API_BASE_URL`).

#### 2.3. `README.md`

The `README.md` file provides essential information about the project, including setup instructions, API endpoints, and usage examples. It serves as the primary documentation for developers. Key aspects include:

*   **Setup Instructions**: Details on how to clone the repository, create a virtual environment, install dependencies, and configure environment variables.
*   **Database Setup**: SQL schema for creating the `grants` table in Supabase.
*   **API Endpoints**: Descriptions and examples of available API endpoints for managing grants, keywords, organizations, and webhooks.
*   **Grant Summaries**: Instructions on how to generate grant summaries using the OpenAI or Ollama models.
*   **Scheduled Tasks**: Information on how to set up cron jobs for automated tasks.
*   **Troubleshooting**: Tips for resolving common issues, such as environment variable loading and API connection problems.

### 3\. Component Relationships and Data Flow

The following Mermaid diagram illustrates the relationships between the main components:

#mermaid-0mm9d5m{font-family:system-ui,-apple-system,sans-serif;font-size:16px;fill:#000000;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-0mm9d5m .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-0mm9d5m .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-0mm9d5m .error-icon{fill:#552222;}#mermaid-0mm9d5m .error-text{fill:#552222;stroke:#552222;}#mermaid-0mm9d5m .edge-thickness-normal{stroke-width:1px;}#mermaid-0mm9d5m .edge-thickness-thick{stroke-width:3.5px;}#mermaid-0mm9d5m .edge-pattern-solid{stroke-dasharray:0;}#mermaid-0mm9d5m .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-0mm9d5m .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-0mm9d5m .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-0mm9d5m .marker{fill:#666;stroke:#666;}#mermaid-0mm9d5m .marker.cross{stroke:#666;}#mermaid-0mm9d5m svg{font-family:system-ui,-apple-system,sans-serif;font-size:16px;}#mermaid-0mm9d5m p{margin:0;}#mermaid-0mm9d5m .label{font-family:system-ui,-apple-system,sans-serif;color:#000000;}#mermaid-0mm9d5m .cluster-label text{fill:#333;}#mermaid-0mm9d5m .cluster-label span{color:#333;}#mermaid-0mm9d5m .cluster-label span p{background-color:transparent;}#mermaid-0mm9d5m .label text,#mermaid-0mm9d5m span{fill:#000000;color:#000000;}#mermaid-0mm9d5m .node rect,#mermaid-0mm9d5m .node circle,#mermaid-0mm9d5m .node ellipse,#mermaid-0mm9d5m .node polygon,#mermaid-0mm9d5m .node path{fill:#eee;stroke:#999;stroke-width:1px;}#mermaid-0mm9d5m .rough-node .label text,#mermaid-0mm9d5m .node .label text,#mermaid-0mm9d5m .image-shape .label,#mermaid-0mm9d5m .icon-shape .label{text-anchor:middle;}#mermaid-0mm9d5m .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-0mm9d5m .rough-node .label,#mermaid-0mm9d5m .node .label,#mermaid-0mm9d5m .image-shape .label,#mermaid-0mm9d5m .icon-shape .label{text-align:center;}#mermaid-0mm9d5m .node.clickable{cursor:pointer;}#mermaid-0mm9d5m .root .anchor path{fill:#666!important;stroke-width:0;stroke:#666;}#mermaid-0mm9d5m .arrowheadPath{fill:#333333;}#mermaid-0mm9d5m .edgePath .path{stroke:#666;stroke-width:2.0px;}#mermaid-0mm9d5m .flowchart-link{stroke:#666;fill:none;}#mermaid-0mm9d5m .edgeLabel{background-color:white;text-align:center;}#mermaid-0mm9d5m .edgeLabel p{background-color:white;}#mermaid-0mm9d5m .edgeLabel rect{opacity:0.5;background-color:white;fill:white;}#mermaid-0mm9d5m .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-0mm9d5m .cluster rect{fill:hsl(0, 0%, 98.9215686275%);stroke:#707070;stroke-width:1px;}#mermaid-0mm9d5m .cluster text{fill:#333;}#mermaid-0mm9d5m .cluster span{color:#333;}#mermaid-0mm9d5m div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:system-ui,-apple-system,sans-serif;font-size:12px;background:hsl(-160, 0%, 93.3333333333%);border:1px solid #707070;border-radius:2px;pointer-events:none;z-index:100;}#mermaid-0mm9d5m .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#000000;}#mermaid-0mm9d5m rect.text{fill:none;stroke-width:0;}#mermaid-0mm9d5m .icon-shape,#mermaid-0mm9d5m .image-shape{background-color:white;text-align:center;}#mermaid-0mm9d5m .icon-shape p,#mermaid-0mm9d5m .image-shape p{background-color:white;padding:2px;}#mermaid-0mm9d5m .icon-shape rect,#mermaid-0mm9d5m .image-shape rect{opacity:0.5;background-color:white;fill:white;}#mermaid-0mm9d5m .node rect,#mermaid-0mm9d5m .node circle,#mermaid-0mm9d5m .node ellipse,#mermaid-0mm9d5m .node polygon,#mermaid-0mm9d5m .node path{fill:#f4f4f4;stroke:#999;stroke-width:1px;}#mermaid-0mm9d5m .edgePath .path{stroke:#666;stroke-width:1.5px;}#mermaid-0mm9d5m .edgeLabel{background-color:transparent;color:#fff;}#mermaid-0mm9d5m .label{color:#fff;}#mermaid-0mm9d5m .cluster rect{fill:#f4f4f4;stroke:#999;stroke-width:1px;}#mermaid-0mm9d5m .actor{fill:#f4f4f4;stroke:#999;stroke-width:1px;}#mermaid-0mm9d5m text.actor{fill:#fff;stroke:none;}#mermaid-0mm9d5m .messageText{fill:#fff;stroke:none;}#mermaid-0mm9d5m .messageLine0,#mermaid-0mm9d5m .messageLine1{stroke:#666;}#mermaid-0mm9d5m .noteText{fill:#fff;}#mermaid-0mm9d5m \[data-theme="dark"\] .node rect,#mermaid-0mm9d5m \[data-theme="dark"\] .node circle,#mermaid-0mm9d5m \[data-theme="dark"\] .node ellipse,#mermaid-0mm9d5m \[data-theme="dark"\] .node polygon,#mermaid-0mm9d5m \[data-theme="dark"\] .node path{fill:#2d3748;stroke:#4a5568;}#mermaid-0mm9d5m \[data-theme="dark"\] .edgePath .path{stroke:#a0aec0;}#mermaid-0mm9d5m \[data-theme="dark"\] .edgeLabel{background-color:#1a202c;color:#e2e8f0;}#mermaid-0mm9d5m \[data-theme="dark"\] .label{color:#e2e8f0;}#mermaid-0mm9d5m \[data-theme="dark"\] .cluster rect{fill:#2d3748;stroke:#4a5568;}#mermaid-0mm9d5m \[data-theme="dark"\] .flowchart-link{stroke:#a0aec0;}#mermaid-0mm9d5m \[data-theme="dark"\] .actor{fill:#2d3748;stroke:#4a5568;}#mermaid-0mm9d5m \[data-theme="dark"\] text.actor{fill:#e2e8f0;stroke:none;}#mermaid-0mm9d5m \[data-theme="dark"\] .messageText{fill:#ffffff;stroke:none;font-weight:500;}#mermaid-0mm9d5m \[data-theme="dark"\] .messageLine0,#mermaid-0mm9d5m \[data-theme="dark"\] .messageLine1{stroke:#a0aec0;stroke-width:1.5px;}#mermaid-0mm9d5m \[data-theme="dark"\] .noteText{fill:#e2e8f0;}#mermaid-0mm9d5m \[data-theme="dark"\] #sequenceNumber{fill:#ffffff;}#mermaid-0mm9d5m \[data-theme="dark"\] text.sequenceText{fill:#ffffff;font-weight:500;}#mermaid-0mm9d5m \[data-theme="dark"\] text.loopText,#mermaid-0mm9d5m \[data-theme="dark"\] text.loopText tspan{fill:#ffffff;}#mermaid-0mm9d5m \[data-theme="dark"\] .messageText,#mermaid-0mm9d5m \[data-theme="dark"\] text.sequenceText{paint-order:stroke;stroke:#1a202c;stroke-width:2px;stroke-linecap:round;stroke-linejoin:round;}#mermaid-0mm9d5m text\[text-anchor\]\[dominant-baseline\],#mermaid-0mm9d5m text\[text-anchor\]\[alignment-baseline\]{fill:#fff!important;}#mermaid-0mm9d5m :root{--mermaid-font-family:system-ui,-apple-system,sans-serif;}

Client Application

FastAPI - app/main.py

API Routers

Business Logic

Supabase Database

Ollama/DeepSeek AI

app/core/config.py

Environment Variables

Click to zoom

**Explanation:**

1.  The **Client Application** (e.g., a web browser or a script) sends requests to the **FastAPI** application (`app/main.py`).
2.  FastAPI routes the requests to the appropriate **API Routers** (e.g., `grants`, `keywords`).
3.  The API Routers delegate the requests to the **Business Logic** layer, which contains the core functionality of the application.
4.  The Business Logic interacts with the **Supabase Database** to store and retrieve data.
5.  For generating grant summaries, the Business Logic interacts with **Ollama/DeepSeek AI**.
6.  The **`app/core/config.py`** component provides configuration settings to the FastAPI application, loading them from **Environment Variables**.

### 4\. Architecture

The architecture follows a layered approach:

1.  **Presentation Layer**: Handles incoming requests and returns responses (FastAPI endpoints).
2.  **Business Logic Layer**: Implements the core functionality of the application, such as fetching grants, generating summaries, and matching organizations.
3.  **Data Access Layer**: Interacts with the Supabase database to store and retrieve data.
4.  **External Services Layer**: Integrates with external services such as Grants.gov API and Ollama/DeepSeek AI.
5.  **Configuration Layer**: Manages application settings using environment variables.

### 5\. API Workflow Example

The following sequence diagram illustrates the workflow for fetching grant opportunities based on keywords:

SupabaseGrantsGovAPIKeywordsRouterFastAPIClientSupabaseGrantsGovAPIKeywordsRouterFastAPIClient#mermaid-wmrobsq{font-family:system-ui,-apple-system,sans-serif;font-size:16px;fill:#000000;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-wmrobsq .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-wmrobsq .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-wmrobsq .error-icon{fill:#552222;}#mermaid-wmrobsq .error-text{fill:#552222;stroke:#552222;}#mermaid-wmrobsq .edge-thickness-normal{stroke-width:1px;}#mermaid-wmrobsq .edge-thickness-thick{stroke-width:3.5px;}#mermaid-wmrobsq .edge-pattern-solid{stroke-dasharray:0;}#mermaid-wmrobsq .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-wmrobsq .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-wmrobsq .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-wmrobsq .marker{fill:#666;stroke:#666;}#mermaid-wmrobsq .marker.cross{stroke:#666;}#mermaid-wmrobsq svg{font-family:system-ui,-apple-system,sans-serif;font-size:16px;}#mermaid-wmrobsq p{margin:0;}#mermaid-wmrobsq .actor{stroke:hsl(0, 0%, 83%);fill:#eee;}#mermaid-wmrobsq text.actor>tspan{fill:#333;stroke:none;}#mermaid-wmrobsq .actor-line{stroke:hsl(0, 0%, 83%);}#mermaid-wmrobsq .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:#333;}#mermaid-wmrobsq .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:#333;}#mermaid-wmrobsq #arrowhead path{fill:#333;stroke:#333;}#mermaid-wmrobsq .sequenceNumber{fill:white;}#mermaid-wmrobsq #sequencenumber{fill:#333;}#mermaid-wmrobsq #crosshead path{fill:#333;stroke:#333;}#mermaid-wmrobsq .messageText{fill:#333;stroke:none;}#mermaid-wmrobsq .labelBox{stroke:hsl(0, 0%, 83%);fill:#eee;}#mermaid-wmrobsq .labelText,#mermaid-wmrobsq .labelText>tspan{fill:#333;stroke:none;}#mermaid-wmrobsq .loopText,#mermaid-wmrobsq .loopText>tspan{fill:#333;stroke:none;}#mermaid-wmrobsq .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:hsl(0, 0%, 83%);fill:hsl(0, 0%, 83%);}#mermaid-wmrobsq .note{stroke:#999;fill:#666;}#mermaid-wmrobsq .noteText,#mermaid-wmrobsq .noteText>tspan{fill:#fff;stroke:none;}#mermaid-wmrobsq .activation0{fill:#f4f4f4;stroke:#666;}#mermaid-wmrobsq .activation1{fill:#f4f4f4;stroke:#666;}#mermaid-wmrobsq .activation2{fill:#f4f4f4;stroke:#666;}#mermaid-wmrobsq .actorPopupMenu{position:absolute;}#mermaid-wmrobsq .actorPopupMenuPanel{position:absolute;fill:#eee;box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#mermaid-wmrobsq .actor-man line{stroke:hsl(0, 0%, 83%);fill:#eee;}#mermaid-wmrobsq .actor-man circle,#mermaid-wmrobsq line{stroke:hsl(0, 0%, 83%);fill:#eee;stroke-width:2px;}#mermaid-wmrobsq .node rect,#mermaid-wmrobsq .node circle,#mermaid-wmrobsq .node ellipse,#mermaid-wmrobsq .node polygon,#mermaid-wmrobsq .node path{fill:#f4f4f4;stroke:#999;stroke-width:1px;}#mermaid-wmrobsq .edgePath .path{stroke:#666;stroke-width:1.5px;}#mermaid-wmrobsq .edgeLabel{background-color:transparent;color:#fff;}#mermaid-wmrobsq .label{color:#fff;}#mermaid-wmrobsq .cluster rect{fill:#f4f4f4;stroke:#999;stroke-width:1px;}#mermaid-wmrobsq .actor{fill:#f4f4f4;stroke:#999;stroke-width:1px;}#mermaid-wmrobsq text.actor{fill:#fff;stroke:none;}#mermaid-wmrobsq .messageText{fill:#fff;stroke:none;}#mermaid-wmrobsq .messageLine0,#mermaid-wmrobsq .messageLine1{stroke:#666;}#mermaid-wmrobsq .noteText{fill:#fff;}#mermaid-wmrobsq \[data-theme="dark"\] .node rect,#mermaid-wmrobsq \[data-theme="dark"\] .node circle,#mermaid-wmrobsq \[data-theme="dark"\] .node ellipse,#mermaid-wmrobsq \[data-theme="dark"\] .node polygon,#mermaid-wmrobsq \[data-theme="dark"\] .node path{fill:#2d3748;stroke:#4a5568;}#mermaid-wmrobsq \[data-theme="dark"\] .edgePath .path{stroke:#a0aec0;}#mermaid-wmrobsq \[data-theme="dark"\] .edgeLabel{background-color:#1a202c;color:#e2e8f0;}#mermaid-wmrobsq \[data-theme="dark"\] .label{color:#e2e8f0;}#mermaid-wmrobsq \[data-theme="dark"\] .cluster rect{fill:#2d3748;stroke:#4a5568;}#mermaid-wmrobsq \[data-theme="dark"\] .flowchart-link{stroke:#a0aec0;}#mermaid-wmrobsq \[data-theme="dark"\] .actor{fill:#2d3748;stroke:#4a5568;}#mermaid-wmrobsq \[data-theme="dark"\] text.actor{fill:#e2e8f0;stroke:none;}#mermaid-wmrobsq \[data-theme="dark"\] .messageText{fill:#ffffff;stroke:none;font-weight:500;}#mermaid-wmrobsq \[data-theme="dark"\] .messageLine0,#mermaid-wmrobsq \[data-theme="dark"\] .messageLine1{stroke:#a0aec0;stroke-width:1.5px;}#mermaid-wmrobsq \[data-theme="dark"\] .noteText{fill:#e2e8f0;}#mermaid-wmrobsq \[data-theme="dark"\] #sequenceNumber{fill:#ffffff;}#mermaid-wmrobsq \[data-theme="dark"\] text.sequenceText{fill:#ffffff;font-weight:500;}#mermaid-wmrobsq \[data-theme="dark"\] text.loopText,#mermaid-wmrobsq \[data-theme="dark"\] text.loopText tspan{fill:#ffffff;}#mermaid-wmrobsq \[data-theme="dark"\] .messageText,#mermaid-wmrobsq \[data-theme="dark"\] text.sequenceText{paint-order:stroke;stroke:#1a202c;stroke-width:2px;stroke-linecap:round;stroke-linejoin:round;}#mermaid-wmrobsq text\[text-anchor\]\[dominant-baseline\],#mermaid-wmrobsq text\[text-anchor\]\[alignment-baseline\]{fill:#fff!important;}#mermaid-wmrobsq :root{--mermaid-font-family:system-ui,-apple-system,sans-serif;}GET /api/v1/grants/search?keyword=researchRoute to search\_grants endpointCall Grants.gov API with keywordReturn grant opportunitiesStore grant dataAcknowledge data storageReturn results to FastAPIReturn grant opportunities

Click to zoom

**Explanation:**

1.  The **Client** sends a GET request to the `/api/v1/grants/search` endpoint with a keyword.
2.  **FastAPI** routes the request to the `search_grants` endpoint in the `KeywordsRouter`.
3.  The `KeywordsRouter` calls the **Grants.gov API** with the provided keyword.
4.  The **Grants.gov API** returns grant opportunities matching the keyword.
5.  The `KeywordsRouter` stores the grant data in the **Supabase** database.
6.  **Supabase** acknowledges the data storage.
7.  The `KeywordsRouter` returns the results to **FastAPI**.
8.  **FastAPI** returns the grant opportunities to the **Client**.

### 6\. Setup and Usage Instructions

1.  **Clone the Repository**:
    
    `1git clone https://github.com/quixilabs/api-grant-watchers.git 2cd api-grant-watchers`
    
2.  **Create a Virtual Environment**:
    
    `1python -m venv venv 2source venv/bin/activate  # On Windows: venv\Scripts\activate`
    
3.  **Install Dependencies**:
    
    `1pip install -r requirements.txt`
    
4.  **Configure Environment Variables**:
    
    *   Copy `.env.example` to `.env`:
        
        `1cp .env.example .env`
        
    *   Update the `.env` file with your Supabase URL, API key, OpenAI API key (if using OpenAI for summaries), and other necessary configurations.
5.  **Run Database Migrations**:
    
    `1python apply_migrations.py`
    
6.  **Start the Application**:
    
    `1python run.py`
    
    The API will be available at `http://localhost:8020`.
    

### 7\. Conclusion

This architecture overview provides a comprehensive understanding of the Grant Watchers API, including its core components, relationships, data flow, and setup instructions. By following this guide, developers can effectively contribute to and maintain the project.

#### Related Pages:

API EndpointsDatabase Schema