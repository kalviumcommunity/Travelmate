# TravelMate – Low-Level Design (LLD)

## 1. Introduction

This document describes the low-level design of TravelMate, an AI-powered travel planning application.

The application uses React.js for the frontend and Python FastAPI for the backend. Gemini 1.5 Flash is integrated into the backend to generate personalized travel itineraries.

## 2. Application Structure

The system is divided into two primary parts:

- Frontend application
- Backend application

### 2.1 Frontend

The frontend is responsible for user interaction and communication with the backend.

Main responsibilities:
- Display the travel planning interface.
- Accept travel-related user inputs.
- Send itinerary generation requests.
- Handle API responses.
- Display generated itinerary content.

### 2.2 Backend

The backend uses FastAPI to expose REST API endpoints.

Main responsibilities:
- Receive frontend requests.
- Validate and process input data.
- Prepare prompts for the Gemini model.
- Send requests to Gemini 1.5 Flash.
- Return generated itinerary content.

## 3. API Implementation

### 3.1 Generate Itinerary API

**Endpoint:** `/api/generate`  
**HTTP Method:** `POST`  
**Backend Framework:** FastAPI

**Purpose:**

Accept travel requirements from the frontend and generate a personalized itinerary using Gemini 1.5 Flash.

**Processing Flow:**

1. Receive the POST request.
2. Extract the submitted travel information.
3. Validate the required input.
4. Prepare the prompt for the AI model.
5. Send the prompt to Gemini 1.5 Flash.
6. Receive the generated itinerary.
7. Return the result as an API response.

**Conceptual Request Example:**

```json
{
  "destination": "Example destination",
  "preferences": "Sightseeing and local food"
}
```

*Note: This is an illustrative example, not a verified copy of the actual request schema.*

**Conceptual Response Example:**

```json
{
  "itinerary": "AI-generated travel itinerary"
}
```

*The actual response property names must be checked against the FastAPI implementation.*

## 4. AI Integration

### 4.1 Model

**Model:** Gemini 1.5 Flash

The backend uses the Gemini model to generate travel suggestions from user-provided requirements.

### 4.2 AI Processing Steps

1. Receive travel input from the frontend.
2. Convert the input into a prompt.
3. Send the prompt to Gemini 1.5 Flash.
4. Receive the generated response.
5. Return the response through the API.

### 4.3 API Credential Management

The Gemini API key should be stored in a backend environment variable.

```env
GEMINI_API_KEY=your_api_key
```

The credential should not be hardcoded into frontend source files or committed to GitHub.

## 5. Frontend-Backend Communication

The React frontend communicates with the FastAPI backend using HTTP requests.

**Request Configuration:**

- Method: POST
- Endpoint: `/api/generate`
- Content Type: JSON

**Communication Sequence:**

```text
User
 |
 v
React Component
 |
 v
API Request
 |
 v
FastAPI Endpoint
 |
 v
Gemini Integration
 |
 v
Generated Response
 |
 v
React Component
 |
 v
Display Itinerary
```

## 6. Error Handling

The application should account for possible failures during itinerary generation.

| Scenario | Expected Handling |
|---|---|
| Missing required input | Return an appropriate validation error |
| Backend unavailable | Display a request failure message |
| Gemini API failure | Handle the model request error |
| Invalid API response | Avoid displaying malformed output |
| Network failure | Inform the user that the request could not be completed |

These are expected error-handling requirements; verify the exact implemented behavior in the code.

## 7. Configuration

### Backend

The backend runs locally on port `8000`.

Example development command:

```bash
uvicorn main:app --reload --port 8000
```

The production server should bind to the host and port provided by its deployment environment.

### Frontend

The frontend should use a configurable backend API base URL.

Example:

```env
VITE_API_URL=http://localhost:8000
```

The deployed frontend should use the deployed backend URL instead of localhost.

## 8. Deployment

The planned deployment configuration:

- Frontend: Netlify
- Backend: Render
- AI integration: Gemini API

Backend start command:

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

Required deployment configuration:
- Configure `GEMINI_API_KEY` in backend environment variables.
- Configure `VITE_API_URL` in frontend environment variables.
- Configure backend CORS for the deployed frontend origin.

## 9. Limitations

- AI-generated suggestions may require independent verification.
- The application does not establish real-time availability of travel services.
- Hotel and flight bookings are not documented as implemented.
- External travel-service integrations are not documented as implemented.
- Generated itineraries should not be treated as verified booking information.

## 10. Future Improvements

- Add persistent itinerary storage.
- Add user accounts if authentication is implemented.
- Integrate verified destination and map data.
- Support itinerary editing and regeneration.
- Add automated API testing.
- Improve validation and structured itinerary output.