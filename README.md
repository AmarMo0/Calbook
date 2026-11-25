# Google Calendar AI Assistant

A conversational AI assistant built with **Python, LangChain, and the Google Calendar API** that enables users to interact with their Google Calendar through natural-language requests.

The application connects LLM capabilities with external calendar tools to retrieve calendar events, check availability, and schedule meetings with a customer approval step.

## Overview

The project explores how LLMs can interact with external services through tool integration.

Instead of manually navigating Google Calendar, users can communicate their scheduling requirements in natural language. The assistant interprets the request and interacts with the Google Calendar API to perform the corresponding operations.

## Key Features

- **Natural Language Interaction:** Understands conversational meeting and scheduling requests.
- **Calendar Event Retrieval:** Retrieves existing events from Google Calendar.
- **Availability Lookup:** Checks calendar availability before scheduling.
- **Meeting Scheduling:** Creates calendar events using the Google Calendar API.
- **Tool Integration:** Connects LLM decisions with external calendar operations through LangChain tools.
- **Human-in-the-Loop Approval:** Uses an approval step before executing meeting-booking operations.
- **OAuth 2.0 Authentication:** Uses Google's OAuth authentication flow to authorize calendar access.

## Architecture

The application separates calendar API operations from the LLM agent logic.

```mermaid
flowchart TD
    A([User Request]) --> B[LLM Agent]
    B --> C[Request Interpretation]
    C --> D{Tool Required?}
    D -->|Yes| E[Calendar Tools]
    E --> F[Google Calendar API]
    F --> G[Retrieve Availability]
    G --> H[Preview Meeting Details]
    H --> I{Customer Approval}
    I -->|Approved| J[Create Calendar Event]
    I -->|Rejected| K([End])
    J --> L[Confirmation]
    L --> M([End])
    D -->|No| N[Conversational Response]
```

## Workflow

1. **User Request:** The user provides a scheduling request in natural language.
2. **Request Interpretation:** The LLM interprets the request and determines the required calendar operation.
3. **Tool Selection:** The agent invokes the appropriate calendar tool.
4. **Availability Check:** The application retrieves existing calendar events to evaluate availability.
5. **Meeting Preview:** The proposed meeting details are presented before execution.
6. **Human Approval:** The user approves or rejects the proposed booking.
7. **Event Creation:** Upon approval, the application creates the event through the Google Calendar API.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| LLM Framework | LangChain |
| LLM Provider | OpenAI API |
| Calendar Integration | Google Calendar API |
| Authentication | Google OAuth 2.0 |
| Tool Integration | LangChain Tools |
| Workflow Approval | Human-in-the-Loop |
| State Management | LangGraph-compatible checkpointing |
| Version Control | Git, GitHub |

## Project Structure

```text
google-calendar-assistant/
│
├── agent.py
├── calender.py
├── credentials.json
├── token.json
├── .env
└── .gitignore
```

- `agent.py`: Contains the LLM agent, calendar tools, and approval workflow.
- `calender.py`: Handles Google Calendar authentication and API operations.
- `credentials.json`: Google OAuth client credentials.
- `token.json`: Generated OAuth authentication token.

## Getting Started

### Prerequisites

- Python 3.10+
- Google account with Google Calendar
- Google Cloud project
- OpenAI API key

### 1. Enable Google Calendar API

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select a Google Cloud project.
3. Enable the Google Calendar API.
4. Configure the OAuth consent screen.
5. Create an OAuth 2.0 Desktop Application credential.
6. Download the credentials file and save it as `credentials.json` in the project root.

### 2. Install Dependencies

```bash
pip install google-api-python-client
pip install google-auth-httplib2
pip install google-auth-oauthlib
pip install langchain
pip install langchain-openai
pip install python-dotenv
```

### 3. Configure Environment Variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_api_key
```

### 4. Authentication

On the first execution, Google OAuth authentication is performed to authorize access to the user's calendar.

The generated authentication token is stored locally in `token.json` for subsequent API requests.

### 5. Run the Application

```bash
python agent.py
```

## Security Considerations

- Never commit `credentials.json` or `token.json` to a public repository.
- Keep API keys in environment variables.
- Configure `.gitignore` to exclude credentials and sensitive local files.
- Request only the Google Calendar permissions required by the application.

## Future Improvements

- Meeting rescheduling and cancellation.
- Calendar conflict resolution.
- Recurring meeting support.
- Meeting transcript and notes summarization.
- Improved conversational memory and scheduling preferences.

## Author

**Amar Mohamed Koura**

[GitHub](https://github.com/AmarMo0) | [LinkedIn](https://www.linkedin.com/in/ammar-koura-18090b16b/)
