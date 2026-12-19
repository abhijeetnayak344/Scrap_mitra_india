# ScrapMitra - Requirements Specification

## Project Overview

**ScrapMitra** is a comprehensive digital marketplace platform that connects the entire scrap recycling supply chain: customers, scrap collection centres, collectors, recycling companies, and administrators.

**Tagline:** "Turn Scrap Into Value"

---

## Business Objectives

1. Enable transparent, convenient scrap selling for customers
2. Connect customers with verified, nearby scrap centres
3. Facilitate efficient scrap collection through assigned collectors
4. Provide inventory management for scrap centres
5. Create a B2B marketplace for recycling companies to purchase scrap
6. Support both direct purchase and competitive bidding models
7. Ensure platform integrity through business verification and role-based access

---

## Stakeholders and User Roles

### 1. Customer
- Individual or household selling scrap materials
- Primary interaction: Request pickup, receive payment, rate service

### 2. Scrap Centre Owner
- Local business collecting and aggregating scrap
- Primary interaction: Accept requests, manage collectors, manage inventory, sell to recyclers

### 3. Scrap Collector
- Field agent employed by scrap centres
- Primary interaction: Visit customers, weigh scrap, record evidence, complete transactions

### 4. Recycling Company
- Industrial buyer purchasing scrap for recycling
- Primary interaction: Browse listings, purchase directly, participate in bidding

### 5. Administrator
- Platform operator ensuring quality and compliance
- Primary interaction: Verify businesses, manage categories, resolve issues, monitor platform

---

## Functional Requirements

### FR1: User Management

#### FR1.1: Registration and Authentication
- All user types can register with email and password
- JWT-based authentication with access and refresh tokens
- Role assignment during registration
- Email validation required
- Password strength requirements enforced
- Secure password hashing using Django's authentication system

#### FR1.2: Profile Management
- Users can update profile information
- Customers can manage multiple delivery addresses
- Businesses can update company information
- Profile photo upload support
- Contact information management

#### FR1.3: Role-Based Access Control
- Five distinct roles with specific permissions
- Role verification before sensitive operations
- Object-level permissions (users can only access their own data)
- Admin-only operations properly restricted

---

### FR2: Business Verification

#### FR2.1: Business Registration
- Scrap centres register with business details
- Recycling companies register with company information
- Required fields: Business name, registration number, address, contact
- Document upload during registration

#### FR2.2: Document Management
- Upload business registration certificate
- Upload authorization documents (especially for e-waste and batteries)
- Multiple document support
- File type validation (PDF, JPG, PNG)
- File size limits enforced

#### FR2.3: Verification Workflow
- Admin receives verification requests
- Admin can view uploaded documents
- Admin can approve or reject with reason
- Businesses notified of verification status
- Only verified businesses can operate on platform

---

### FR3: Scrap Categories and Pricing

#### FR3.1: Category Management
- Admin creates and manages scrap categories
- Categories organized by type: Metals, Plastics, Paper, E-waste, Other
- Each category has name, description, unit of measurement
- Active/inactive status
- Special handling requirements for hazardous materials

#### FR3.2: Price Rate Management
- Admin sets indicative price rates per category
- Price per unit (kg, ton, piece)
- Historical price tracking
- Rates visible to all users for transparency
- Actual transaction prices may vary based on quality

#### FR3.3: Supported Categories
**Metals:** Iron, Copper, Aluminium, Brass, Steel
**Plastics:** PET, HDPE, PVC, PP
**Paper:** Newspaper, Cardboard, Office Paper, Mixed Paper
**E-waste:** Motherboards, RAM, CPUs, Circuit Boards, Chips, Cables, Computer Parts
**Other:** Batteries, Other recyclable materials

---

### FR4: Customer Pickup Workflow

#### FR4.1: Pickup Request Creation
- Customer selects scrap categories
- Customer estimates quantities per category
- Customer uploads scrap photographs (multiple images)
- Customer selects or adds pickup address
- Customer views nearby verified scrap centres with distance
- Customer selects preferred scrap centre
- Customer submits pickup request

#### FR4.2: Request Management (Scrap Centre)
- Scrap centre receives new pickup notifications
- Scrap centre views request details with photos
- Scrap centre can accept or reject request
- Rejection requires reason
- Accepted requests move to collector assignment

