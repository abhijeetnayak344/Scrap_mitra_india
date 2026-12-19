# ScrapMitra - Technical Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                         │
│                                                              │
│  ┌────────────┐  ┌────────────┐  ┌──────────────────────┐  │
│  │  Browser   │  │   Mobile   │  │   Admin Dashboard    │  │
│  │  (Desktop) │  │  (Browser) │  │                      │  │
│  └──────┬─────┘  └──────┬─────┘  └──────────┬───────────┘  │
│         │                │                   │              │
│         └────────────────┴───────────────────┘              │
│                          │                                  │
└──────────────────────────┼──────────────────────────────────┘
                           │
                    HTTPS / JSON
                           │
┌──────────────────────────┼──────────────────────────────────┐
│                   FRONTEND LAYER (Vercel)                    │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │          React + TypeScript + Vite                     │ │
│  │  ┌──────────┐  ┌──────────┐  ┌─────────────────────┐  │ │
│  │  │  Pages   │  │Components│  │  State Management   │  │ │
│  │  │  Routing │  │  Layouts │  │  (React Query)      │  │ │
│  │  └──────────┘  └──────────┘  └─────────────────────┘  │ │
│  │  ┌──────────┐  ┌──────────┐  ┌─────────────────────┐  │ │
│  │  │  Hooks   │  │ Services │  │  Form Validation    │  │ │
│  │  │          │  │  (Axios) │  │  (Zod + RHF)        │  │ │
│  │  └──────────┘  └──────────┘  └─────────────────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
└──────────────────────────┼──────────────────────────────────┘
                           │
                    REST API (JWT)
                           │
┌──────────────────────────┼──────────────────────────────────┐
│              BACKEND LAYER (Render/Railway)                  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │             Django + Django REST Framework             │ │
│  │  ┌──────────┐  ┌──────────┐  ┌─────────────────────┐  │ │
│  │  │   API    │  │  Business│  │   Authentication    │  │ │
│  │  │Endpoints │  │   Logic  │  │   (SimpleJWT)       │  │ │
│  │  └──────────┘  └──────────┘  └─────────────────────┘  │ │
│  │  ┌──────────┐  ┌──────────┐  ┌─────────────────────┐  │ │
│  │  │Serializers│  │Permissions│  │  Background Jobs    │  │ │
│  │  │          │  │          │  │  (Celery-optional)  │  │ │
│  │  └──────────┘  └──────────┘  └─────────────────────┘  │ │
│  └────────────────────────────────────────────────────────┘ │
└──────────────────────────┼──────────────────────────────────┘
                           │
                    Django ORM (PostgreSQL)
                           │
┌──────────────────────────┼──────────────────────────────────┐
│                     DATA LAYER                               │
│                                                              │
│  ┌────────────────────┐  ┌────────────────────────────────┐ │
│  │    PostgreSQL      │  │       Cloudinary/S3            │ │
│  │  (Managed DB)      │  │   (Media Storage)              │ │
│  │  - Relational Data │  │   - Images                     │ │
│  │  - Transactions    │  │   - Documents                  │ │
│  └────────────────────┘  └────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────┐  ┌────────────────────────────────┐ │
│  │       Redis        │  │      OpenStreetMap             │ │
│  │  (Caching/Celery)  │  │   (Map Tiles - External)       │ │
│  │  - Optional        │  │   - Via Leaflet                │ │
│  └────────────────────┘  └────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

### 1.2 Architecture Principles

1. **Separation of Concerns**: Frontend and backend are completely independent
2. **API-First Design**: All functionality exposed through versioned REST APIs
3. **Stateless Backend**: JWT tokens for authentication, no server-side sessions
4. **Independent Deployability**: Frontend (Vercel) and backend (Render/Railway) deploy separately
5. **Data Integrity**: PostgreSQL with ACID transactions for financial operations
6. **Security by Default**: Authentication, authorization, and input validation at every layer

---

## 2. Technology Stack Details

### 2.1 Frontend Stack

#### Core Technologies
- **React 18**: Component-based UI library
- **TypeScript 5**: Type safety and developer experience
- **Vite 5**: Fast build tool and dev server
- **Tailwind CSS 3**: Utility-first CSS framework

#### State Management & Data Fetching
- **TanStack React Query (v5)**: Server state management, caching, synchronization
- **React Context**: Authentication state and global UI state
- **Local Storage**: JWT token persistence

#### Routing & Navigation
- **React Router DOM v6**: Client-side routing with protected routes

#### Forms & Validation
- **React Hook Form**: Performant form state management
- **Zod**: Schema-based validation library
- **@hookform/resolvers**: React Hook Form + Zod integration

#### UI Components & Animation
- **Lucide React**: Icon library
- **Framer Motion**: Animation library for smooth transitions
- **Recharts**: Charting library for analytics dashboards

#### Maps
- **Leaflet**: Open-source map library
- **React-Leaflet**: React components for Leaflet
- **OpenStreetMap**: Map tile provider (free)

#### HTTP Client
- **Axios**: Promise-based HTTP client with interceptors

### 2.2 Backend Stack

#### Core Framework
- **Python 3.11+**: Programming language
- **Django 5.0**: High-level web framework
- **Django REST Framework 3.14**: RESTful API toolkit

#### Authentication & Security
- **djangorestframework-simplejwt**: JWT authentication
- **django-cors-headers**: CORS handling
- **Django's built-in auth**: Password hashing, user management

#### API Documentation
- **drf-spectacular**: OpenAPI 3 schema generation (Swagger/ReDoc)

