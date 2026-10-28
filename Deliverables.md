# Deliverable 1

## Project definition and Software Requirements Specification

### 1. Introduction
#### 1.1 Product Perspective  

BidHaus is a self-contained web application. It is not a component of a larger system. Its domain — auctions, bids, seller verification and the escrow that protects each payment — is implemented entirely inside the application, over its own database. The only external system it exchanges data with is an email delivery service, used to notify the participants of an auction.

Because BidHaus is developed in an academic context, it does not process real money. The escrow is implemented as a simulated state machine inside the application: the payment of a winning bidder is recorded as held, and it moves to released or refunded according to the confirmation of the buyer or the resolution of a dispute. No funds are transferred, and no card or bank data is collected or stored. In the same way, the verification of a seller does not consult an external identity provider: the seller submits the document and an administrator of the platform approves or rejects it. 

        ┌──────────────┐         ┌───────────────────────────────────────┐
        │   Browser    │◄─HTTPS─►│                                       │
        │  (bidder /   │         │           BidHaus web app             │
        │   seller)    │         │           (Python + Django)           │
        └──────────────┘         │                                       │
                                 │  ┌─────────────────────────────────┐  │
        ┌──────────────┐         │  │ Simulated escrow (state machine)│  │
        │   Browser    │◄─HTTPS─►│  ├─────────────────────────────────┤  │
        │   (admin)    │         │  │ Manual identity verification    │  │
        └──────────────┘         │  ├─────────────────────────────────┤  │
                                 │  │ Fraud-risk analytics            │  │
                                 │  └─────────────────────────────────┘  │
                                 └──────┬──────────────────────┬─────────┘
                                        │                      │  SMTP     ┌──────────────────┐
                               ┌────────▼────────┐             └──────────►│  Email service   │
                               │  SQLite (file)  │                         └──────────────────┘
                               └─────────────────┘

**a) System Interfaces.** BidHaus exchanges data with one external system: the email delivery service, towards which it sends the auction result notifications and the outbid notifications. It is accessed over the public network and does not share a database with BidHaus. The escrow and the identity verification, which in a production deployment would be external systems, are simulated inside the application and therefore expose no external interface in this version.
 
**b) User Interfaces.** A responsive web interface rendered by the browser, built with Django templates and served over HTTPS. It supports viewports between 360 and 1920 pixels wide. Three interfaces are distinguished by role: the public catalogue and bidding interface, the seller interface for publishing and managing auctions, and the administration interface for identity verification and dispute resolution. The interface language is Spanish and prices are displayed in Colombian pesos (COP).
 
**c) Hardware Interfaces.** The application requires no dedicated hardware. It runs on a standard Linux server. On the client side it requires a device with a modern browser; the camera of the device may be used to capture the photograph required for seller verification, through the standard file-upload mechanism of the browser.
 
**d) Software Interfaces.** Python 3.10 or higher, Django as the web framework, SQLite as the database engine — accessed through the Django ORM and operated in WAL mode — and Pillow for image processing. The only external software interface consumed by the application is the SMTP interface of the email service.
 
**e) Communications Interfaces.** HTTPS over TCP/IP for all the browser traffic. SMTP over TLS towards the email service. No other external communication is established.
 
**f) Memory.** No extraordinary memory requirement. Each application process is expected to operate within 512 MB of RAM. Auction photographs are stored on the file system and served as static media, not held in memory.
 
**g) Operations.** The application operates unattended. A scheduled process runs every minute to close the auctions whose closing date has been reached. Administrators intervene only to resolve identity verifications and disputes.
 
**h) Site Adaptation Requirements.** All environment-dependent values — path of the database file, SMTP credentials, currency, time zone and the commission percentage of the platform — are supplied through environment variables. The initial deployment targets Colombia: currency COP, time zone America/Bogotá, interface in Spanish.

---
 
#### 1.2 Product Functions

BidHaus is an online auction marketplace for second-hand, refurbished and collectible goods, built around two guarantees: every seller is identity-verified, and every payment is protected by escrow. Its major functions are grouped as follows.
 
