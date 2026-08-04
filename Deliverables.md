# Deliverable 1

## Project definition and Software Requirements Specification

### 1. Introduction
#### 1.1 Product perspective  

BidHaus is a self-contained web application. It is not a component of a larger system. Its domain — auctions, bids, seller verification and the escrow that protects each payment — is implemented entirely inside the application, over its own database. The only external system it exchanges data with is an email delivery service, used to notify the participants of an auction.

Because BidHaus is developed in an academic context, it does not process real money. The escrow is implemented as a simulated state machine inside the application: the payment of a winning bidder is recorded as held, and it moves to released or refunded according to the confirmation of the buyer or the resolution of a dispute. No funds are transferred, and no card or bank data is collected or stored. In the same way, the verification of a seller does not consult an external identity provider: the seller submits the document and an administrator of the platform approves or rejects it. Both decisions isolate the domain logic behind a single boundary, so that a real payment provider or a real identity provider could be plugged in later without altering the rest of the system.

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

a) System interfaces. BidHaus exchanges data with one external system: the email delivery service, towards which it sends the auction result notifications and the outbid notifications. It is accessed over the public network and does not share a database with BidHaus. The escrow and the identity verification, which in a production deployment would be external systems, are simulated inside the application and therefore expose no external interface in this version.

b) User interfaces. A responsive web interface rendered by the browser, built with Django templates and served over HTTPS. It supports viewports between 360 and 1920 pixels wide. Three interfaces are distinguished by role: the public catalogue and bidding interface, the seller interface for publishing and managing auctions, and the administration interface for identity verification and dispute resolution. The interface language is Spanish and prices are displayed in Colombian pesos (COP).

c) Hardware interfaces. The application requires no dedicated hardware. It runs on a standard Linux server. On the client side it requires a device with a modern browser; the camera of the device may be used to capture the photograph required for seller verification, through the standard file-upload mechanism of the browser.

d) Software interfaces. Python 3.10 or higher, Django as the web framework, SQLite as the database engine — accessed through the Django ORM and operated in WAL mode — and Pillow for image processing. The only external software interface consumed by the application is the SMTP interface of the email service.

e) Communications interfaces. HTTPS over TCP/IP for all the browser traffic. SMTP over TLS towards the email service. No other external communication is established.

f) Memory. No extraordinary memory requirement. Each application process is expected to operate within 512 MB of RAM. Auction photographs are stored on the file system and served as static media, not held in memory.

g) Operations. The application operates unattended. A scheduled process runs every minute to close the auctions whose closing date has been reached. Database backups are executed daily. Administrators intervene only to resolve identity verifications and disputes.

h) Site adaptation requirements. All environment-dependent values — path of the database file, SMTP credentials, currency, time zone and the commission percentage of the platform — are supplied through environment variables. The initial deployment targets Colombia: currency COP, time zone America/Bogotá, interface in Spanish.
 
#### 1.2 Product functions
#### 1.3 User characteristics
#### 1.4 Limitations

### 2. Specific requirements
#### 2.1 Functions
#### 2.2 Usability requirements
#### 2.3 Logical database requirements

### 3. Video