# 1. Introduction


## 1.1 Product Perspective
This system is an interactive website that connects users with personalized recommendations for destinations and travel plans based on their general descriptions. No exact parameters or detailed plans are required from the user; instead, the system uses an **Artificial Intelligence (AI) API** that interprets what the user expresses, suggesting destinations and plans that match their preferences.

The system integrates with the AI to process unstructured input data (such as free-form descriptions from the user about their travel desires) and generate recommendations.

**Interfaces and constraints:**
- **System interfaces**: The website interacts with the AI through an API that interprets user data and generates recommendations. There are no direct dependencies on other systems apart from communication with the API.
- **User interfaces**: The system provides a web interface where users can enter their travel preferences in a free-form format, without the need to specify exact details.
- **Hardware interfaces**: No specialized hardware is required, only devices with internet access to reach the website.
- **Software interfaces**: The system interacts with the AI API that analyzes the text entered by the user. It may also integrate with other travel recommendation or booking services (if necessary in future phases).
- **Communication interfaces**: The website must be capable of sending and receiving data from the AI API efficiently.
- **Operations**: The system must be accessible 24/7 so that users can consult and receive recommendations at any time.
- **Site adaptation**: The site should be compatible with both mobile and desktop devices to provide a seamless experience.

## 1.2 Product Functions
The system will provide the following functions:
1. **Interpretation of user input**: Users provide general descriptions (without exact details) about what they are looking for in a vacation.
2. **Recommendation generation**: Based on data processed by the AI, the system will suggest ideal destinations and travel plans based on the user’s preferences.
3. **User interface**: A website where the user can freely input their desires and receive accurate suggestions.
4. **Optimizing the user experience**: The system will adjust dynamically based on previous interactions and the user’s preferences to provide more refined suggestions over time.

## 1.3 User Characteristics
This system is designed for users who:
- Do not have detailed technical knowledge about travel.
- Are looking for a simple and dynamic travel planning experience.
- Are of any educational level, as the interface is designed to be intuitive and accessible.
- Could be frequent travelers or occasional planners.
- The solution should be accessible for people with disabilities, following web accessibility guidelines.

## 1.4 Limitations
Some limitations that may affect the project’s development include:
- **Regulations**: Compliance with local data privacy regulations (such as GDPR, if applicable).
- **Hardware limitations**: The system should work on most common consumer devices (mobiles, tablets, and desktop computers).
- **Interfaces with other applications**: The system may need to integrate with travel booking platforms or maps in the future, which could require certain additional interfaces.
- **Quality**: The system should be reliable, with high uptime and minimal downtime.
- **Security**: Ensuring that user information is protected and no sensitive data is leaked.


Perfecto, con lo que me diste ya puedo armarte el esquema de acuerdo a lo que pedía el fragmento.
Aquí tienes tu **sección extra del SRS** lista para pegar en el documento y rellenar si lo necesitas:

---



# 2. References

## a) Sample Input/Output Formats, Cost Analysis Descriptions, or User Survey Results

**Sample Input:**
*"I’m planning to go to Spain in 2 weeks, specifically to Barcelona. I would like to stay in a hotel with a swimming pool. My budget is limited, so please minimize the prices."*

**Sample Output:**

* **Destination:** Barcelona, Spain
* **Accommodation:** Hotel Sol y Mar – Double room with swimming pool access
* **Price:** \$650 for 7 nights (taxes included)
* **Available Dates:** March 14 – March 21, 2025
* **Activities Nearby:** Sagrada Familia guided tour, Barceloneta Beach visit, Tapas tasting experience
* **Transportation Options:** Metro L4 (direct to main attractions) – €1.50 per trip
* **Budget Optimization:** Selected hotels with breakfast included and within walking distance of attractions to reduce transportation costs.


## b) Supporting or Background Information

