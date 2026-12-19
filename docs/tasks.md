# ScrapMitra - Implementation Tasks

## Overview

This document breaks down the ScrapMitra platform development into manageable, sequential tasks organized by implementation phases. Each task includes acceptance criteria and dependencies.

---

## PHASE 1: PROJECT FOUNDATION & SETUP

### Task 1.1: Project Structure Setup
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** None

**Sub-tasks:**
- [ ] Create root project directory structure
- [ ] Initialize Git repository
- [ ] Create `.gitignore` for Python and Node
- [ ] Create `docs/` directory with spec files
- [ ] Create `frontend/` directory
- [ ] Create `backend/` directory
- [ ] Create root `README.md` with project overview
- [ ] Create `docker-compose.yml` placeholder

**Acceptance Criteria:**
- Clean directory structure exists
- Git initialized with proper `.gitignore`
- Documentation directory contains specs

---

### Task 1.2: Frontend Initial Setup
**Priority:** Critical  
**Estimated Time:** 1 hour  
**Dependencies:** Task 1.1

**Sub-tasks:**
- [ ] Initialize Vite + React + TypeScript project
- [ ] Install core dependencies:
  - react-router-dom
  - axios
  - @tanstack/react-query
  - react-hook-form
  - zod, @hookform/resolvers
  - tailwindcss, autoprefixer, postcss
  - framer-motion
  - lucide-react
  - recharts
  - leaflet, react-leaflet, @types/leaflet
- [ ] Configure Tailwind CSS
- [ ] Configure TypeScript (`tsconfig.json`)
- [ ] Create `src/` directory structure
- [ ] Create placeholder `App.tsx` and `main.tsx`
- [ ] Create `.env.example` with `VITE_API_BASE_URL`
- [ ] Verify dev server runs: `npm run dev`

**Acceptance Criteria:**
- `npm install` completes without errors
- `npm run dev` starts development server
- Browser shows React welcome screen
- Tailwind CSS configured and working

---

### Task 1.3: Backend Initial Setup
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** Task 1.1

**Sub-tasks:**
- [ ] Create Python virtual environment
- [ ] Create `requirements.txt` with dependencies:
  - Django
  - djangorestframework
  - djangorestframework-simplejwt
  - django-cors-headers
  - django-filter
  - drf-spectacular
  - psycopg2-binary
  - Pillow
  - python-decouple
  - gunicorn
- [ ] Initialize Django project: `django-admin startproject config .`
- [ ] Configure settings structure (base, development, production)
- [ ] Create Django apps: accounts, businesses, pickups, inventory, marketplace, payments, notifications, reviews, complaints, analytics
- [ ] Create `.env.example` with required variables
- [ ] Configure `INSTALLED_APPS`
- [ ] Configure `REST_FRAMEWORK` settings
- [ ] Configure `SIMPLE_JWT` settings
- [ ] Configure CORS
- [ ] Verify Django runs: `python manage.py runserver`

**Acceptance Criteria:**
- Virtual environment created
- All dependencies install successfully
- Django server runs without errors
- Apps registered in `INSTALLED_APPS`
- Settings properly organized

---

### Task 1.4: Database Setup (PostgreSQL)
**Priority:** Critical  
**Estimated Time:** 1 hour  
**Dependencies:** Task 1.3

**Sub-tasks:**
- [ ] Create PostgreSQL database locally
- [ ] Configure `DATABASE` settings in Django
- [ ] Test database connection
- [ ] Run initial migration: `python manage.py migrate`
- [ ] Create superuser for testing

**Acceptance Criteria:**
- PostgreSQL database created
- Django successfully connects to database
- Initial migrations applied
- Superuser created

---

### Task 1.5: Docker Configuration
**Priority:** High  
**Estimated Time:** 2 hours  
**Dependencies:** Tasks 1.2, 1.3, 1.4

**Sub-tasks:**
- [ ] Create `frontend/Dockerfile`
- [ ] Create `backend/Dockerfile`
- [ ] Create `docker-compose.yml` with:
  - Frontend service
  - Backend service
  - PostgreSQL service
  - Redis service (optional)
- [ ] Create `docker-compose.dev.yml` for development overrides
- [ ] Test Docker Compose build and run
- [ ] Document Docker setup in README

**Acceptance Criteria:**
- `docker-compose up` builds and runs all services
- Frontend accessible at http://localhost:5173
- Backend accessible at http://localhost:8000
- Database persists data between restarts

---

## PHASE 2: AUTHENTICATION & USER MANAGEMENT

### Task 2.1: User Model & Database Schema
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Task 1.4

**Sub-tasks:**
- [ ] Extend Django User model in `accounts/models.py`
- [ ] Add fields: phone, role (choices), is_verified, profile_photo
- [ ] Create Address model
- [ ] Create migration files
- [ ] Run migrations
- [ ] Test models in Django shell

**Acceptance Criteria:**
- User model extends AbstractUser
- Role field with CUSTOMER, SCRAP_CENTRE, COLLECTOR, RECYCLING_COMPANY, ADMIN
- Address model with foreign key to User
- Migrations applied successfully
- Models can be created and queried

---

### Task 2.2: Authentication API Endpoints
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Task 2.1

**Sub-tasks:**
- [ ] Create User serializers (read, write, detail)
- [ ] Create registration view and endpoint
- [ ] Create login view (JWT tokens)
- [ ] Create token refresh endpoint
- [ ] Create "get current user" endpoint
- [ ] Create update profile endpoint
- [ ] Create change password endpoint
- [ ] Add URL routes in `accounts/urls.py`
- [ ] Include in main `config/urls.py`
- [ ] Test all endpoints with Postman/Thunder Client

**Acceptance Criteria:**
- POST /api/v1/auth/register/ creates user and returns JWT
- POST /api/v1/auth/login/ authenticates and returns JWT
- POST /api/v1/auth/refresh/ refreshes access token
- GET /api/v1/auth/me/ returns authenticated user data
- PUT /api/v1/auth/me/ updates user profile
- POST /api/v1/auth/change-password/ changes password
- All endpoints validated and working

---

### Task 2.3: Frontend Authentication Service
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 1.2, 2.2

**Sub-tasks:**
- [ ] Create `services/api.ts` with Axios instance
- [ ] Configure Axios interceptors for JWT
- [ ] Create `services/authService.ts` with API calls
- [ ] Create `types/user.ts` with TypeScript types
- [ ] Create `schemas/authSchemas.ts` with Zod validation
- [ ] Test API calls from browser console

**Acceptance Criteria:**
- Axios instance configured with base URL
- Interceptor adds Authorization header
- Interceptor handles 401 and refreshes token
- authService functions call backend APIs
- TypeScript types match backend models

---

### Task 2.4: Authentication Context & Hook
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** Task 2.3

**Sub-tasks:**
- [ ] Create `contexts/AuthContext.tsx`
- [ ] Implement AuthProvider with state: user, tokens, isAuthenticated
- [ ] Implement login, register, logout functions
- [ ] Store tokens in localStorage (or secure storage)
- [ ] Create `hooks/useAuth.ts` hook
- [ ] Wrap `App.tsx` with AuthProvider
- [ ] Test context state in dev tools

**Acceptance Criteria:**
- AuthContext provides user and authentication status
- Login stores token and updates context
- Logout clears token and resets context
- useAuth hook accessible from components
- Token persists across page refreshes

---

### Task 2.5: Login & Registration Pages
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Tasks 2.3, 2.4

**Sub-tasks:**
- [ ] Create `pages/auth/LoginPage.tsx`
- [ ] Create `pages/auth/RegisterPage.tsx`
- [ ] Implement login form with React Hook Form + Zod
- [ ] Implement registration form with role selection
- [ ] Add form validation and error display
- [ ] Add loading states
- [ ] Add success/error notifications
- [ ] Style with Tailwind CSS
- [ ] Add routes in `routes/AppRoutes.tsx`
- [ ] Test full registration and login flow