#### Database
- **PostgreSQL 15+**: Relational database
- **psycopg2-binary**: PostgreSQL adapter for Python
- **Django ORM**: Object-relational mapping

#### Background Tasks (Optional)
- **Celery**: Distributed task queue
- **Redis**: Message broker for Celery

#### Additional Django Packages
- **django-filter**: Query parameter filtering
- **Pillow**: Image processing
- **python-decouple**: Environment variable management

### 2.3 DevOps & Infrastructure

#### Containerization
- **Docker**: Application containerization
- **Docker Compose**: Multi-container orchestration for local development

#### Hosting
- **Vercel**: Frontend static hosting with CDN
- **Render/Railway**: Backend hosting with managed PostgreSQL
- **Cloudinary**: Media asset management and CDN

#### Version Control
- **Git**: Source control
- **GitHub**: Repository hosting

---

## 3. Database Design

### 3.1 Entity Relationship Overview

```
User (Core)
├── Customer Profile
├── Business (Scrap Centre / Recycling Company)
│   ├── Business Documents
│   └── Employees (including Collectors)
└── Admin Profile

Scrap Management
├── Scrap Category
│   └── Price Rate
├── Pickup Request
│   ├── Pickup Items
│   ├── Pickup Assignment
│   └── Weighment Records
└── Customer Transaction

Inventory & Marketplace
├── Inventory Lot
├── Marketplace Listing
│   └── Bids
├── Inventory Reservation
└── Recycling Order

Support & Analytics
├── Notification
├── Review
├── Complaint
└── Audit Log
```

### 3.2 Core Models

#### 3.2.1 User Model (Django's AbstractUser extension)

```python
User:
  - id: UUID (PK)
  - email: EmailField (unique)
  - username: CharField (unique, optional)
  - password: CharField (hashed)
  - first_name: CharField
  - last_name: CharField
  - phone: CharField
  - role: CharField (CUSTOMER, SCRAP_CENTRE, COLLECTOR, RECYCLING_COMPANY, ADMIN)
  - is_verified: BooleanField (email verification)
  - is_active: BooleanField
  - created_at: DateTimeField
  - updated_at: DateTimeField
  - profile_photo: ImageField (optional)
```

#### 3.2.2 Address Model

```python
Address:
  - id: UUID (PK)
  - user: FK(User)
  - label: CharField (Home, Office, etc.)
  - street_address: TextField
  - city: CharField
  - state: CharField
  - postal_code: CharField
  - country: CharField (default: India)
  - latitude: DecimalField (10, 8)
  - longitude: DecimalField (11, 8)
  - is_default: BooleanField
  - created_at: DateTimeField
```

#### 3.2.3 Business Model

```python
Business:
  - id: UUID (PK)
  - owner: OneToOne(User) [for SCRAP_CENTRE or RECYCLING_COMPANY]
  - business_name: CharField
  - business_type: CharField (SCRAP_CENTRE, RECYCLING_COMPANY)
  - registration_number: CharField (unique)
  - email: EmailField
  - phone: CharField
  - address: TextField
  - latitude: DecimalField
  - longitude: DecimalField
  - city: CharField
  - state: CharField
  - verification_status: CharField (PENDING, APPROVED, REJECTED)
  - verification_date: DateTimeField (nullable)
  - verified_by: FK(User, null=True) [Admin who verified]
  - rejection_reason: TextField (nullable)
  - description: TextField
  - operating_hours: TextField (optional)
  - is_active: BooleanField
  - created_at: DateTimeField
  - updated_at: DateTimeField
```

#### 3.2.4 Business Document Model

```python
BusinessDocument:
  - id: UUID (PK)
  - business: FK(Business)
  - document_type: CharField (REGISTRATION, AUTHORIZATION, TAX, OTHER)
  - document_name: CharField
  - document_file: FileField (Cloudinary)
  - uploaded_at: DateTimeField
  - verified: BooleanField (default=False)
```

#### 3.2.5 Employee Model

```python
Employee:
  - id: UUID (PK)
  - business: FK(Business)
  - user: OneToOne(User) [COLLECTOR role]
  - employee_id: CharField (unique within business)
  - position: CharField (default: COLLECTOR)
  - hire_date: DateField
  - is_active: BooleanField
  - created_at: DateTimeField
```

### 3.3 Scrap Management Models

#### 3.3.1 Scrap Category Model

```python
ScrapCategory:
  - id: UUID (PK)
  - name: CharField (unique) [Iron, Copper, PET, etc.]
  - category_type: CharField (METAL, PLASTIC, PAPER, EWASTE, OTHER)
  - description: TextField
  - unit: CharField (KG, TON, PIECE)
  - is_active: BooleanField
  - requires_special_handling: BooleanField
  - handling_instructions: TextField (nullable)
  - created_at: DateTimeField
  - updated_at: DateTimeField
```

#### 3.3.2 Price Rate Model

```python
PriceRate:
  - id: UUID (PK)
  - category: FK(ScrapCategory)
  - price_per_unit: DecimalField (10, 2) [INR per kg/ton/piece]
  - effective_from: DateTimeField
  - effective_until: DateTimeField (nullable)
  - set_by: FK(User) [Admin]
  - is_active: BooleanField
  - created_at: DateTimeField
```

#### 3.3.3 Pickup Request Model

```python
PickupRequest:
  - id: UUID (PK)
  - customer: FK(User)
  - pickup_address: FK(Address)
  - scrap_centre: FK(Business, null=True)
  - status: CharField [PENDING, ACCEPTED, REJECTED, etc.]
  - request_notes: TextField
  - rejection_reason: TextField (nullable)
  - scheduled_date: DateField (nullable)
  - scheduled_time: TimeField (nullable)
  - created_at: DateTimeField
  - updated_at: DateTimeField
  - accepted_at: DateTimeField (nullable)
  - completed_at: DateTimeField (nullable)
```

