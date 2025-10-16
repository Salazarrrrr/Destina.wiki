<html>
<body>
<!--StartFragment--><h2 data-start="353" data-end="413">Deliverable 2: Solution Design + Functionality Preview</h2>
<h3 data-start="415" data-end="441">1. Architecture &amp; Data</h3>
<hr data-start="443" data-end="446">
<h4 data-start="448" data-end="475">1.1 Deployment Diagram</h4>
<p data-start="476" data-end="729">This diagram represents the system’s infrastructure, showing the physical and logical nodes (frontend, backend, database, and network).<br data-start="611" data-end="614">
It specifies the <strong data-start="631" data-end="670">technologies used in each component</strong>, such as programming languages, frameworks, or versions.</p>
<img width="1237" height="730" alt="Captura de pantalla 2025-10-16 003441" src="https://github.com/user-attachments/assets/89d21c68-3ca1-4e41-b3a1-4f0097c652f9" />

<p data-start="744" data-end="966"><strong data-start="744" data-end="760">Description:</strong><br data-start="760" data-end="763">
The deployment diagram shows how the client-side (Next.js interface), backend (Django REST API), and PostgreSQL database interact through an HTTP network.
The frontend communicates with the backend through REST endpoints, while the backend handles requests, processes data, and manages persistent storage.
<hr data-start="968" data-end="971">
<h4 data-start="973" data-end="999">1.2 Component Diagram</h4>
<p data-start="1000" data-end="1171">This diagram represents the <strong data-start="1028" data-end="1048">software modules</strong> and their dependency relationships.<br data-start="1084" data-end="1087">
Each component should include its name and a short description of its functionality.</p>
<img width="1157" height="732" alt="Captura de pantalla 2025-10-16 003917" src="https://github.com/user-attachments/assets/df6f1f75-4963-43de-ba6b-f7d0f6df3e12" />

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

<p data-start="1677" data-end="1828"><strong data-start="1677" data-end="1693">Description:</strong><br data-start="1693" data-end="1696">
The data model represents entities such as <code data-start="1739" data-end="1745">User</code>, <code data-start="1747" data-end="1753">Lead</code>, and <code data-start="1759" data-end="1766">Place</code>, as well as their one-to-many and many-to-many relationships.</p>
<hr data-start="1830" data-end="1833">
<h3 data-start="1835" data-end="1849">2. Mockups</h3>
<p data-start="1851" data-end="1987">The mockups show the <strong data-start="1872" data-end="1896">main user interfaces</strong> at the wireframe level, illustrating how the requirements from Sprint 2 are implemented.</p>
<p data-start="1989" data-end="2016"><strong data-start="1989" data-end="2000">[Image]</strong><br data-start="2000" data-end="2003">
<strong data-start="2003" data-end="2014">[Image]</strong></p><!--EndFragment-->
</body>
</html>