This platform is a web application similar to Airbnb but enhanced with **Artificial Intelligence (AI)** capabilities to deliver a personalized travel planning experience.
Instead of manually browsing through numerous listings and filter options, users can simply describe their trip in natural language (destination, budget, and desired activities). The AI processes this unstructured input and generates optimized recommendations that include accommodations, activities, and budget-friendly travel arrangements.
This approach improves decision-making efficiency and ensures a better match with users’ preferences.


## c) Problem to Be Solved by the Software

Most current travel and accommodation platforms offer limited filters that fail to fully capture a traveler’s intent. While they may allow searches by location, price, and basic amenities, they often overlook specific activity preferences or proximity to planned attractions.
This software addresses that gap by integrating AI-powered search capabilities to deliver results that match not only accommodation needs but also the user’s planned activities, budget constraints, and travel dates.


## d) Special Packaging Instructions

None.

---
# 3. Specific Requirements

_All requirements meet the following characteristics: necessary, implementation-free, unambiguous, consistent, complete, singular, feasible, traceable, and verifiable. In addition, they avoid vague terms, superlatives, comparative expressions, and open-ended wording._

## 3.1 Functional Requirements (FR)

**FR01** – The system shall allow the user to enter a free-text description of their travel preferences in an input field.  
**FR02** – The system shall send the user’s description to the Artificial Intelligence API for analysis.  
**FR03** – The system shall receive and process the API’s response with travel recommendations.  
**FR04** – The system shall display recommendations in a structured format including destination, activities, accommodation, and transportation.  
**FR05** – The system shall allow the user to save a recommendation to their profile for future reference.  
**FR06** – The system shall allow the user to edit their preferences and generate new recommendations.  
**FR07** – The system shall filter recommendations according to the budget range specified by the user.  
**FR08** – The system shall sort recommendations by price, relevance, or travel date.  
**FR09** – The system shall allow the user to create an account using an email address and password.  
**FR10** – The system shall allow the user to log in securely through authentication.  
**FR11** – The system shall store each user’s request history and corresponding recommendations.  
**FR12** – The system shall allow the user to delete their account and all associated personal data.  
**FR13** – The system shall display a map showing the location of recommended destinations.  
**FR14** – The system shall integrate a rating system so users can evaluate the usefulness of recommendations.  
**FR15** – The system shall allow the user to share a recommendation through a link.  
**FR16** – The system shall allow the user to mark destinations as favorites.  
**FR17** – The system shall display estimated weather conditions for the travel date in each recommended destination.  
**FR18** – The system shall display real-time accommodation availability if connected to external providers.  
**FR19** – The system shall allow users to download generated recommendations as a PDF file.  
**FR20** – The system shall record usage metrics for internal analysis.  

---

## 3.2 Usability Requirements (UR)

**UR01** – The system shall respond to a user’s request within a maximum of 5 seconds under normal load conditions.  
**UR02** – The system shall be accessible and comply with WCAG 2.1 AA standards for users with disabilities.  
**UR03** – The system shall maintain a responsive design that adapts correctly to desktop, tablet, and mobile screens.  
**UR04** – The system shall use a consistent interface design across all pages to facilitate navigation.  
**UR05** – The system shall allow a non-technical user to request a travel recommendation in no more than 3 steps.  

---

## 3.3 Logical Database Requirements (DBR)

**DBR01** – The database shall store user data including name, email address, encrypted credentials, and request history.  
**DBR02** – The database shall record each generated recommendation with date, time, search parameters, and associated results.  
**DBR03** – The database shall allow filtered queries by user, date, and destination.  
**DBR04** – The database shall enforce referential integrity constraints between users and their associated recommendations.  
**DBR05** – The database shall maintain daily backups with a minimum retention of 30 days.  

---

## 3.4 Constraints (CR)