**Acceptance Criteria:**
- Login form validates email and password
- Registration form validates all fields
- Role selection dropdown works
- Forms show inline validation errors
- Successful login redirects to dashboard
- Successful registration creates account and logs in
- Error messages display for invalid credentials

---

### Task 2.6: Protected Routes
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** Tasks 2.4, 2.5

**Sub-tasks:**
- [ ] Create `routes/ProtectedRoute.tsx` component
- [ ] Check authentication status
- [ ] Redirect to login if not authenticated
- [ ] Create `routes/RoleRoute.tsx` for role-based routing
- [ ] Check user role against allowed roles
- [ ] Show 403 Forbidden if role mismatch
- [ ] Wrap dashboard routes with ProtectedRoute
- [ ] Test access control

**Acceptance Criteria:**
- Unauthenticated users redirected to login
- Authenticated users can access protected routes
- Users cannot access routes for other roles
- Proper error pages shown for forbidden access

---

### Task 2.7: Address Management
**Priority:** High  
**Estimated Time:** 3 hours  
**Dependencies:** Task 2.2

**Sub-tasks:**
- [ ] Create Address serializers
- [ ] Create Address viewset (list, create, update, delete, set_default)
- [ ] Add URL routes
- [ ] Create `services/addressService.ts`
- [ ] Create `pages/customer/AddressesPage.tsx`
- [ ] Create AddressForm component
- [ ] Test CRUD operations

**Acceptance Criteria:**
- API endpoints for address CRUD working
- Frontend can list, add, edit, delete addresses
- User can set default address
- Addresses properly linked to authenticated user

---

## PHASE 3: BUSINESS REGISTRATION & VERIFICATION

### Task 3.1: Business Models
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** Task 2.1

**Sub-tasks:**
- [ ] Create Business model in `businesses/models.py`
- [ ] Create BusinessDocument model
- [ ] Create Employee model
- [ ] Add relationships: Business OneToOne with User
- [ ] Add verification_status field with choices
- [ ] Create and run migrations
- [ ] Test models in Django shell

**Acceptance Criteria:**
- Business model with all required fields
- BusinessDocument model for file uploads
- Employee model linking collectors to business
- Migrations applied successfully

---

### Task 3.2: Business Registration API
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Task 3.1

**Sub-tasks:**
- [ ] Create Business serializers
- [ ] Create BusinessDocument serializers
- [ ] Create business registration endpoint
- [ ] Create document upload endpoint
- [ ] Create "get my business" endpoint
- [ ] Create update business endpoint
- [ ] Add permissions: IsBusinessOwner
- [ ] Add URL routes
- [ ] Configure Cloudinary for file uploads
- [ ] Test file upload

**Acceptance Criteria:**
- POST /api/v1/businesses/register/ creates business
- Business owner can upload documents
- Documents stored in Cloudinary
- Only business owner can access their business data

---

### Task 3.3: Business Verification (Admin)
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Task 3.2

**Sub-tasks:**
- [ ] Create admin business verification views
- [ ] Create endpoints:
  - GET /api/v1/admin/businesses/pending/
  - POST /api/v1/admin/businesses/{id}/approve/
  - POST /api/v1/admin/businesses/{id}/reject/
- [ ] Add IsAdmin permission
- [ ] Send notification on verification status change
- [ ] Test approval and rejection flows

**Acceptance Criteria:**
- Admin can list pending businesses
- Admin can approve business (status changes to APPROVED)
- Admin can reject with reason
- Business owner receives notification

---

### Task 3.4: Business Registration Frontend
**Priority:** Critical  
**Estimated Time:** 5 hours  
**Dependencies:** Tasks 2.5, 3.2

**Sub-tasks:**
- [ ] Create `pages/business/RegisterBusinessPage.tsx`
- [ ] Create BusinessRegistrationForm component
- [ ] Add business type selection (Scrap Centre / Recycling Company)
- [ ] Add document upload component
- [ ] Add map component for location selection
- [ ] Integrate with Leaflet/OpenStreetMap
- [ ] Handle geolocation API
- [ ] Add form validation
- [ ] Test full registration flow

**Acceptance Criteria:**
- Business registration form validates all fields
- User can select location on map or enter manually
- User can upload multiple documents
- Successful registration shows pending verification message
- Documents uploaded to Cloudinary

---

### Task 3.5: Admin Business Verification UI
**Priority:** High  
**Estimated Time:** 4 hours  
**Dependencies:** Tasks 2.6, 3.3

**Sub-tasks:**
- [ ] Create `pages/admin/BusinessVerificationPage.tsx`
- [ ] List pending businesses
- [ ] Create BusinessVerificationDetail component
- [ ] Display uploaded documents
- [ ] Add approve/reject buttons
- [ ] Show rejection reason modal
- [ ] Test approval and rejection

**Acceptance Criteria:**
- Admin can see list of pending businesses
- Admin can view business details and documents
- Admin can approve or reject with reason
- Status updates immediately reflected

---

## PHASE 4: SCRAP CATEGORIES & PRICING

### Task 4.1: Scrap Category Models
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** Task 1.4

**Sub-tasks:**
- [ ] Create ScrapCategory model
- [ ] Create PriceRate model
- [ ] Add fields: category_type, unit, is_active, requires_special_handling
- [ ] Create and run migrations
- [ ] Seed initial categories via management command
- [ ] Test models

**Acceptance Criteria:**
- ScrapCategory model with category types
- PriceRate model with effective date ranges
- Migrations applied
- Initial categories seeded

---

### Task 4.2: Category & Price Rate APIs
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Task 4.1

**Sub-tasks:**
- [ ] Create ScrapCategory serializers and viewset
- [ ] Create PriceRate serializers and viewset
- [ ] Public endpoints for listing categories and rates
- [ ] Admin-only endpoints for create/update/delete
- [ ] Add permissions
- [ ] Add URL routes
- [ ] Test CRUD operations

**Acceptance Criteria:**
- GET /api/v1/categories/ returns active categories (public)
- GET /api/v1/price-rates/ returns current rates (public)
- Admin can create, update categories and rates
- Non-admin users cannot modify

---

### Task 4.3: Admin Category Management UI
**Priority:** High  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 2.6, 4.2

**Sub-tasks:**
- [ ] Create `pages/admin/CategoriesPage.tsx`
- [ ] List all categories
- [ ] Create CategoryForm component
- [ ] Add/Edit/Deactivate categories
- [ ] Create PriceRatesPage
- [ ] Add/Edit price rates
- [ ] Test full flow

**Acceptance Criteria:**
- Admin can view all categories
- Admin can add new categories
- Admin can edit existing categories
- Admin can set price rates with effective dates

---

## PHASE 5: CUSTOMER PICKUP WORKFLOW

### Task 5.1: Pickup Request Models
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 2.1, 3.1, 4.1

**Sub-tasks:**
- [ ] Create PickupRequest model
- [ ] Create PickupItem model
- [ ] Create PickupAssignment model
- [ ] Create WeighmentRecord model
- [ ] Create CustomerTransaction model
- [ ] Add status choices and transitions
- [ ] Create and run migrations
- [ ] Test models

**Acceptance Criteria:**
- All pickup-related models created
- Status field with proper choices
- Relationships properly defined
- Migrations applied

---

### Task 5.2: Pickup Request APIs (Customer)
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Task 5.1

