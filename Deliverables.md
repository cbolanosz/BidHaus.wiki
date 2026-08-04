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

BidHaus is an online auction marketplace for second-hand, refurbished and collectible goods, built around two guarantees: every seller is identity-verified, and every payment is protected by escrow.
 
The product allows a verified seller to publish an auction with its photographs, description, condition, category, starting price and closing date. Any user can browse the catalogue, filter it and consult the complete bid history of an auction. A registered bidder can place bids, and the system keeps the current price updated and notifies a bidder when their bid is surpassed. When the closing date is reached the system closes the auction automatically, marks the winning bid and notifies both parties.
 
Once an auction closes, the payment of the winner is retained in an escrow account and is only released to the seller after the buyer confirms the reception of the item. If the item does not arrive as described, the buyer can open a dispute and attach evidence, and an administrator resolves it by releasing the funds or refunding the buyer. The platform deducts a commission from each completed sale.
 
To support trust, the system verifies the identity of sellers, displays a verified-seller badge on their auctions, and allows both parties to rate each other after a transaction. Using its own transaction data, the system also computes a fraud-risk score for every published auction, and may show a fair-price range and a reputation dashboard for sellers.

#### 1.3 User Characteristics
#### 1.4 Limitations

### 2. Specific Requirements
#### 2.1 Functions
#### 2.2 Usability Requirements
#### 2.3 Logical Database Requirements

### 3. Video