#### FR4.3: Collector Assignment
- Scrap centre assigns available collector to request
- Collector receives assignment notification
- Collector views customer contact and pickup location
- Collector can update status: ON_THE_WAY, ARRIVED

#### FR4.4: Weighment Process
- Collector weighs each scrap category separately
- Collector records actual weight per category
- Collector uploads weighment evidence photos
- System calculates price using current rates
- Collector can adjust price based on quality assessment
- Collector submits final offer to customer

#### FR4.5: Customer Approval
- Customer receives final weighment and price notification
- Customer views actual weights vs estimates
- Customer views price breakdown by category
- Customer can accept or reject final offer
- Rejection requires reason

#### FR4.6: Transaction Completion
- Accepted offers create completed transaction
- Payment method and status recorded
- Transaction amount finalized
- Scrap centre inventory updated automatically
- Both parties can view transaction in history
- Customer can submit rating and review

#### FR4.7: Status Tracking
**Status Flow:**
1. PENDING (request submitted)
2. ACCEPTED (scrap centre accepted)
3. REJECTED (scrap centre declined)
4. COLLECTOR_ASSIGNED (collector assigned)
5. ON_THE_WAY (collector traveling)
6. ARRIVED (collector at location)
7. WEIGHMENT_COMPLETED (actual weights recorded)
8. AWAITING_CUSTOMER_APPROVAL (waiting for customer decision)
9. COMPLETED (transaction finalized)
10. CANCELLED (cancelled by either party)

Timestamps recorded for each status transition.

---

### FR5: Inventory Management

#### FR5.1: Inventory Creation
- Automatic inventory creation from completed pickups
- Manual inventory entry for direct purchases
- Required fields: Category, quantity, unit, cost, selling price
- Optional fields: Storage location, notes
- Photograph attachment

#### FR5.2: Inventory Tracking
- Real-time quantity updates
- Status tracking: AVAILABLE, RESERVED, PARTIALLY_SOLD, SOLD, UNAVAILABLE
- Purchase/collection cost tracking
- Current selling price management
- Collection source reference (pickup request or manual)
- Collection date tracking

#### FR5.3: Inventory Operations
- View all inventory lots with filters
- Update selling prices
- Mark inventory as unavailable
- Merge similar inventory lots (optional)
- View inventory history and transactions
- Low stock alerts (optional)

#### FR5.4: Concurrency Protection
- Inventory reservations during order processing
- Prevent overselling through database constraints
- Transaction-level atomicity for order operations
- Automatic reservation expiration for unpaid orders (optional)

---

### FR6: Recycling Marketplace

#### FR6.1: Direct Purchase

**Listing Creation:**
- Scrap centre creates direct sale listing
- Required fields: Category, available quantity, price per unit, description
- Optional fields: Minimum order quantity, photographs
- Location automatically included
- Listing visibility: All verified recycling companies

**Browsing and Filtering:**
- Recycling companies browse all active listings
- Filter by: Category, location/distance, price range, quantity range
- Search by keywords
- Sort by: Price, quantity, distance, date posted

**Purchase Process:**
- Buyer views listing details with photos and location
- Buyer selects desired quantity (validated against availability)
- System calculates total price
- Buyer places order
- Inventory automatically reserved
- Scrap centre receives order notification
- Order tracking with status updates
- Payment recording
- Fulfilment confirmation

#### FR6.2: Competitive Bidding

**Bidding Listing Creation:**
- Scrap centre creates bidding-type listing
- Required fields: Category, total quantity, starting price, minimum bid increment
- Bidding window: Start date/time, end date/time
- Minimum purchase quantity
- Maximum bids per company (optional)

**Bidding Process:**
- Verified recycling companies view active auctions
- Companies place bids with offered price and quantity
- Real-time bid status visible to bidder only
- Current highest bid information (anonymized)
- Bid modification before deadline (optional)
- Automatic bid expiration at end time

**Bid Management:**
- Scrap centre views all bids received
- Bids sorted by price, quantity, company rating
- Scrap centre can accept multiple non-conflicting bids
- Accepted bid creates order and reserves inventory
- Rejected bidders notified
- Bid history maintained