#### 3.3.4 Pickup Item Model

```python
PickupItem:
  - id: UUID (PK)
  - pickup_request: FK(PickupRequest)
  - category: FK(ScrapCategory)
  - estimated_quantity: DecimalField (10, 2)
  - photo: ImageField (Cloudinary, nullable)
  - notes: TextField (nullable)
```

#### 3.3.5 Pickup Assignment Model

```python
PickupAssignment:
  - id: UUID (PK)
  - pickup_request: OneToOne(PickupRequest)
  - collector: FK(User) [COLLECTOR role]
  - assigned_at: DateTimeField
  - assigned_by: FK(User) [Scrap centre owner]
  - collector_status: CharField [ASSIGNED, ON_THE_WAY, ARRIVED, COMPLETED]
  - arrival_time: DateTimeField (nullable)
  - completion_time: DateTimeField (nullable)
  - notes: TextField (nullable)
```

#### 3.3.6 Weighment Record Model

```python
WeighmentRecord:
  - id: UUID (PK)
  - pickup_assignment: FK(PickupAssignment)
  - category: FK(ScrapCategory)
  - actual_quantity: DecimalField (10, 3)
  - unit: CharField
  - quality_grade: CharField (EXCELLENT, GOOD, AVERAGE, POOR)
  - applicable_rate: DecimalField (10, 2)
  - calculated_price: DecimalField (10, 2)
  - weighment_photo: ImageField (Cloudinary, nullable)
  - notes: TextField (nullable)
  - recorded_at: DateTimeField
```

#### 3.3.7 Customer Transaction Model

```python
CustomerTransaction:
  - id: UUID (PK)
  - transaction_number: CharField (unique, auto-generated)
  - pickup_request: OneToOne(PickupRequest)
  - customer: FK(User)
  - scrap_centre: FK(Business)
  - collector: FK(User)
  - total_amount: DecimalField (10, 2)
  - payment_method: CharField (CASH, BANK_TRANSFER, ONLINE)
  - payment_status: CharField (PENDING, COMPLETED, FAILED)
  - payment_reference: CharField (nullable)
  - customer_approved_at: DateTimeField
  - completed_at: DateTimeField
  - created_at: DateTimeField
```

### 3.4 Inventory Models

#### 3.4.1 Inventory Lot Model

```python
InventoryLot:
  - id: UUID (PK)
  - scrap_centre: FK(Business)
  - category: FK(ScrapCategory)
  - quantity: DecimalField (10, 3)
  - unit: CharField
  - purchase_cost: DecimalField (10, 2) [total cost]
  - selling_price_per_unit: DecimalField (10, 2)
  - source_type: CharField (CUSTOMER_PICKUP, DIRECT_PURCHASE, OTHER)
  - source_reference: FK(CustomerTransaction, null=True)
  - storage_location: CharField (nullable)
  - status: CharField (AVAILABLE, RESERVED, PARTIALLY_SOLD, SOLD, UNAVAILABLE)
  - photo: ImageField (nullable)
  - notes: TextField (nullable)
  - collected_at: DateField
  - created_at: DateTimeField
  - updated_at: DateTimeField
```

### 3.5 Marketplace Models

#### 3.5.1 Marketplace Listing Model

```python
MarketplaceListing:
  - id: UUID (PK)
  - scrap_centre: FK(Business)
  - inventory_lot: FK(InventoryLot)
  - listing_type: CharField (DIRECT_SALE, BIDDING)
  - title: CharField
  - description: TextField
  - category: FK(ScrapCategory)
  - available_quantity: DecimalField (10, 3)
  - unit: CharField
  - price_per_unit: DecimalField (10, 2) [for direct sale]
  - starting_price: DecimalField (10, 2, nullable) [for bidding]
  - minimum_bid_increment: DecimalField (10, 2, nullable)
  - minimum_purchase_quantity: DecimalField (10, 3)
  - bidding_start_time: DateTimeField (nullable)
  - bidding_end_time: DateTimeField (nullable)
  - is_active: BooleanField
  - photo: ImageField (nullable)
  - created_at: DateTimeField
  - updated_at: DateTimeField
  - closed_at: DateTimeField (nullable)
```

#### 3.5.2 Bid Model

```python
Bid:
  - id: UUID (PK)
  - listing: FK(MarketplaceListing)
  - bidder: FK(Business) [Recycling Company]
  - bid_amount: DecimalField (10, 2) [price per unit]
  - quantity: DecimalField (10, 3)
  - total_bid_value: DecimalField (10, 2) [calculated]
  - status: CharField (PENDING, ACCEPTED, REJECTED, EXPIRED)
  - notes: TextField (nullable)
  - placed_at: DateTimeField
  - reviewed_at: DateTimeField (nullable)
  - reviewed_by: FK(User, null=True)
```

#### 3.5.3 Recycling Order Model

```python
RecyclingOrder:
  - id: UUID (PK)
  - order_number: CharField (unique, auto-generated)
  - buyer: FK(Business) [Recycling Company]
  - seller: FK(Business) [Scrap Centre]
  - listing: FK(MarketplaceListing)
  - source_bid: FK(Bid, null=True)
  - category: FK(ScrapCategory)
  - quantity: DecimalField (10, 3)
  - price_per_unit: DecimalField (10, 2)
  - total_amount: DecimalField (10, 2)
  - status: CharField (PENDING, CONFIRMED, READY_FOR_PICKUP, IN_TRANSIT, DELIVERED, COMPLETED, CANCELLED)
  - payment_status: CharField (PENDING, COMPLETED, FAILED, REFUNDED)
  - payment_method: CharField (nullable)
  - payment_reference: CharField (nullable)
  - delivery_address: TextField
  - delivery_notes: TextField (nullable)
  - created_at: DateTimeField
  - confirmed_at: DateTimeField (nullable)
  - delivered_at: DateTimeField (nullable)
  - completed_at: DateTimeField (nullable)
```

