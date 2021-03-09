## Microservices Stack

### Transactional Email Software (Open Source)

**Postal (1st Choice)**
*** 
> Pros:
> * Complete mail servers
> * Provide API
> * Filter spams
> * Modifiable source code
> * Automated installation (easy to install)
> * Support IP pool for higher volume email sending

> Cons:
> * Learning curve

> Requirements:
> * Ruby
> * MySQL
> * Node.js
> * Git

> Price:
> Open Source

**Cuttlefish (2nd Choice)**
*** 
> Pros:
> * Clean UI/UX
> * Monitor bounce back, successfully reached destination, clicked email, opened email

> Cons:
> * No API support

> Requirements:
> * Ruby 2.5.1
> * PostgresQL
> * Redis (2.4 or greater)
> * Postfix (optional for local development)

> Price:
> Open Source

**Mail-In-A-Box**
*** 
> Pros:
> * Easy setup/configuration
> * HTTP/TLS support
> * REST API

> Cons:
> * Legacy version of OS (Ubuntu14)

> Requirements:
> * Ubuntu 14.04 64bit VPS (Fresh installation)
> * 768MB RAM or more (recommended, 1GB)
> * 30GB or more HDD free space
> * Allow the following ports: 22 (SSH), 25 (SMTP), 53 (DNS; must be open for both TCP, UDP), 80 (HTTP), 443 (HTTPS), 587 (SMTP submission), and 993 (IMAP), if server is behind firewall/router

> Price:
> Open Source


### Transactional Email Provider

**SendInBlue (1st Choice)**
*** 
> Pros:
> * Does marketing, transactional, and sending SMS (all configurable from a dashboard)
> * Drag and drop builder
> * A/B test campaign
> * Various integration tools with CRM and Ecommerce platform

> Cons:
> * Prices (free-tier is enough for a developer, but not for enterprise)

> Price:
> | Number of emails per month  | Cost | Price per 1000 emails |
> | --------------------------- | ---- | --------------------- |
> | 20,000 | $20 | $1 |
> | 100,000 | $31.2 | $0.31 |
> | 500,000 | Custom | - |
> Free Tier - 300 emails per day or ~9,000 per month

**SendGrid (2nd Choice)**
***
> Pros:
> * Developer friendly
> * Well Documented API
> * Email could be sent from mobile or web
> * 24/7 support even for free plan
> * Robust analytics

> Cons:
> No support for desktop

> Price:
> | Number of emails per month  | Cost | Price per 1000 emails |
> | --------------------------- | ---- | --------------------- |
> | 20,000 | $14.95 | $0.75 |
> | 100,000 | $29.95.2 | $0.3 |
> | 500,000 | $199.5 | $0.4 |
> Free Tier - 40,000 free emails for 30 days then, 100 per day or ~3000 per month

Mandrill (MailChimp)
*** 
> Pros:
> * Added benefits if already using MailChimp suite of tools

> Cons:
> * Add-on to MailChimp (added cost)

> Price:
> | Number of emails per month  | Cost | Price per 1000 emails |
> | --------------------------- | ---- | --------------------- |
> | 20,000 | $2 + S | $0.1 |
> | 100,000 | $10 + S | $0.1 |
> | 500,000 | $50 + S | $0.1 |
> Free Tier - NONE
> S - Subscription fee to MailChimp

Amazon SES
***
> Pros:
> * Easy integration with other AWS solutions
> * Send email via API or SMTP server
> * Cost-efficient (only if application is hosted on Free-Tier on EC2)

> Cons:
> * Unfriendly UX dashboard

> Price:
> | Number of emails per month  | Cost | Price per 1000 emails |
> | --------------------------- | ---- | --------------------- |
> | 20,000 | $2 | $0.1 |
> | 100,000 | $10 | $0.1 |
> | 500,000 | $50 | $0.1 |
> Free Tier - 62,000 free emails for 30 days if application hosted on EC2, else NONE
