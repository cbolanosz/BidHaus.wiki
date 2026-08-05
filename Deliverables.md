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
| **Auction publication** | Creation of an auction with its title, description, condition, category, starting price, closing date and photographs. |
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

#### Auctions and bidding
 
* **FR01 M – Seller can publish an auction**
  The BidHaus system shall provide a registered seller with the ability to publish an auction with title, description, condition, category, starting price and closing date within 5 seconds.
* **FR02 M – Seller can upload auction photographs**
  After the seller creates an auction, the BidHaus system shall provide the seller with the ability to upload between 1 and 8 photographs of at most 5 MB each within 10 seconds.
* **FR03 M – User can search and filter auctions**
  The BidHaus system shall provide a user with the ability to search auctions by category, price range, condition and seller rating within 3 seconds.
* **FR04 M – User can view the bid history**
  While a user is on the auction detail page, the BidHaus system shall display the complete bid history ordered from highest to lowest within 3 seconds.
* **FR05 M – Bidder can place a bid**
  If a bidder submits an amount higher than the current highest bid, then the BidHaus system shall register the bid within 2 seconds.
* **FR06 M – System updates the current price**
  After a bid is registered, the BidHaus system shall update the current price of the auction within 2 seconds.
* **FR07 M – System closes an auction automatically**
  As soon as the closing date of an auction is reached, the BidHaus system shall close the auction within 30 seconds.
* **FR08 M – System marks the winning bid**
  After an auction closes, the BidHaus system shall mark the highest bid as the winning bid within 30 seconds.
* **FR09 S – Winner receives the auction result**
  After an auction closes, the BidHaus system should be able to send a result notification towards the email service of the winning bidder within 2 minutes.
* **FR10 S – Seller receives the auction result**
  After an auction closes, the BidHaus system should be able to send a result notification towards the email service of the seller within 2 minutes.
* **FR11 S – Bidder is notified when outbid**
  If a bid surpasses the bid of another bidder, then the BidHaus system should be able to send an outbid notification towards the email service of that bidder within 1 minute.
* **FR12 S – User can view own published auctions**
  After the user has published an auction, the BidHaus system should provide the user with the ability to consult all the auctions they have published within 3 seconds.
* **FR13 S – User can view own placed bids**
  After the user has placed a bid, the BidHaus system should provide the user with the ability to consult all the bids they have placed within 3 seconds.
#### Escrow and payments
 
* **FR14 M – System retains the payment in escrow**
  After an auction closes, the BidHaus system shall retain the payment of the winning bidder in an escrow account within 10 seconds.
* **FR15 M – Buyer can confirm the reception of an item**
  After the seller ships an item, the BidHaus system shall provide the buyer with the ability to confirm its reception within 3 seconds.
* **FR16 M – System releases the escrow funds**
  After the buyer confirms the reception of an item, the BidHaus system shall release the retained funds towards the account of the seller within 24 hours.
* **FR17 S – Buyer can open a dispute**
  If the buyer does not receive the item as described, then the BidHaus system should provide the buyer with the ability to open a dispute within 10 seconds.
* **FR18 S – Buyer can attach evidence to a dispute**
  After the buyer opens a dispute, the BidHaus system should provide the buyer with the ability to attach up to 5 evidence files within 10 seconds.
* **FR19 S – Administrator can resolve a dispute**
  After a dispute is opened, the BidHaus system should provide an administrator with the ability to resolve it within 24 hours.
* **FR20 S – System deducts the platform commission**
  As soon as the funds of an auction are released, the BidHaus system should deduct the platform commission from the payment of the seller within 10 seconds.
#### Identity and trust
 
* **FR21 M – Seller can submit an identity document**
  Before the seller publishes their first auction, the BidHaus system shall provide the seller with the ability to submit an identity document for verification within 5 seconds.
* **FR22 M – System displays the verified-seller badge**
  While a user is viewing an auction of a verified seller, the BidHaus system shall display the verified-seller badge within 2 seconds.
* **FR23 S – Administrator can approve or reject a verification**
  After a seller submits an identity document, the BidHaus system should provide an administrator with the ability to approve or reject the request within 5 seconds.
* **FR24 S – Participants can rate the counterpart**
  After a transaction is completed, the BidHaus system should provide each participant with the ability to rate the counterpart from 1 to 5 stars within 3 seconds.
#### Data analytics
 
* **FR25 M – System calculates the fraud-risk score**
  After an auction is published, the BidHaus system shall calculate a fraud-risk score between 0 and 100 for that auction within 1 minute.
* **FR26 M – User can view the fraud-risk score**
  While a user is on the auction detail page, the BidHaus system shall display the fraud-risk score of the auction within 3 seconds.
* **FR27 C – User can view the fair-price range**
  While a user is on the auction detail page, the BidHaus system could display the fair-price range of the item, calculated from the closing prices of the last 6 months in the same category and condition, within 3 seconds.
* **FR28 C – Seller can view a reputation dashboard**
  After the seller completes their first sale, the BidHaus system could provide the seller with the ability to consult a dashboard with sales, average rating, disputes and completion rate within 5 seconds.
* **FR29 C – Bidder can define automatic proxy bidding**
  While an auction is open, the BidHaus system could provide a bidder with the ability to define a maximum amount for automatic proxy bidding within 2 seconds.
#### Accounts
 
* **FR30 S – Visitor can sign up**
  Before the visitor places a bid, the BidHaus system should provide the visitor with the ability to create an account with email, password and full name within 5 seconds.
* **FR31 S – User can log in**
  Before the user accesses their account, the BidHaus system should provide the user with the ability to log in with email and password within 3 seconds.
* **FR32 S – User can log out**
  After the user logs in, the BidHaus system should provide the user with the ability to log out within 2 seconds.
* **FR33 S – User can reset a forgotten password**
  If the user forgets their password, then the BidHaus system should provide the user with the ability to reset it through a recovery link sent to their email within 2 minutes.
#### Excluded from this version
 
* **FR34 W – International shipping is not offered**
  The BidHaus system won't provide a seller with the ability to offer international shipping.
* **FR35 W – Native mobile application is not provided**
  The BidHaus system won't provide a user with the ability to operate through a native mobile application.
**Totals:** 33 functional requirements — 16 Must, 14 Should, 3 Could — plus 2 excluded from this version.
 
**Sprint distribution.** Must requirements are placed between sprints 1 and 3, Should requirements between sprints 2 and 4, and Could requirements in sprint 4 if time and resources allow.
 
| Sprint | Requirements | Count |
|---|---|---|
| Sprint 1 | FR01, FR02, FR03, FR04, FR05, FR06, FR07, FR08 | 8 |
| Sprint 2 | FR09, FR10, FR11, FR21, FR22, FR30, FR31, FR32 | 8 |
| Sprint 3 | FR12, FR13, FR14, FR15, FR16, FR20, FR23, FR25, FR26 | 9 |
| Sprint 4 | FR17, FR18, FR19, FR24, FR27, FR28, FR29, FR33 | 8 |
 
---

#### 2.2 Usability Requirements
#### 2.3 Logical Database Requirements

### 3. Video