#### 3.5.4 Inventory Reservation Model

```python
InventoryReservation:
  - id: UUID (PK)
  - inventory_lot: FK(InventoryLot)
  - order: FK(RecyclingOrder)
  - reserved_quantity: DecimalField (10, 3)
  - reserved_at: DateTimeField
  - expires_at: DateTimeField (nullable)
  - is_active: BooleanField
```

### 3.6 Support Models

#### 3.6.1 Notification Model

```python
Notification:
  - id: UUID (PK)
  - user: FK(User)
  - notification_type: CharField
  - title: CharField
  - message: TextField
  - related_object_type: CharField (nullable) [PickupRequest, Order, etc.]
  - related_object_id: UUIDField (nullable)
  - is_read: BooleanField (default=False)
  - created_at: DateTimeField
  - read_at: DateTimeField (nullable)
```

#### 3.6.2 Review Model

```python
Review:
  - id: UUID (PK)
  - transaction: FK(CustomerTransaction)
  - customer: FK(User)
  - scrap_centre: FK(Business)
  - collector: FK(User, null=True)
  - centre_rating: IntegerField (1-5)
  - collector_rating: IntegerField (1-5, nullable)
  - review_text: TextField (nullable)
  - created_at: DateTimeField
```

#### 3.6.3 Complaint Model

```python
Complaint:
  - id: UUID (PK)
  - complaint_number: CharField (unique, auto-generated)
  - complainant: FK(User)
  - category: CharField (SERVICE_QUALITY, PRICING_DISPUTE, NON_DELIVERY, OTHER)
  - subject: CharField
  - description: TextField
  - related_transaction: FK(CustomerTransaction, null=True)
  - related_order: FK(RecyclingOrder, null=True)
  - evidence_file: FileField (nullable)
  - status: CharField (OPEN, IN_PROGRESS, RESOLVED, CLOSED)
  - priority: CharField (LOW, MEDIUM, HIGH)
  - admin_notes: TextField (nullable)
  - created_at: DateTimeField
  - updated_at: DateTimeField
  - resolved_at: DateTimeField (nullable)
```

#### 3.6.4 Audit Log Model

```python
AuditLog:
  - id: UUID (PK)
  - user: FK(User, null=True)
  - action: CharField (LOGIN, VERIFY_BUSINESS, COMPLETE_TRANSACTION, etc.)
  - model_type: CharField (nullable)
  - object_id: UUIDField (nullable)
  - changes: JSONField (before/after values)
  - ip_address: GenericIPAddressField (nullable)
  - user_agent: TextField (nullable)
  - timestamp: DateTimeField
```

### 3.7 Database Indexes

```sql
-- User lookups
CREATE INDEX idx_user_email ON users(email);
CREATE INDEX idx_user_role ON users(role);

-- Business queries
CREATE INDEX idx_business_verification ON businesses(verification_status);
CREATE INDEX idx_business_type ON businesses(business_type);
CREATE INDEX idx_business_location ON businesses(latitude, longitude);

-- Pickup requests
CREATE INDEX idx_pickup_customer ON pickup_requests(customer_id);
CREATE INDEX idx_pickup_centre ON pickup_requests(scrap_centre_id);
CREATE INDEX idx_pickup_status ON pickup_requests(status);
CREATE INDEX idx_pickup_created ON pickup_requests(created_at);

-- Inventory
CREATE INDEX idx_inventory_centre ON inventory_lots(scrap_centre_id);
CREATE INDEX idx_inventory_category ON inventory_lots(category_id);
CREATE INDEX idx_inventory_status ON inventory_lots(status);

-- Marketplace
CREATE INDEX idx_listing_active ON marketplace_listings(is_active);
CREATE INDEX idx_listing_type ON marketplace_listings(listing_type);
CREATE INDEX idx_listing_category ON marketplace_listings(category_id);
CREATE INDEX idx_bid_listing ON bids(listing_id);
CREATE INDEX idx_bid_bidder ON bids(bidder_id);

-- Orders
CREATE INDEX idx_order_buyer ON recycling_orders(buyer_id);
CREATE INDEX idx_order_seller ON recycling_orders(seller_id);
CREATE INDEX idx_order_status ON recycling_orders(status);

-- Notifications
CREATE INDEX idx_notification_user_read ON notifications(user_id, is_read);
CREATE INDEX idx_notification_created ON notifications(created_at);
```

---

## 4. API Design

### 4.1 API Conventions

**Base URL:** `/api/v1/`

**Authentication:** JWT Bearer Token in `Authorization` header

**Request Format:** JSON

**Response Format:**
```json
{
  "success": true,
  "data": { ... },
  "message": "Operation successful",
  "errors": null
}
```

**Error Response:**
```json
{
  "success": false,
  "data": null,
  "message": "Error message",
  "errors": {
    "field_name": ["Error detail"]
  }
}
```

**Pagination:**
```json
{
  "success": true,
  "data": {
    "count": 100,
    "next": "http://api.example.com/api/v1/resource/?page=3",
    "previous": "http://api.example.com/api/v1/resource/?page=1",
    "results": [ ... ]
  }
}
```

