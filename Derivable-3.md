<html>
<body>
<!--StartFragment--><h1 data-start="253" data-end="301">Deliverable 3: MVP (Minimum Viable Product)</h1>
<p data-start="303" data-end="603">This deliverable presents the <strong data-start="333" data-end="372">first functional version of Destina</strong>, showcasing the system’s main features implemented through its architecture, database, and brand identity.<br data-start="479" data-end="482">
It includes improvements made after previous iterations and provides visual evidence of the Minimum Viable Product (MVP).</p>
<hr data-start="605" data-end="608">
<h2 data-start="610" data-end="635">1. Architecture &amp; Data</h2>
<h3 data-start="637" data-end="663">1.1 Deployment Diagram</h3>
<p data-start="664" data-end="888">This updated diagram refines the infrastructure defined in Deliverable 2.<br data-start="737" data-end="740">
It includes new nodes and configurations that reflect the <strong data-start="798" data-end="835">current implementation of the MVP</strong>, with details of the technologies and versions used.</p>
<img width="1237" height="730" alt="Captura de pantalla 2025-10-16 003441" src="https://github.com/user-attachments/assets/e4606841-7eda-4b3e-99ad-c704459a0d73" />
This diagram illustrates the system’s physical and logical architecture, detailing how Destina operates across multiple devices and environments.
It shows the interaction between client devices (PC and mobile) and the cloud-based server, which hosts all application components.
The server environment runs on Linux and includes modules such as User Management, Recommendations, Destinations, and Plans, all built with Django and the Django REST Framework.
Communication between components occurs through secure HTTPS connections, ensuring confidentiality between the client, server, and external services like AI APIs and Map/Booking APIs.

</li>
</ul>

<hr data-start="1478" data-end="1481">
<h3 data-start="1483" data-end="1508">1.2 Component Diagram</h3>
<p data-start="1509" data-end="1730">This component diagram illustrates refinements in <em data-start="1559" data-end="1568">Destina</em>’s software structure.<br data-start="1590" data-end="1593">
Modules are now more defined, highlighting responsibilities, dependencies, and new features such as API integration and data persistence.</p>
<img width="1157" height="732" alt="Captura de pantalla 2025-10-16 003917" src="https://github.com/user-attachments/assets/394eec55-7048-4263-b93a-db1a4290b428" />

<p data-start="1745" data-end="1763"><strong data-start="1745" data-end="1761">Description:</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Component | Description
This diagram represents the logical structure of Destina, showing how its main subsystems interact.
It highlights the following key layers:

Website Subsystem: Handles user sessions, authentication, and the interface that sends and receives data.

Recommendation Core: Processes user input, profiles preferences, and generates recommendations.

AI Integration: Connects to the AI Recommendation API, transforming natural language into structured insights.

User Management: Manages user profiles and analytics.

External Services (Future): Provides potential integrations with booking and geolocation APIs.

</div></div>
<blockquote data-start="2259" data-end="2365">
<p data-start="2261" data-end="2365"><strong data-start="2261" data-end="2277">Improvement:</strong> Added modules for external API communication and local caching to optimize performance.</p>
</blockquote>
<hr data-start="2367" data-end="2370">
<h3 data-start="2372" data-end="2390">1.3 Data Model</h3>
<p data-start="2391" data-end="2485">The updated Relational Data Model (RDS) reflects database enhancements required for the MVP.</p>
<img width="1088" height="650" alt="Untitled" src="https://github.com/user-attachments/assets/5ff74729-ecac-4183-bb23-5ccf85e99d33" />


<p data-start="2500" data-end="2615"><strong data-start="2500" data-end="2516">Description:</strong><br data-start="2516" data-end="2519">
This diagram represents the Relational Data Model (RDM) of Destina, capturing all core entities, their attributes, and the relationships among them.
It provides a clear overview of how users, destinations, listings, and bookings interact within the system, forming the backbone of data storage and operations.

Main Entities:

User:
Stores authentication and profile details such as email, password hash, and role.
Each user can create listings, make bookings, and send chat messages.

Destination:
Represents travel destinations with attributes like name, country, and description.
It’s linked to multiple listings and serves as the geographical anchor for recommendations.

Category:
Defines classification tags for listings (e.g., “Beach”, “Mountain”, “City Escape”).
Each category can have an icon and description for UI representation.

Listing:
Central entity representing an accommodation or experience offered by a host.
It references a User (host), a Destination, and a Category.
Contains details like price, rating average, and activation status.

Image:
Stores image URLs for each listing, allowing one to be marked as the main image for display.

Booking:
Manages reservations, linking a User to a Listing.
Includes fields for start and end dates, total price, booking status, and creation timestamp.

ChatMessage:
Enables communication between users and the system (or AI assistant).
Each message is associated with a session and includes metadata like sender, text, and timestamp.

PopularSearch:
Records trending user searches to improve recommendation algorithms.
Tracks search text and how many times each term has been used.

Design Highlights:

Fully normalized structure for efficiency and data consistency.

Designed for relational databases such as PostgreSQL or MySQL.

Facilitates easy integration with Django ORM and REST APIs.

Supports future scalability for analytics, AI-driven recommendations, and real-time messaging.
<hr data-start="2985" data-end="2988">
<h2 data-start="2990" data-end="3011">2. Corporate Image</h2>
<p data-start="3013" data-end="3180">The <em data-start="3017" data-end="3026">Destina</em> brand aims to convey <strong data-start="3048" data-end="3085">trust, simplicity, and innovation</strong> in digital travel planning.<br data-start="3113" data-end="3116">
This section defines the key elements of the project’s identity.</p>
<img width="925" height="479" alt="image" src="https://github.com/user-attachments/assets/3746447f-282e-4f0e-81b3-477d5d129155" />
<img width="900" height="70" alt="image" src="https://github.com/user-attachments/assets/7fb7699a-62cc-42dd-8fe0-9bc67ec3d93d" />
<img width="900" height="460" alt="image" src="https://github.com/user-attachments/assets/0ebef0fc-1203-4dad-9c4c-335f9a32bdde" />
<img width="900" height="460" alt="image" src="https://github.com/user-attachments/assets/abdae352-37bd-4add-b10c-5216a91be527" />

<h2 data-start="2990" data-end="3011">2. project management</h2>


<!--StartFragment--><html><head></head><body>
Member | Role | Responsibilities
-- | -- | --
Esteban Salazar | Frontend Developer | Implements the final UI and integrates components dynamically with backend data.
Emmanuel Castañeda | Backend Developer | Finalizes API endpoints, connects AI recommendation flow, and ensures authentication logic.
Samuel Daza | Database Engineer | Optimizes queries, ensures data persistence, and performs database migrations.
Daniel Viana | AI Integration Specialist | Integrates ChatGPT with Django API, handles prompt engineering and model fine-tuning for results.
Jean Paul Guillot | Project Manager / QA | Coordinates testing sessions, ensures documentation delivery, and oversees final integration of components.

</body></html><!--EndFragment-->

<h2>Videos</h2>
<ul>
  <li>
    <a href="https://youtu.be/0u5dDU6vEmE" target="_blank">
      https://youtu.be/0u5dDU6vEmE
    </a>
  </li>
  <li>
    <a href="https://youtu.be/4E-KeS585_4" target="_blank">
      https://youtu.be/4E-KeS585_4
    </a>
  </li>
</ul>
** Video pitch **
https://youtu.be/UpCSSoahmxo

</body>
</html>