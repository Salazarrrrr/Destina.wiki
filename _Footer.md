3. Specific Requirements

All requirements meet the following characteristics: necessary, implementation-free, unambiguous, consistent, complete, singular, feasible, traceable, and verifiable. In addition, they avoid vague terms, superlatives, comparative expressions, and open-ended wording.

3.1 Functional Requirements (FR)

FR01 – The system shall allow the user to enter a free-text description of their travel preferences in an input field.
FR02 – The system shall send the user’s description to the Artificial Intelligence API for analysis.
FR03 – The system shall receive and process the API’s response with travel recommendations.
FR04 – The system shall display recommendations in a structured format including destination, activities, accommodation, and transportation.
FR05 – The system shall allow the user to save a recommendation to their profile for future reference.
FR06 – The system shall allow the user to edit their preferences and generate new recommendations.
FR07 – The system shall filter recommendations according to the budget range specified by the user.
FR08 – The system shall sort recommendations by price, relevance, or travel date.
FR09 – The system shall allow the user to create an account using an email address and password.
FR10 – The system shall allow the user to log in securely through authentication.
FR11 – The system shall store each user’s request history and corresponding recommendations.
FR12 – The system shall allow the user to delete their account and all associated personal data.
FR13 – The system shall display a map showing the location of recommended destinations.
FR14 – The system shall integrate a rating system so users can evaluate the usefulness of recommendations.
FR15 – The system shall allow the user to share a recommendation through a link.
FR16 – The system shall allow the user to mark destinations as favorites.
FR17 – The system shall display estimated weather conditions for the travel date in each recommended destination.
FR18 – The system shall display real-time accommodation availability if connected to external providers.
FR19 – The system shall allow users to download generated recommendations as a PDF file.
FR20 – The system shall record usage metrics for internal analysis.

3.2 Usability Requirements (UR)

UR01 – The system shall respond to a user’s request within a maximum of 5 seconds under normal load conditions.
UR02 – The system shall be accessible and comply with WCAG 2.1 AA standards for users with disabilities.
UR03 – The system shall maintain a responsive design that adapts correctly to desktop, tablet, and mobile screens.
UR04 – The system shall use a consistent interface design across all pages to facilitate navigation.
UR05 – The system shall allow a non-technical user to request a travel recommendation in no more than 3 steps.

3.3 Logical Database Requirements (DBR)

DBR01 – The database shall store user data including name, email address, encrypted credentials, and request history.
DBR02 – The database shall record each generated recommendation with date, time, search parameters, and associated results.
DBR03 – The database shall allow filtered queries by user, date, and destination.
DBR04 – The database shall enforce referential integrity constraints between users and their associated recommendations.
DBR05 – The database shall maintain daily backups with a minimum retention of 30 days.

3.4 Constraints (CR)

CR01 – The system shall comply with applicable personal data protection regulations, including GDPR if applicable.
CR02 – The system shall operate 24/7 with planned downtime not exceeding 4 hours per month.
CR03 – The system shall function on modern browsers (Chrome, Firefox, Edge, Safari) in their two latest stable versions.
CR04 – The system shall be developed using web technologies that allow integration with the Artificial Intelligence API.
CR05 – The system shall not store sensitive data such as credit card information unless compliant with PCI DSS standards.