### 4.2 API Endpoints Structure

#### Authentication (`/api/v1/auth/`)
- `POST /register/` - User registration
- `POST /login/` - User login (returns JWT tokens)
- `POST /refresh/` - Refresh access token
- `POST /logout/` - Logout (optional, blacklist token)
- `GET /me/` - Get current user profile
- `PUT /me/` - Update current user profile
- `POST /change-password/` - Change password

#### Addresses (`/api/v1/addresses/`)
- `GET /` - List user's addresses
- `POST /` - Create new address
- `GET /{id}/` - Get address details
- `PUT /{id}/` - Update address
- `DELETE /{id}/` - Delete address
- `POST /{id}/set-default/` - Set as default address

#### Businesses (`/api/v1/businesses/`)
- `POST /register/` - Register new business
- `GET /me/` - Get current user's business
- `PUT /me/` - Update business profile
- `POST /me/documents/` - Upload business document
- `GET /me/documents/` - List business documents
- `GET /nearby/` - Get nearby scrap centres (query params: lat, lng, radius)
- `GET /{id}/` - Get public business profile
- `GET /{id}/reviews/` - Get business reviews

#### Admin - Business Verification (`/api/v1/admin/businesses/`)
- `GET /pending/` - List pending verification requests
- `GET /{id}/` - Get business verification details
- `POST /{id}/approve/` - Approve business
- `POST /{id}/reject/` - Reject business (with reason)
- `POST /{id}/suspend/` - Suspend business
- `POST /{id}/reactivate/` - Reactivate business

#### Scrap Categories (`/api/v1/categories/`)
- `GET /` - List all active categories (public)
- `GET /{id}/` - Get category details
- `POST /` - Create category (admin only)
- `PUT /{id}/` - Update category (admin only)
- `DELETE /{id}/` - Deactivate category (admin only)

#### Price Rates (`/api/v1/price-rates/`)
- `GET /` - List current active rates (public)
- `GET /category/{category_id}/` - Get rates for category
- `GET /history/` - Get rate history (admin only)
- `POST /` - Create new rate (admin only)
- `PUT /{id}/` - Update rate (admin only)

#### Pickup Requests (`/api/v1/pickups/`)
- `GET /` - List pickups (filtered by role and user)
- `POST /` - Create pickup request (customer)
- `GET /{id}/` - Get pickup details
- `PUT /{id}/` - Update pickup (limited fields)
- `DELETE /{id}/` - Cancel pickup
- `POST /{id}/accept/` - Accept pickup (scrap centre)
- `POST /{id}/reject/` - Reject pickup (scrap centre)
- `POST /{id}/assign-collector/` - Assign collector (scrap centre)
- `POST /{id}/update-status/` - Update collector status (collector)
- `POST /{id}/submit-weighment/` - Submit weighment (collector)
- `POST /{id}/approve/` - Customer approves final offer (customer)
- `POST /{id}/reject-offer/` - Customer rejects final offer (customer)

#### Inventory (`/api/v1/inventory/`)
- `GET /` - List inventory lots (scrap centre)
- `POST /` - Create inventory lot (scrap centre)
- `GET /{id}/` - Get inventory details
- `PUT /{id}/` - Update inventory
- `DELETE /{id}/` - Remove inventory
- `GET /stats/` - Get inventory statistics

#### Marketplace Listings (`/api/v1/marketplace/`)
- `GET /listings/` - Browse all active listings (public/authenticated)
- `POST /listings/` - Create listing (scrap centre)
- `GET /listings/{id}/` - Get listing details
- `PUT /listings/{id}/` - Update listing (scrap centre)
- `DELETE /listings/{id}/` - Close listing (scrap centre)
- `GET /listings/my-listings/` - Get scrap centre's own listings
- `GET /listings/search/` - Search listings with filters

#### Bids (`/api/v1/marketplace/bids/`)
- `GET /` - List user's bids (recycling company)
- `POST /` - Place bid (recycling company)
- `GET /{id}/` - Get bid details
- `PUT /{id}/` - Update bid (before review)
- `DELETE /{id}/` - Withdraw bid
- `GET /listing/{listing_id}/` - Get bids for listing (scrap centre only)
- `POST /{id}/accept/` - Accept bid (scrap centre)
- `POST /{id}/reject/` - Reject bid (scrap centre)

#### Orders (`/api/v1/orders/`)
- `GET /` - List orders (filtered by role)
- `POST /` - Create order from direct listing (recycling company)
- `GET /{id}/` - Get order details
- `PUT /{id}/status/` - Update order status
- `POST /{id}/confirm-payment/` - Confirm payment
- `POST /{id}/cancel/` - Cancel order
- `GET /buyer/` - Orders as buyer (recycling company)
- `GET /seller/` - Orders as seller (scrap centre)

#### Transactions (`/api/v1/transactions/`)
- `GET /customer/` - Customer transaction history
- `GET /business/` - Business transaction history
- `GET /{id}/` - Get transaction details
- `GET /stats/` - Transaction statistics

#### Notifications (`/api/v1/notifications/`)
- `GET /` - List user notifications
- `GET /unread-count/` - Get unread count
- `POST /{id}/mark-read/` - Mark as read
- `POST /mark-all-read/` - Mark all as read
- `DELETE /{id}/` - Delete notification

#### Reviews (`/api/v1/reviews/`)
- `GET /` - List reviews (filtered)
- `POST /` - Create review (customer, after transaction)
- `GET /{id}/` - Get review details
- `GET /business/{business_id}/` - Get reviews for business