| Function group | Summary |
|---|---|
| **Account management** | Creation of an account, log in, log out and recovery of a forgotten password. |
| **Seller verification** | Submission of an identity document by a seller, approval or rejection by an administrator, and display of the verified-seller badge on the auctions of a verified seller. |
| **Auction publication** | Creation of an auction with its title, description, condition, category, starting price, closing date and photographs, and approval or rejection of the publication request by an administrator. |
| **Catalogue and search** | Browsing of the published auctions and filtering by category, price range, condition and seller rating. |
| **Bidding** | Registration of bids over an auction, update of the current price, display of the bid history, automatic closing of the auction at its closing date and designation of the winning bid. |
| **Notifications** | Delivery of the auction result to the winner and to the seller, and warning to a bidder whose bid has been surpassed. |
| **Protected payment** | Retention of the payment of the winner in escrow, confirmation of reception by the buyer, release of the funds to the seller and deduction of the platform commission. |
| **Dispute resolution** | Opening of a dispute with evidence files by the buyer and its resolution by an administrator, either releasing the funds or refunding the buyer. |
| **Reputation** | Mutual rating between the participants of a completed transaction. |
| **Data analytics** | Calculation and display of a fraud-risk score per auction, of a fair-price range per category, and of a reputation dashboard for the seller. |

---

#### 1.3 User Characteristics

**Bidders.** Adults between 20 and 45 years old who already buy second-hand goods online through general marketplaces and social networks. Secondary or higher education, comfortable with e-commerce interfaces, but not necessarily with technical knowledge. Many of them have been defrauded before, or know someone who has, so they are distrustful and will abandon a purchase if the payment step is not clearly explained. They access mostly from mobile devices.
 
**Sellers.** Individuals and small resellers who sell occasionally and have no established store or brand. Similar educational profile to bidders, with more experience publishing listings. They are willing to complete an identity verification if it results in more sales. They access from both desktop and mobile devices to publish and photograph items.
 
**Administrators.** Members of the operating team. They have technical training in the platform and are responsible for approving identity verifications and resolving disputes. They access from desktop devices.
 
**Accessibility.** No specialised knowledge is assumed for any role. Users with low vision are considered: the interface maintains a text contrast ratio of at least 4.5:1 and does not rely on colour alone to convey the state of an auction.  

---

#### 1.4 Limitations

**1. Regulatory policies.**   

The identity documents of sellers are personal data under Colombian Law 1581 of 2012 (Habeas Data), which restricts how they can be collected, stored and accessed. BidHaus does not collect card or bank data of any kind, so it falls outside the scope of PCI-DSS.
 
**2. Academic context.**   

BidHaus is a university project and is not authorised to process real payments. The escrow is simulated: amounts and states are recorded in the database, but no money is transferred. The verification of a seller is resolved by an administrator instead of an external identity provider.
 
**3. Hardware and database.**   

The application runs on a single server with SQLite. SQLite serialises every write operation, so concurrent bids are queued. This is why the performance requirement is stated for 20 concurrent bidders and not a larger figure.
 
**4. Dependency on the email service.**  

Notifications are delivered by an external email service, so the corresponding requirements admit up to 2 minutes and not an immediate delivery.
 
**5. Control functions.**   

The closing of auctions depends on a scheduled process, so an exact closing at the second cannot be guaranteed. The requirement is stated with a tolerance of 30 seconds.
 
**6. Safety and security considerations.**  
 
Passwords cannot be stored in a recoverable form, which rules out any function that requires reading back an existing password. Access to identity documents is restricted to the administrator role.
 
**7. Scope.**  
 
International shipping and a native mobile application are excluded from this version, as recorded in section 2.1.
 
---

### 2. Specific Requirements
#### 2.1 Functions

1. **FR01 M – Seller can publish an auction**  

   The BidHaus system shall provide a registered seller with the ability to publish an auction with title, description, condition, category,starting price and closing date within 5 seconds. 

2. **FR05 M – Bidder can place a bid**  

   If a bidder submits an amount higher than the current highest bid, then the BidHaus system shall register the bid within 2 seconds.  

3. **FR06 M – System updates the current price**
   After a bid is registered, the BidHaus system shall update the current price of the auction within 2 seconds.  

4. **FR07 M – System closes an auction automatically**  

   As soon as the closing date of an auction is reached, the BidHaus system shall close the auction within 30 seconds.  

5. **FR08 M – System marks the winning bid**  

   After an auction closes, the BidHaus system shall mark the highest bid as the winning bid within 30 seconds.  

