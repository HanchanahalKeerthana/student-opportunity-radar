# Student Opportunity Radar

**An AI-powered Telegram assistant for discovering student opportunities.**

Student Opportunity Radar is a project built using n8n that helps students discover hackathons and other opportunities through a Telegram bot. It combines automated opportunity collection with an AI-powered conversational interface, allowing users to search for relevant opportunities using natural language.

## Overview

Finding relevant hackathons and student opportunities often requires checking multiple platforms and manually tracking registration deadlines.

Student Opportunity Radar aims to simplify this process by bringing opportunity discovery and notifications into one place.

The project currently consists of two workflows:

1. **Automated Opportunity Notifications:** Collects hackathon listings, identifies previously unnotified opportunities and sends notifications through Telegram.
2. **AI-powered Opportunity Search:** Allows users to interact with a Telegram bot, ask questions about opportunities and receive relevant results through an AI-powered conversational interface.

## Features

- Automated retrieval of hackathon listings through the Brabble API.
- Daily scheduled opportunity notifications.
- Duplicate detection to avoid repeatedly notifying users about the same opportunity.
- Telegram bot integration for receiving notifications.
- Natural-language queries for searching opportunities.
- Google Gemini integration for understanding user questions and generating responses.
- Conversation memory to support follow-up questions.
- Opportunity details including organiser, mode, location, registration deadline, prize information and application links, whenever available.

## System Architecture

The project uses n8n as its workflow automation platform.

### 1. Automated Opportunity Notification Workflow

The scheduled workflow follows this process:

1. Schedule Trigger starts the workflow daily at 7 PM.
2. HTTP Request retrieves hackathon listings from the Brabble API.
3. Code node processes the retrieved listing data.
4. Remove Duplicates identifies repeated listings using their IDs.
5. Data Table checks whether an opportunity has already been notified.
6. New opportunities are recorded in the notification table.
7. A Code node prepares the Telegram notification.
8. Telegram sends the notification to the configured chat.

### 2. AI-powered Telegram Chat Workflow

The conversational workflow follows this process:

1. Telegram Trigger receives a user's message.
2. AI Agent interprets the question.
3. Google Gemini processes the request.
4. HTTP Request Tool retrieves opportunity listings from the Brabble API when a search is needed.
5. Simple Memory maintains conversation context using the Telegram chat ID.
6. The AI Agent prepares a response.
7. Telegram Send Message delivers the response to the user.

The HTTP Request Tool uses response optimisation to extract the opportunity listings from the API response.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Telegram Bot API | User interaction and notifications |
| Google Gemini | Natural-language understanding and response generation |
| Brabble API | Opportunity listing data |
| Docker | Running the local n8n environment |
| ngrok | Exposing the local n8n instance for Telegram webhook testing |

## Screenshots


### 1. Automated Notification Workflow

<img width="1912" height="902" alt="Screenshot 2026-11-29 155708" src="https://github.com/user-attachments/assets/f128e230-dcc3-46ae-8141-ddcd94ecda9e" />



### 2. AI Chat Workflow

<img width="1917" height="897" alt="Screenshot 2026-11-29 155825" src="https://github.com/user-attachments/assets/9476f1ea-4fb7-4e04-8d38-823dfedd8bbb" />


### 3. Telegram Opportunity Notification

<img width="972" height="225" alt="Screenshot 2026-11-29 160042" src="https://github.com/user-attachments/assets/a8c55526-f0d6-4cc0-8e6a-e3bd4d0addb7" />



### 4. AI-powered Telegram Conversation

<img width="940" height="360" alt="Screenshot 2026-11-29 160153" src="https://github.com/user-attachments/assets/1faa2d12-6bab-4b83-8981-025a4ae662c6" />


### 5. Opportunity Search Results

<img width="1010" height="872" alt="Screenshot 2026-11-29 160241" src="https://github.com/user-attachments/assets/23a58d98-7768-41cb-b2fc-95a0c97522e4" />



## Project Status

The core workflows have been implemented and tested locally.

The Telegram bot can receive user messages, retrieve opportunity listings, process natural-language queries and return responses. The scheduled notification workflow is designed to deliver newly discovered hackathons without repeating previously notified listings.

The project is currently running through a local n8n environment. A continuously hosted deployment and further performance optimisation are potential future improvements.

## Future Improvements

- Improve search filtering based on location, category, mode and registration deadline.
- Reduce AI response latency when processing large opportunity datasets.
- Expand opportunity coverage to internships, workshops and other student events.
- Improve opportunity ranking and personalisation.
- Deploy the workflows in a continuously available environment.

## Demo Video

Watch the project demonstration to see Student Opportunity Radar in action.

[![Student Opportunity Radar Demo](https://img.youtube.com/vi/hYcZN607QqI/hqdefault.jpg)](https://youtu.be/hYcZN607QqI)

[Watch the Demo on YouTube](https://youtu.be/hYcZN607QqI)

## Security

API keys, Telegram bot tokens and other credentials are maintained separately and must not be committed to this repository.

## Author

**Keerthana**

GitHub: https://github.com/HanchanahalKeerthana

---

**Student Opportunity Radar** — Making student opportunities easier to discover.
