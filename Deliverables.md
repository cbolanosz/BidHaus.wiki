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

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deliverable 4</h1>
<h3>1. Validation of Product Vision and Course Requirements</h3>
<h4>1.1 Product Vision Board Validation</h4>
<p>Each element of the Product Vision Board defined at the beginning of the project (wiki page <em>Activities</em>) is compared with the final state of the application. Note: the fraud-risk score of the original board was renamed <strong>trust score</strong> (shown to users as <em>Índice de confianza</em>) at the request of the professor.</p>

Element | Initial Definition | Achievement Level | Evidence
-- | -- | -- | --
Vision | A marketplace for people who buy second-hand, refurbished and collectible items in online auctions. A web application that verifies every seller's identity, holds each payment in escrow until the buyer confirms the item arrived, and shows a data-driven risk indicator on every auction. Unlike general peer-to-peer auction sites, only verified sellers publish, money is released only after buyer confirmation, and transaction data becomes a fraud-risk and fair-price signal visible before bidding. | Mostly achieved. Verified sellers, escrow and the risk indicator are delivered. The fair-price signal (FR27) is not. | Seller verification: FR21, FR22, FR23; an account must hold the Vendedor role, granted by an approved identity request, to publish (FR1). Escrow: FR14, FR15, FR16 and the dispute flow FR17-FR19. Trust score displayed on every auction: FR25, FR26. Tests: accounts/tests/, escrow/tests/, analytics/tests/.
Target group | Bidders (adults 20-45 who buy second-hand goods online and distrust unknown sellers) and private sellers (individuals and small resellers who pay a commission). C2C auctions in Colombia, starting in Medellín. Out of scope: established e-commerce businesses, regulated categories, international shipping. | Achieved in the design of the product; not validated with real users. | Three roles in accounts.User.Role: Comprador (bidder), Vendedor (seller) and Administrador. Interface in Spanish, amounts in COP and time zone America/Bogota by default (bidhaus/settings.py). International shipping was explicitly excluded (FR34). No usability sessions were run with target users (see section 3).
Needs | Bidders: know whether a private seller is real before paying, get an objective reference for a fair price, and bid knowing the money is released only when they confirm the item. Sellers: be trusted by default through a verified badge and a public reputation. | Mostly achieved. Trust needs of bidders and sellers are covered; the fair-price reference and the seller dashboard are not. | Verified-seller badge on every lot (FR22). Escrow with release only after reception is confirmed (FR15, FR16). Trust score with its six factors shown before bidding (FR25, FR26). Mutual 1-5 star ratings (FR24), with the seller's average shown in the catalogue and in the auction detail and usable as a search filter (FR3). Not delivered: FR27 (fair-price range) and FR28 (seller dashboard).
Product | A web application (Python + Django) with 15 listed features: publish with photographs, search and filter, bid, bid history, automatic close and notifications, identity submission, verified badge, escrow hold, confirm reception and release funds, disputes, platform commission, fraud-risk score, fair-price range, seller reputation dashboard, and sign-up, log-in and ratings. Planned on Django and PostgreSQL. | Mostly achieved: 13 of the 15 listed features. Fair-price range and seller dashboard were not built. The database is SQLite, not PostgreSQL. | 31 of the 36 functional requirements and both non-functional requirements are developed (table 1.3). Built with Django 6.0.7, Pillow 12.3.0, python-dotenv 1.2.4 and SQLite in WAL mode (requirements.txt). SQLite is used instead, so no database server is needed (README). The repository holds 561 automated tests.
Business Goals | (1) Keep transactions that end in a fraud dispute under 1 % and publish that number. (2) Earn revenue through a commission per closed auction. (3) Reach enough verified sellers per active category. (4) Increase auctions per bidder per month. | Partially achieved. The mechanisms for all four goals exist, but only the commission can be demonstrated; the other three need real traffic that an academic deployment does not have. | (1) Every sale is an EscrowTransaction and every claim a Dispute, so the rate can be computed; it has not been measured. (2) A commission (5 % by default, BIDHAUS_COMMISSION_PERCENTAGE) is deducted when the funds are released (FR20). (3) Verification workflow in FR21 and FR23. (4) Mis pujas page (FR13) and outbid emails (FR11) bring bidders back; the metric is not measured. Payments are simulated in this academic project.