6. **FR14 M – System retains the payment in escrow**  

   After an auction closes, the BidHaus system shall retain the payment of the winning bidder in an escrow account within 10 seconds.  

7. **FR15 M – Buyer can confirm the reception of an item**  

   After the seller ships an item, the BidHaus system shall provide the buyer with the ability to confirm its reception within 3 seconds.  

8. **FR16 M – System releases the escrow funds**  

   After the buyer confirms the reception of an item, the BidHaus system shall release the retained funds towards the account of the seller within 24 hours.  

9. **FR03 M – User can search and filter auctions**  

   The BidHaus system shall provide a user with the ability to search auctions by category, price range, condition and seller rating within 3 seconds.  

10. **FR04 M – User can view the bid history**  

    While a user is on the auction detail page, the BidHaus system shall display the complete bid history ordered from highest to lowest within 3 seconds.  

11. **FR02 M – Seller can upload auction photographs**  

    After the seller creates an auction, the BidHaus system shall provide the seller with the ability to upload between 1 and 8 photographs of at most 5 MB each within 10 seconds.  

12. **FR21 M – Seller can submit an identity document**  

    Before the seller publishes their first auction, the BidHaus system shall provide the seller with the ability to submit an identity document for verification within 5 seconds.  

13. **FR22 M – System displays the verified-seller badge**  

    While a user is viewing an auction of a verified seller, the BidHaus system shall display the verified-seller badge within 2 seconds.  

14. **FR25 M – System calculates the fraud-risk score**  

    After an auction is published, the BidHaus system shall calculate a fraud-risk score between 0 and 100 for that auction within 1 minute.  

15. **FR26 M – User can view the fraud-risk score**
    While a user is on the auction detail page, the BidHaus system shall display the fraud-risk score of the auction within 3 seconds.  

16. **FR36 M – Administrator can approve or reject a publication request**  

    After a seller submits an auction for publication, the BidHaus system shall provide an administrator with the ability to approve or reject the publication request within 5 seconds.  

17. **FR09 S – Winner receives the auction result**  

    After an auction closes, the BidHaus system should be able to send a result notification towards the email service of the winning bidder within 2 minutes.  

18. **FR10 S – Seller receives the auction result**  

    After an auction closes, the BidHaus system should be able to send a result notification towards the email service of the seller within 2 minutes.  

19. **FR30 S – Visitor can sign up**  

    Before the visitor places a bid, the BidHaus system should provide the visitor with the ability to create an account with email, password and full name within 5 seconds.  

20. **FR31 S – User can log in**  

    Before the user accesses their account, the BidHaus system should provide the user with the ability to log in with email and password within 3 seconds.  

21. **FR23 S – Administrator can approve or reject a verification**  

    After a seller submits an identity document, the BidHaus system should provide an administrator with the ability to approve or reject the request within 5 seconds.  

22. **FR11 S – Bidder is notified when outbid**  

    If a bid surpasses the bid of another bidder, then the BidHaus system should be able to send an outbid notification towards the email service of that bidder within 1 minute.  

23. **FR17 S – Buyer can open a dispute**  

    If the buyer does not receive the item as described, then the BidHaus system should provide the buyer with the ability to open a dispute within 10 seconds.  

24. **FR18 S – Buyer can attach evidence to a dispute**  

    After the buyer opens a dispute, the BidHaus system should provide the buyer with the ability to attach up to 5 evidence files within 10 seconds.  

25. **FR19 S – Administrator can resolve a dispute**  

    After a dispute is opened, the BidHaus system should provide an administrator with the ability to resolve it within 24 hours.  

26. **FR20 S – System deducts the platform commission**  

    As soon as the funds of an auction are released, the BidHaus system should deduct the platform commission from the payment of the seller within 10 seconds.  

27. **FR12 S – User can view own published auctions**  

After the user has published an auction, the BidHaus system should provide the user with the ability to consult all the auctions they have published within 3 seconds.  

28. **FR13 S – User can view own placed bids**  

    After the user has placed a bid, the BidHaus system should provide the user with the ability to consult all the bids they have placed within 3 seconds.  

29. **FR24 S – Participants can rate the counterpart**  

    After a transaction is completed, the BidHaus system should provide each participant with the ability to rate the counterpart from 1 to 5 stars within 3 seconds.  

30. **FR32 S – User can log out**  

    After the user logs in, the BidHaus system should provide the user with the ability to log out within 2 seconds.  

