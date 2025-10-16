<html>
<body>
<!--StartFragment--><h2 data-start="353" data-end="413">Deliverable 2: Solution Design + Functionality Preview</h2>
<h3 data-start="415" data-end="441">1. Architecture &amp; Data</h3>
<hr data-start="443" data-end="446">
<h4 data-start="448" data-end="475">1.1 Deployment Diagram</h4>
<p data-start="476" data-end="729">This diagram represents the system’s infrastructure, showing the physical and logical nodes (frontend, backend, database, and network).<br data-start="611" data-end="614">
It specifies the <strong data-start="631" data-end="670">technologies used in each component</strong>, such as programming languages, frameworks, or versions.</p>
<img width="1237" height="730" alt="Captura de pantalla 2025-10-16 003441" src="https://github.com/user-attachments/assets/89d21c68-3ca1-4e41-b3a1-4f0097c652f9" />

This diagram illustrates the system’s physical and logical architecture, detailing how Destina operates across multiple devices and environments.
It shows the interaction between client devices (PC and mobile) and the cloud-based server, which hosts all application components.
The server environment runs on Linux and includes modules such as User Management, Recommendations, Destinations, and Plans, all built with Django and the Django REST Framework.
Communication between components occurs through secure HTTPS connections, ensuring confidentiality between the client, server, and external services like AI APIs and Map/Booking APIs.
<h4 data-start="973" data-end="999">1.2 Component Diagram</h4>
<p data-start="1000" data-end="1171">This diagram represents the <strong data-start="1028" data-end="1048">software modules</strong> and their dependency relationships.<br data-start="1084" data-end="1087">
Each component should include its name and a short description of its functionality.</p>
<img width="1850" height="427" alt="image" src="https://github.com/user-attachments/assets/40ffb839-9d73-4037-951e-b7f005ea8d82" />

<p data-start="1186" data-end="1204"><strong data-start="1186" data-end="1202">Description:</strong></p>
<html>
<body>
<!--StartFragment--><html><head></head><body>
Component | Description
-- | --
Frontend (Next.js) | Provides the user interface where travelers interact with the system and input their travel preferences.
Backend API (Django REST Framework) | Processes client requests, manages business logic, and communicates with the database.
Database (PostgreSQL) | Stores all user information, preferences, travel histories, and generated recommendations.

</body></html><!--EndFragment-->
</body>
</html></div></div>
<hr data-start="1498" data-end="1501">
<h4 data-start="1503" data-end="1522">1.3 Data Model</h4>
<p data-start="1523" data-end="1662">The <strong data-start="1527" data-end="1558">Relational Data Model (RDS)</strong> defines the structure of the database, including tables, attributes, primary keys, and relationships.</p>
<img width="982" height="440" alt="Captura de pantalla 2025-10-16 004019" src="https://github.com/user-attachments/assets/a99af052-ac8b-425c-a1e5-0a253a316d9e" />
<h2Descripción/h2>
The Entity-Relationship Diagram (ERD) represents the database schema for Destina, defining entities and relationships that support user interaction and recommendation storage.
Main entities include:

User: Stores user credentials and registration details.

Destination: Contains information about destinations recommended by the system.

Recommendation: Links users to AI-generated travel suggestions.

Review: Allows users to rate and comment on destinations.

Favorite: Records destinations marked as favorites by users.

Utility: Supports extra features such as historical or analytical data.

<h2 data-start="2990" data-end="3011">2. project management</h2>


<!--StartFragment--><html><head>
Member | Role | Responsibilities
-- | -- | --
Esteban Salazar | Frontend Developer | Develops the landing page and user interface using Next.js; ensures responsiveness and component organization.
Emmanuel Castañeda | Backend Developer | Implements the Django API, manages endpoints, and integrates frontend-backend communication.
Samuel Daza | Database Engineer | Designs and manages the relational data model; ensures database connectivity and schema consistency.
Daniel Viana | AI Integration Specialist | Manages connection with the OpenAI API, tests data requests, and implements initial recommendation logic.
Jean Paul Guillot | Project Manager / Documenter | Organizes team progress in Trello, maintains the Wiki documentation, and ensures alignment between roles.

</head><body><!--EndFragment-->

</body>
</html>