#### Complaints (`/api/v1/complaints/`)
- `GET /` - List user's complaints
- `POST /` - Submit complaint
- `GET /{id}/` - Get complaint details
- `PUT /{id}/` - Update complaint (limited)
- `GET /admin/all/` - List all complaints (admin)
- `PUT /admin/{id}/` - Update complaint status (admin)
- `POST /admin/{id}/resolve/` - Resolve complaint (admin)

#### Analytics (`/api/v1/analytics/`)
- `GET /customer/dashboard/` - Customer dashboard stats
- `GET /business/dashboard/` - Business dashboard stats
- `GET /admin/platform/` - Platform-wide analytics (admin)
- `GET /admin/users/` - User statistics (admin)
- `GET /admin/transactions/` - Transaction analytics (admin)

### 4.3 Authentication Flow

1. **Registration:**
   ```
   POST /api/v1/auth/register/
   Body: { email, password, first_name, last_name, role, ... }
   Response: { user, tokens: { access, refresh } }
   ```

2. **Login:**
   ```
   POST /api/v1/auth/login/
   Body: { email, password }
   Response: { user, tokens: { access, refresh } }
   ```

3. **Authenticated Requests:**
   ```
   Headers: { Authorization: "Bearer <access_token>" }
   ```

4. **Token Refresh:**
   ```
   POST /api/v1/auth/refresh/
   Body: { refresh: "<refresh_token>" }
   Response: { access: "<new_access_token>" }
   ```

---

## 5. Frontend Architecture

### 5.1 Directory Structure

```
src/
├── assets/              # Static assets (images, fonts)
├── components/          # Reusable UI components
│   ├── common/         # Buttons, Inputs, Cards, Modals
│   ├── forms/          # Form-specific components
│   ├── layout/         # Header, Footer, Sidebar
│   └── maps/           # Map components
├── features/           # Feature-specific components
│   ├── auth/           # Login, Register components
│   ├── pickups/        # Pickup-related components
│   ├── inventory/      # Inventory components
│   ├── marketplace/    # Marketplace components
│   └── dashboard/      # Dashboard components
├── hooks/              # Custom React hooks
│   ├── useAuth.ts
│   ├── usePickups.ts
│   └── useNotifications.ts
├── layouts/            # Page layouts
│   ├── PublicLayout.tsx
│   ├── DashboardLayout.tsx
│   └── AuthLayout.tsx
├── pages/              # Route pages
│   ├── public/
│   ├── customer/
│   ├── scrap-centre/
│   ├── collector/
│   ├── recycling-company/
│   └── admin/
├── routes/             # Routing configuration
│   ├── AppRoutes.tsx
│   ├── ProtectedRoute.tsx
│   └── RoleRoute.tsx
├── schemas/            # Zod validation schemas
│   ├── authSchemas.ts
│   ├── pickupSchemas.ts
│   └── orderSchemas.ts
├── services/           # API service functions
│   ├── api.ts          # Axios instance
│   ├── authService.ts
│   ├── pickupService.ts
│   └── marketplaceService.ts
├── types/              # TypeScript type definitions
│   ├── user.ts
│   ├── pickup.ts
│   └── marketplace.ts
├── utils/              # Utility functions
│   ├── formatters.ts
│   ├── validators.ts
│   └── constants.ts
├── App.tsx             # Root component
└── main.tsx            # Entry point
```

### 5.2 State Management Strategy

#### React Query for Server State
- API data fetching and caching
- Automatic refetching and invalidation
- Optimistic updates
- Background synchronization

#### React Context for Client State
- Authentication state (user, tokens)
- Theme preferences
- UI state (sidebar open/closed)

#### React Hook Form for Form State
- Form field state
- Validation state
- Submission handling

### 5.3 Routing Structure

```typescript
/ (Public)
├── /login
├── /register
├── /about
├── /how-it-works
├── /categories
├── /contact

/dashboard (Protected, role-based)
├── /customer
│   ├── /overview
│   ├── /create-pickup
│   ├── /pickups
│   ├── /pickups/:id
│   ├── /transactions
│   ├── /nearby-centres
│   └── /profile
├── /scrap-centre
│   ├── /overview
│   ├── /pickups
│   ├── /pickups/:id
│   ├── /collectors
│   ├── /inventory
│   ├── /marketplace
│   ├── /orders
│   └── /profile
├── /collector
│   ├── /pickups
│   ├── /pickups/:id/weighment
│   └── /profile
├── /recycling-company
│   ├── /marketplace
│   ├── /marketplace/:id
│   ├── /bids
│   ├── /orders
│   └── /profile
└── /admin
    ├── /dashboard
    ├── /users
    ├── /businesses
    ├── /businesses/:id/verify
    ├── /categories
    ├── /price-rates
    ├── /pickups
    ├── /orders
    ├── /complaints
    └── /audit-logs
```

### 5.4 Key React Hooks

```typescript
// Authentication
useAuth() - { user, login, logout, register, isAuthenticated }

// Pickups
usePickups() - Query pickup requests
useCreatePickup() - Mutation to create pickup
usePickupDetails(id) - Query single pickup
useAcceptPickup() - Mutation to accept pickup

// Marketplace
useListings(filters) - Query marketplace listings
useCreateListing() - Mutation to create listing
usePlaceBid() - Mutation to place bid
useOrders() - Query orders

// Notifications
useNotifications() - Query notifications
useUnreadCount() - Query unread count
useMarkAsRead() - Mutation to mark read

// Generic
usePagination(queryFn) - Pagination logic
useDebounce(value, delay) - Debounced value
useGeolocation() - Browser geolocation
```

---

## 6. Backend Architecture

