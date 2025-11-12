# Deliverable 4: MVP + Documentation

## 1. Project Requirements

The **Destina** system aims to provide a personalized travel planning experience through a web application that interprets users’ free-text descriptions and generates recommendations powered by Artificial Intelligence.

Below are the functional requirements defined in *Deliverable 1* and their implementation status.

| Requirement ID | Description | Developed | Sprint |
|----------------|-------------|------------|---------|
| FR01 | Responsive Design. | Yes | 1 |
| UR01 | Fast Content Loading. | Yes | 2 |
| FR03 | Fast and Reliable Recommendations. | Yes | 4 |
| FR07.1 | Basic Search by Destination and Budget. | Yes | 3 |
| FR07.2 | Destination Suggestions Based on Budget. | Yes | 4 |
| FR07.3 | Detailed Expense Breakdown. | Yes | 4 |
| FR08 | Filtering by Personal Interests. | No | - |
| FR11 | Search History of Previous Searches. | Yes | 2 |
| FR13 | Lead Capture Form. | Yes | 4 |
| FR15.1 | Group Travel Planning. | No | - |
| FR15.2 | Share Travel Plans. | No | - |
| FR16 | Save Favorite Places. | Yes | 2 |

---

## 2. System Design

### 2.1. Deployment View

The **Destina** system follows a client-server web architecture:
- **Frontend:** Next.js 14 + Tailwind CSS  
- **Backend:** Django 5 (Python 3.12)  
- **Database:** PostgreSQL  
- **AI API:** REST connection to external AI services 

*(Insert UML Deployment Diagram here showing the components and connections.)*

<img width="2143" height="751" alt="Despliegue drawio (2)" src="https://github.com/user-attachments/assets/155392b6-98ea-432b-af58-55c0337f809f" />

### 2.2. Implementation View

Main components:
- **Frontend (Next.js):** User interface, text input, and results display.  
- **Backend (Django):** Business logic, AI communication, authentication.  
- **Database (PostgreSQL):** User data, search history, recommendations.  
- **AI Module:** Handles requests and generates personalized suggestions.

<img width="691" height="378" alt="Componentes_P1 drawio" src="https://github.com/user-attachments/assets/ec23759e-11ff-44c7-aa7f-058fdefa9dab" />

---

### 2.3. Data Model

Main entities:
- **User:** Basic info and encrypted credentials.  
- **Request:** Free-text input submitted by the user.  
- **Recommendation:** AI-generated response linked to the user request.

<img width="1088" height="650" alt="501851421-5ff74729-ecac-4183-bb23-5ccf85e99d33" src="https://github.com/user-attachments/assets/a2a3c49f-158e-48ad-8063-c4d198e6107b" />

---

## 3. Usability Analysis

Three users tested the web solution. Key findings:

| Observation / Comment | Possible Improvement | Implemented |
|------------------------|----------------------|--------------|
| The interface is intuitive but response time is high. | Optimize API calls and add loading states. | Yes |
| Recommendations could be visually clearer. | Display results as cards with icons and images. | No |
| Some inputs produce irrelevant outputs. | Adjust AI prompts and refine input handling. | Yes |

---

## 4. Repository

Repository: [https://github.com/Salazarrrrr/Destina](https://github.com/Salazarrrrr/Destina)

The **README.md** file includes:
- Installation commands and required dependencies.  
- Commands to run frontend and backend.  
- Environment variables for AI API integration.  
- Descriptive commits linked to each requirement.

---

## 5. Video

> 🔗 Add the link to the project demo video (YouTube or Vimeo)

**Recommended structure (4–5 minutes):**
1. Project pitch (1 min)  
2. Functional demonstration (3 min)  
3. Product Owner / user feedback (1 min)

---

## 6. Project Management

### 6.1. Backlog
Managed via **Trello**, including user stories, acceptance criteria, task status, and assigned team members.

### 6.2. Weekly Meetings
**Last week:** Frontend setup and AI connection.  
**Next week:** Database integration and deployment.  
**Blockers:** API keys and environment setup.

### 6.3. Retrospective
- **Keep:** Strong communication and documentation.  
- **Start:** Short sprint demos and closer follow-up.  
- **Stop:** Relying too much on one team member.

---

## 7. Sprint Review

During Sprint 4, the functional MVP version was presented:
- Full flow from user input → AI processing → recommendations.  
- Integration between frontend, backend, and AI API.  
- Demonstration of the most valuable requirements for the final product.