**Business Rules:**
- Bids below starting price rejected automatically
- Total bid quantity cannot exceed available quantity
- Expired listings cannot receive new bids
- Bid amounts must meet minimum increment
- Each company can see only their own bids

---

### FR7: Order Management

#### FR7.1: Order Lifecycle
**Statuses:**
- PENDING (order placed, payment pending)
- CONFIRMED (payment received, preparing shipment)
- READY_FOR_PICKUP (ready for collection)
- IN_TRANSIT (shipped or being transported)
- DELIVERED (received by buyer)
- COMPLETED (transaction closed)
- CANCELLED (cancelled before fulfilment)

#### FR7.2: Order Operations
- Order creation from direct purchase or accepted bid
- Order details: Buyer, seller, items, quantities, prices, total
- Payment status tracking
- Delivery/pickup information
- Status update notifications
- Order cancellation (before fulfilment only)
- Order history for both parties

---

### FR8: Payment Management

#### FR8.1: Payment Recording
- Payment method selection: Cash, Bank Transfer, Online (future)
- Payment amount validation
- Payment status: PENDING, COMPLETED, FAILED, REFUNDED
- Payment reference number
- Payment date and time
- Link to transaction or order

#### FR8.2: Payment Architecture
- Modular design for future gateway integration
- Transaction amount calculated server-side only
- Payment verification workflow
- Payment history and receipts
- Support for partial payments (optional)

#### FR8.3: Future Integration Readiness
- Structure prepared for Razorpay integration
- Webhook endpoint architecture
- Payment callback handling structure
- Refund workflow structure

---

### FR9: Notifications

#### FR9.1: Notification Types
**Customer:**
- Pickup request accepted/rejected
- Collector assigned
- Collector on the way
- Weighment completed, approval required
- Transaction completed
- Review reminder

**Scrap Centre:**
- New pickup request received
- Customer approved/rejected offer
- New marketplace order
- New bid received
- Payment received

**Collector:**
- New pickup assigned
- Pickup cancelled

**Recycling Company:**
- Bid accepted/rejected
- Order status updated
- New listings matching preferences (optional)

**Admin:**
- New business verification request
- Complaint submitted

#### FR9.2: Notification Features
- In-app notification center
- Read/unread status
- Notification timestamp
- Clickable links to relevant pages
- Notification preferences (optional)
- Mark all as read functionality

---

### FR10: Reviews and Ratings

#### FR10.1: Customer Reviews
- Rate scrap centre (1-5 stars)
- Rate collector (1-5 stars)
- Written review (optional)
- Review tied to completed transaction
- One review per transaction

#### FR10.2: Review Display
- Average rating displayed on scrap centre profile
- Recent reviews visible to all users
- Review date and customer name (or anonymous option)
- Inappropriate review flagging

---

### FR11: Complaints and Support

#### FR11.1: Complaint Submission
- Users can submit complaints
- Complaint categories: Service Quality, Pricing Dispute, Non-delivery, Other
- Description and evidence upload
- Reference to related transaction or order
- Complaint status tracking

#### FR11.2: Complaint Resolution
- Admin views all complaints
- Admin can assign priority
- Admin can add internal notes
- Admin can change status: OPEN, IN_PROGRESS, RESOLVED, CLOSED
- Users notified of status changes

---

### FR12: Location and Maps

#### FR12.1: Location Services
- Scrap centre location recording (latitude, longitude, address)
- Customer pickup address with coordinates
- Browser geolocation API integration
- Manual address entry fallback
- Address validation

#### FR12.2: Map Features
- Nearby scrap centres display on map (Leaflet + OpenStreetMap)
- Distance calculation from customer to centres
- Map markers with centre information
- Centre details popup on marker click
- Directions link (optional)

#### FR12.3: Privacy
- Customer precise location not exposed to unrelated users
- Only assigned collectors see exact pickup address
- Scrap centres see approximate area until request accepted

---

### FR13: Analytics and Reporting

#### FR13.1: Customer Analytics
- Total pickups requested
- Total transactions completed
- Total earnings from scrap
- Pickup history timeline

#### FR13.2: Scrap Centre Analytics
- Total pickups completed
- Total revenue from customer pickups
- Total revenue from marketplace sales
- Inventory value
- Top performing categories
- Collector performance metrics
- Monthly revenue trends