31. **FR33 S – User can reset a forgotten password**  

    If the user forgets their password, then the BidHaus system should provide the user with the ability to reset it through a recovery link sent to their email within 2 minutes.  

32. **FR27 C – User can view the fair-price range**  

    While a user is on the auction detail page, the BidHaus system could display the fair-price range of the item, calculated from the closing prices of the last 6 months in the same category and condition, within 3 seconds.  

33. **FR28 C – Seller can view a reputation dashboard**  

    After the seller completes their first sale, the BidHaus system could provide the seller with the ability to consult a dashboard with sales, average rating, disputes and completion rate within 5 seconds.  

34. **FR29 C – Bidder can define automatic proxy bidding**  

    While an auction is open, the BidHaus system could provide a bidder with the ability to define a maximum amount for automatic proxy bidding within 2 seconds.  

35. **FR34 W – International shipping is not offered**  

    The BidHaus system won't provide a seller with the ability to offer international shipping.  

36. **FR35 W – Native mobile application is not provided**  

    The BidHaus system won't provide a user with the ability to operate through a native mobile application.
 
---

#### 2.2 Usability Requirements

Usability in BidHaus is defined as the degree to which users can effectively, efficiently and confidently complete the actions of publishing, finding, bidding on and paying for an item, in a context where the buyer does not know and does not trust the counterpart.
 
1. **UR01 – Learnability (First Auction Publication)**

   After first accessing the platform, a seller shall be able to complete the publication of an auction without external assistance.

   **Metric:** The publication flow requires no more than 5 screens or form sections, from the start of the publication to the confirmation.

   **Verification:** Inspection of the publication flow, counting the steps from the catalogue to the confirmation screen.

2. **UR02 – Efficiency (Bid Placement)**

   While a user is on the auction detail page, the BidHaus system shall provide the bidder with the ability to place a bid in at most 2 clicks.

   **Metric:** Number of clicks from the auction detail page to the confirmation of the bid ≤ 2.

   **Verification:** Walkthrough of the bidding flow, counting the clicks.

3. **UR03 – Feedback (Escrow State Visibility)**

   While a transaction is in progress, the BidHaus system shall display its escrow state within 3 seconds.

   **Metric:** The four states of the escrow — held, released, refunded and in dispute — are visible on the transaction page in 100 % of the cases.

   **Verification:** Inspection of the transaction page in each of the four states.

4. **UR04 – Error Recovery**

   If a user submits a form with an invalid value, then the BidHaus system shall display an error message in Spanish indicating the field that caused it within 2 seconds.

   **Metric:** 100 % of the validation messages identify the field and describe the correction required.

   **Verification:** Test of each form of the application with invalid values, checking the message displayed.

5. **UR05 – Accessibility (Colour Contrast)**

   The BidHaus system shall display all the text content with a contrast ratio of at least 4.5:1 according to WCAG 2.1 level AA.

   **Metric:** Contrast ratio ≥ 4.5:1 in 100 % of the text elements.

   **Verification:** Automated analysis of each page with a WCAG contrast checking tool.

6. **UR06 – Adaptability (Device Support)**

   The BidHaus system shall display each page correctly in viewports between 360 and 1920 pixels wide.

   **Metric:** No horizontal scrolling and no overlapping elements at 360, 768, 1024 and 1920 pixels of width.

   **Verification:** Inspection of every page in the browser developer tools at the four widths.

7. **UR07 – Findability (Catalogue Navigation)**

   The BidHaus system should provide a user with the ability to reach an auction of a given category from the home page in at most 3 interactions.

   **Metric:** Number of interactions from the home page to the auction detail ≤ 3.

   **Verification:** Walkthrough of the catalogue for three different categories, counting the interactions.

8. **UR08 – Efficiency (Auction Monitoring)**

   While an auction is open, the BidHaus system should display its current price, its remaining time and its bid history on a single page.

   **Metric:** The three elements are visible without navigating to another page.

   **Verification:** Inspection of the auction detail page.

---

#### 2.3 Logical Database Requirements

### 2.3 Logical Database Requirements

1. **DBR01 – User Entity Storage**

   The BidHaus system shall store for each user: unique email address, hashed password, full name, role, verification state and account creation date.
   **Type of information:** Identity and configuration data
   **Frequency of use:** Accessed on every login and on every page that identifies the user
   **Integrity constraint:** The email address shall be unique
   **Access:** The hashed password shall not be readable by any role
   **Retention:** Stored until account deletion