**CR01** – The system shall comply with applicable personal data protection regulations, including GDPR if applicable.  
**CR02** – The system shall operate 24/7 with planned downtime not exceeding 4 hours per month.  
**CR03** – The system shall function on modern browsers (Chrome, Firefox, Edge, Safari) in their two latest stable versions.  
**CR04** – The system shall be developed using web technologies that allow integration with the Artificial Intelligence API.  
**CR05** – The system shall not store sensitive data such as credit card information unless compliant with PCI DSS standards.  

---

## 3.5 Diagrams

### 1.1 Deployment Diagram
<img width="2013" height="812" alt="Despliegue" src="https://github.com/user-attachments/assets/041aa1c0-7375-4a69-b76f-1a5a626d3bd9" />

*Figure 1.1: Deployment Diagram of the system.*

### 1.2 Component Diagram
<img width="1891" height="440" alt="Componentes" src="https://github.com/user-attachments/assets/9f862d5a-e225-4439-9155-4a97c4ad8a01" />

*Figure 1.2: Component Diagram of the system.*
![WhatsApp Image 2025-09-16 at 2 52 36 PM](https://github.com/user-attachments/assets/4990498d-f82e-4b52-a6ef-1e7e7bc6c5d0)

### 1.3 Data Model
<img width="779" height="361" alt="Relacional" src="https://github.com/user-attachments/assets/7015fde7-b78f-4fc1-8aa9-8933514eecf7" />

*Figure 1.3: Data Model (ERD) of the system.*

---
# 4. Video

YouTube Link: https://youtu.be/LnGORsmwJY4

---
# 5. Project Management

### Esteban Salazar

- **What did you do last week?**
I created the initial landing page using Next.js with a simple design and placeholder sections.

- **What are you going to do this week?**
I will improve the structure of the landing page and prepare a basic form to capture destination and budget.

- **Are there any obstacles in the way?**
I need guidance on how the backend will receive the form data.

### Emmanuel Castañeda

- **What did you do last week?**
I reviewed how to set up a Django project and explored how to configure it to connect with Next.js.

- **What are you going to do this week?**
I will initialize the Django project and create the first API endpoint to test communication with the frontend.

- **Are there any obstacles in the way?**
I am not yet sure how to structure the connection between Django and the SQL database.

### Samuel Daza

- **What did you do last week?**
I researched options for using PostgreSQL or MySQL with Django and identified some models we might need (users, trips, searches).

- **What are you going to do this week?**
I will create a draft of the database schema and test the connection with Django locally.

- **Are there any obstacles in the way?**
I need the team to confirm what data will be stored first (users, search history, recommendations).

### Daniel Viana

- **What did you do last week?**
I studied the OpenAI API documentation and tested a simple request to generate text responses.

- **What are you going to do this week?**
I will test sending a destination and budget to ChatGPT to simulate a mock travel recommendation.

- **Are there any obstacles in the way?**
I need to know how the backend will integrate my API calls and where the responses will be stored.

### Jean Paul Guillot

- **What did you do last week?**
I organized the team’s tasks in Trello and wrote initial documentation about the project’s architecture.

- **What are you going to do this week?**
I will document the integration plan (Next.js + Django + SQL + ChatGPT) and make sure everyone is aligned.

- **Are there any obstacles in the way?**
Sometimes tasks are not clearly defined, so I need more detailed input from each role to update the documentation.

## Retrospective Report

---

## Continue Doing
- Clear communication during weekly meetings.  
- Organizing and tracking tasks in Trello.  
- Documenting initial progress in the Wiki.  
- Basic research on technologies (Next.js, Django, SQL, ChatGPT API).  

---

## Start Doing
- Begin integrating small demos in meetings to validate progress.  
- Define responsibilities more precisely for each member to avoid overlap.  
- Start setting up a shared development environment for easier collaboration.  
- Establish coding standards and a Git branching workflow.  

---

## Stop Doing
- Avoid postponing commits until the end of the week — push code more frequently.  
- Stop leaving tasks vague or without a clear scope.  
- Reduce dependency on a single member for decisions — ensure collective input.  

---