#### FR13.3: Recycling Company Analytics
- Total purchases
- Total spending
- Purchase history by category
- Supplier relationships

#### FR13.4: Platform Analytics (Admin)
- Total users by role
- Total businesses (verified, pending, rejected)
- Total transactions and volume
- Revenue by category
- Geographic distribution
- Growth metrics over time
- Active listings and bids
- Complaint resolution time

---

### FR14: Audit and Compliance

#### FR14.1: Audit Logging
- Record sensitive operations: User login, role changes, verification actions
- Record business operations: Transaction completion, inventory updates
- Record financial operations: Payment recording, order placement
- Log includes: User, action, timestamp, IP address, before/after values

#### FR14.2: Compliance Features
- E-waste and battery handling warnings
- Required authorization checks
- Document retention
- Data export capability (GDPR readiness)
- Account deletion workflow

---

## Non-Functional Requirements

### NFR1: Performance
- API response time < 500ms for 95th percentile
- Page load time < 3 seconds on 4G connection
- Support 1000 concurrent users
- Database query optimization with proper indexing

### NFR2: Security
- HTTPS only in production
- JWT token expiration and refresh
- Password hashing using Django's PBKDF2
- CORS properly configured
- File upload validation (type, size, content)
- SQL injection prevention through ORM
- XSS prevention through React's default escaping
- CSRF protection for state-changing operations
- Rate limiting on authentication endpoints
- Environment variables for all secrets
- No secrets in source code or frontend builds

### NFR3: Scalability
- Horizontal scaling capability
- Database connection pooling
- Static asset CDN delivery
- Background job processing with Celery (where needed)
- Caching strategy (Redis)

### NFR4: Reliability
- 99.5% uptime target
- Database backup daily
- Transaction atomicity for critical operations
- Graceful error handling
- Automatic retry for transient failures

### NFR5: Usability
- Responsive design (mobile, tablet, desktop)
- Intuitive navigation
- Consistent UI patterns
- Clear error messages
- Loading states for async operations
- Empty states with helpful guidance
- Form validation with inline feedback
- Accessibility: Semantic HTML, ARIA labels, keyboard navigation

### NFR6: Maintainability
- Clear code organization
- Consistent naming conventions
- Comprehensive documentation
- API versioning (/api/v1/)
- Database migrations tracked in version control
- Environment-specific configuration
- Logging for debugging

### NFR7: Compatibility
- Modern browsers: Chrome, Firefox, Safari, Edge (last 2 versions)
- Mobile browsers: iOS Safari, Chrome Android
- Progressive enhancement approach

---

## Technical Constraints

### TC1: Technology Stack (Mandatory)
- Frontend: React + TypeScript + Vite + Tailwind CSS
- Backend: Django + Django REST Framework + Python 3
- Database: PostgreSQL
- Authentication: JWT (SimpleJWT)
- Maps: Leaflet + OpenStreetMap
- No substitution with Node.js, Next.js, Firebase, Supabase, or other frameworks

### TC2: Deployment
- Frontend: Vercel (SPA deployment)
- Backend: Render or Railway (Python hosting)
- Database: Managed PostgreSQL
- Media Storage: Cloudinary or compatible service
- Independent deployability of frontend and backend

### TC3: Development
- Docker and Docker Compose for local development
- Git version control
- Environment-based configuration
- Clear separation of concerns

---

## Data Requirements

### DR1: Data Validation
- Server-side validation for all inputs
- Client-side validation for immediate feedback
- Decimal precision for monetary values
- Quantity and weight validation (non-negative, reasonable ranges)
- Date and time validation
- File type and size validation

### DR2: Data Integrity
- Foreign key constraints
- Unique constraints where appropriate
- Not null constraints for required fields
- Check constraints for status values
- Database-level defaults for timestamps

### DR3: Data Retention
- Transaction history: Indefinite
- Audit logs: Minimum 1 year
- User accounts: Until deletion requested
- Notifications: 90 days (configurable)
- Completed orders: Indefinite

---

## Integration Requirements

### IR1: Third-Party Services
- Cloudinary: Media upload and storage
- OpenStreetMap: Map tiles and geocoding
- Email service: User notifications (future)
- SMS service: OTP verification (future)
- Payment gateway: Razorpay (future)