2. **DBR02 – Auction Entity Storage**

   The BidHaus system shall store for each auction: a unique auction identifier, seller reference, category reference, title, description, condition, starting price, current price, closing date, state and winning bid reference.
   **Type of information:** Catalogue and transactional data
   **Frequency of use:** Read on every catalogue and auction detail request; the current price is written on every bid
   **Integrity constraint:** Each auction shall reference an existing seller, and its closing date shall be later than its publication date
   **Access:** Readable by any user; writable only by its seller while the auction is open
   **Retention:** Stored for at least 5 years after the auction closes

3. **DBR03 – Auction Photograph Storage**

   The BidHaus system shall store for each auction between 1 and 8 photographs, each one with its auction reference, its file reference and its display order.
   **Type of information:** User-generated media
   **Frequency of use:** Accessed whenever an auction is displayed
   **Integrity constraint:** Each published auction shall have at least 1 and at most 8 photographs, and no photograph shall exceed 5 MB
   **Access:** Readable by any user; writable only by the seller of the auction
   **Retention:** Stored while its auction is stored

4. **DBR04 – Bid Entity Storage**

   The BidHaus system shall store for each bid: a unique bid identifier, auction reference, bidder reference, amount and timestamp.
   **Type of information:** Transactional data
   **Frequency of use:** Written on every bid, concentrated in the final minutes before an auction closes; read on every auction detail request
   **Integrity constraint:** The amount shall be higher than the current price of its auction at the moment of the registration, and the bidder shall not be the seller of that auction
   **Access:** Readable by any user; not modifiable nor deletable by any role once registered
   **Retention:** Stored for at least 5 years together with its auction

5. **DBR05 – Escrow Transaction Storage**

   The BidHaus system shall store for each closed auction one escrow transaction with: auction reference, buyer reference, seller reference, amount, commission, current state and creation timestamp.
   **Type of information:** Simulated financial data
   **Frequency of use:** Accessed whenever a buyer or a seller consults the state of a completed transaction
   **Integrity constraint:** Each auction shall originate at most one escrow transaction, and its state shall be one of held, released, refunded or in dispute
   **Access:** Restricted to its buyer, its seller and the administrator role
   **Retention:** Stored for at least 5 years after the transaction is closed

6. **DBR06 – Escrow State Change Records**

   The BidHaus system shall store for each change of state of an escrow transaction: the transaction reference, the previous state, the new state, the actor who caused it and the timestamp.
   **Type of information:** Audit data
   **Frequency of use:** Written on every transition of a transaction; read whenever a dispute is resolved
   **Integrity constraint:** A state change record shall not be modified nor deleted once created
   **Access:** Readable by the participants of the transaction and by the administrator role
   **Retention:** Stored for at least 5 years together with its transaction

7. **DBR07 – Dispute and Evidence Storage**

   The BidHaus system shall store for each dispute: the escrow transaction reference, the buyer who opened it, its description, its state, its resolution and up to 5 evidence files.
   **Type of information:** Conflict resolution data
   **Frequency of use:** Accessed when the buyer follows the dispute and when an administrator resolves it
   **Integrity constraint:** Each escrow transaction shall originate at most one dispute, and each dispute shall reference an existing transaction
   **Access:** Restricted to its buyer, its seller and the administrator role
   **Retention:** Stored for at least 5 years after the dispute is resolved

8. **DBR08 – Seller Verification Request Storage**

   The BidHaus system shall store for each verification request: the seller reference, the identity document, its state, the administrator who resolved it and the resolution timestamp.
   **Type of information:** Personal data subject to Colombian Law 1581 of 2012
   **Frequency of use:** Written when a seller submits a document; read when an administrator resolves the request
   **Integrity constraint:** A seller shall have at most one verification request in a pending state
   **Access:** The identity document shall be readable only by the administrator role
   **Retention:** The identity document shall be deleted once the request is resolved; only the result of the verification is retained while the account exists