### 6.1 Django Apps Structure

```
backend/
├── config/                      # Django project settings
│   ├── settings/
│   │   ├── base.py
│   │   ├── development.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
├── apps/
│   ├── accounts/               # User management
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── permissions.py
│   │   └── urls.py
│   ├── businesses/             # Business management
│   ├── pickups/                # Pickup workflow
│   ├── inventory/              # Inventory management
│   ├── marketplace/            # Listings, bids, orders
│   ├── payments/               # Payment records
│   ├── notifications/          # Notification system
│   ├── reviews/                # Reviews and ratings
│   ├── complaints/             # Complaint management
│   └── analytics/              # Analytics and reporting
├── core/                       # Shared utilities
│   ├── permissions.py
│   ├── pagination.py
│   ├── exceptions.py
│   └── utils.py
├── manage.py
└── requirements.txt
```

### 6.2 Permission Classes

```python
# Custom permissions
class IsCustomer(BasePermission)
class IsScrapCentre(BasePermission)
class IsCollector(BasePermission)
class IsRecyclingCompany(BasePermission)
class IsAdmin(BasePermission)
class IsBusinessOwner(BasePermission)
class IsObjectOwner(BasePermission)
class IsVerifiedBusiness(BasePermission)
```

### 6.3 Serializer Pattern

```python
# Read serializer (detailed)
class PickupRequestDetailSerializer(serializers.ModelSerializer):
    customer = UserSerializer(read_only=True)
    items = PickupItemSerializer(many=True, read_only=True)
    # Include all related data

# Write serializer (create/update)
class PickupRequestCreateSerializer(serializers.ModelSerializer):
    items = PickupItemCreateSerializer(many=True)
    # Nested write operations

# List serializer (minimal)
class PickupRequestListSerializer(serializers.ModelSerializer):
    # Only essential fields for list views
```

### 6.4 Key Business Logic

#### Pickup Workflow Logic
```python
# pickups/services.py

def accept_pickup_request(pickup_id, scrap_centre_id, user):
    # Validate scrap centre ownership
    # Update status to ACCEPTED
    # Create notification for customer
    # Return updated pickup

def assign_collector(pickup_id, collector_id, assigner):
    # Validate collector belongs to scrap centre
    # Create PickupAssignment
    # Update pickup status
    # Create notification for collector
    # Return assignment

def submit_weighment(assignment_id, weighment_data, collector):
    # Validate collector authorization
    # Create WeighmentRecords
    # Calculate prices using current rates
    # Update pickup status to AWAITING_CUSTOMER_APPROVAL
    # Create notification for customer
    # Return weighment records

def approve_transaction(pickup_id, customer):
    # Validate customer authorization
    # Create CustomerTransaction
    # Update pickup status to COMPLETED
    # Create/update InventoryLot
    # Create notifications
    # Return transaction
```

#### Inventory Reservation Logic
```python
# marketplace/services.py

@transaction.atomic
def place_order(listing_id, quantity, buyer):
    # Lock inventory lot (select_for_update)
    # Validate available quantity
    # Create RecyclingOrder
    # Create InventoryReservation
    # Update inventory lot status
    # Create notification for seller
    # Return order

@transaction.atomic
def accept_bid(bid_id, scrap_centre):
    # Validate bid belongs to listing owned by scrap centre
    # Lock inventory lot
    # Validate inventory still available
    # Create RecyclingOrder from bid
    # Create InventoryReservation
    # Update bid status to ACCEPTED
    # Create notification for bidder
    # Return order
```

---

## 7. Security Architecture

### 7.1 Authentication Security

- **Password Hashing:** Django's PBKDF2 with SHA256
- **JWT Tokens:**
  - Access Token: Short-lived (15 minutes)
  - Refresh Token: Longer-lived (7 days)
  - Stored securely in httpOnly cookies or secure storage
- **Token Blacklisting:** Optional, for logout functionality

### 7.2 Authorization Strategy

1. **Role-Based Access Control (RBAC)**
   - Enforced at view level with permission classes
   - Enforced at object level for ownership checks

2. **Object-Level Permissions**
   ```python
   # Example: Only pickup owner or assigned centre can view
   if not (request.user == pickup.customer or 
           request.user.business == pickup.scrap_centre.owner):
       raise PermissionDenied
   ```

3. **Business Verification Checks**
   ```python
   # Only verified businesses can operate
   if listing.scrap_centre.verification_status != 'APPROVED':
       raise ValidationError("Business not verified")
   ```

### 7.3 Input Validation

- **Django REST Framework Serializers:** Field-level validation
- **Custom Validators:** Business logic validation
- **Database Constraints:** Enforce at DB level
- **File Upload Validation:**
  - File type whitelist (images, PDFs)
  - File size limits
  - Virus scanning (optional, with third-party service)

### 7.4 API Security

- **CORS:** Configured with specific allowed origins
- **CSRF:** Django's CSRF middleware for session-based endpoints
- **Rate Limiting:** django-ratelimit on sensitive endpoints
- **SQL Injection:** Protected by Django ORM
- **XSS:** React's default escaping, DRF's safe rendering

### 7.5 Data Privacy

- **Sensitive Data Protection:**
  - Customer addresses visible only to assigned collectors
  - Bid amounts private to bidder and listing owner
  - Business documents accessible only to owner and admin
- **Audit Logging:** All sensitive operations logged
- **Data Encryption:** HTTPS in transit, at-rest encryption via cloud provider

---

## 8. Deployment Architecture

### 8.1 Local Development (Docker Compose)