### IR2: API Design
- RESTful conventions
- JSON request and response format
- Consistent error response structure
- API versioning in URL path
- OpenAPI/Swagger documentation via drf-spectacular
- Pagination for list endpoints
- Filtering and searching capabilities

---

## Testing Requirements

### TR1: Backend Testing
- Unit tests for models and business logic
- API endpoint tests
- Authentication and permission tests
- Transaction and concurrency tests
- Database constraint tests
- Minimum 70% code coverage target

### TR2: Frontend Testing
- Component rendering tests (optional)
- Form validation tests
- End-to-end workflow tests for critical paths

### TR3: Manual Testing Checklist
- User registration and login for all roles
- Business verification workflow
- Complete pickup workflow from request to completion
- Inventory management operations
- Direct purchase flow
- Bidding flow
- Role-based access restrictions
- Mobile responsiveness
- Cross-browser compatibility

---

## Deployment Requirements

### DEP1: Local Development
- Docker Compose configuration
- Development environment setup documentation
- Sample data seeding scripts
- .env.example files with all required variables

### DEP2: Production Deployment
- Vercel configuration for frontend SPA
- Backend deployment configuration (Gunicorn, environment variables)
- Database migration strategy
- Static file and media handling
- Health check endpoints
- Monitoring and logging setup

### DEP3: CI/CD (Optional)
- Automated testing on pull requests
- Automated deployment on merge to main
- Environment-specific deployments

---

## Documentation Requirements

### DOC1: Code Documentation
- Inline comments for complex logic
- Function and class docstrings
- API endpoint documentation via Swagger
- README files in each major directory

### DOC2: User Documentation
- Platform user guide
- Role-specific tutorials
- FAQ section
- Contact and support information

### DOC3: Technical Documentation
- Architecture overview
- Database schema with ER diagram
- API documentation
- Deployment guide
- Environment variable reference
- Development setup guide

---

## Success Criteria

The ScrapMitra platform is considered successfully implemented when:

1. All five user roles can register, authenticate, and access their respective dashboards
2. Admin can verify scrap centres and recycling companies
3. Customers can create pickup requests and view nearby verified centres
4. Scrap centres can accept requests and assign collectors
5. Collectors can submit weighment with photographic evidence
6. Customers can approve or reject final offers
7. Completed transactions update inventory automatically
8. Scrap centres can create direct sale and bidding listings
9. Recycling companies can purchase directly and place bids
10. Inventory reservations prevent overselling
11. All major workflows connected to real APIs (not mock data)
12. Database migrations run successfully
13. Backend tests pass with reasonable coverage
14. Frontend builds successfully for production
15. Docker Compose local setup works
16. Vercel deployment configuration complete
17. Backend deployment documentation complete
18. No hardcoded secrets or credentials
19. Security best practices implemented
20. Comprehensive documentation provided

---

## Out of Scope (Future Enhancements)

The following features are explicitly out of scope for the initial release but may be considered for future versions:

- Real-time chat between customers and collectors
- Mobile native apps (iOS, Android)
- Real-time notifications via WebSocket or push notifications
- Advanced analytics and AI-powered pricing suggestions
- Multi-language support
- Subscription plans for businesses
- Loyalty and referral programs
- Integration with logistics providers for order delivery
- Automated quality assessment from photographs
- Blockchain-based transaction verification
- Carbon credit calculation and tracking
- Government compliance reporting automation

---

## Glossary

- **Scrap**: Recyclable waste materials including metals, plastics, paper, and electronic waste
- **Pickup Request**: Customer's request for scrap collection from their location
- **Weighment**: Process of weighing collected scrap and determining actual quantities
- **Inventory Lot**: Batch of scrap material held by a scrap centre
- **Listing**: Marketplace offer created by scrap centre for selling inventory
- **Bid**: Offer placed by recycling company in a competitive auction
- **Verification**: Admin approval process for businesses to operate on platform
- **Transaction**: Completed financial exchange between parties
- **Order**: Purchase commitment from recycling company to scrap centre

---

**Document Version:** 1.0  
**Last Updated:** 2025  
**Status:** Approved for Implementation