9. **DBR09 – Rating Records**

   The BidHaus system shall store for each completed transaction up to two ratings, each one with the rater reference, the rated user reference, the score and the timestamp.
   **Type of information:** Reputation data
   **Frequency of use:** Accessed whenever a seller profile or an auction is displayed
   **Integrity constraint:** The score shall be an integer between 1 and 5, a user shall not rate themselves, and each participant shall rate at most once per transaction
   **Access:** Readable by any user; writable only by the participants of the transaction
   **Retention:** Maintained while the rated account exists

10. **DBR10 – Fraud-Risk Score Records**

    The BidHaus system shall store for each published auction its fraud-risk score, the date of its calculation and the factors that produced it.
    **Type of information:** Analytical data derived from the transaction history
    **Frequency of use:** Written when an auction is published and recalculated periodically; read on every auction detail request
    **Integrity constraint:** The score shall be an integer between 0 and 100
    **Access:** Readable by any user
    **Retention:** Stored while its auction is stored

#### Data entities and their relationships
```

User ──1:N──► Auction ──1:N──► Bid ◄──N:1── User
 │                │
 │                ├──1:N──► Photograph               
 │                ├──N:1──► Category
 │                ├──1:1──► FraudRiskScore
 │                └──1:1──► EscrowTransaction ──1:N──► StateChange
 │                                   │
 │                                   └──1:0..1──► Dispute ──1:N──► Evidence   
 │
 ├──1:0..1──► VerificationRequest
 └──1:N────► Rating                                  
```

---

### 3. Video

https://eafit-my.sharepoint.com/:v:/g/personal/cdbolanosg_eafit_edu_co/IQAplQSzV0EDT5RnVSnHhesUAXF3k8Pzts-aQJ8CXR4JI7c?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=w2C4yE

# Deliverable 3

### 1. Architecture & Data

#### 1.1 Deployment Diagram
<img width="1320" height="551" alt="image" src="https://github.com/user-attachments/assets/4c95d9b2-1ff0-4f8e-99cd-03e76364dd86" />

#### 1.2 Component Diagram 
<img width="972" height="480" alt="BidHaus-componentes-sprint3 drawio" src="https://github.com/user-attachments/assets/ad06755e-b336-4568-85e8-a178518a4709" />

#### 1.3 Data Model
<img width="1200" height="912" alt="Untitled Diagram-Page-2 drawio" src="https://github.com/user-attachments/assets/06c50198-bcc0-4be5-9508-6cab50fe27b0" /> 

### 2. Corporate Image

#### Logo
<img width="100%" alt="bidhaus-logotipo" src="https://github.com/user-attachments/assets/05571337-4e2a-4ceb-9434-211ce471ac9f" />

#### Slogan
<p align="center">
  <img width="320" height="180" alt="BidHaus · Lienzo@1x" src="https://github.com/user-attachments/assets/b89e99fa-12aa-402e-805b-b4a37a933e64" />
</p>

#### Color Pallete
<img width="100%" alt="bidhaus-paleta-de-color" src="https://github.com/user-attachments/assets/9038a1c9-793b-44e1-98fa-9e2ee03efd6f" />

#### Sign Up
<img width="100%" alt="Pantalla de creación de cuenta" src="https://github.com/user-attachments/assets/05780ff0-67c2-40ea-9505-279c448c34eb" />

#### Log In
<img width="100%" alt="Pantalla de inicio de sesión" src="https://github.com/user-attachments/assets/2376337d-29a6-44d9-9373-e8829abdc00d" />

#### Auctions
<img width="100%" alt="Catálogo de subastas abiertas" src="https://github.com/user-attachments/assets/13a891a9-73c1-4ecf-9add-fa486fc2f584" />

#### My Auctions
<img width="100%" alt="Lista de subastas publicadas por el vendedor" src="https://github.com/user-attachments/assets/49b6deff-9ed9-4441-ae7d-313f625753cf" />

### 3. Video

# Deliverable 4

### 1. Validation of Product Vision and Course Requirements

#### 1.1 Product Vision Board Validation
#### 1.2 Data Analytics Requirement Validation
#### 1.3 Project Requirements
#### 1.4 Deployment Validation

### 2. System design
#### 2.1 Deployment View
#### 2.2 Implementation View
<img width="100%" alt="BidHaus-componentes-sprint4 drawio" src="https://github.com/user-attachments/assets/aafe3092-039a-4251-908e-bcae8e7c5ae8" />

#### 2.3. Data Model

### 3. Usability analysis
### 4. Executive Project Infographic
### 5. Limitations and Future Work