**Sub-tasks:**
- [ ] Create PickupRequest serializers
- [ ] Create PickupItem serializers
- [ ] Create viewset for pickup requests
- [ ] Endpoint: POST /api/v1/pickups/ (create request)
- [ ] Endpoint: GET /api/v1/pickups/ (list user's requests)
- [ ] Endpoint: GET /api/v1/pickups/{id}/ (get details)
- [ ] Endpoint: DELETE /api/v1/pickups/{id}/ (cancel request)
- [ ] Add IsCustomer permission
- [ ] Test endpoints

**Acceptance Criteria:**
- Customer can create pickup request with items
- Customer can upload photos for items
- Customer can view their pickup requests
- Customer can cancel pending requests

---

### Task 5.3: Nearby Scrap Centres API
**Priority:** High  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 3.1, 5.1

**Sub-tasks:**
- [ ] Create endpoint: GET /api/v1/businesses/nearby/
- [ ] Accept lat, lng, radius query params
- [ ] Calculate distance using PostGIS or Haversine formula
- [ ] Return only verified scrap centres
- [ ] Sort by distance
- [ ] Test with different locations

**Acceptance Criteria:**
- API returns nearby scrap centres
- Distances calculated correctly
- Only verified businesses shown
- Results sorted by distance

---

### Task 5.4: Customer Pickup Creation UI
**Priority:** Critical  
**Estimated Time:** 6 hours  
**Dependencies:** Tasks 2.5, 4.2, 5.2, 5.3

**Sub-tasks:**
- [ ] Create `pages/customer/CreatePickupPage.tsx`
- [ ] Multi-step form wizard:
  - Step 1: Select scrap categories and quantities
  - Step 2: Upload photos
  - Step 3: Select pickup address
  - Step 4: View nearby scrap centres on map
  - Step 5: Select scrap centre and confirm
- [ ] Integrate Leaflet map
- [ ] Show distance and ratings
- [ ] Handle form submission
- [ ] Test full flow

**Acceptance Criteria:**
- Customer can select multiple scrap categories
- Customer can upload multiple photos
- Customer can select address or add new
- Map shows nearby verified scrap centres with markers
- Customer can select scrap centre and submit request
- Success message shown after submission

---

### Task 5.5: Scrap Centre Pickup Management API
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Task 5.2

**Sub-tasks:**
- [ ] Endpoint: GET /api/v1/pickups/ (scrap centre view)
- [ ] Filter by status and scrap centre
- [ ] Endpoint: POST /api/v1/pickups/{id}/accept/
- [ ] Endpoint: POST /api/v1/pickups/{id}/reject/
- [ ] Endpoint: POST /api/v1/pickups/{id}/assign-collector/
- [ ] Update status appropriately
- [ ] Create notifications
- [ ] Add IsScrapCentre permission
- [ ] Test all endpoints

**Acceptance Criteria:**
- Scrap centre sees only requests for their business
- Scrap centre can accept requests
- Scrap centre can reject with reason
- Scrap centre can assign collector from their employees
- Status transitions correctly

---

### Task 5.6: Scrap Centre Pickup Management UI
**Priority:** Critical  
**Estimated Time:** 5 hours  
**Dependencies:** Tasks 2.6, 5.5

**Sub-tasks:**
- [ ] Create `pages/scrap-centre/PickupsPage.tsx`
- [ ] List incoming pickup requests
- [ ] Filter by status
- [ ] Create PickupDetailPage
- [ ] Show customer details, items, photos
- [ ] Add accept/reject buttons
- [ ] Add assign collector dropdown
- [ ] Test full flow

**Acceptance Criteria:**
- Scrap centre sees list of pickup requests
- Can view full details including photos
- Can accept or reject request
- Can assign available collector
- Status updates reflected immediately

---

### Task 5.7: Collector Assignment & Status Update API
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Task 5.5

**Sub-tasks:**
- [ ] Endpoint: POST /api/v1/pickups/{id}/update-status/
- [ ] Allow collector to update status: ON_THE_WAY, ARRIVED
- [ ] Add IsCollector permission
- [ ] Validate collector is assigned to request
- [ ] Create notifications for customer
- [ ] Test status updates

**Acceptance Criteria:**
- Collector can update pickup status
- Only assigned collector can update
- Customer receives notifications on status changes
- Invalid status transitions rejected

---

### Task 5.8: Weighment Submission API
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Task 5.7

**Sub-tasks:**
- [ ] Endpoint: POST /api/v1/pickups/{id}/submit-weighment/
- [ ] Accept weighment data: category, actual_quantity, quality_grade, photo
- [ ] Create WeighmentRecord entries
- [ ] Fetch current price rates
- [ ] Calculate total price
- [ ] Update pickup status to AWAITING_CUSTOMER_APPROVAL
- [ ] Create notification for customer
- [ ] Test calculation logic

**Acceptance Criteria:**
- Collector can submit actual weights per category
- Collector can upload weighment photos
- Prices calculated using current rates
- Customer notified with final offer
- Status updated correctly

---

### Task 5.9: Collector Weighment UI
**Priority:** Critical  
**Estimated Time:** 5 hours  
**Dependencies:** Tasks 2.6, 5.8

**Sub-tasks:**
- [ ] Create `pages/collector/WeighmentPage.tsx`
- [ ] List assigned pickups
- [ ] Create WeighmentForm component
- [ ] For each category: actual weight input, quality grade, photo upload
- [ ] Show calculated price preview
- [ ] Submit weighment button
- [ ] Test full weighment process

**Acceptance Criteria:**
- Collector sees assigned pickups
- Collector can enter actual weights
- Collector can select quality grade
- Collector can upload weighment photos
- Price calculated and shown before submission
- Submission creates weighment records

---

### Task 5.10: Customer Approval/Rejection API
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Task 5.8

**Sub-tasks:**
- [ ] Endpoint: POST /api/v1/pickups/{id}/approve/
- [ ] Create CustomerTransaction
- [ ] Update pickup status to COMPLETED
- [ ] Create/update InventoryLot for scrap centre
- [ ] Create notifications
- [ ] Endpoint: POST /api/v1/pickups/{id}/reject-offer/
- [ ] Update pickup status (allow renegotiation or cancel)
- [ ] Test both flows

**Acceptance Criteria:**
- Customer can approve final offer
- Approval creates transaction and updates inventory
- Customer can reject offer
- Both actions update status and create notifications
- Inventory correctly updated with collected scrap

---

### Task 5.11: Customer Approval UI
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Tasks 2.6, 5.10

**Sub-tasks:**
- [ ] Create PickupApprovalPage for customer
- [ ] Show weighment details with photos
- [ ] Show estimated vs actual quantities
- [ ] Show price breakdown by category
- [ ] Show total amount
- [ ] Add approve/reject buttons
- [ ] Show rejection reason modal
- [ ] Test approval flow

**Acceptance Criteria:**
- Customer sees final weighment details
- Customer sees price breakdown
- Customer can approve offer
- Customer can reject with reason
- Appropriate confirmation messages shown

---

### Task 5.12: Transaction History
**Priority:** High  
**Estimated Time:** 3 hours  
**Dependencies:** Task 5.10

**Sub-tasks:**
- [ ] Endpoint: GET /api/v1/transactions/customer/
- [ ] Endpoint: GET /api/v1/transactions/business/
- [ ] Create Transaction serializers
- [ ] Create TransactionHistoryPage for customer
- [ ] Create TransactionHistoryPage for scrap centre
- [ ] Show list with filters (date range, status)
- [ ] Show transaction details modal
- [ ] Test both views

**Acceptance Criteria:**
- Customer can view completed transactions
- Scrap centre can view all transactions
- Transactions sortable and filterable
- Details include all relevant information

---

## PHASE 6: INVENTORY MANAGEMENT

### Task 6.1: Inventory Lot Model
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** Tasks 3.1, 4.1

**Sub-tasks:**
- [ ] Create InventoryLot model (if not done in 5.1)
- [ ] Add fields: quantity, purchase_cost, selling_price_per_unit, status
- [ ] Add source_type and source_reference
- [ ] Create and run migrations
- [ ] Test model

**Acceptance Criteria:**
- InventoryLot model with all fields
- Status choices defined
- Migrations applied

---

### Task 6.2: Inventory Management API
**Priority:** High  
**Estimated Time:** 4 hours  
**Dependencies:** Task 6.1

**Sub-tasks:**
- [ ] Create InventoryLot serializers
- [ ] Create viewset for inventory
- [ ] Endpoint: GET /api/v1/inventory/ (list scrap centre's inventory)
- [ ] Endpoint: POST /api/v1/inventory/ (create manual entry)
- [ ] Endpoint: PUT /api/v1/inventory/{id}/ (update)
- [ ] Endpoint: GET /api/v1/inventory/stats/ (inventory statistics)
- [ ] Add IsScrapCentre permission
- [ ] Test CRUD operations

**Acceptance Criteria:**
- Scrap centre can view their inventory
- Scrap centre can manually add inventory
- Scrap centre can update selling prices
- Inventory automatically created from completed pickups
- Statistics endpoint returns totals by category

---

### Task 6.3: Inventory Management UI
**Priority:** High  
**Estimated Time:** 5 hours  
**Dependencies:** Tasks 2.6, 6.2

**Sub-tasks:**
- [ ] Create `pages/scrap-centre/InventoryPage.tsx`
- [ ] List inventory lots with filters
- [ ] Show quantity, category, cost, selling price, status
- [ ] Create InventoryForm for manual entry
- [ ] Create UpdatePriceModal
- [ ] Show inventory statistics dashboard
- [ ] Test full inventory management

**Acceptance Criteria:**
- Scrap centre sees all inventory lots
- Can filter by category and status
- Can add manual inventory entry
- Can update selling prices
- Statistics show totals and values

---

## PHASE 7: RECYCLING MARKETPLACE

### Task 7.1: Marketplace Listing Models
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Task 6.1

**Sub-tasks:**
- [ ] Create MarketplaceListing model
- [ ] Create Bid model
- [ ] Create RecyclingOrder model
- [ ] Create InventoryReservation model
- [ ] Add listing_type: DIRECT_SALE, BIDDING
- [ ] Create and run migrations
- [ ] Test models

**Acceptance Criteria:**
- All marketplace models created
- Relationships properly defined
- Migrations applied

---

### Task 7.2: Direct Purchase API
**Priority:** Critical  
**Estimated Time:** 5 hours  
**Dependencies:** Task 7.1

**Sub-tasks:**
- [ ] Create MarketplaceListing serializers
- [ ] Endpoint: POST /api/v1/marketplace/listings/ (create listing)
- [ ] Endpoint: GET /api/v1/marketplace/listings/ (browse listings)
- [ ] Add filters: category, location, price range, quantity
- [ ] Endpoint: GET /api/v1/marketplace/listings/{id}/ (details)
- [ ] Endpoint: POST /api/v1/orders/ (place direct order)
- [ ] Implement inventory reservation logic with transactions.atomic
- [ ] Add permissions
- [ ] Test order placement and inventory reservation

**Acceptance Criteria:**
- Scrap centre can create direct sale listing
- Recycling companies can browse listings
- Listings filterable and searchable
- Order placement reserves inventory
- Concurrent orders handled correctly (no overselling)

---

### Task 7.3: Bidding API
**Priority:** Critical  
**Estimated Time:** 5 hours  
**Dependencies:** Task 7.2

**Sub-tasks:**
- [ ] Endpoint: POST /api/v1/marketplace/bids/ (place bid)
- [ ] Validate bid against listing rules
- [ ] Check bidding window (start/end time)
- [ ] Endpoint: GET /api/v1/marketplace/bids/ (user's bids)
- [ ] Endpoint: GET /api/v1/marketplace/bids/listing/{id}/ (bids for listing, scrap centre only)
- [ ] Endpoint: POST /api/v1/marketplace/bids/{id}/accept/ (accept bid)
- [ ] Create RecyclingOrder from accepted bid
- [ ] Reserve inventory
- [ ] Update bid status
- [ ] Test full bidding flow

**Acceptance Criteria:**
- Recycling companies can place bids on bidding listings
- Bids validated (amount, quantity, timing)
- Scrap centre can view all bids
- Scrap centre can accept multiple non-conflicting bids
- Accepted bid creates order and reserves inventory

---

### Task 7.4: Marketplace Browsing UI
**Priority:** Critical  
**Estimated Time:** 6 hours  
**Dependencies:** Tasks 2.6, 7.2

**Sub-tasks:**
- [ ] Create `pages/recycling-company/MarketplacePage.tsx`
- [ ] Grid/list view of listings
- [ ] Filter sidebar: category, location, price, quantity
- [ ] Search bar
- [ ] Create ListingCard component
- [ ] Show distance, price, quantity, photos
- [ ] Create ListingDetailPage
- [ ] Show full listing details
- [ ] Add "Purchase" button for direct sale
- [ ] Add "Place Bid" button for bidding
- [ ] Test browsing and filtering

**Acceptance Criteria:**
- Recycling companies see all active listings
- Filters work correctly
- Listing cards show essential information
- Detail page shows complete listing info

---

### Task 7.5: Direct Purchase UI
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Task 7.4

**Sub-tasks:**
- [ ] Create PurchaseModal component
- [ ] Quantity input with validation
- [ ] Show total price calculation
- [ ] Handle order placement
- [ ] Show success/error messages
- [ ] Redirect to order details
- [ ] Test purchase flow

**Acceptance Criteria:**
- Recycling company can enter purchase quantity
- Total calculated and shown
- Order placed successfully
- Inventory reserved
- Confirmation shown

---

### Task 7.6: Bidding UI
**Priority:** Critical  
**Estimated Time:** 5 hours  
**Dependencies:** Task 7.5

**Sub-tasks:**
- [ ] Create PlaceBidModal component
- [ ] Bid amount and quantity inputs
- [ ] Show bidding rules and time remaining
- [ ] Handle bid submission
- [ ] Create MyBidsPage
- [ ] Show bid status
- [ ] Test bidding flow

**Acceptance Criteria:**
- Recycling company can place bid with amount and quantity
- Bid validated before submission
- User can view their bids and statuses
- Bid status updates when scrap centre responds

---

### Task 7.7: Scrap Centre Listing Management UI
**Priority:** Critical  
**Estimated Time:** 5 hours  
**Dependencies:** Tasks 2.6, 7.2, 7.3

**Sub-tasks:**
- [ ] Create `pages/scrap-centre/CreateListingPage.tsx`
- [ ] Listing form: select inventory lot, type (direct/bidding)
- [ ] For bidding: set start/end time, starting price
- [ ] Photo upload
- [ ] Create MyListingsPage
- [ ] Show active/closed listings
- [ ] Create BidManagementPage
- [ ] List bids for each listing
- [ ] Accept/reject bid buttons
- [ ] Test full listing and bid management

**Acceptance Criteria:**
- Scrap centre can create listing from inventory
- Can choose direct sale or bidding
- Can view their own listings
- Can view bids received
- Can accept or reject bids
- Accepted bids create orders

---

### Task 7.8: Order Management API
**Priority:** High  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 7.2, 7.3

**Sub-tasks:**
- [ ] Endpoint: GET /api/v1/orders/ (list user's orders)
- [ ] Endpoint: GET /api/v1/orders/{id}/ (order details)
- [ ] Endpoint: PUT /api/v1/orders/{id}/status/ (update status)
- [ ] Endpoint: POST /api/v1/orders/{id}/confirm-payment/
- [ ] Endpoint: POST /api/v1/orders/{id}/cancel/
- [ ] Add permissions for buyer and seller
- [ ] Test status updates

**Acceptance Criteria:**
- Both buyer and seller can view order details
- Seller can update order status (preparing, ready, in transit, delivered)
- Payment status trackable
- Orders cancellable before fulfilment

---

### Task 7.9: Order Management UI
**Priority:** High  
**Estimated Time:** 4 hours  
**Dependencies:** Tasks 2.6, 7.8

**Sub-tasks:**
- [ ] Create OrdersPage for recycling company
- [ ] Create OrdersPage for scrap centre
- [ ] Show order list with status
- [ ] Create OrderDetailPage
- [ ] Show order timeline
- [ ] Add status update actions (for seller)
- [ ] Test order tracking

**Acceptance Criteria:**
- Recycling company sees their purchase orders
- Scrap centre sees their sale orders
- Order details show all relevant information
- Status can be updated by seller
- Both parties see status changes

---

## PHASE 8: NOTIFICATIONS & REVIEWS

### Task 8.1: Notification Model & API
**Priority:** High  
**Estimated Time:** 3 hours  
**Dependencies:** Task 2.1

**Sub-tasks:**
- [ ] Create Notification model
- [ ] Add fields: user, type, title, message, related_object, is_read
- [ ] Create notification creation helper function
- [ ] Endpoint: GET /api/v1/notifications/
- [ ] Endpoint: GET /api/v1/notifications/unread-count/
- [ ] Endpoint: POST /api/v1/notifications/{id}/mark-read/
- [ ] Endpoint: POST /api/v1/notifications/mark-all-read/
- [ ] Integrate notification creation in all relevant workflows
- [ ] Test notifications

**Acceptance Criteria:**
- Notification model created
- Notifications created for key events:
  - Pickup accepted/rejected
  - Collector assigned
  - Weighment submitted
  - Transaction completed
  - Bid accepted/rejected
  - Order status changed
  - Business verified
- API endpoints working
- Unread count accurate

---

### Task 8.2: Notification UI
**Priority:** High  
**Estimated Time:** 4 hours  
**Dependencies:** Tasks 2.6, 8.1

**Sub-tasks:**
- [ ] Create NotificationDropdown component
- [ ] Show unread count badge
- [ ] List recent notifications
- [ ] Mark as read on click
- [ ] Link to relevant pages
- [ ] Create NotificationsPage for all notifications
- [ ] Test notification flow

**Acceptance Criteria:**
- Notification icon in header with unread badge
- Dropdown shows recent notifications
- Clicking notification marks as read and navigates
- Full notifications page shows all with filters

---

### Task 8.3: Review Model & API
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** Task 5.10

**Sub-tasks:**
- [ ] Create Review model
- [ ] Link to CustomerTransaction
- [ ] Endpoint: POST /api/v1/reviews/ (create review)
- [ ] Endpoint: GET /api/v1/reviews/business/{id}/ (get reviews for business)
- [ ] Validate: one review per transaction
- [ ] Calculate average rating for business
- [ ] Test review creation

**Acceptance Criteria:**
- Customer can submit review after completed transaction
- Rating (1-5 stars) for scrap centre and collector
- Optional review text
- Average rating calculated and shown on business profile

---

### Task 8.4: Review UI
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 2.6, 8.3

**Sub-tasks:**
- [ ] Create ReviewForm component
- [ ] Show after transaction completion
- [ ] Star rating input
- [ ] Text area for review
- [ ] Create ReviewsList component
- [ ] Show reviews on business profile page
- [ ] Test review submission

**Acceptance Criteria:**
- Customer can submit review after pickup completion
- Star rating and text review
- Reviews displayed on scrap centre profile
- Average rating shown

---

## PHASE 9: COMPLAINTS & ADMIN FEATURES

### Task 9.1: Complaint Model & API
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** Task 2.1

**Sub-tasks:**
- [ ] Create Complaint model
- [ ] Add fields: complainant, category, subject, description, status, priority
- [ ] Endpoint: POST /api/v1/complaints/ (submit complaint)
- [ ] Endpoint: GET /api/v1/complaints/ (user's complaints)
- [ ] Endpoint: GET /api/v1/admin/complaints/ (all complaints, admin only)
- [ ] Endpoint: PUT /api/v1/admin/complaints/{id}/ (update status)
- [ ] Test complaint submission

**Acceptance Criteria:**
- Users can submit complaints
- Complaints linked to transactions or orders
- Admin can view all complaints
- Admin can update status and add notes

---

### Task 9.2: Complaint UI
**Priority:** Medium  
**Estimated Time:** 4 hours  
**Dependencies:** Tasks 2.6, 9.1

**Sub-tasks:**
- [ ] Create ComplaintForm component
- [ ] Add "Report Issue" buttons on transaction/order pages
- [ ] Create MyComplaintsPage
- [ ] Create AdminComplaintsPage
- [ ] Admin can update status and add notes
- [ ] Test complaint flow

**Acceptance Criteria:**
- Users can submit complaints from relevant pages
- Users can view their complaints and status
- Admin sees all complaints with filters
- Admin can resolve complaints

---

### Task 9.3: Audit Log Model & Implementation
**Priority:** Low  
**Estimated Time:** 3 hours  
**Dependencies:** Task 2.1

**Sub-tasks:**
- [ ] Create AuditLog model
- [ ] Create audit logging helper function
- [ ] Integrate in key operations:
  - User login
  - Business verification
  - Transaction completion
  - Order placement
  - Admin actions
- [ ] Endpoint: GET /api/v1/admin/audit-logs/
- [ ] Test logging

**Acceptance Criteria:**
- Audit logs created for sensitive operations
- Logs include user, action, timestamp, changes
- Admin can view audit logs

---

### Task 9.4: Admin Dashboard & Analytics
**Priority:** High  
**Estimated Time:** 6 hours  
**Dependencies:** Tasks 2.6, 3.3, 4.2, 9.1

**Sub-tasks:**
- [ ] Create analytics endpoints:
  - Platform statistics
  - User statistics by role
  - Transaction volume and revenue
  - Pickup statistics
  - Order statistics
- [ ] Create `pages/admin/DashboardPage.tsx`
- [ ] Show key metrics with charts (Recharts)
- [ ] Total users, businesses, transactions, revenue
- [ ] Charts: transactions over time, revenue by category
- [ ] Recent activities
- [ ] Test dashboard

**Acceptance Criteria:**
- Admin dashboard shows platform statistics
- Charts visualize key metrics
- Data accurate and updates in real-time

---

### Task 9.5: User Management (Admin)
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 2.6, 2.2

**Sub-tasks:**
- [ ] Endpoint: GET /api/v1/admin/users/ (list all users)
- [ ] Endpoint: PUT /api/v1/admin/users/{id}/suspend/
- [ ] Endpoint: PUT /api/v1/admin/users/{id}/reactivate/
- [ ] Create UsersManagementPage
- [ ] List users with filters by role
- [ ] Suspend/reactivate users
- [ ] Test user management

**Acceptance Criteria:**
- Admin can view all users
- Admin can filter by role and status
- Admin can suspend or reactivate accounts
- Actions logged in audit log

---

## PHASE 10: DASHBOARDS & UI POLISH

### Task 10.1: Customer Dashboard
**Priority:** High  
**Estimated Time:** 5 hours  
**Dependencies:** Tasks 5.4, 5.11, 5.12

**Sub-tasks:**
- [ ] Create `pages/customer/DashboardPage.tsx`
- [ ] Show overview: total pickups, total earnings
- [ ] Show recent pickup requests with status
- [ ] Show pending approvals
- [ ] Quick action buttons: Create Pickup, View Nearby Centres
- [ ] Charts: earnings over time
- [ ] Test dashboard

**Acceptance Criteria:**
- Customer dashboard shows overview statistics
- Recent pickups listed with status
- Quick actions accessible
- Charts visualize data

---

### Task 10.2: Scrap Centre Dashboard
**Priority:** High  
**Estimated Time:** 6 hours  
**Dependencies:** Tasks 5.6, 6.3, 7.7, 7.9

**Sub-tasks:**
- [ ] Create `pages/scrap-centre/DashboardPage.tsx`
- [ ] Show overview: pending pickups, active listings, pending orders
- [ ] Show revenue statistics
- [ ] Show inventory value
- [ ] Charts: revenue over time, revenue by category
- [ ] Recent activities
- [ ] Test dashboard

**Acceptance Criteria:**
- Scrap centre dashboard shows business overview
- Key metrics displayed
- Charts show revenue trends
- Quick access to pending items

---

### Task 10.3: Collector Dashboard
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 5.9

**Sub-tasks:**
- [ ] Create `pages/collector/DashboardPage.tsx`
- [ ] Show assigned pickups
- [ ] Show completed pickups count
- [ ] Quick access to active pickups
- [ ] Test dashboard

**Acceptance Criteria:**
- Collector sees assigned pickups
- Can quickly access active pickup details
- Completed pickups tracked

---

### Task 10.4: Recycling Company Dashboard
**Priority:** High  
**Estimated Time:** 5 hours  
**Dependencies:** Tasks 7.4, 7.6, 7.9

**Sub-tasks:**
- [ ] Create `pages/recycling-company/DashboardPage.tsx`
- [ ] Show overview: active bids, pending orders, completed purchases
- [ ] Show total spending
- [ ] Charts: purchases over time, purchases by category
- [ ] Recent marketplace listings
- [ ] Test dashboard

**Acceptance Criteria:**
- Recycling company dashboard shows overview
- Key metrics and charts
- Quick access to marketplace and orders

---

### Task 10.5: Public Landing Page
**Priority:** High  
**Estimated Time:** 6 hours  
**Dependencies:** Task 1.2

**Sub-tasks:**
- [ ] Create `pages/public/LandingPage.tsx`
- [ ] Hero section with tagline and CTA
- [ ] Features section: How ScrapMitra works
- [ ] Category showcase
- [ ] Testimonials (placeholder)
- [ ] Call to action sections
- [ ] Responsive design
- [ ] Animations with Framer Motion
- [ ] Test on mobile and desktop

**Acceptance Criteria:**
- Professional, modern landing page
- Responsive design
- Clear value proposition
- Call-to-action buttons link to registration

---

### Task 10.6: Public Informational Pages
**Priority:** Medium  
**Estimated Time:** 4 hours  
**Dependencies:** Task 10.5

**Sub-tasks:**
- [ ] Create AboutPage
- [ ] Create HowItWorksPage (explain workflow with illustrations)
- [ ] Create CategoriesPage (list all scrap categories and indicative prices)
- [ ] Create ContactPage
- [ ] Create PrivacyPolicyPage
- [ ] Create TermsAndConditionsPage
- [ ] Add navigation links in header and footer
- [ ] Test all pages

**Acceptance Criteria:**
- All public pages created and accessible
- Content informative and well-designed
- Responsive layout

---

### Task 10.7: Layout & Navigation Components
**Priority:** High  
**Estimated Time:** 5 hours  
**Dependencies:** Task 1.2

**Sub-tasks:**
- [ ] Create Header component
- [ ] Add navigation based on authentication and role
- [ ] Add notification icon
- [ ] Add user menu dropdown (profile, logout)
- [ ] Create Footer component
- [ ] Create Sidebar for dashboard navigation
- [ ] Create DashboardLayout
- [ ] Create PublicLayout
- [ ] Responsive mobile menu
- [ ] Test navigation

**Acceptance Criteria:**
- Header shows appropriate links based on auth status and role
- Sidebar navigation for dashboard
- Mobile-friendly responsive menu
- User can logout from menu

---

### Task 10.8: UI Component Library
**Priority:** High  
**Estimated Time:** 6 hours  
**Dependencies:** Task 1.2

**Sub-tasks:**
- [ ] Create reusable components in `components/common/`:
  - Button (variants: primary, secondary, danger, outline)
  - Input (text, number, email, password, textarea)
  - Select / Dropdown
  - Card
  - Modal
  - Badge
  - Alert / Toast
  - Loading Spinner
  - EmptyState
  - Pagination
  - Table
- [ ] Style with Tailwind CSS
- [ ] Add TypeScript types
- [ ] Test components

**Acceptance Criteria:**
- Reusable component library created
- Consistent styling across app
- Components properly typed
- Accessible (ARIA labels, keyboard navigation)

---

### Task 10.9: Form Components
**Priority:** High  
**Estimated Time:** 4 hours  
**Dependencies:** Task 10.8

**Sub-tasks:**
- [ ] Create `components/forms/`:
  - FormField (wraps Input with label and error display)
  - SelectField
  - FileUpload
  - ImageUpload (with preview)
  - DatePicker
  - TimePicker
  - LocationPicker (map component)
- [ ] Integrate with React Hook Form
- [ ] Display validation errors
- [ ] Test form components

**Acceptance Criteria:**
- Form components integrated with React Hook Form
- Validation errors displayed inline
- File/image uploads with preview

---

### Task 10.10: Loading, Empty, and Error States
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** Task 10.8

**Sub-tasks:**
- [ ] Add loading spinners/skeletons to all data-fetching components
- [ ] Create EmptyState components for:
  - No pickups
  - No inventory
  - No listings
  - No orders
  - No notifications
- [ ] Create ErrorState component
- [ ] Handle API errors gracefully
- [ ] Test all states

**Acceptance Criteria:**
- Loading states shown while fetching data
- Empty states with helpful messages and actions
- Errors displayed user-friendly messages
- No broken UI during loading/error

---

## PHASE 11: TESTING & QUALITY ASSURANCE

### Task 11.1: Backend Unit Tests
**Priority:** High  
**Estimated Time:** 8 hours  
**Dependencies:** All backend tasks

**Sub-tasks:**
- [ ] Write tests for User model and authentication
- [ ] Write tests for Business verification
- [ ] Write tests for Pickup workflow
- [ ] Write tests for Weighment and transaction
- [ ] Write tests for Inventory operations
- [ ] Write tests for Marketplace listing and ordering
- [ ] Write tests for Bidding
- [ ] Write tests for Inventory reservation (concurrency)
- [ ] Write tests for Permissions
- [ ] Run tests: `python manage.py test`
- [ ] Aim for 70%+ coverage

**Acceptance Criteria:**
- Test suite covers critical workflows
- All tests pass
- Code coverage at least 70%
- Concurrency tests ensure no overselling

---

### Task 11.2: Frontend Integration Tests
**Priority:** Medium  
**Estimated Time:** 6 hours  
**Dependencies:** All frontend tasks

**Sub-tasks:**
- [ ] Test authentication flow (register, login, logout)
- [ ] Test pickup creation flow
- [ ] Test marketplace browsing and ordering
- [ ] Test form validation
- [ ] Test protected routes
- [ ] Test role-based access
- [ ] Fix any identified issues

**Acceptance Criteria:**
- Key user flows tested
- Forms validate correctly
- Routes properly protected
- No major bugs identified

---

### Task 11.3: Manual End-to-End Testing
**Priority:** Critical  
**Estimated Time:** 10 hours  
**Dependencies:** All implementation tasks

**Manual Test Cases:**

**Test Case 1: Customer Pickup Flow**
- [ ] Register as customer
- [ ] Add address
- [ ] Create pickup request
- [ ] Upload photos
- [ ] Select scrap centre
- [ ] Wait for acceptance and collector assignment
- [ ] Receive weighment notification
- [ ] Approve transaction
- [ ] View transaction history

**Test Case 2: Scrap Centre Operations**
- [ ] Register scrap centre
- [ ] Upload documents
- [ ] Wait for admin verification
- [ ] Accept pickup request
- [ ] Assign collector
- [ ] View completed transaction
- [ ] Check inventory updated
- [ ] Create marketplace listing

**Test Case 3: Collector Workflow**
- [ ] Login as collector
- [ ] View assigned pickup
- [ ] Update status (on the way, arrived)
- [ ] Submit weighment with photos
- [ ] Verify weighment submitted

**Test Case 4: Recycling Company Purchase**
- [ ] Register as recycling company
- [ ] Wait for admin verification
- [ ] Browse marketplace
- [ ] Place direct order
- [ ] View order status

**Test Case 5: Bidding Flow**
- [ ] Scrap centre creates bidding listing
- [ ] Recycling company places bid
- [ ] Scrap centre views bids
- [ ] Scrap centre accepts bid
- [ ] Order created and inventory reserved

**Test Case 6: Admin Verification**
- [ ] Admin login
- [ ] View pending business verifications
- [ ] Approve scrap centre
- [ ] Approve recycling company
- [ ] Manage categories and prices

**Test Case 7: Role-Based Access**
- [ ] Customer cannot access scrap centre pages
- [ ] Collector cannot access admin pages
- [ ] Non-verified business cannot create listings

**Acceptance Criteria:**
- All test cases pass successfully
- No critical bugs identified
- All major workflows functional

---

### Task 11.4: Security Audit
**Priority:** High  
**Estimated Time:** 4 hours  
**Dependencies:** All implementation tasks

**Sub-tasks:**
- [ ] Review authentication implementation
- [ ] Check password hashing
- [ ] Verify JWT token security
- [ ] Test permission enforcement
- [ ] Test object-level permissions
- [ ] Check for SQL injection vulnerabilities
- [ ] Check for XSS vulnerabilities
- [ ] Verify file upload validation
- [ ] Check CORS configuration
- [ ] Verify no secrets in source code
- [ ] Verify environment variables used correctly
- [ ] Test rate limiting (if implemented)
- [ ] Review audit logging coverage

**Acceptance Criteria:**
- No critical security vulnerabilities
- Authentication and authorization properly enforced
- Sensitive operations logged
- File uploads validated
- No secrets exposed

---

### Task 11.5: Performance Testing
**Priority:** Medium  
**Estimated Time:** 4 hours  
**Dependencies:** All implementation tasks

**Sub-tasks:**
- [ ] Test API response times
- [ ] Check database query performance (Django Debug Toolbar)
- [ ] Optimize slow queries (add indexes, select_related)
- [ ] Test frontend page load times
- [ ] Optimize bundle size (Vite bundle analysis)
- [ ] Test on slow network (3G throttling)
- [ ] Test with large datasets
- [ ] Fix performance issues

**Acceptance Criteria:**
- API responses < 500ms for 95th percentile
- No N+1 query issues
- Frontend loads < 3 seconds on 4G
- Bundle size optimized

---

## PHASE 12: DEPLOYMENT & DOCUMENTATION

### Task 12.1: Environment Configuration
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** All implementation tasks

**Sub-tasks:**
- [ ] Create comprehensive `.env.example` for backend
- [ ] Create `.env.example` for frontend
- [ ] Document all environment variables
- [ ] Create production settings file
- [ ] Configure DEBUG=False for production
- [ ] Configure ALLOWED_HOSTS
- [ ] Configure CORS_ALLOWED_ORIGINS
- [ ] Configure CSRF_TRUSTED_ORIGINS
- [ ] Configure static and media file handling

**Acceptance Criteria:**
- .env.example files complete
- All required variables documented
- Production settings properly configured
- No hardcoded values

---

### Task 12.2: Database Migration for Production
**Priority:** Critical  
**Estimated Time:** 2 hours  
**Dependencies:** Task 12.1

**Sub-tasks:**
- [ ] Ensure all migrations created
- [ ] Ensure migrations can be run from scratch
- [ ] Create data seeding script for initial data:
  - Scrap categories
  - Initial price rates
  - Admin user
- [ ] Test migration on fresh database
- [ ] Document migration process

**Acceptance Criteria:**
- All migrations committed to repository
- Migrations run successfully on fresh database
- Seeding script creates initial data
- Process documented

---

### Task 12.3: Cloudinary Setup
**Priority:** High  
**Estimated Time:** 2 hours  
**Dependencies:** Tasks 3.2, 5.2

**Sub-tasks:**
- [ ] Create Cloudinary account
- [ ] Configure Cloudinary in Django settings
- [ ] Test file uploads to Cloudinary
- [ ] Configure image transformations (optional)
- [ ] Document Cloudinary setup
- [ ] Add CLOUDINARY_URL to .env.example

**Acceptance Criteria:**
- Cloudinary configured
- File uploads work
- URLs return valid images
- Configuration documented

---

### Task 12.4: Backend Deployment (Render/Railway)
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** Tasks 12.1, 12.2, 12.3

**Sub-tasks:**
- [ ] Choose hosting platform (Render or Railway)
- [ ] Create account
- [ ] Create PostgreSQL database
- [ ] Create web service for Django backend
- [ ] Configure environment variables
- [ ] Configure build command
- [ ] Configure start command (Gunicorn)
- [ ] Set up automatic deployments from Git
- [ ] Run migrations on production database
- [ ] Create admin user on production
- [ ] Test backend health endpoint
- [ ] Verify API endpoints accessible
- [ ] Document deployment process

**Acceptance Criteria:**
- Backend deployed and accessible
- Database connected
- Migrations run successfully
- API endpoints responding
- SSL/HTTPS enabled
- Deployment documented

---

### Task 12.5: Frontend Deployment (Vercel)
**Priority:** Critical  
**Estimated Time:** 3 hours  
**Dependencies:** Tasks 12.1, 12.4

**Sub-tasks:**
- [ ] Create Vercel account
- [ ] Connect Git repository
- [ ] Configure build settings:
  - Build command: `npm run build`
  - Output directory: `dist`
- [ ] Configure environment variables:
  - VITE_API_BASE_URL (production backend URL)
- [ ] Create `vercel.json` for SPA routing
- [ ] Deploy frontend
- [ ] Test deployment
- [ ] Verify API calls work (CORS)
- [ ] Test all routes (SPA routing)
- [ ] Configure custom domain (optional)
- [ ] Document deployment process

**Acceptance Criteria:**
- Frontend deployed on Vercel
- Production build successful
- All routes accessible (SPA routing works)
- API calls reach backend successfully
- Deployment documented

---

### Task 12.6: Docker Production Configuration
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** Task 1.5

**Sub-tasks:**
- [ ] Optimize Docker images for production
- [ ] Multi-stage builds
- [ ] Configure Docker Compose for production
- [ ] Add Nginx as reverse proxy (optional)
- [ ] Test Docker production setup locally
- [ ] Document Docker deployment option

**Acceptance Criteria:**
- Production Docker Compose configuration
- Images optimized
- Setup documented as alternative deployment

---

### Task 12.7: Comprehensive README
**Priority:** High  
**Estimated Time:** 4 hours  
**Dependencies:** All tasks

**Sub-tasks:**
- [ ] Write project overview
- [ ] Document technology stack
- [ ] Document features
- [ ] Write local development setup instructions
  - Prerequisites
  - Frontend setup
  - Backend setup
  - Database setup
  - Docker setup
- [ ] Write deployment instructions
- [ ] Document environment variables
- [ ] Add API documentation link
- [ ] Add screenshots (optional)
- [ ] Add contributing guidelines
- [ ] Add license

**Acceptance Criteria:**
- Comprehensive README.md at project root
- Clear setup instructions
- Deployment guide included
- Professional presentation

---

### Task 12.8: API Documentation
**Priority:** High  
**Estimated Time:** 3 hours  
**Dependencies:** All backend API tasks

**Sub-tasks:**
- [ ] Configure drf-spectacular
- [ ] Generate OpenAPI schema
- [ ] Configure Swagger UI endpoint: `/api/v1/schema/swagger-ui/`
- [ ] Configure ReDoc endpoint: `/api/v1/schema/redoc/`
- [ ] Review and enhance docstrings
- [ ] Add example request/response in docstrings
- [ ] Test documentation endpoints
- [ ] Link in README

**Acceptance Criteria:**
- Swagger UI accessible
- ReDoc accessible
- All endpoints documented
- Examples provided
- Link in README

---

### Task 12.9: Architecture & Database Documentation
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** All implementation tasks

**Sub-tasks:**
- [ ] Create `docs/architecture.md` (if not already created)
- [ ] Create `docs/database-schema.md`
- [ ] Generate ER diagram (using Django Extensions or manual tool)
- [ ] Document key database tables
- [ ] Document relationships
- [ ] Document indexes
- [ ] Link in README

**Acceptance Criteria:**
- Architecture documented
- Database schema documented
- ER diagram included
- Clear and professional

---

### Task 12.10: User Guide & Tutorials
**Priority:** Medium  
**Estimated Time:** 4 hours  
**Dependencies:** All implementation tasks

**Sub-tasks:**
- [ ] Create `docs/user-guide.md`
- [ ] Write guides for each user role:
  - Customer: How to request a pickup
  - Scrap Centre: How to manage pickups and inventory
  - Collector: How to submit weighment
  - Recycling Company: How to purchase scrap
  - Admin: How to verify businesses and manage platform
- [ ] Add screenshots or screencasts (optional)
- [ ] Link in README

**Acceptance Criteria:**
- User guide created
- Clear instructions for each role
- Professional presentation

---

## PHASE 13: FINAL REVIEW & POLISH

### Task 13.1: Cross-Browser Testing
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** All frontend tasks

**Sub-tasks:**
- [ ] Test on Chrome
- [ ] Test on Firefox
- [ ] Test on Safari
- [ ] Test on Edge
- [ ] Test on mobile browsers (iOS Safari, Chrome Android)
- [ ] Fix browser-specific issues
- [ ] Verify responsiveness on all devices

**Acceptance Criteria:**
- Application works on all major browsers
- Responsive on mobile, tablet, desktop
- No major visual or functional issues

---

### Task 13.2: Accessibility Audit
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** All frontend tasks

**Sub-tasks:**
- [ ] Run Lighthouse accessibility audit
- [ ] Check semantic HTML
- [ ] Add ARIA labels where needed
- [ ] Test keyboard navigation
- [ ] Verify color contrast ratios
- [ ] Test with screen reader (basic)
- [ ] Fix accessibility issues

**Acceptance Criteria:**
- Lighthouse accessibility score > 90
- Keyboard navigation works
- Semantic HTML used
- ARIA labels added
- Color contrast meets WCAG AA

---

### Task 13.3: Code Cleanup & Refactoring
**Priority:** Medium  
**Estimated Time:** 4 hours  
**Dependencies:** All implementation tasks

**Sub-tasks:**
- [ ] Remove commented-out code
- [ ] Remove console.logs and debug statements
- [ ] Remove unused imports
- [ ] Consistent code formatting (Prettier, Black)
- [ ] Add missing comments for complex logic
- [ ] Remove TODO comments or convert to issues
- [ ] Refactor duplicate code
- [ ] Review and improve naming

**Acceptance Criteria:**
- Clean, readable code
- No debug statements in production
- Consistent formatting
- DRY principle followed

---

### Task 13.4: Final Security Review
**Priority:** High  
**Estimated Time:** 2 hours  
**Dependencies:** Task 11.4

**Sub-tasks:**
- [ ] Verify no secrets committed to Git
- [ ] Check .gitignore is comprehensive
- [ ] Verify production DEBUG=False
- [ ] Verify ALLOWED_HOSTS configured
- [ ] Verify CORS properly restricted
- [ ] Check file upload validation
- [ ] Review permissions one final time
- [ ] Check for exposed sensitive data in API responses

**Acceptance Criteria:**
- No secrets in repository
- Production security configured correctly
- Permissions properly enforced
- No sensitive data leaked

---

### Task 13.5: Performance Optimization
**Priority:** Medium  
**Estimated Time:** 3 hours  
**Dependencies:** Task 11.5

**Sub-tasks:**
- [ ] Final database query optimization
- [ ] Add caching where beneficial
- [ ] Optimize frontend bundle size
- [ ] Lazy load heavy components
- [ ] Compress images
- [ ] Enable gzip compression (server config)
- [ ] Test final performance

**Acceptance Criteria:**
- Database queries optimized
- Frontend bundle size reasonable
- Images compressed
- Performance targets met

---

### Task 13.6: Final Testing Checklist
**Priority:** Critical  
**Estimated Time:** 4 hours  
**Dependencies:** All implementation and testing tasks

**Final Verification:**
- [ ] All five roles can register and login
- [ ] Admin can verify scrap centres and recycling companies
- [ ] Customer can create pickup request
- [ ] Customer can view nearby verified scrap centres on map
- [ ] Scrap centre can accept and assign collector
- [ ] Collector can submit weighment with photos
- [ ] Customer can approve/reject final offer
- [ ] Completed transaction updates inventory
- [ ] Scrap centre can create direct sale listing
- [ ] Scrap centre can create bidding listing
- [ ] Recycling company can browse and filter listings
- [ ] Recycling company can place direct order
- [ ] Recycling company can place bid
- [ ] Scrap centre can accept bid
- [ ] Inventory cannot be oversold (concurrent orders)
- [ ] Notifications work for all events
- [ ] All dashboards load correctly
- [ ] All APIs return correct data
- [ ] Frontend production build succeeds
- [ ] Backend tests pass
- [ ] No console errors in browser
- [ ] Docker local setup works
- [ ] Vercel deployment working
- [ ] Backend deployment working
- [ ] Database migrations run successfully
- [ ] API documentation accessible
- [ ] README comprehensive

**Acceptance Criteria:**
- ALL items checked and verified
- No critical bugs
- All acceptance criteria from requirements met

---

### Task 13.7: Launch Preparation
**Priority:** High  
**Estimated Time:** 2 hours  
**Dependencies:** Task 13.6

**Sub-tasks:**
- [ ] Create production admin user
- [ ] Seed initial scrap categories and rates
- [ ] Configure monitoring (optional: Sentry)
- [ ] Set up backup strategy
- [ ] Prepare launch announcement (if applicable)
- [ ] Final smoke test on production

**Acceptance Criteria:**
- Production environment ready
- Initial data seeded
- Monitoring configured
- Backup strategy in place

---

## Summary

**Total Estimated Time:** ~300+ hours

**Critical Path:**
1. Phase 1: Foundation (10 hours)
2. Phase 2: Authentication (20 hours)
3. Phase 3: Business Verification (20 hours)
4. Phase 4: Categories & Pricing (8 hours)
5. Phase 5: Pickup Workflow (45 hours)
6. Phase 6: Inventory (11 hours)
7. Phase 7: Marketplace (40 hours)
8. Phase 8: Notifications & Reviews (17 hours)
9. Phase 9: Complaints & Admin (19 hours)
10. Phase 10: Dashboards & UI (45 hours)
11. Phase 11: Testing (28 hours)
12. Phase 12: Deployment & Documentation (30 hours)
13. Phase 13: Final Review (21 hours)

**Suggested Workflow:**
- Start with Phase 1-2 to establish foundation
- Complete Phase 3-4 for business logic foundation
- Implement Phase 5 (pickup workflow) as first major feature
- Build Phase 6-7 (inventory and marketplace) as second major feature
- Add Phase 8-9 (supporting features)
- Polish with Phase 10 (dashboards and UI)
- Thoroughly test with Phase 11
- Deploy with Phase 12
- Final review with Phase 13

**Success Criteria Reminder:**
The project is complete when all 20 acceptance criteria from the requirements are met.

---

**Document Version:** 1.0  
**Last Updated:** 2025  
**Status:** Ready for Implementation