```yaml
services:
  frontend:
    build: ./frontend
    ports: ["5173:5173"]
    environment:
      - VITE_API_BASE_URL=http://localhost:8000
  
  backend:
    build: ./backend
    ports: ["8000:8000"]
    depends_on: [db, redis]
    environment:
      - DATABASE_URL=postgresql://...
      - REDIS_URL=redis://redis:6379
  
  db:
    image: postgres:15
    volumes: [postgres_data:/var/lib/postgresql/data]
  
  redis:
    image: redis:7-alpine
```

### 8.2 Production Deployment

#### Frontend (Vercel)
```json
// vercel.json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/" }
  ],
  "env": {
    "VITE_API_BASE_URL": "https://api.scrapmitra.com"
  }
}
```

#### Backend (Render/Railway)
- **Runtime:** Python 3.11+
- **Web Server:** Gunicorn with multiple workers
- **Database:** Managed PostgreSQL
- **Environment Variables:**
  - `SECRET_KEY`
  - `DATABASE_URL`
  - `ALLOWED_HOSTS`
  - `CORS_ALLOWED_ORIGINS`
  - `CLOUDINARY_URL`
  - `DEBUG=False`

#### Media Storage (Cloudinary)
- Image and document uploads
- Automatic optimization
- CDN delivery

### 8.3 CI/CD Pipeline (Optional)

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test-backend:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Setup Python
      - Install dependencies
      - Run tests
  
  deploy-frontend:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Deploy to Vercel
  
  deploy-backend:
    runs-on: ubuntu-latest
    needs: test-backend
    steps:
      - Checkout code
      - Deploy to Render/Railway
```

---

## 9. Performance Considerations

### 9.1 Database Optimization

- **Indexes:** On frequently queried fields (see section 3.7)
- **Select Related / Prefetch Related:** Reduce N+1 queries
- **Connection Pooling:** PgBouncer for production
- **Query Optimization:** Use Django Debug Toolbar in development

### 9.2 Caching Strategy

- **Redis Caching:**
  - Scrap category list (rarely changes)
  - Current price rates (changes infrequently)
  - Business verification status
- **Frontend Caching:**
  - React Query default caching
  - Browser caching for static assets
  - Service Worker (optional PWA feature)

### 9.3 Frontend Performance

- **Code Splitting:** Dynamic imports for routes
- **Lazy Loading:** Images and heavy components
- **Tree Shaking:** Vite automatically removes unused code
- **Asset Optimization:** Image compression, Cloudinary transforms
- **Bundle Analysis:** vite-bundle-visualizer

---

## 10. Testing Strategy

### 10.1 Backend Testing

```python
# tests/test_pickup_workflow.py
class PickupWorkflowTestCase(TestCase):
    def test_customer_creates_pickup_request(self):
        # Test pickup creation
    
    def test_scrap_centre_accepts_request(self):
        # Test acceptance logic
    
    def test_collector_submits_weighment(self):
        # Test weighment submission
    
    def test_customer_approves_transaction(self):
        # Test transaction completion and inventory update
    
    def test_unauthorized_access_denied(self):
        # Test permission enforcement
```

### 10.2 Frontend Testing

- **Component Tests:** React Testing Library
- **E2E Tests:** Playwright or Cypress (optional)
- **Manual Testing:** Comprehensive manual testing checklist

### 10.3 Test Coverage Goals

- Backend: Minimum 70% code coverage
- Critical paths: 100% coverage
  - Authentication
  - Pickup workflow
  - Order placement
  - Inventory reservation

---

## 11. Monitoring and Logging

### 11.1 Backend Logging

```python
# settings.py
LOGGING = {
    'version': 1,
    'handlers': {
        'file': {
            'class': 'logging.FileHandler',
            'filename': 'logs/django.log',
        },
    },
    'loggers': {
        'django': {'handlers': ['file'], 'level': 'INFO'},
        'apps': {'handlers': ['file'], 'level': 'DEBUG'},
    },
}
```

### 11.2 Error Tracking

- **Sentry Integration:** Capture exceptions in production
- **Custom Error Pages:** User-friendly error messages
- **Health Check Endpoint:** `/api/v1/health/` for uptime monitoring

### 11.3 Analytics

- **Business Metrics:**
  - Total pickups per day/week/month
  - Average transaction value
  - Business verification rate
  - Order completion rate
- **Technical Metrics:**
  - API response times
  - Error rates
  - Database query performance

---

## 12. Future Enhancements

### Phase 2 Features
1. Real-time chat system
2. Push notifications (FCM)
3. SMS notifications for critical updates
4. Advanced analytics dashboards
5. Mobile apps (React Native)

### Phase 3 Features
1. AI-based scrap quality assessment from photos
2. Dynamic pricing based on market trends
3. Integration with logistics providers
4. Carbon footprint tracking
5. Government compliance reporting

### Payment Gateway Integration
1. Razorpay integration for online payments
2. Automatic payment reconciliation
3. Refund processing
4. Payment analytics

---

## 13. Conclusion

This design document provides a comprehensive blueprint for building ScrapMitra. The architecture emphasizes:

- **Modularity:** Clear separation between frontend and backend
- **Scalability:** Stateless backend, independent scaling
- **Security:** Multi-layer security from authentication to data privacy
- **Maintainability:** Clean code organization, comprehensive documentation
- **User Experience:** Responsive design, real-time updates, intuitive workflows

All technology choices align with the strict requirements: React/TypeScript/Vite for frontend, Django/DRF/PostgreSQL for backend, independent deployment on Vercel and Render/Railway.

---

**Document Version:** 1.0  
**Last Updated:** 2025  
**Status:** Approved for Implementation
