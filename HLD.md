# TravelMate – High-Level Design (HLD)

## 1. Introduction

TravelMate is an AI-powered travel planning application that generates personalized itineraries based on user-provided travel requirements.

The system follows a frontend-backend architecture. The React frontend collects user inputs and communicates with a Python FastAPI backend. The backend integrates with Google's Gemini 1.5 Flash model to generate travel suggestions.

## 2. System Architecture

The application consists of three main components:

1. **Frontend:** React.js application responsible for user interaction and displaying generated itineraries.
2. **Backend:** Python FastAPI application responsible for receiving requests, processing inputs, and communicating with the AI model.
3. **AI Service:** Gemini 1.5 Flash, which generates itinerary suggestions based on the submitted travel requirements.

### Architecture Flow

```text
              USER
                |
                v
        REACT FRONTEND
                |
                | REST API Request
                v
        FASTAPI BACKEND
          Port: 8000
                |
                v
       INPUT PROCESSING
                |
                v
       GEMINI 1.5 FLASH
                |
                v
       GENERATED ITINERARY
                |
                v
        FASTAPI RESPONSE
                |
                v
        REACT FRONTEND
                |
                v
          USER OUTPUT
```

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Python |
| Backend Framework | FastAPI |
| AI Integration | Gemini 1.5 Flash |
| API Style | REST |
| Server | Uvicorn |

## 4. Major System Components

### 4.1 Frontend Layer

The frontend provides the user interface for entering travel requirements and viewing generated itineraries.

Responsibilities:
- Collect travel-related inputs.
- Send requests to the backend.
- Display generated itinerary responses.
- Present the output in a user-readable format.

### 4.2 Backend Layer

The backend is developed using Python and FastAPI.

Responsibilities:
- Receive frontend API requests.
- Process travel-related input.
- Prepare the request for the AI model.
- Communicate with Gemini 1.5 Flash.
- Return the generated response to the frontend.

### 4.3 AI Integration Layer

Gemini 1.5 Flash is used to generate personalized travel suggestions.

Responsibilities:
- Process the travel requirements provided to the backend.
- Generate itinerary suggestions.
- Return generated content to the backend for delivery to the frontend.

## 5. API Design

### Generate Travel Itinerary

| Property | Description |
|---|---|
| Endpoint | `/api/generate` |
| Method | POST |
| Framework | FastAPI |
| Purpose | Generate an AI-based travel itinerary |

**Request Flow:**
1. The user enters travel requirements.
2. The frontend sends a POST request.
3. FastAPI receives and processes the input.
4. The backend communicates with Gemini 1.5 Flash.
5. The generated itinerary is returned to the frontend.

The exact request and response field names should be documented from the implemented API code.

## 6. Data Flow

1. User enters travel preferences in the React application.
2. Frontend sends the information to the FastAPI backend.
3. Backend prepares the AI generation request.
4. Gemini 1.5 Flash processes the request.
5. The model returns generated itinerary content.
6. Backend sends the response to the frontend.
7. Frontend displays the generated itinerary.

## 7. Security Considerations

- Store the Gemini API key in a backend environment variable.
- Avoid exposing API credentials in frontend code.
- Validate incoming API requests.
- Configure CORS to allow requests from the intended frontend origin.
- Avoid logging sensitive credentials.

## 8. Deployment Architecture

The planned deployment setup is:

| Component | Deployment Platform |
|---|---|
| Frontend | Netlify |
| Backend | Render |
| AI Service | Google Gemini API |

The frontend communicates with the deployed backend through its configured API URL.

Environment variables:
- `GEMINI_API_KEY` – backend AI API credential.
- `VITE_API_URL` – frontend backend API base URL.

## 9. Future Enhancements

- Save and retrieve previous travel itineraries.
- Add destination-specific recommendations using verified external data.
- Integrate maps and location-based suggestions.
- Add hotel and flight information through external services.
- Allow users to edit and regenerate itinerary sections.