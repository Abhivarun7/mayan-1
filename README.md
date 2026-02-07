# Mayan Platform - Flexible Database Schema Design

## 🎯 Core Principle: Multi-Tenant, Multi-Purpose Schema
This schema is designed as a **skeleton framework** that can handle:
- Hotels
- Function Halls
- Homestays
- Resorts
- Banquet Halls
- Any venue type you can imagine

**The same tables accommodate all business types through flexible design patterns.**

---

## 📊 DATABASE OVERVIEW

### Total Tables: 28
1. **User Management** (3 tables)
2. **Property Management** (7 tables)
3. **Service Providers** (6 tables)
4. **Booking Management** (3 tables)
5. **Payments & Finance** (3 tables)
6. **Reviews & Ratings** (2 tables)
7. **Analytics** (1 table)
8. **Communications** (1 table)
9. **System Config** (1 table)

---

## 1. USER MANAGEMENT TABLES

### 1.1 `users` - Core User Table
**Purpose**: Single table for ALL user types (customers, owners, service providers, admins)

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100),
    profile_photo_url VARCHAR(500),
    date_of_birth DATE,
    gender ENUM('male', 'female', 'other'),
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    email_verified_at TIMESTAMP NULL,
    phone_verified_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    last_login_at TIMESTAMP NULL,
    
    INDEX idx_email (email),
    INDEX idx_phone (phone),
    INDEX idx_active (is_active)
);
```

**Key Design Decision**: One user can have multiple roles (owner + service provider + customer)

---

### 1.2 `user_roles` - Role Assignment
**Purpose**: Links users to their roles with entity association

```sql
CREATE TABLE user_roles (
    user_role_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    role_type ENUM(
        'super_admin',
        'admin',
        'property_owner',
        'property_manager',
        'service_provider',
        'customer'
    ) NOT NULL,
    entity_id BIGINT NULL, -- Links to property_id or provider_id
    entity_type ENUM('property', 'service') NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    INDEX idx_user_role (user_id, role_type),
    INDEX idx_entity (entity_id, entity_type)
);
```

**Example Usage**:
```
User ID 123:
- Role: property_owner, entity_id: 456 (property_id), entity_type: 'property'
- Role: service_provider, entity_id: 789 (provider_id), entity_type: 'service'
- Role: customer
```

---

### 1.3 `user_addresses` - Multiple Addresses
```sql
CREATE TABLE user_addresses (
    address_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    address_type ENUM('home', 'work', 'billing', 'shipping') DEFAULT 'home',
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    country VARCHAR(100) NOT NULL DEFAULT 'India',
    pincode VARCHAR(20) NOT NULL,
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    INDEX idx_user (user_id)
);
```

---

## 2. PROPERTY MANAGEMENT TABLES

### 2.1 `property_types` - Business Type Master
**Purpose**: Define what kinds of properties the platform supports

```sql
CREATE TABLE property_types (
    property_type_id INT PRIMARY KEY AUTO_INCREMENT,
    type_name VARCHAR(100) NOT NULL UNIQUE,
    type_slug VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    icon_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Pre-populate with common types
INSERT INTO property_types (type_name, type_slug) VALUES
('Function Hall', 'function_hall'),
('Hotel', 'hotel'),
('Homestay', 'homestay'),
('Resort', 'resort'),
('Banquet Hall', 'banquet_hall'),
('Community Center', 'community_center');
```

**Scalability**: Add new types anytime without schema changes!

---

### 2.2 `properties` - The Universal Venue Table
**Purpose**: ONE table for all venue types (hotels, halls, homestays, etc.)

```sql
CREATE TABLE properties (
    property_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    property_type_id INT NOT NULL,
    owner_user_id BIGINT NOT NULL,
    
    -- Basic Details
    property_name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    
    -- Location (MANDATORY per PRD)
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    country VARCHAR(100) DEFAULT 'India',
    pincode VARCHAR(20) NOT NULL,
    
    -- Capacity
    max_guests INT,
    seating_capacity INT,
    standing_capacity INT,
    
    -- Flexible Pricing (accommodates all business models)
    base_price_12hrs DECIMAL(10, 2), -- For function halls
    base_price_24hrs DECIMAL(10, 2), -- For function halls/full day
    price_per_night DECIMAL(10, 2),  -- For hotels/homestays/resorts
    price_per_hour DECIMAL(10, 2),   -- Hourly booking option
    weekend_multiplier DECIMAL(3, 2) DEFAULT 1.00,
    peak_season_multiplier DECIMAL(3, 2) DEFAULT 1.00,
    security_deposit DECIMAL(10, 2) DEFAULT 0,
    
    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    verification_status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
    
    -- Ratings
    average_rating DECIMAL(2, 1) DEFAULT 0.0,
    total_reviews INT DEFAULT 0,
    
    -- Metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    published_at TIMESTAMP NULL,
    
    FOREIGN KEY (property_type_id) REFERENCES property_types(property_type_id),
    FOREIGN KEY (owner_user_id) REFERENCES users(user_id),
    
    INDEX idx_location (latitude, longitude),
    INDEX idx_city_state (city, state),
    INDEX idx_type (property_type_id),
    INDEX idx_active (is_active),
    INDEX idx_owner (owner_user_id),
    FULLTEXT idx_search (property_name, description)
);
```

**Why This Works**:
- Function Hall? Uses `base_price_12hrs` and `base_price_24hrs`
- Hotel? Uses `price_per_night`
- Co-working space? Uses `price_per_hour`
- ALL in one table!

---

### 2.3 `property_media` - Images & Videos
**Purpose**: Portfolio gallery for each property (minimum 5, maximum 20 photos per PRD)

```sql
CREATE TABLE property_media (
    media_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    property_id BIGINT NOT NULL,
    media_type ENUM('image', 'video') NOT NULL,
    media_url VARCHAR(500) NOT NULL,
    thumbnail_url VARCHAR(500),
    title VARCHAR(255),
    description TEXT,
    display_order INT DEFAULT 0,
    is_cover BOOLEAN DEFAULT FALSE, -- Main cover image
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (property_id) REFERENCES properties(property_id) ON DELETE CASCADE,
    INDEX idx_property (property_id),
    INDEX idx_cover (property_id, is_cover)
);
```

---

### 2.4 `amenities` - Master Amenities List
```sql
CREATE TABLE amenities (
    amenity_id INT PRIMARY KEY AUTO_INCREMENT,
    amenity_name VARCHAR(100) NOT NULL,
    amenity_slug VARCHAR(100) NOT NULL UNIQUE,
    category ENUM('basic', 'room', 'safety', 'accessibility', 'entertainment', 'business', 'outdoor') DEFAULT 'basic',
    icon_name VARCHAR(100),
    is_active BOOLEAN DEFAULT TRUE
);

-- Pre-populate from PRD requirements
INSERT INTO amenities (amenity_name, amenity_slug, category) VALUES
('Air Conditioning', 'ac', 'basic'),
('Parking', 'parking', 'basic'),
('WiFi', 'wifi', 'basic'),
('Generator Backup', 'generator', 'safety'),
('Sound System', 'sound_system', 'entertainment'),
('Stage', 'stage', 'entertainment'),
('Kitchen', 'kitchen', 'basic'),
('Dining Area', 'dining_area', 'basic'),
('Restrooms', 'restrooms', 'basic'),
('Green Room', 'green_room', 'entertainment'),
('Swimming Pool', 'pool', 'outdoor'),
('Gym', 'gym', 'entertainment');
```

---

### 2.5 `property_amenity_mapping` - Link Properties to Amenities
**Purpose**: Many-to-many relationship with additional details

```sql
CREATE TABLE property_amenity_mapping (
    mapping_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    property_id BIGINT NOT NULL,
    amenity_id INT NOT NULL,
    quantity INT DEFAULT 1, -- e.g., 2 restrooms, 50 parking spaces
    additional_details TEXT, -- e.g., "AC in all rooms", "Valet parking available"
    is_chargeable BOOLEAN DEFAULT FALSE,
    charge_amount DECIMAL(10, 2),
    
    FOREIGN KEY (property_id) REFERENCES properties(property_id) ON DELETE CASCADE,
    FOREIGN KEY (amenity_id) REFERENCES amenities(amenity_id),
    UNIQUE KEY unique_property_amenity (property_id, amenity_id),
    INDEX idx_property (property_id)
);
```

---

### 2.6 `property_rooms` - For Multi-Room Properties
**Purpose**: Hotels/Homestays with different room types

```sql
CREATE TABLE property_rooms (
    room_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    property_id BIGINT NOT NULL,
    room_type_name VARCHAR(100) NOT NULL, -- 'Deluxe', 'Suite', 'Standard', 'AC Room', etc.
    room_count INT NOT NULL DEFAULT 1,
    max_occupancy INT NOT NULL,
    base_price DECIMAL(10, 2) NOT NULL,
    description TEXT,
    size_sqft INT,
    bed_configuration VARCHAR(100), -- 'King', 'Twin', '2 Queens', etc.
    
    FOREIGN KEY (property_id) REFERENCES properties(property_id) ON DELETE CASCADE,
    INDEX idx_property (property_id)
);
```

**Usage**:
- Function Hall? No rooms needed (room_count = 0)
- Hotel with 10 Deluxe rooms? room_count = 10
- Homestay with 3 different room types? 3 rows in this table

---

### 2.7 `property_availability` - Calendar Management
**Purpose**: Track available/blocked dates

```sql
CREATE TABLE property_availability (
    availability_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    property_id BIGINT NOT NULL,
    room_id BIGINT NULL, -- NULL for function halls, specific for hotels
    date DATE NOT NULL,
    is_available BOOLEAN DEFAULT TRUE,
    available_count INT DEFAULT 1, -- For hotels with multiple rooms
    blocked_reason ENUM('booked', 'maintenance', 'owner_block', 'holiday') NULL,
    special_price DECIMAL(10, 2) NULL, -- Override base price for this date
    
    FOREIGN KEY (property_id) REFERENCES properties(property_id) ON DELETE CASCADE,
    FOREIGN KEY (room_id) REFERENCES property_rooms(room_id) ON DELETE CASCADE,
    UNIQUE KEY unique_property_date (property_id, room_id, date),
    INDEX idx_date_range (property_id, date)
);
```

---

## 3. SERVICE PROVIDER TABLES

### 3.1 `service_categories` - Service Types Master
```sql
CREATE TABLE service_categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(100) NOT NULL UNIQUE,
    category_slug VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    icon_url VARCHAR(500),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Pre-populate from PRD
INSERT INTO service_categories (category_name, category_slug) VALUES
('Photography', 'photography'),
('Videography', 'videography'),
('Poojari/Priest', 'poojari'),
('Makeup Artist', 'makeup'),
('Mehendi Artist', 'mehendi'),
('Decoration', 'decoration'),
('Catering', 'catering'),
('Tent House', 'tent_house'),
('DJ/Music', 'dj_music'),
('Event Planning', 'event_planning');
```

---

### 3.2 `service_providers` - Service Provider Profiles
```sql
CREATE TABLE service_providers (
    provider_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    category_id INT NOT NULL,
    business_name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    
    -- Location
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    service_radius_km INT DEFAULT 50, -- How far they'll travel
    
    -- Professional Details (from PRD)
    years_of_experience INT,
    certifications TEXT,
    languages_known VARCHAR(255), -- Comma-separated (for Poojari)
    
    -- Ratings
    average_rating DECIMAL(2, 1) DEFAULT 0.0,
    total_reviews INT DEFAULT 0,
    
    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    verification_status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES service_categories(category_id),
    
    INDEX idx_category (category_id),
    INDEX idx_location (city, state),
    INDEX idx_user (user_id),
    FULLTEXT idx_search (business_name, description)
);
```

---

### 3.3 `service_provider_media` - Portfolio
```sql
CREATE TABLE service_provider_media (
    media_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    provider_id BIGINT NOT NULL,
    media_type ENUM('image', 'video') NOT NULL,
    media_url VARCHAR(500) NOT NULL,
    thumbnail_url VARCHAR(500),
    title VARCHAR(255),
    description TEXT,
    display_order INT DEFAULT 0,
    is_cover BOOLEAN DEFAULT FALSE,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (provider_id) REFERENCES service_providers(provider_id) ON DELETE CASCADE,
    INDEX idx_provider (provider_id)
);
```

---

### 3.4 `service_packages` - Service Pricing
```sql
CREATE TABLE service_packages (
    package_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    provider_id BIGINT NOT NULL,
    package_name VARCHAR(255) NOT NULL,
    package_type ENUM('basic', 'standard', 'premium', 'custom') DEFAULT 'basic',
    description TEXT,
    base_price DECIMAL(10, 2) NOT NULL,
    duration_hours INT, -- For time-based services
    
    -- Service-specific fields (flexible)
    guest_count_min INT, -- For catering
    guest_count_max INT,
    price_per_plate DECIMAL(10, 2), -- For catering
    
    -- Inclusions
    inclusions JSON, -- Flexible field for what's included
    /*
    Example JSON structure:
    {
        "photos_count": 500,
        "albums": 2,
        "edited_photos": 200,
        "videographer": true,
        "drone_shots": false
    }
    */
    
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (provider_id) REFERENCES service_providers(provider_id) ON DELETE CASCADE,
    INDEX idx_provider (provider_id)
);
```

---

### 3.5 `service_menu_items` - Catering Menus
**Purpose**: Specific for caterers to list individual dishes

```sql
CREATE TABLE service_menu_items (
    item_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    provider_id BIGINT NOT NULL,
    package_id BIGINT NULL, -- Can be part of a package
    item_name VARCHAR(255) NOT NULL,
    category ENUM('appetizer', 'main_course', 'dessert', 'beverage', 'special') NOT NULL,
    food_type ENUM('veg', 'non_veg', 'vegan', 'jain') NOT NULL,
    price_per_plate DECIMAL(10, 2),
    description TEXT,
    image_url VARCHAR(500),
    is_available BOOLEAN DEFAULT TRUE,
    
    FOREIGN KEY (provider_id) REFERENCES service_providers(provider_id) ON DELETE CASCADE,
    FOREIGN KEY (package_id) REFERENCES service_packages(package_id) ON DELETE SET NULL,
    INDEX idx_provider (provider_id),
    INDEX idx_food_type (food_type)
);
```

---

### 3.6 `service_availability` - Service Provider Calendar
```sql
CREATE TABLE service_availability (
    availability_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    provider_id BIGINT NOT NULL,
    date DATE NOT NULL,
    is_available BOOLEAN DEFAULT TRUE,
    blocked_reason ENUM('booked', 'personal', 'holiday') NULL,
    max_bookings_per_day INT DEFAULT 1,
    current_bookings INT DEFAULT 0,
    
    FOREIGN KEY (provider_id) REFERENCES service_providers(provider_id) ON DELETE CASCADE,
    UNIQUE KEY unique_provider_date (provider_id, date),
    INDEX idx_date_range (provider_id, date)
);
```

---

## 4. BOOKING MANAGEMENT TABLES

### 4.1 `bookings` - Main Booking Table
**Purpose**: Handles ALL types of bookings (property, service, combined)

```sql
CREATE TABLE bookings (
    booking_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    booking_reference VARCHAR(50) UNIQUE NOT NULL, -- e.g., 'MAYAN-2026-001234'
    
    -- Customer Details
    user_id BIGINT NOT NULL,
    customer_name VARCHAR(255) NOT NULL,
    customer_email VARCHAR(255) NOT NULL,
    customer_phone VARCHAR(20) NOT NULL,
    
    -- Booking Type
    booking_type ENUM('property', 'service', 'combined') NOT NULL,
    
    -- Property Booking (if applicable)
    property_id BIGINT NULL,
    room_id BIGINT NULL, -- For hotels
    check_in_date DATE,
    check_out_date DATE,
    check_in_time TIME,
    check_out_time TIME,
    
    -- Guest Details
    number_of_guests INT,
    number_of_rooms INT DEFAULT 1,
    
    -- Event Details (for function halls)
    event_type VARCHAR(100), -- 'wedding', 'birthday', 'corporate', etc.
    event_name VARCHAR(255),
    
    -- Pricing
    base_amount DECIMAL(10, 2) NOT NULL,
    service_charges DECIMAL(10, 2) DEFAULT 0,
    tax_amount DECIMAL(10, 2) DEFAULT 0,
    discount_amount DECIMAL(10, 2) DEFAULT 0,
    total_amount DECIMAL(10, 2) NOT NULL,
    security_deposit DECIMAL(10, 2) DEFAULT 0,
    
    -- Booking Status
    booking_status ENUM(
        'pending',
        'confirmed',
        'checked_in',
        'checked_out',
        'completed',
        'cancelled',
        'refunded'
    ) DEFAULT 'pending',
    
    -- Entry Type (from PRD)
    entry_type ENUM('online', 'manual') DEFAULT 'online',
    entered_by_user_id BIGINT NULL, -- For manual entries by manager/owner
    
    -- Special Requests
    special_requests TEXT,
    
    -- Timestamps
    booking_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    confirmed_at TIMESTAMP NULL,
    cancelled_at TIMESTAMP NULL,
    cancellation_reason TEXT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (property_id) REFERENCES properties(property_id) ON DELETE SET NULL,
    FOREIGN KEY (room_id) REFERENCES property_rooms(room_id) ON DELETE SET NULL,
    FOREIGN KEY (entered_by_user_id) REFERENCES users(user_id),
    
    INDEX idx_user (user_id),
    INDEX idx_property (property_id),
    INDEX idx_dates (check_in_date, check_out_date),
    INDEX idx_status (booking_status),
    INDEX idx_reference (booking_reference)
);
```

---

### 4.2 `booking_services` - Services Added to Bookings
**Purpose**: Links bookings to service providers (photographer, decorator, etc.)

```sql
CREATE TABLE booking_services (
    booking_service_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    booking_id BIGINT NOT NULL,
    provider_id BIGINT NOT NULL,
    package_id BIGINT NULL,
    
    service_date DATE NOT NULL,
    service_start_time TIME,
    service_duration_hours INT,
    
    -- Pricing
    base_price DECIMAL(10, 2) NOT NULL,
    additional_charges DECIMAL(10, 2) DEFAULT 0,
    total_price DECIMAL(10, 2) NOT NULL,
    
    -- Status (per PRD workflow)
    service_status ENUM('pending', 'accepted', 'rejected', 'completed', 'cancelled') DEFAULT 'pending',
    provider_notes TEXT,
    
    accepted_at TIMESTAMP NULL,
    rejected_at TIMESTAMP NULL,
    completed_at TIMESTAMP NULL,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (booking_id) REFERENCES bookings(booking_id) ON DELETE CASCADE,
    FOREIGN KEY (provider_id) REFERENCES service_providers(provider_id),
    FOREIGN KEY (package_id) REFERENCES service_packages(package_id) ON DELETE SET NULL,
    
    INDEX idx_booking (booking_id),
    INDEX idx_provider (provider_id),
    INDEX idx_date (service_date)
);
```

---

### 4.3 `booking_catering` - Detailed Catering Orders
**Purpose**: Track individual menu items in catering orders

```sql
CREATE TABLE booking_catering (
    booking_catering_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    booking_service_id BIGINT NOT NULL,
    item_id BIGINT NOT NULL,
    quantity INT NOT NULL, -- Number of plates
    price_per_plate DECIMAL(10, 2) NOT NULL,
    total_price DECIMAL(10, 2) NOT NULL,
    
    FOREIGN KEY (booking_service_id) REFERENCES booking_services(booking_service_id) ON DELETE CASCADE,
    FOREIGN KEY (item_id) REFERENCES service_menu_items(item_id),
    
    INDEX idx_booking_service (booking_service_id)
);
```

---

## 5. PAYMENT & FINANCIAL TABLES

### 5.1 `payments` - Payment Transactions
```sql
CREATE TABLE payments (
    payment_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    booking_id BIGINT NOT NULL,
    
    -- Payment Details
    payment_reference VARCHAR(100) UNIQUE NOT NULL,
    payment_gateway ENUM('razorpay', 'paytm', 'phonepe', 'stripe', 'cash', 'bank_transfer') NOT NULL,
    gateway_transaction_id VARCHAR(255),
    
    -- Amount
    amount DECIMAL(10, 2) NOT NULL,
    payment_type ENUM('booking', 'security_deposit', 'additional_charges', 'refund') DEFAULT 'booking',
    
    -- Status
    payment_status ENUM('pending', 'processing', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    
    -- Metadata
    payment_method VARCHAR(50), -- 'upi', 'card', 'netbanking', etc.
    gateway_response JSON, -- Store complete gateway response
    
    -- Timestamps
    payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP NULL,
    failed_at TIMESTAMP NULL,
    failure_reason TEXT,
    
    FOREIGN KEY (booking_id) REFERENCES bookings(booking_id),
    INDEX idx_booking (booking_id),
    INDEX idx_status (payment_status),
    INDEX idx_reference (payment_reference)
);
```

---

### 5.2 `refunds` - Refund Tracking
```sql
CREATE TABLE refunds (
    refund_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    booking_id BIGINT NOT NULL,
    payment_id BIGINT NOT NULL,
    
    -- Refund Details
    refund_reference VARCHAR(100) UNIQUE NOT NULL,
    refund_amount DECIMAL(10, 2) NOT NULL,
    refund_reason TEXT,
    
    -- Policy
    cancellation_policy_applied VARCHAR(100),
    deduction_amount DECIMAL(10, 2) DEFAULT 0,
    deduction_reason TEXT,
    
    -- Status
    refund_status ENUM('pending', 'processing', 'completed', 'failed') DEFAULT 'pending',
    
    -- Processing
    processed_by_user_id BIGINT NULL,
    gateway_refund_id VARCHAR(255),
    
    -- Timestamps
    requested_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    processed_at TIMESTAMP NULL,
    completed_at TIMESTAMP NULL,
    
    FOREIGN KEY (booking_id) REFERENCES bookings(booking_id),
    FOREIGN KEY (payment_id) REFERENCES payments(payment_id),
    FOREIGN KEY (processed_by_user_id) REFERENCES users(user_id),
    
    INDEX idx_booking (booking_id),
    INDEX idx_status (refund_status)
);
```

---

### 5.3 `cancellation_policies` - Flexible Cancellation Rules
```sql
CREATE TABLE cancellation_policies (
    policy_id INT PRIMARY KEY AUTO_INCREMENT,
    policy_name VARCHAR(100) NOT NULL,
    entity_type ENUM('property', 'service') NOT NULL,
    entity_id BIGINT NOT NULL, -- property_id or provider_id
    
    -- Policy Rules (stored as JSON for flexibility)
    policy_rules JSON,
    /*
    Example JSON:
    [
        {"days_before": 30, "refund_percent": 100},
        {"days_before": 15, "refund_percent": 50},
        {"days_before": 7, "refund_percent": 25},
        {"days_before": 0, "refund_percent": 0}
    ]
    */
    
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_entity (entity_type, entity_id)
);
```

---

## 6. REVIEWS & RATINGS

### 6.1 `reviews` - Customer Reviews
```sql
CREATE TABLE reviews (
    review_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    booking_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    
    -- Review Target
    entity_type ENUM('property', 'service') NOT NULL,
    entity_id BIGINT NOT NULL, -- property_id or provider_id
    
    -- Ratings (1-5 scale)
    overall_rating DECIMAL(2, 1) NOT NULL,
    cleanliness_rating DECIMAL(2, 1),
    service_rating DECIMAL(2, 1),
    value_rating DECIMAL(2, 1),
    location_rating DECIMAL(2, 1),
    
    -- Review Content
    title VARCHAR(255),
    review_text TEXT,
    
    -- Media
    has_photos BOOLEAN DEFAULT FALSE,
    
    -- Status
    is_verified BOOLEAN DEFAULT FALSE, -- Verified booking
    is_approved BOOLEAN DEFAULT TRUE,
    is_flagged BOOLEAN DEFAULT FALSE,
    
    -- Response
    owner_response TEXT,
    responded_at TIMESTAMP NULL,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (booking_id) REFERENCES bookings(booking_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    
    INDEX idx_entity (entity_type, entity_id),
    INDEX idx_user (user_id),
    INDEX idx_rating (overall_rating),
    INDEX idx_approved (is_approved)
);
```

---

### 6.2 `review_media` - Review Photos/Videos
```sql
CREATE TABLE review_media (
    media_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    review_id BIGINT NOT NULL,
    media_type ENUM('image', 'video') NOT NULL,
    media_url VARCHAR(500) NOT NULL,
    thumbnail_url VARCHAR(500),
    display_order INT DEFAULT 0,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (review_id) REFERENCES reviews(review_id) ON DELETE CASCADE,
    INDEX idx_review (review_id)
);
```

---

## 7. ANALYTICS & REPORTING

### 7.1 `revenue_tracking` - Daily Revenue Aggregation
```sql
CREATE TABLE revenue_tracking (
    revenue_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    
    -- Entity
    entity_type ENUM('property', 'service', 'platform') NOT NULL,
    entity_id BIGINT NULL,
    
    -- Date
    revenue_date DATE NOT NULL,
    
    -- Metrics (from PRD analytics requirements)
    total_bookings INT DEFAULT 0,
    completed_bookings INT DEFAULT 0,
    cancelled_bookings INT DEFAULT 0,
    total_revenue DECIMAL(12, 2) DEFAULT 0,
    platform_commission DECIMAL(12, 2) DEFAULT 0,
    net_revenue DECIMAL(12, 2) DEFAULT 0,
    
    -- Refunds
    total_refunds DECIMAL(12, 2) DEFAULT 0,
    
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    UNIQUE KEY unique_entity_date (entity_type, entity_id, revenue_date),
    INDEX idx_date (revenue_date),
    INDEX idx_entity (entity_type, entity_id)
);
```

**Updates via daily cron job or trigger**

---

## 8. NOTIFICATIONS

### 8.1 `notifications` - In-App Notifications
```sql
CREATE TABLE notifications (
    notification_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    
    notification_type ENUM(
        'booking_confirmation',
        'booking_cancellation',
        'payment_success',
        'payment_failure',
        'review_received',
        'service_request',
        'reminder'
    ) NOT NULL,
    
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    
    -- Related Entity
    entity_type VARCHAR(50),
    entity_id BIGINT,
    
    is_read BOOLEAN DEFAULT FALSE,
    read_at TIMESTAMP NULL,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    INDEX idx_user_unread (user_id, is_read),
    INDEX idx_created (created_at)
);
```

---

## 9. SYSTEM CONFIGURATION

### 9.1 `system_settings` - Platform Settings
```sql
CREATE TABLE system_settings (
    setting_id INT PRIMARY KEY AUTO_INCREMENT,
    setting_key VARCHAR(100) UNIQUE NOT NULL,
    setting_value TEXT,
    setting_type ENUM('string', 'number', 'boolean', 'json') DEFAULT 'string',
    description TEXT,
    is_public BOOLEAN DEFAULT FALSE, -- Can be accessed by frontend
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Pre-populate
INSERT INTO system_settings (setting_key, setting_value, setting_type, description) VALUES
('platform_commission_percent', '10', 'number', 'Platform commission percentage'),
('tax_gst_percent', '18', 'number', 'GST tax percentage'),
('booking_advance_payment_percent', '30', 'number', 'Minimum advance payment percentage'),
('max_photos_per_property', '20', 'number', 'Maximum photos per property'),
('min_photos_per_property', '5', 'number', 'Minimum photos per property');
```

---

## 🎯 KEY DESIGN PRINCIPLES

### 1. **Skeleton Flexibility**
- Same tables work for hotels, function halls, homestays
- Just change `property_type_id` - no schema changes needed
- Add new business types by inserting into `property_types`

### 2. **Role-Based Access Control**
```
One user can be:
- Property owner of Hotel A
- Manager of Function Hall B
- Photographer service provider
- Regular customer
All managed through user_roles table!
```

### 3. **Universal Booking System**
```
booking_type = 'combined'
├── Property: Grand Palace Function Hall
└── Services:
    ├── Photography Package
    ├── Decoration
    └── Catering (200 plates)
```

### 4. **Flexible Pricing Models**
- **Function Hall**: Uses base_price_12hrs, base_price_24hrs
- **Hotel**: Uses price_per_night
- **Co-working**: Uses price_per_hour
- **All supported in ONE table!**

### 5. **Location-Based Everything**
- Mandatory latitude/longitude (per PRD)
- Ready for:
  - Radius-based searches
  - "Near me" features
  - Distance calculations
  - Google Maps integration

---

## 📋 EXAMPLE DATA FLOW

### Scenario: Wedding Booking at Function Hall

1. **User creates account** → `users` table
2. **User assigned customer role** → `user_roles` table
3. **Search for function halls in Bangalore**
   - Query `properties` WHERE city='Bangalore' AND property_type_id=1
4. **Select "Grand Palace Function Hall"**
   - Get from `properties`, `property_media`, `property_amenity_mapping`
5. **Add services:**
   - Photography → `booking_services` links to photographer's `provider_id`
   - Catering → `booking_services` + `booking_catering` for menu items
6. **Make payment** → `payments` table
7. **Booking confirmed** → `bookings` table, status='confirmed'
8. **Photographer accepts** → `booking_services` status='accepted'
9. **Event happens** → Update to status='completed'
10. **Leave review** → `reviews` table

---

## 🚀 IMPLEMENTATION STEPS

### Phase 1: Core Setup
```sql
1. Create all tables
2. Add foreign keys
3. Create indexes
4. Insert master data (property_types, service_categories, amenities)
```

### Phase 2: Triggers
```sql
-- Trigger to update availability after booking
CREATE TRIGGER after_booking_insert
AFTER INSERT ON bookings
FOR EACH ROW
BEGIN
    -- Block dates in property_availability
    -- Update service_availability
END;

-- Trigger to update average ratings
CREATE TRIGGER after_review_insert
AFTER INSERT ON reviews
FOR EACH ROW
BEGIN
    -- Recalculate average rating
    -- Update properties or service_providers table
END;
```

### Phase 3: Stored Procedures
```sql
-- Search properties with filters
CREATE PROCEDURE search_properties(
    IN p_city VARCHAR(100),
    IN p_check_in DATE,
    IN p_check_out DATE,
    IN p_guests INT
)
-- Returns available properties

-- Calculate booking price
CREATE PROCEDURE calculate_booking_price(
    IN p_property_id BIGINT,
    IN p_check_in DATE,
    IN p_check_out DATE,
    IN p_services JSON
)
-- Returns total price breakdown
```

### Phase 4: Views
```sql
-- Available properties view
CREATE VIEW available_properties AS
SELECT p.*, pt.type_name
FROM properties p
JOIN property_types pt ON p.property_type_id = pt.property_type_id
WHERE p.is_active = TRUE AND p.is_verified = TRUE;

-- Upcoming bookings view
CREATE VIEW upcoming_bookings AS
SELECT * FROM bookings
WHERE check_in_date >= CURDATE()
AND booking_status IN ('confirmed', 'pending');
```

---

## 💡 SCALABILITY FEATURES

1. **Indexes**: All foreign keys indexed
2. **Fulltext Search**: On property names and descriptions
3. **JSON Fields**: For flexible data (inclusions, gateway responses)
4. **Partitioning Ready**: Can partition bookings by date
5. **Caching Ready**: Revenue tracking pre-aggregated
6. **Geo-Spatial Ready**: Latitude/longitude for geo queries

---

## ✅ PRD COMPLIANCE CHECKLIST

- ✅ Multi-role user system (Super Admin, Admin, Owner, Manager, Service Providers, Customer)
- ✅ Function hall management with all required fields
- ✅ Service provider portfolios (Photographer, Poojari, Makeup, Tent, Decorations, Catering)
- ✅ Mandatory latitude/longitude for locations
- ✅ Online + Manual booking support
- ✅ Revenue tracking and analytics
- ✅ Payment gateway integration ready
- ✅ Cancellation and refund management
- ✅ Reviews and ratings system
- ✅ Availability calendar management
- ✅ Role-based permissions

---

## 🎉 SUMMARY

This database schema provides a **skeleton framework** that can power:
- Function hall booking platforms
- Hotel reservation systems
- Homestay marketplaces
- Multi-venue event platforms
- Service provider marketplaces

**All from the SAME set of tables!**

The secret? Flexible design with:
- Universal property table
- Service provider integration
- Role-based access control
- JSON fields for extensibility
- Master tables for categories

Add new business types without changing schema - just insert new rows into master tables!
