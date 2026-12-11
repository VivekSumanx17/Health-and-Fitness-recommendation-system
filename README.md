# AI-Powered Health and Fitness Recommendation System

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google-Gemini%20AI-4285F4?logo=google&logoColor=white)
![Generative AI](https://img.shields.io/badge/Generative-AI-purple)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?logo=vercel)

## Overview

An AI-powered web application designed to generate personalized health, nutrition, and fitness recommendations based on individual user requirements.

The system integrates Google Gemini AI with a Flask backend to generate customized dietary suggestions, exercise routines, meal options, and general wellness recommendations.

By leveraging Generative AI and prompt engineering, the application delivers dynamic recommendations instead of relying on predefined fitness plans.

## Live Demo

[Launch Health and Fitness Recommendation System](https://healthandfitnessrecommendationsyste.vercel.app/)

## Problem Statement

Many individuals struggle to find suitable diet and workout plans that align with their lifestyle, fitness objectives, dietary preferences, and health restrictions.

Generic fitness recommendations often fail to consider individual requirements.

Traditional approaches may involve:

- Generic diet and workout plans.
- Time-consuming online research.
- Difficulty finding suitable meal options.
- Limited personalization.
- Inconsistent information across multiple platforms.

This project explores how Generative AI can make personalized wellness information more accessible through a single web application.

## Proposed Solution

The proposed system uses Google Gemini AI to generate customized health and fitness recommendations from user-provided information.

The Flask backend collects user inputs, constructs a contextual AI prompt, communicates with the Gemini API, processes the generated response, and displays the recommendations through a structured web interface.

## Key Features

### Personalized Diet Recommendations

- Goal-oriented dietary suggestions.
- Recommendations based on dietary preferences.
- Consideration of user-provided dietary restrictions.
- AI-generated nutrition suggestions.

### Customized Workout Recommendations

- Fitness goal-based exercise suggestions.
- Personalized workout options.
- Recommendations based on user-provided health information.
- Support for different fitness objectives.

### Meal Recommendations

- Breakfast suggestions.
- Dinner suggestions.
- Healthy snack ideas.
- Hydration recommendations.
- General supplement information.

### Generative AI Integration

- Google Gemini 2.5 Flash integration.
- Context-aware recommendation generation.
- Dynamic prompt construction.
- User-specific response generation.
- Structured AI response processing.
- Basic API exception handling.

### Web Application

- Simple user-friendly interface.
- Flask-based backend.
- HTML and CSS frontend.
- Categorized recommendation display.
- Cloud deployment using Vercel.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Flask | Backend web framework |
| Google Gemini AI | Recommendation generation |
| Gemini 2.5 Flash | Generative AI model |
| Prompt Engineering | Contextual AI instructions |
| HTML5 | Web page structure |
| CSS3 | User interface styling |
| Jinja2 | Dynamic HTML rendering |
| Gunicorn | Python WSGI server dependency |
| Git & GitHub | Version control |
| Vercel | Cloud hosting and deployment |

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[Health and Fitness Input Form]
    B --> C[Flask Backend]
    C --> D[User Input Processing]
    D --> E[Dynamic Prompt Generation]
    E --> F[Google Gemini API]
    F --> G[Gemini 2.5 Flash Model]
    G --> H[AI Generated Recommendations]
    H --> I[Response Parsing]
    I --> J[Categorized Recommendations]
    J --> K[Recommendation Web Page]
    K --> A
```

## User Input Parameters

The application collects the following information:

| Parameter | Description |
|-----------|-------------|
| Dietary Preferences | Preferred food and dietary choices |
| Fitness Goal | Weight management, muscle building, or general fitness objectives |
| Dietary Restrictions | Food restrictions and allergies provided by the user |
| Health Conditions | Relevant health information provided by the user |
| Personal Query | Additional requirements or fitness-related questions |

These inputs are incorporated into a dynamic prompt to generate personalized recommendations.

## Recommendation Categories

The generated response is organized into seven categories:

| Category | Description |
|----------|-------------|
| Diet Recommendations | Personalized dietary suggestions |
| Workout Options | Goal-oriented exercise recommendations |
| Breakfast Ideas | Suggested breakfast meals |
| Dinner Options | Suggested dinner meals |
| Useful Snacks | Snack recommendations |
| Supplements | General supplement information |
| Hydration Tips | Water intake and hydration suggestions |

The prompt requests five diet suggestions, five workout options, five breakfast ideas, and five dinner options, along with additional wellness information.

The exact number and quality of recommendations depend on the AI-generated response.

## AI Implementation

### Google Gemini Integration

The application integrates the Google Gemini API using the Python `google-generativeai` library.

**Model configured in the application:**

```text
gemini-2.5-flash
```

The model generates recommendations dynamically using the information provided by the user.

### Prompt Engineering

A structured prompt is generated using the following inputs:

- Dietary preferences.
- Fitness objectives.
- Dietary restrictions.
- Health conditions.
- Additional user queries.

The prompt specifies recommendation categories and requests concise, user-friendly responses.

This approach enables the application to generate different recommendations for different user requirements.

### Response Processing

The backend processes the AI-generated response through the following steps:

1. Receives the generated text from Gemini.
2. Splits the response into individual lines.
3. Identifies recommendation section headings.
4. Removes numerical prefixes where applicable.
5. Organizes recommendations into Python lists.
6. Passes the categorized data to the HTML template.
7. Displays the final recommendations to the user.

## Project Structure

```text
Health-and-Fitness-recommendation-system/
│
├── api/
│   └── index.py
│
├── static/
│   ├── style.css
│   └── image.png
│
├── templates/
│   ├── index.html
│   └── suggestion_page.html
│
├── requirements.txt
├── vercel.json
└── README.md
```

### File Description

| File | Description |
|------|-------------|
| api/index.py | Flask backend, prompt generation, Gemini integration, and response processing |
| templates/index.html | User input form |
| templates/suggestion_page.html | Recommendation results page |
| static/style.css | Frontend styling |
| static/image.png | Application image asset |
| requirements.txt | Python package dependencies |
| vercel.json | Vercel routing configuration |
| README.md | Project documentation |

## Application Routes

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/` | Displays the health and fitness input form |
| POST | `/recommendation` | Processes user inputs and generates recommendations |

## Installation and Setup

### Prerequisites

- Python 3.10 or a compatible newer version.
- pip package manager.
- Git.
- Google Gemini API key.

### 1. Clone the Repository

```bash
git clone https://github.com/VivekSumanx17/Health-and-Fitness-recommendation-system.git
```

### 2. Navigate to the Project Directory

```bash
cd Health-and-Fitness-recommendation-system
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

For Linux or macOS:

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

## Dependencies

The repository currently specifies the following dependencies:

```text
Flask==3.0.3
google-generativeai==0.7.2
gunicorn==21.2.0
```

These versions reflect the existing project configuration.

## Google Gemini API Configuration

### 1. Generate an API Key

Visit Google AI Studio:

[Google AI Studio](https://aistudio.google.com/apikey)

Generate a Gemini API key for your application.

### 2. Configure the Environment Variable

The application reads the API key from the following environment variable:

```text
GOOGLE_API_KEY
```

For Windows PowerShell:

```powershell
$env:GOOGLE_API_KEY="your_api_key_here"
```

For Windows Command Prompt:

```cmd
set GOOGLE_API_KEY=your_api_key_here
```

For Linux or macOS:

```bash
export GOOGLE_API_KEY="your_api_key_here"
```

Never hardcode or commit your API key to GitHub.

## Running the Application

Start the Flask development server from the project root:

```bash
python api/index.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000
```

The application requires a valid API key, available API quota, internet connectivity, and access to the configured Gemini model.

## How It Works

1. The user opens the web application.
2. The user enters dietary preferences, fitness objectives, restrictions, and additional requirements.
3. The Flask backend receives the submitted form data.
4. A personalized prompt is constructed.
5. The prompt is sent to the Google Gemini API.
6. Gemini generates customized recommendations.
7. The backend parses and categorizes the response.
8. The recommendations are displayed on a dedicated results page.

## Example Use Case

### Sample User Input

| Parameter | Example |
|-----------|---------|
| Dietary Preference | Vegetarian |
| Fitness Goal | Weight loss |
| Dietary Restrictions | Avoid peanuts |
| Health Conditions | None reported |
| Personal Query | Suggest beginner-friendly workouts and affordable meals |

### Expected Output

The application generates suggestions across the following categories:

- Goal-oriented vegetarian diet options.
- Beginner-friendly workout recommendations.
- Breakfast and dinner ideas.
- Suitable snack suggestions.
- General supplement information.
- Hydration recommendations.

The generated output varies depending on user inputs and the AI model response.

## Deployment

The application is hosted on Vercel.

### Deploy Your Own Version

1. Fork or clone this repository.
2. Sign in to Vercel.
3. Create a new project.
4. Import the GitHub repository.
5. Open the project environment variable settings.
6. Add the following environment variable:

| Environment Variable | Value |
|----------------------|-------|
| GOOGLE_API_KEY | Your Gemini API key |

7. Deploy the application.

The repository includes a `vercel.json` configuration that routes application requests to `api/index.py`.

## Real-World Applications

- AI-powered fitness assistants.
- Personalized wellness applications.
- Nutrition recommendation platforms.
- Digital lifestyle management tools.
- Generative AI-based recommendation systems.
- Educational health and fitness applications.

## Technical Highlights

- Integration of a Large Language Model with a Python web application.
- Dynamic prompt generation using multiple user input parameters.
- Backend integration with an external AI API.
- Parsing unstructured AI-generated text into categorized data.
- Server-side rendering using Flask and Jinja2.
- Environment variable-based API credential management.
- Cloud deployment using Vercel.

## Limitations

- Recommendations depend on the accuracy of user-provided information.
- AI-generated responses may contain inaccurate or unsuitable suggestions.
- The system does not provide clinically validated recommendations.
- Internet connectivity and Gemini API availability are required.
- API usage limits may affect application availability.
- Response parsing depends on recognizable section headings.
- The application does not independently verify dietary restrictions or medical conditions.
- User inputs are transmitted to an external AI service.

## Future Improvements

- User authentication and profile management.
- Personalized calorie and macronutrient calculations.
- BMI and BMR calculators.
- Daily fitness and nutrition tracking.
- Database integration for recommendation history.
- Structured JSON-based AI responses.
- Migration to the newer Google Gen AI SDK.
- Improved API error handling.
- AI-powered conversational fitness assistant.
- Multilingual recommendation support.
- Improved privacy controls.
- Mobile application development.

## Disclaimer

This project is developed for educational and informational purposes.

The recommendations generated by the AI system are not a substitute for professional medical advice, diagnosis, or treatment.

Users should consult qualified healthcare professionals, registered dietitians, or certified fitness professionals before making significant dietary, supplement, or exercise changes.

Users should avoid submitting sensitive or personally identifiable medical information.

## Author

**Vivek Suman**

Passionate about Artificial Intelligence, Machine Learning, Software Development, and building practical AI-powered applications.

- GitHub: [VivekSumanx17](https://github.com/VivekSumanx17)
- Portfolio: [Developer Portfolio](https://portfolio-zeta-mauve-y8av122bey.vercel.app/)

---

If you find this project useful, consider giving the repository a star.

**Designed and Developed by Vivek Suman**