<h3>4. Executive Project Infographic</h3>
<p><a href="https://claude.ai/chat/bidhaus-infographic.png">BidHaus executive infographic</a></p>
<h3>5. Limitations and Future Work</h3>
<h4>Technical limitations</h4>
<ul>
<li><strong>SQLite and a single writer.</strong> SQLite serialises every write. Concurrent bids are queued behind an in-process lock (<code>BID_WRITE_LOCK</code>), which meets NFR2 (20 concurrent bidders, 2 seconds) on one server process but does not coordinate several processes or servers.</li>
<li><strong>Closing depends on a scheduler.</strong> Django has no scheduler of its own, so <code>close_auctions</code> must run from cron. The 30-second tolerance of FR7 holds only while cron runs; an auction past its date is also closed when somebody opens its page.</li>
<li><strong>Synchronous notifications.</strong> Emails are sent in the same process that registers the bid or closes the auction, so a bid that outbids someone waits for the SMTP server (normally a second or two). A failed send is written to the log.</li>
<li><strong>External email dependency.</strong> Notifications need a working mailbox and credentials in <code>.env</code> (a Gmail app password by default), so delivery time (FR9 to FR11) depends on a third party.</li>
<li><strong>Files on the local disk.</strong> Photographs, identity documents and dispute evidence live on the server's file system, which does not scale across several servers.</li>
<li><strong>Single password hasher.</strong> <code>PBKDF2PasswordHasher</code> is the only configured hasher (NFR1).</li>
<li><strong>No live updates.</strong> The application has no push mechanism, so a bidder does not receive price changes without asking the server again.</li>
</ul>
<h4>Functional limitations</h4>
<ul>
<li><strong>Simulated payments.</strong> The escrow is a state machine in the database; no money moves and no payment gateway is integrated. This is deliberate for an academic project, but it is the main distance from a real product.</li>
<li><strong>Manual identity verification.</strong> An administrator reviews each document by hand; no external identity provider is consulted, which does not scale and depends on the administrator's judgment.</li>
<li><strong>Trust score calculated once.</strong> The score is computed when the auction is published and is not recalculated, so it does not reflect what happens afterwards (a seller's later sales, new ratings).</li>
<li><strong>Categories managed by hand.</strong> Categories are created only from the Django admin.</li>
<li><strong>Spanish and COP only.</strong> The interface language, currency and time zone are fixed for Colombia.</li>
<li><strong>Out of scope by decision.</strong> International shipping (FR34) and a native mobile application (FR35).</li>
</ul>
<h4>Features planned but not completed</h4>
<ul>
<li><strong>FR27, Fair-price range.</strong> Would show, from the closing prices of the last 6 months in the same category and condition, whether the current price is fair. Missing: not started; reserved as <em>Could have</em>.</li>
<li><strong>FR28, Seller reputation dashboard.</strong> Would show sales, average rating, disputes and completion rate to a verified seller. Missing: not started; reserved as <em>Could have</em> for sprint 4 only if time allowed.</li>
<li><strong>FR29, Automatic proxy bidding.</strong> Would let a bidder set a maximum amount and have the application bid for them. Missing: not started; reserved as <em>Could have</em>.</li>
</ul>
<h4>Future enhancements that could increase the value of the system</h4>
<ul>
<li><strong>Real payments.</strong> Integrate a payment provider with native escrow support, so that held funds are real.</li>
<li><strong>Scalable infrastructure.</strong> Move to PostgreSQL, run closing and emails through a task queue, and store files in object storage, which removes the single-writer, scheduler and local-disk limitations.</li>
<li><strong>Live auctions.</strong> Push price and countdown updates to the browser, and notify bidders in the last minutes.</li>
<li><strong>Richer analytics.</strong> Recalculate the trust score as the seller's history grows, add the fair-price range and the seller dashboard, and measure the business goals of the Vision Board (fraud-dispute rate under 1 %, verified sellers per category, auctions per bidder).</li>
<li><strong>Automated identity verification.</strong> Delegate document checks to an identity provider and keep the administrator only for the cases it cannot decide.</li>
<li><strong>Validated usability.</strong> Run sessions with real bidders and sellers, fix what they find and record it in section 3.</li>
<li><strong>Mobile experience.</strong> A native application or a progressive web app, since most bidders access from mobile devices.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

# Deliverable 4

### 1. Validation of Product Vision and Course Requirements

#### 1.1 Product Vision Board Validation

Each element of the Product Vision Board defined at the beginning of the project (wiki page *Activities*) is compared with the final state of the application. Note: the fraud-risk score of the original board was renamed **trust score** (shown to users as *Índice de confianza*) at the request of the professor.

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| **Vision** | A marketplace for people who buy second-hand, refurbished and collectible items in online auctions. A web application that verifies every seller's identity, holds each payment in escrow until the buyer confirms the item arrived, and shows a data-driven risk indicator on every auction. Unlike general peer-to-peer auction sites, only verified sellers publish, money is released only after buyer confirmation, and transaction data becomes a fraud-risk and **fair-price** signal visible before bidding. | **Mostly achieved.** Verified sellers, escrow and the risk indicator are delivered. The fair-price signal (FR27) is not. | Seller verification: FR21, FR22, FR23; an account must hold the *Vendedor* role, granted by an approved identity request, to publish (FR1). Escrow: FR14, FR15, FR16 and the dispute flow FR17-FR19. Trust score displayed on every auction: FR25, FR26. Tests: `accounts/tests/`, `escrow/tests/`, `analytics/tests/`. |
| **Target group** | Bidders (adults 20-45 who buy second-hand goods online and distrust unknown sellers) and private sellers (individuals and small resellers who pay a commission). C2C auctions in Colombia, starting in Medellín. Out of scope: established e-commerce businesses, regulated categories, international shipping. | **Achieved in the design of the product; not validated with real users.** | Three roles in `accounts.User.Role`: *Comprador* (bidder), *Vendedor* (seller) and *Administrador*. Interface in Spanish, amounts in COP and time zone `America/Bogota` by default (`bidhaus/settings.py`). International shipping was explicitly excluded (FR34). No usability sessions were run with target users (see section 3). |
| **Needs** | Bidders: know whether a private seller is real before paying, get an objective reference for a fair price, and bid knowing the money is released only when they confirm the item. Sellers: be trusted by default through a verified badge and a public reputation. | **Mostly achieved.** Trust needs of bidders and sellers are covered; the fair-price reference and the seller dashboard are not. | Verified-seller badge on every lot (FR22). Escrow with release only after reception is confirmed (FR15, FR16). Trust score with its six factors shown before bidding (FR25, FR26). Mutual 1-5 star ratings (FR24), with the seller's average shown in the catalogue and in the auction detail and usable as a search filter (FR3). Not delivered: FR27 (fair-price range) and FR28 (seller dashboard). |
| **Product** | A web application (Python + Django) with 15 listed features: publish with photographs, search and filter, bid, bid history, automatic close and notifications, identity submission, verified badge, escrow hold, confirm reception and release funds, disputes, platform commission, fraud-risk score, fair-price range, seller reputation dashboard, and sign-up, log-in and ratings. Planned on Django and PostgreSQL. | **Mostly achieved: 13 of the 15 listed features.** Fair-price range and seller dashboard were not built. The database is SQLite, not PostgreSQL. | 31 of the 36 functional requirements and both non-functional requirements are developed (table 1.3). Built with Django 6.0.7, Pillow 12.3.0, python-dotenv 1.2.4 and SQLite in WAL mode (`requirements.txt`). SQLite is used instead, so no database server is needed (README). The repository holds 561 automated tests. |
| **Business Goals** | (1) Keep transactions that end in a fraud dispute under 1 % and publish that number. (2) Earn revenue through a commission per closed auction. (3) Reach enough verified sellers per active category. (4) Increase auctions per bidder per month. | **Partially achieved.** The mechanisms for all four goals exist, but only the commission can be demonstrated; the other three need real traffic that an academic deployment does not have. | (1) Every sale is an `EscrowTransaction` and every claim a `Dispute`, so the rate can be computed; it has not been measured. (2) A commission (5 % by default, `BIDHAUS_COMMISSION_PERCENTAGE`) is deducted when the funds are released (FR20). (3) Verification workflow in FR21 and FR23. (4) *Mis pujas* page (FR13) and outbid emails (FR11) bring bidders back; the metric is not measured. Payments are simulated in this academic project. |

#### 1.2 Data Analytics Requirement Validation

BidHaus incorporates data analytics through its own `analytics` application, which derives a trust score for every auction from the platform's data, and through the reputation data collected after each completed transaction. Two further analytics features were specified and not built.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| **Trust score per auction (FR25, FR26)**: score from 0 to 100, calculated when an auction is published and stored together with the reason behind each point | Seller verification state (30 pts); whether the seller has sold before on BidHaus (20); account older than 30 days (10); number of photographs, three or more (15); description length, 200 characters or more (10); starting price against the average starting price of the same category, not below 40 % of it (15) | How much a specific lot can be trusted, with each of the six factors shown as met or not met on the auction page | A bidder decides whether to bid, and how much to risk, before any money moves. |
| **Seller average rating (FR24, FR3)** | 1-5 star ratings that buyer and seller give each other after a completed transaction (`reputation.Rating`) | The average rating and the number of ratings of each seller, shown in the catalogue and in the auction detail | A bidder chooses between sellers, or filters the catalogue by a minimum seller rating. |
| **Fair-price range (FR27)**: *not developed* | Closing prices of the last 6 months in the same category and condition | Would show whether the current price is fair | Would help a bidder decide how high to bid. Reserved as *Could have*. |
| **Seller reputation dashboard (FR28)**: *not developed* | Sales, average rating, disputes and completion rate of a seller | Would summarise the performance of a verified seller | Would help a seller improve and a bidder judge them. Reserved as *Could have*. |

#### 1.3 Project Requirements

The table lists every requirement of the Software Requirements Specification (Deliverable 1). The sprint is the one in which the requirement was actually implemented and the responsible member is the author of its commits in the repository. No new requirements were added during development.

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| FR1 | The BidHaus system shall provide a registered seller with the ability to publish an auction with title, description, condition, category, starting price and closing date within 5 seconds. | Yes | 1 | Cristian Bolaños |
| FR2 | The BidHaus system shall provide a seller with the ability to upload between 1 and 8 photos of at most 5 MB each per auction within 10 seconds. | Yes | 1 | Cristian Bolaños |
| FR3 | The BidHaus system shall provide a user with the ability to search auctions by category, price range, condition and seller rating within 3 seconds. | Yes | 1 | Cristian Bolaños |
| FR4 | The BidHaus system shall display the complete bid history of an auction, ordered from highest to lowest, within 3 seconds. | Yes | 1 | Juan Bedoya |
| FR5 | The BidHaus system shall provide a registered bidder with the ability to place a bid higher than the current highest bid of an auction within 2 seconds. | Yes | 1 | Juan Bedoya |
| FR6 | After a bid is registered, the BidHaus system shall update the current price of the auction within 2 seconds. | Yes | 1 | Juan Bedoya |
| FR7 | As soon as the closing date of an auction is reached, the BidHaus system shall close the auction within 30 seconds. | Yes | 1 | Cristian Bolaños |
| FR8 | After an auction closes, the BidHaus system shall mark the highest bid as the winning bid within 30 seconds. | Yes | 1 | Cristian Bolaños |
| FR9 | After an auction closes, the BidHaus system should be able to send a result notification towards the email service of the winning bidder within 2 minutes. | Yes | 2 | Miguel Marín |
| FR10 | After an auction closes, the BidHaus system should be able to send a result notification towards the email service of the seller within 2 minutes. | Yes | 2 | Miguel Marín |
| FR11 | The BidHaus system should be able to send an outbid notification towards the email service of the outbid bidder within 1 minute. | Yes | 2 | Miguel Marín |
| FR12 | The BidHaus system should provide a registered user with the ability to consult all the auctions they have published within 3 seconds. | Yes | 3 | Cristian Bolaños (own-auction detail page: Miguel Marín) |
| FR13 | The BidHaus system should provide a registered user with the ability to consult all the bids they have placed within 3 seconds. | Yes | 4 | Miguel Marín |
| FR14 | After an auction closes, the BidHaus system shall retain the payment of the winning bidder in an escrow account within 10 seconds. | Yes | 3 | Cristian Bolaños |
| FR15 | The BidHaus system shall provide a buyer with the ability to confirm the reception of an item within 3 seconds. | Yes | 3 | Cristian Bolaños |
| FR16 | After the buyer confirms the reception of an item, the BidHaus system shall release the retained funds towards the account of the seller within 24 hours. | Yes | 3 | Cristian Bolaños |
| FR17 | The BidHaus system should provide a buyer with the ability to open a dispute for a completed transaction within 10 seconds. | Yes | 4 | Cristian Bolaños |
| FR18 | The BidHaus system should provide a buyer with the ability to attach up to 5 evidence files to an open dispute within 10 seconds. | Yes | 4 | Cristian Bolaños |
| FR19 | The BidHaus system should provide an administrator with the ability to resolve each open dispute within 24 hours. | Yes | 4 | Cristian Bolaños |
| FR20 | As soon as the funds of an auction are released, the BidHaus system should deduct the platform commission from the payment of the seller within 10 seconds. | Yes | 3 | Cristian Bolaños |
| FR21 | The BidHaus system shall provide a seller with the ability to submit an identity document for verification within 5 seconds. | Yes | 2 | Juan Bedoya |
| FR22 | The BidHaus system shall display the verified-seller badge on each auction published by a verified seller within 2 seconds. | Yes | 2 | Juan Bedoya |
| FR23 | The BidHaus system should provide an administrator with the ability to approve or reject each identity-verification request within 5 seconds. | Yes | 2 | Cristian Bolaños |
| FR24 | After a transaction is completed, the BidHaus system should provide each participant with the ability to rate the counterpart from 1 to 5 stars within 3 seconds. | Yes | 4 | Cristian Bolaños |
| FR25 | The BidHaus system shall calculate a fraud-risk score between 0 and 100 for each published auction within 1 minute. | Yes | 3 | Juan Bedoya |
| FR26 | The BidHaus system shall display the fraud-risk score of an auction within 3 seconds. | Yes | 3 | Miguel Marín |
| FR27 | The BidHaus system could display the fair-price range of an auctioned item, calculated from the closing prices of the last 6 months in the same category and condition, within 3 seconds. | No | - | Could have: reserved for sprint 4 only if time allowed |
| FR28 | The BidHaus system could provide a verified seller with the ability to consult a dashboard with sales, average rating, disputes and completion rate within 5 seconds. | No | - | Could have: reserved for sprint 4 only if time allowed |
| FR29 | The BidHaus system could provide a bidder with the ability to define a maximum amount for automatic proxy bidding within 2 seconds. | No | - | Could have: reserved for sprint 4 only if time allowed |
| FR30 | The BidHaus system should provide a visitor with the ability to create an account with email, password and full name within 5 seconds. | Yes | 2 | Cristian Bolaños |
| FR31 | The BidHaus system should provide a registered user with the ability to log in with email and password within 3 seconds. | Yes | 2 | Cristian Bolaños |
| FR32 | The BidHaus system should provide a registered user with the ability to log out within 2 seconds. | Yes | 2 | Cristian Bolaños |
| FR33 | The BidHaus system should provide a registered user with the ability to reset their password through a recovery link sent to their email within 2 minutes. | Yes | 4 | Juan Bedoya |
| FR34 | The BidHaus system won't provide a seller with the ability to offer international shipping. | No | - | Won't have (now): excluded from this version by decision |
| FR35 | The BidHaus system won't provide a user with the ability to operate through a native mobile application. | No | - | Won't have (now): excluded from this version by decision |
| FR36 | The BidHaus system shall provide an administrator with the ability to approve or reject an auction publication request within 5 seconds. | Yes | 3 | Miguel Marín |
| NFR1 | The BidHaus system should store all the user passwords hashed according to the OWASP password storage standard. | Yes | 4 | Juan Bedoya |
| NFR2 | While at least 20 users are placing bids concurrently, the BidHaus system should register each bid within 2 seconds. | Yes | 4 | Miguel Marín |

**Summary:** 31 of 36 functional requirements developed (all 16 *Must* and all 15 *Should*) and 2 of 2 non-functional requirements. FR25 and FR26 keep the wording of the specification (*fraud-risk score*); in the application the score is called *trust score*. The five requirements not developed are the three *Could have* items (FR27, FR28, FR29) and the two *Won't have (now)* items (FR34, FR35).

#### 1.4 Deployment Validation

### 2. System design

#### 2.1 Deployment View

```mermaid
flowchart TB
    subgraph client["«device» Client device (desktop or mobile)"]
        browser["«execution environment»<br/>Web browser<br/>HTML + CSS"]
    end

    subgraph server["«device» Application server (Linux)"]
        subgraph python["«execution environment» Python 3.12+"]
            app["«artifact» BidHaus web application<br/>Django 6.0.7<br/>accounts, auctions, escrow, reputation, analytics"]
            pillow["«artifact» Pillow 12.3.0<br/>image validation"]
            dotenv["«artifact» python-dotenv 1.2.4<br/>reads the .env file"]
            closer["«artifact» close_auctions<br/>management command"]
        end
        cron["«execution environment»<br/>cron, every 30 seconds"]
        db[("«artifact» db.sqlite3<br/>SQLite, WAL mode")]
        media["«artifact» media/<br/>auction photographs"]
        private["«artifact» private-media/<br/>identity documents and dispute evidence"]
    end

    mail["«external system»<br/>Email service<br/>smtp.gmail.com:587"]

    browser -- "HTTPS" --> app
    app -- "Django ORM" --> db
    app -- "file system" --> media
    app -- "file system" --> private
    app -- "SMTP over TLS" --> mail
    cron -- "runs" --> closer
    closer -- "Django ORM" --> db
    closer -- "SMTP over TLS" --> mail
```

| Node | Technology | Version | Role |
|---|---|---|---|
| Client device | Any modern web browser | - | Renders the Django templates (HTML and CSS, no JavaScript framework) |
| Application server | Python | 3.12 or higher | Runs the application; `runserver` in development, `bidhaus/wsgi.py` as the entry point for a WSGI server |
| Web framework | Django | 6.0.7 | Model-View-Template, with a service layer between views and models |
| Image library | Pillow | 12.3.0 | Required by `ImageField` for the auction photographs |
| Configuration | python-dotenv | 1.2.4 | Loads the `.env` file; a real environment variable always wins |
| Database | SQLite (WAL mode) | bundled with Python | Single file `db.sqlite3` |
| Scheduler | cron | - | Runs `python manage.py close_auctions` every 30 seconds (FR7 to FR10) |
| External system | SMTP service (Gmail by default) | - | Result and outbid notifications (FR9, FR10, FR11) |

#### 2.2 Implementation View
<img width="100%" alt="BidHaus-componentes-sprint4 drawio" src="https://github.com/user-attachments/assets/aafe3092-039a-4251-908e-bcae8e7c5ae8" />

#### 2.3. Data Model

Relational model of the application, as defined in the Django models and migrations (`accounts`, `auctions`, `escrow`, `reputation` and `analytics`). The tables that Django itself creates (sessions, permissions, content types) are omitted.

```mermaid
erDiagram
    USER ||--o{ AUCTION : "sells"
    USER ||--o{ BID : "places"
    USER ||--o{ VERIFICATION_REQUEST : "submits"
    USER ||--o{ ESCROW_TRANSACTION : "buys"
    USER ||--o{ ESCROW_TRANSACTION : "sells"
    USER ||--o{ RATING : "gives"
    USER ||--o{ RATING : "receives"
    CATEGORY ||--o{ AUCTION : "groups"
    AUCTION ||--o{ PHOTOGRAPH : "has 1 to 8"
    AUCTION ||--o{ BID : "receives"
    AUCTION |o--o| BID : "winning bid"
    AUCTION ||--o| TRUST_SCORE : "is scored by"
    AUCTION ||--o| ESCROW_TRANSACTION : "originates"
    ESCROW_TRANSACTION ||--o{ STATE_CHANGE : "records"
    ESCROW_TRANSACTION ||--o| DISPUTE : "may originate"
    ESCROW_TRANSACTION ||--o{ RATING : "is rated by"
    DISPUTE ||--o{ EVIDENCE : "holds up to 5"

    USER {
        int id PK
        string email UK
        string password "hashed"
        string full_name
        string role "bidder, seller, administrator"
        boolean is_verified
        datetime date_joined
    }
    VERIFICATION_REQUEST {
        int id PK
        int seller_id FK
        file identity_document "private storage"
        string state "pending, approved, rejected"
        datetime submitted_at
        int resolved_by_id FK
        datetime resolved_at
    }
    CATEGORY {
        int id PK
        string name UK
    }
    AUCTION {
        int id PK
        int seller_id FK
        int category_id FK
        string title
        text description
        string condition "new, refurbished, used, for_parts"
        decimal starting_price
        decimal current_price
        datetime closing_date
        string state "pending, open, closed, rejected"
        int winning_bid_id FK
        datetime published_at
        int resolved_by_id FK
        datetime resolved_at
    }
    PHOTOGRAPH {
        int id PK
        int auction_id FK
        image image
        int display_order
    }
    BID {
        int id PK
        int auction_id FK
        int bidder_id FK
        decimal amount
        datetime timestamp "indexed with bidder_id"
    }
    TRUST_SCORE {
        int id PK
        int auction_id FK "one to one"
        int score "0 to 100"
        json factors
        datetime calculated_at
    }
    ESCROW_TRANSACTION {
        int id PK
        int auction_id FK "one to one"
        int buyer_id FK
        int seller_id FK
        decimal amount
        decimal commission
        string state "held, released, refunded, in_dispute"
        datetime created_at
    }
    STATE_CHANGE {
        int id PK
        int transaction_id FK
        string previous_state
        string new_state
        int actor_id FK
        datetime timestamp
    }
    DISPUTE {
        int id PK
        int transaction_id FK "one to one"
        int opened_by_id FK
        text description
        string state "open, resolved"
        text resolution
        datetime opened_at
    }
    EVIDENCE {
        int id PK
        int dispute_id FK
        file file "private storage"
        datetime attached_at
    }
    RATING {
        int id PK
        int transaction_id FK
        int rater_id FK
        int rated_id FK
        int score "1 to 5"
        datetime created_at
    }
```

Integrity rules enforced by the model: an auction originates at most one escrow transaction and a transaction at most one dispute (one-to-one relations); a bid can be neither modified nor deleted once registered; an auction has at most one trust score; and a dispute holds at most five evidence files.

### 3. Usability analysis

No usability validation sessions with potential users were conducted during this project, so there are no user-reported usability issues to record. The table is kept to document that no issue was identified through user testing; it is the starting point for the work described in section 5.

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|
| No usability sessions with potential users were held, so no issue was recorded | - | - |

### 4. Executive Project Infographic

![[BidHaus executive infographic](https://claude.ai/chat/bidhaus-infographic.png)](bidhaus-infographic.png)

### 5. Limitations and Future Work

#### Technical limitations

- **SQLite and a single writer.** SQLite serialises every write. Concurrent bids are queued behind an in-process lock (`BID_WRITE_LOCK`), which meets NFR2 (20 concurrent bidders, 2 seconds) on one server process but does not coordinate several processes or servers.
- **Closing depends on a scheduler.** Django has no scheduler of its own, so `close_auctions` must run from cron. The 30-second tolerance of FR7 holds only while cron runs; an auction past its date is also closed when somebody opens its page.
- **Synchronous notifications.** Emails are sent in the same process that registers the bid or closes the auction, so a bid that outbids someone waits for the SMTP server (normally a second or two). A failed send is written to the log.
- **External email dependency.** Notifications need a working mailbox and credentials in `.env` (a Gmail app password by default), so delivery time (FR9 to FR11) depends on a third party.
- **Files on the local disk.** Photographs, identity documents and dispute evidence live on the server's file system, which does not scale across several servers.
- **Single password hasher.** `PBKDF2PasswordHasher` is the only configured hasher (NFR1).
- **No live updates.** The application has no push mechanism, so a bidder does not receive price changes without asking the server again.

#### Functional limitations

- **Simulated payments.** The escrow is a state machine in the database; no money moves and no payment gateway is integrated. This is deliberate for an academic project, but it is the main distance from a real product.
- **Manual identity verification.** An administrator reviews each document by hand; no external identity provider is consulted, which does not scale and depends on the administrator's judgment.
- **Trust score calculated once.** The score is computed when the auction is published and is not recalculated, so it does not reflect what happens afterwards (a seller's later sales, new ratings).
- **Categories managed by hand.** Categories are created only from the Django admin.
- **Spanish and COP only.** The interface language, currency and time zone are fixed for Colombia.
- **Out of scope by decision.** International shipping (FR34) and a native mobile application (FR35).

#### Features planned but not completed

- **FR27, Fair-price range.** Would show, from the closing prices of the last 6 months in the same category and condition, whether the current price is fair. Missing: not started; reserved as *Could have*.
- **FR28, Seller reputation dashboard.** Would show sales, average rating, disputes and completion rate to a verified seller. Missing: not started; reserved as *Could have* for sprint 4 only if time allowed.
- **FR29, Automatic proxy bidding.** Would let a bidder set a maximum amount and have the application bid for them. Missing: not started; reserved as *Could have*.

#### Future enhancements that could increase the value of the system

- **Real payments.** Integrate a payment provider with native escrow support, so that held funds are real.
- **Scalable infrastructure.** Move to PostgreSQL, run closing and emails through a task queue, and store files in object storage, which removes the single-writer, scheduler and local-disk limitations.
- **Live auctions.** Push price and countdown updates to the browser, and notify bidders in the last minutes.
- **Richer analytics.** Recalculate the trust score as the seller's history grows, add the fair-price range and the seller dashboard, and measure the business goals of the Vision Board (fraud-dispute rate under 1 %, verified sellers per category, auctions per bidder).
- **Automated identity verification.** Delegate document checks to an identity provider and keep the administrator only for the cases it cannot decide.
- **Validated usability.** Run sessions with real bidders and sellers, fix what they find and record it in section 3.
- **Mobile experience.** A native application or a progressive web app, since most bidders access from mobile devices.