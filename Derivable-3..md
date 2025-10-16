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
<strong data-start="1076" data-end="1090">OpenAI API</strong>.<br data-start="1091" data-end="1094">
Each component now interacts dynamically:</p>
<ul data-start="1138" data-end="1360">
<li data-start="1138" data-end="1191">
<p data-start="1140" data-end="1191">The <strong data-start="1144" data-end="1156">frontend</strong> sends user input to the backend.</p>
</li>
<li data-start="1192" data-end="1251">
<p data-start="1194" data-end="1251">The <strong data-start="1198" data-end="1209">backend</strong> processes and sends data to the AI API.</p>
</li>
<li data-start="1252" data-end="1360">
<p data-start="1254" data-end="1360">The <strong data-start="1258" data-end="1264">AI</strong> returns recommendations that are stored in the database and displayed to the user in real time.</p>
</li>
</ul>
<blockquote data-start="1362" data-end="1476">
<p data-start="1364" data-end="1476">Updates include: real API integration, deployed server configuration, and enhanced data flow between components.</p>
</blockquote>
<hr data-start="1478" data-end="1481">
<h3 data-start="1483" data-end="1508">1.2 Component Diagram</h3>
<p data-start="1509" data-end="1730">This component diagram illustrates refinements in <em data-start="1559" data-end="1568">Destina</em>’s software structure.<br data-start="1590" data-end="1593">
Modules are now more defined, highlighting responsibilities, dependencies, and new features such as API integration and data persistence.</p>
<img width="1157" height="732" alt="Captura de pantalla 2025-10-16 003917" src="https://github.com/user-attachments/assets/394eec55-7048-4263-b93a-db1a4290b428" />

<p data-start="1745" data-end="1763"><strong data-start="1745" data-end="1761">Description:</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Component | Description
-- | --
Frontend (Next.js) | Provides the user interface, handles navigation, and displays recommendations dynamically.
Backend API (Django) | Central logic processor managing requests, AI integration, and data validation.
Database (PostgreSQL) | Stores users, preferences, recommendations, and feedback data.
AI Integration (OpenAI API) | Generates personalized travel suggestions using natural language input.

</div></div>
<blockquote data-start="2259" data-end="2365">
<p data-start="2261" data-end="2365"><strong data-start="2261" data-end="2277">Improvement:</strong> Added modules for external API communication and local caching to optimize performance.</p>
</blockquote>
<hr data-start="2367" data-end="2370">
<h3 data-start="2372" data-end="2390">1.3 Data Model</h3>
<p data-start="2391" data-end="2485">The updated Relational Data Model (RDS) reflects database enhancements required for the MVP.</p>
<img width="1088" height="650" alt="Untitled" src="https://github.com/user-attachments/assets/5ff74729-ecac-4183-bb23-5ccf85e99d33" />


<p data-start="2500" data-end="2615"><strong data-start="2500" data-end="2516">Description:</strong><br data-start="2516" data-end="2519">
New tables have been added to manage <strong data-start="2556" data-end="2572">AI responses</strong>, <strong data-start="2574" data-end="2591">user feedback</strong>, and <strong data-start="2597" data-end="2612">system logs</strong>.</p>
<ul data-start="2616" data-end="2871">
<li data-start="2616" data-end="2661">
<p data-start="2618" data-end="2661"><strong data-start="2618" data-end="2626">User</strong> → personal info and preferences.</p>
</li>
<li data-start="2662" data-end="2736">
<p data-start="2664" data-end="2736"><strong data-start="2664" data-end="2682">Recommendation</strong> → AI-generated results with timestamps and budgets.</p>
</li>
<li data-start="2737" data-end="2808">
<p data-start="2739" data-end="2808"><strong data-start="2739" data-end="2751">Feedback</strong> → stores user ratings and comments on recommendations.</p>
</li>
<li data-start="2809" data-end="2871">
<p data-start="2811" data-end="2871"><strong data-start="2811" data-end="2820">Place</strong> → destinations connected to each recommendation.</p>
</li>
</ul>
<blockquote data-start="2873" data-end="2983">
<p data-start="2875" data-end="2983">These additions ensure traceability, analytics capability, and continuous improvement through user feedback.</p>
</blockquote>
<hr data-start="2985" data-end="2988">
<h2 data-start="2990" data-end="3011">2. Corporate Image</h2>
<p data-start="3013" data-end="3180">The <em data-start="3017" data-end="3026">Destina</em> brand aims to convey <strong data-start="3048" data-end="3085">trust, simplicity, and innovation</strong> in digital travel planning.<br data-start="3113" data-end="3116">
This section defines the key elements of the project’s identity.</p>
<img width="1024" height="1024" alt="WhatsApp Image 2025-10-15 at 9 26 39 PM" src="https://github.com/user-attachments/assets/b0fdfb41-41c0-4c87-bee9-a81e4c7ca1ae" />

</body>
</html>