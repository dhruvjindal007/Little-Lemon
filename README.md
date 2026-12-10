<div align="center">

# 🍋 Little Lemon

### A Full-Stack Restaurant Experience with a Local AI Assistant

**Explore the menu · Reserve a table · Build an order · Discover dishes with AI**

A restaurant web application built with React, Django REST Framework and MySQL, combining an interactive dining experience with backend-connected reservations and a menu-aware conversational assistant powered by Ollama.

[![React](https://img.shields.io/badge/React-18-495E57?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Django](https://img.shields.io/badge/Django-5.1.7-495E57?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-F4CE14?style=for-the-badge&logo=mysql&logoColor=333333)](https://www.mysql.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Phi--3_Mini-F4CE14?style=for-the-badge&logo=ollama&logoColor=333333)](https://ollama.com/)

[![DRF](https://img.shields.io/badge/REST_Framework-3.15.2-8B302F?style=flat-square)](https://www.django-rest-framework.org/)
[![React Router](https://img.shields.io/badge/React_Router-7-CA4245?style=flat-square&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Leaflet](https://img.shields.io/badge/Leaflet-Maps-199900?style=flat-square&logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![License](https://img.shields.io/badge/License-Apache_2.0-495E57?style=flat-square)](LICENSE)

**[Live Website ↗](https://little-lemon-three-theta.vercel.app/)** &nbsp;·&nbsp; **[Features](#features)** &nbsp;·&nbsp; **[Architecture](#system-architecture)** &nbsp;·&nbsp; **[Getting Started](#getting-started)** &nbsp;·&nbsp; **[API Reference](#api-reference)**

</div>

---

## Overview

Little Lemon is a full-stack restaurant application that brings menu discovery, table reservations, customer interaction and an ordering interface into one experience. The project pairs a component-based React frontend with a Django REST backend, relational data models and local language-model inference.

Its distinguishing feature is a conversational restaurant assistant: rather than relying on a generic chatbot, the application supplies the restaurant's menu as context for a locally hosted Phi-3 Mini model, enabling dish suggestions and menu-related conversations without a cloud LLM API key.

<table>
<tr>
<td width="50%" valign="top">
<h3>Customer experience</h3>
Browse categorized dishes, explore specials, reserve a table, interact with a cart and ask the AI assistant for suggestions.
</td>
<td width="50%" valign="top">
<h3>Engineering experience</h3>
Explore REST endpoints, token authentication, relational persistence, React state management and local LLM integration.
</td>
</tr>
</table>

## Features

| Module | Capabilities | Implementation |
| :--- | :--- | :--- |
| Restaurant homepage | Hero section, specials, sample testimonials and menu preview | React, Swiper |
| Menu discovery | Categorized dishes with descriptions and prices | Shared frontend menu data |
| Table reservations | Date, time, guest count, occasion and submission feedback | React → DRF → MySQL |
| Customer login | Username/password authentication and token storage | Djoser, DRF token authentication |
| Registration interface | Standard signup and simulated Google signup | Frontend prototype |
| Online ordering | Add/remove quantities, subtotal, delivery charge, tip and demo tax calculation | React local state |
| AI dining assistant | Menu-context prompting, greeting, dish suggestions and chat interface | Django, Ollama, Phi-3 Mini |
| Restaurant location | Interactive map and location marker | React Leaflet, OpenStreetMap |
| Administration | Django admin and REST resources for restaurant data | Django, DRF |

> [!NOTE]
> This is a development-stage restaurant application. Reservations and login have backend integrations; the checkout and signup screens currently demonstrate UI behavior rather than completed payment, order-persistence or registration workflows. The public Vercel URL is a frontend deployment link; backend availability is not guaranteed by that link.

## System architecture

```mermaid
flowchart TB
    U[Restaurant visitor] --> UI[React 18 application]
    UI --> ROUTER[React Router]
    ROUTER --> P[Home / Menu / About]
    ROUTER --> O[Ordering interface]
    ROUTER --> B[Booking / Login]
    UI --> C[AI chat widget]
    P --> M[Shared menu data]
    O --> CART[Local cart state]
    B --> API[Django REST Framework]
    P -. Menu preview request .-> API
    C --> API
    API --> AUTH[Djoser / Token authentication]
    API --> ORM[Django ORM]
    ORM --> DB[(MySQL)]
    API --> OL[Ollama local inference]
    OL --> PHI[Phi-3 Mini]
    classDef ui fill:#495E57,stroke:#495E57,color:#fff;
    classDef accent fill:#F4CE14,stroke:#C6A611,color:#222;
    class UI,ROUTER,API,AUTH ui;
    class DB,OL,PHI accent;
```

The diagram reflects the implemented components, including frontend-only flows and the attempted homepage API integration. The menu preview requires authentication and response-field alignment before it can reliably render database content.

## AI-powered dining assistant

The assistant uses a local model served through Ollama. The React client serializes the shared menu into text and sends it with the latest customer message to Django. The backend constructs a restaurant-specific prompt, requests inference, removes repeated lines and returns the answer to the chat interface.

```mermaid
sequenceDiagram
    actor Guest
    participant Chat as React Chatbot
    participant API as Django chatbot endpoint
    participant LLM as Ollama / Phi-3 Mini
    Guest->>Chat: Ask about a dish
    Chat->>Chat: Format menu context
    Chat->>API: POST message + menu
    API->>API: Construct restaurant prompt
    API->>LLM: POST /api/generate
    LLM-->>API: Generated response
    API->>API: Remove duplicate lines / greetings
    API-->>Chat: JSON response
    Chat-->>Guest: Display suggestion
```

| Configuration | Current implementation |
| :--- | :--- |
| Model | `phi3:mini` |
| Inference host | `http://localhost:11434` |
| Ollama endpoint | `/api/generate` |
| Django endpoint | `POST /restaurant/chatbot/` |
| Context | Categories, dish names, descriptions and prices |
| Response mode | Non-streaming JSON |
| Conversation state | Display history in React; latest message and menu sent per request |

The floating widget includes open/close interactions, click-outside handling and automatic scrolling. The homepage also embeds a chat component. Model output is experimental and should not be treated as verified allergen, dietary or availability information.

## Reservation workflow

```mermaid
flowchart LR
    A[Login] --> B[Store auth token]
    B --> C[Enter booking details]
    C --> D[POST reservation]
    D --> E{API response}
    E -->|Success| F[Confirmation alert]
    E -->|Error| G[Error feedback]
```

The booking form collects the reservation date, one of the predefined time slots, guest count and occasion. It sends a JSON request using the stored authentication token. Django's `BookingViewSet` and serializer handle the record, backed by the `Booking` model.

The displayed slots are static options, not a live capacity or availability calculation. The current data model does not enforce table capacity or prevent overlapping reservations.

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 18, JavaScript, CSS, Create React App (`react-scripts` 5) |
| Routing & UI | React Router DOM 7, Swiper 11, Lucide React, React Icons |
| Mapping | Leaflet 1.9, React Leaflet 4, OpenStreetMap |
| Backend | Python, Django 5.1.7, Django REST Framework 3.15.2 |
| Authentication | Djoser 2.3.1, DRF token and session authentication |
| Database | MySQL, Django ORM, `mysqlclient` |
| AI integration | Ollama, Phi-3 Mini, Python Requests |
| Configuration | python-dotenv, django-cors-headers |
| Frontend hosting | Vercel |

The versions above reflect the repository's declared dependencies; they are not claims of latest releases. Simple JWT is also listed in the Python requirements, but the active REST configuration uses token and session authentication, not JWT.

## Project structure

Selected files and directories inspected in the repository:

```text
Little-Lemon/
├── littlelemon/                  # Django backend
│   ├── manage.py
│   ├── requirements.txt
│   ├── littlelemon/
│   │   ├── settings.py           # Database, apps, REST and CORS configuration
│   │   └── urls.py               # Root URL routing
│   └── reservation/
│       ├── models.py             # Booking, Menu and MenuItem models
│       ├── serializers.py        # REST serialization
│       ├── views.py              # REST views and AI inference integration
│       └── urls.py               # Restaurant API routes
├── project/                      # React frontend
│   ├── package.json
│   ├── vercel.json
│   └── src/
│       ├── index.js              # React and BrowserRouter entry point
│       ├── App.js                # Shared layout and route definitions
│       ├── HomePage.js
│       ├── BookingPage.js
│       ├── Menu.js
│       ├── menuData.js           # Shared menu source (imported by components)
│       ├── Order.js
│       ├── About.js
│       ├── Login.js
│       ├── Signup.js
│       ├── Chatbot.js
│       └── ChatWidget.js
├── .gitignore
├── LICENSE
└── README.md
```

## Getting started

### Prerequisites

- Git
- Python compatible with Django 5.1 and the pinned requirements (Python 3.12 is a reasonable starting point)
- Node.js and npm (Node.js 22 recommended; the existing CRA toolchain may need compatibility troubleshooting)
- MySQL running locally on port `3306`
- Ollama for the optional AI assistant

### 1. Clone the repository

```bash
git clone https://github.com/dhruvjindal007/Little-Lemon.git
cd Little-Lemon
```

### 2. Set up the Django backend

```bash
cd littlelemon
python -m venv .venv
```

<details>
<summary><b>Activate the virtual environment</b></summary>

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Windows Command Prompt**

```bat
.venv\Scripts\activate.bat
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

</details>

```bash
python -m pip install -r requirements.txt
```

Create a MySQL database, for example `littlelemon`, and a local MySQL user with privileges for that database. From an administrative MySQL session:

```sql
CREATE DATABASE littlelemon CHARACTER SET utf8mb4;
CREATE USER 'littlelemon_user'@'localhost' IDENTIFIED BY 'replace-with-a-local-password';
GRANT ALL PRIVILEGES ON littlelemon.* TO 'littlelemon_user'@'localhost';
```

Create `littlelemon/.env` (beside `manage.py`), using your actual database credentials:

```dotenv
NAME=littlelemon
USER=littlelemon_user
PASSWORD=replace-with-your-database-password
SECRET_KEY=replace-with-a-unique-django-secret-key
```

Generate a Django secret key locally if needed:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

> [!IMPORTANT]
> The actual settings use **MySQL**, not SQLite. The database host and port are currently fixed to `127.0.0.1:3306`. Ensure the `.env` values are loaded correctly; existing environment variables (especially `USER` on Unix-like systems) can take precedence with the current dotenv setup. Never commit real credentials or tokens.

Apply migrations and create a development account:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 127.0.0.1:8000
```

Django API: `http://127.0.0.1:8000/` · Admin: `http://127.0.0.1:8000/admin/`

For a normal customer account, create a test user through Django admin or the Djoser registration endpoint. The frontend signup form is currently simulated.

### 3. Run the React frontend

Open a separate terminal at the repository root:

```bash
cd project
npm install
npm start
```

Open **http://localhost:3000**. The current login handler redirects to that address, so use it consistently for the frontend. Keep the backend running on port `8000`.

### 4. Enable the local AI assistant

Install [Ollama](https://ollama.com/) for your operating system, then download the model:

```bash
ollama pull phi3:mini
```

Start the Ollama service if it is not already running:

```bash
ollama serve
```

The model must be accessible from the Django process at `http://localhost:11434`. No external LLM API key is required for this implemented path.

<details>
<summary><b>Troubleshooting local setup</b></summary>

| Issue | What to check |
| :--- | :--- |
| MySQL connection fails | Database exists, credentials match, MySQL is running, and the environment is loaded. |
| `mysqlclient` installation fails | Install the MySQL development headers/build tools required for your operating system. |
| Booking returns unauthorized | Log in using an existing Django user and confirm the `Token` authentication header is sent. |
| Homepage menu fails | Remove the hard-coded credential and align authentication and serializer fields with the UI. |
| AI response fails | Check that Ollama is running, the model has been pulled, and port 11434 is accessible to Django. |
| Frontend uses an unexpected port | Free port 3000 or update the hard-coded login redirect. |

</details>

## Application routes

| Route | Screen |
| :--- | :--- |
| `/` | Homepage and specials |
| `/menu` | Categorized restaurant menu |
| `/booking` | Reservation form |
| `/order` | Ordering and cart demonstration |
| `/about` | Restaurant information and interactive map |
| `/login` | Customer login |
| `/signup` | Registration UI prototype |

## API reference

The following routes are exposed by the inspected Django URL configuration. Restaurant routes are also mounted under `/api/`; this table uses the canonical paths shown below.

| Method | Endpoint | Purpose | Access |
| :--- | :--- | :--- | :--- |
| POST | `/auth/token/login/` | Obtain a DRF authentication token | Credentials |
| POST | `/auth/token/logout/` | Revoke current token | Authenticated |
| POST | `/auth/users/` | Register a user through Djoser | Registration |
| GET, POST | `/restaurant/tables/` | List or create bookings | Authenticated |
| GET, PUT, PATCH, DELETE | `/restaurant/tables/{id}/` | Retrieve, update or delete booking | Authenticated |
| GET, POST | `/restaurant/menu-items/` | List or create menu items | Authenticated |
| GET, PUT, PATCH, DELETE | `/restaurant/menu-items/{id}` | Manage an individual menu item (no trailing slash) | Authenticated |
| GET, POST | `/restaurant/users/` | User viewset collection | Authenticated |
| POST | `/restaurant/chatbot/` | Generate a menu-aware response | Public in current code |
| GET | `/restaurant/message/` | Example JSON message | Public |

<details>
<summary><b>Example API requests</b></summary>

Login:

```bash
curl -X POST http://127.0.0.1:8000/auth/token/login/ \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo","password":"your-password"}'
```

Create a reservation (replace the example token and choose a future date):

```bash
curl -X POST http://127.0.0.1:8000/restaurant/tables/ \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Token YOUR_AUTH_TOKEN' \
  -d '{"date":"2030-06-15","time":"19:00","guests":4,"occasion":"Birthday"}'
```

Ask the AI assistant:

```bash
curl -X POST http://127.0.0.1:8000/restaurant/chatbot/ \
  -H 'Content-Type: application/json' \
  -d '{"message":"Suggest a light dish","menu":"Bruschetta: toasted bread with tomatoes"}'
```

These examples use Bash-style quoting; in PowerShell use `curl.exe` with suitable quoting or `Invoke-RestMethod`.

</details>

### Data models

| Model | Fields (excluding automatically generated IDs) |
| :--- | :--- |
| `Booking` | `date`, `time`, `guests`, `occasion` |
| `Menu` | `title`, `price`, `inventory` |
| `MenuItem` | `title`, `price`, `inventory` |
| Django `User` | Built-in authentication model |

`MenuItem` is the model used by the current menu API. `Menu` is a separate model with similar fields. Bookings do not currently have a user foreign key.

## Build and testing

From `project/`:

```bash
npm run build
npm test -- --watchAll=false
```

From `littlelemon/`, with the Python environment activated and database configured:

```bash
python manage.py check
python manage.py test
```

The frontend uses Create React App, so the production output is `project/build/`. The commands above are available development checks; no test coverage or passing results are claimed here.

## Deployment

The repository links to a [Vercel-hosted frontend](https://little-lemon-three-theta.vercel.app/). Its frontend configuration includes a static build and a catch-all route for client-side navigation.

For a frontend deployment, select `project/` as the root, use `npm run build`, and publish `build/`. Preserve SPA routing for direct visits to paths such as `/booking`.

A fully connected public deployment additionally requires a hosted Django service, a reachable MySQL database and an Ollama instance accessible to the backend. Current frontend requests contain local API URLs, and the chatbot targets a local Ollama service. Configure these addresses before deploying the integrated application; the Vercel frontend alone does not provide the backend or model runtime.

## Development roadmap

- [ ] Replace hard-coded API URLs with a configurable base URL and remove/rotate the hard-coded frontend credential.
- [ ] Align homepage menu rendering with the REST serializer and use the correct authentication scheme.
- [ ] Connect signup to Djoser and implement actual social authentication if required.
- [ ] Add booking ownership, authorization, capacity checks and conflict prevention.
- [ ] Persist orders and cart checkout on the server; add payment integration if needed.
- [ ] Harden production settings: disable debug, configure allowed hosts and CORS, require HTTPS, and improve token storage.
- [ ] Restrict management API permissions and protect the public chatbot with input limits, rate limiting and inference timeouts.
- [ ] Add integration tests for reservations, authentication and AI failure handling.

These items describe recommended next steps, not completed features.

## License

Distributed under the Apache License 2.0. See [LICENSE](LICENSE) for details.

---

<div align="center">

**Little Lemon** · A full-stack restaurant application and local AI integration project

Developed by **[Dhruv Jindal](https://github.com/dhruvjindal007)**

[GitHub Repository](https://github.com/dhruvjindal007/Little-Lemon) &nbsp;·&nbsp; [Live Frontend](https://little-lemon-three-theta.vercel.app/)

</div>
