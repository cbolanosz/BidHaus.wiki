# Deliverable 1

## Project definition and Software Requirements Specification

### 1. Introduction
#### 1.1 Product perspective  

BidHaus is a self-contained web application. It is not a component of a larger system, but it depends on three external services to operate: an identity-verification provider, a payment provider that supports escrow accounts, and an email delivery service. The application owns its own database and business logic; the external services are consumed through their public interfaces and can be replaced without changing the domain layer.
 
**a) System interfaces.** BidHaus exchanges data with three external systems: the payment provider (creation of escrow holds, release of funds, refunds), the identity-verification provider (submission of identity documents and retrieval of the verification result), and the email service (delivery of auction and dispute notifications). All three are accessed over the public network; none of them shares a database with BidHaus.
 
**b) User interfaces.** A responsive web interface rendered by the browser, built with Django templates and served over HTTPS. It supports viewports between 360 and 1920 pixels wide. Three interfaces are distinguished by role: the public catalogue and bidding interface, the seller interface for publishing and managing auctions, and the administration interface for identity verification and dispute resolution. The interface language is Spanish and prices are displayed in Colombian pesos (COP).
 
**c) Hardware interfaces.** The application requires no dedicated hardware. It runs on a standard Linux server. On the client side it requires a device with a modern browser; the camera of the device may be used to capture the photograph required for seller verification, through the standard file-upload mechanism of the browser.
 
**d) Software interfaces.** Python 3.10 or higher, Django as the web framework, PostgreSQL as the database engine, and Pillow for image processing. The application consumes the REST interfaces of the payment and identity-verification providers and the SMTP interface of the email service.
 
**e) Communications interfaces.** HTTPS over TCP/IP for all browser traffic. REST over HTTPS with JSON payloads towards the payment and identity-verification providers. SMTP over TLS towards the email service.
 
**f) Memory.** No extraordinary memory requirement. Each application process is expected to operate within 512 MB of RAM. Auction photographs are stored on the file system and served as static media, not held in memory.
 
**g) Operations.** The application operates unattended. A scheduled process runs every minute to close the auctions whose closing date has been reached. Database backups are executed daily. Administrators intervene only to resolve identity verifications and disputes.
 
**h) Site adaptation requirements.** All environment-dependent values — database connection, SMTP credentials, payment and identity provider keys, currency and time zone — are supplied through environment variables. The initial deployment targets Colombia: currency COP, time zone America/Bogotá, interface in Spanish.
 
#### 1.2 Product functions
#### 1.3 User characteristics
#### 1.4 Limitations

### 2. Specific requirements
#### 2.1 Functions
#### 2.2 Usability requirements
#### 2.3 Logical database requirements

### 3. Video