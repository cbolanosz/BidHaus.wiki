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

**a) Regulatory policies.** The identity documents of sellers are personal data under Colombian Law 1581 of 2012 (Habeas Data), which restricts their collection, storage and access. BidHaus does not collect or store card or bank data of any kind, so it falls outside the scope of PCI-DSS.
 
**a.1) Academic context.** BidHaus is developed as a university project and is therefore not authorised to process real payments. The escrow is simulated: the amounts, their states and their transitions are recorded in the database of the application, but no money is transferred at any point. Consequently, the requirements that describe the retention, release and refund of funds are verified against the state of the simulated transaction and not against a real financial movement. The same applies to the verification of sellers, which is resolved by an administrator instead of an external identity provider.
 
**b) Hardware limitations.** The application is deployed on a single standard server, without a high-availability cluster, and it uses SQLite as its database engine. SQLite serialises every write operation with a database-level lock: concurrent reads are supported, but concurrent bids — which are writes — are queued. This is the reason the performance requirement PR01 is stated for 20 concurrent bidders and not a larger figure, and the reason the bidding module must retry a bid when the database reports a lock instead of rejecting it.
 
**c) Interfaces to other applications.** The delivery of notifications depends on an external email service, so the corresponding requirements admit up to 2 minutes and not an immediate delivery. The release of funds admits up to 24 hours because, in a production deployment, it would be subject to the settlement times of a payment provider; the simulated implementation preserves that window so that the requirement remains valid when a real provider is integrated.
 
**d) Parallel operation.** Several bidders may bid on the same auction simultaneously. The registration of a bid must be serialised for each auction, which constrains the design of the bidding module.
 
**e) Audit functions.** Because a dispute is resolved from the history of the transaction and not from its current situation, the team cannot represent an escrow transaction as a single mutable state. Every transition has to be persisted as an immutable record, which rules out updating a status field in place and forces an append-only design for that part of the model.
 
**f) Control functions.** The closing of auctions depends on a scheduled process, so the precision of the closing is bounded by the execution period of that process. The team cannot guarantee an exact closing at the second, and the requirement is therefore stated with a tolerance of 30 seconds.
 
**g) Quality requirements.** The closing of an auction and the operations of the escrow cannot be lost, which prevents the team from resolving them with fire-and-forget background tasks. Any implementation must be re-executable without producing a duplicate effect, so that an interrupted process can be repeated safely. This constrains the design of the closing and of the release of funds more than that of the catalogue or the search.
 
**h) Criticality of the application.** Although this version does not move real money, the simulated escrow is the evidence a user would rely on in a real deployment. The team is therefore not free to reset, edit or recreate transaction records to fix an error, as it can do with catalogue data during development.
 
**i) Safety and security considerations.** Passwords cannot be stored in a recoverable form, which rules out any function that requires reading back an existing password, such as sending it by email or displaying it to an administrator. Access to identity documents is restricted to the administrator role, which prevents reusing the generic detail views of the application for that data.
 
**j) Scope limitations.** International shipping and a native mobile application are explicitly excluded from this version, as recorded in section 2.1.

### 2. Specific Requirements
#### 2.1 Functions
#### 2.2 Usability Requirements
#### 2.3 Logical Database Requirements

### 3. Video