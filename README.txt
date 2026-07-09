==============================================================================
            CINEMA TICKET BOOKING SYSTEM - PROJECT STRUCTURE
==============================================================================

COMPLETE PROJECT STRUCTURE WITH ALL FILES:
==============================================================================

cinema-booking-system/
│
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Movie.js
│   │   ├── Showtime.js
│   │   ├── Booking.js
│   │   └── Invoice.js
│   │
│   ├── routes/
│   │   ├── movie.routes.js
│   │   ├── showtime.routes.js
│   │   ├── booking.routes.js
│   │   ├── user.routes.js
│   │   └── pricing.routes.js
│   │
│   ├── server.js
│   └── package.json
│
├── src/
│   ├── app/
│   │   ├── models/
│   │   │   ├── movie.model.ts
│   │   │   ├── showtime.model.ts
│   │   │   ├── booking.model.ts
│   │   │   └── user.model.ts
│   │   │
│   │   ├── services/
│   │   │   ├── movie.service.ts
│   │   │   ├── booking.service.ts
│   │   │   ├── pricing.service.ts
│   │   │   └── customer.service.ts
│   │   │
│   │   ├── customer/
│   │   │   ├── customer-dashboard.component.ts
│   │   │   ├── movie-list.component.ts
│   │   │   ├── seat-selection.component.ts
│   │   │   └── booking-confirmation.component.ts
│   │   │
│   │   ├── admin/
│   │   │   ├── admin-dashboard.component.ts
│   │   │   ├── movie-management.component.ts
│   │   │   ├── pricing-management.component.ts
│   │   │   └── booking-tracker.component.ts
│   │   │
│   │   ├── shared/
│   │   │   ├── welcome-screen.component.ts
│   │   │   └── navbar.component.ts
│   │   │
│   │   ├── app.component.ts
│   │   └── app.routes.ts
│   │
│   ├── main.ts
│   ├── index.html
│   └── global_styles.css
│
├── angular.json
├── package.json
├── tsconfig.json
├── tsconfig.app.json
└── README.txt

==============================================================================
                        INSTALLATION & SETUP
==============================================================================

STEP 1: Install Backend Dependencies
--------------------------------------
cd backend
npm install

STEP 2: Install Frontend Dependencies
--------------------------------------
cd ..
npm install

STEP 3: Ensure MongoDB is Running
-----------------------------------
Make sure MongoDB is installed and running on your system:
- Default connection: mongodb://localhost:27017/cinema_booking
- Start MongoDB service if not running

==============================================================================
                         RUNNING THE APPLICATION
==============================================================================

STEP 1: Start MongoDB
----------------------
Ensure MongoDB service is running on port 27017

STEP 2: Start Backend Server
------------------------------
cd backend
node server.js

The backend API will run on: http://localhost:3000

STEP 3: Start Angular Development Server
------------------------------------------
(In a new terminal, from the project root)
npm start
OR
ng serve

The Angular app will run on: http://localhost:4200

==============================================================================
                            APPLICATION FEATURES
==============================================================================

CUSTOMER FEATURES:
------------------
1. Browse Available Movies
   - View all active movies with posters and details
   - Filter by status (Active, Coming Soon)
   - Responsive movie cards with hover effects

2. Select Showtimes
   - View available showtimes for selected movies
   - See seat availability and pricing
   - Multiple screens and time slots

3. Interactive Seat Selection
   - Visual seat map with rows A-H
   - Real-time seat availability
   - Select multiple seats
   - See booked seats in real-time

4. Booking Management
   - Enter customer details
   - Confirm booking with instant reference number
   - View booking history
   - Cancel bookings
   - Download/View invoices

5. Invoice System
   - Detailed billing breakdown
   - Tax calculation (5%)
   - Service charges
   - Printable format

ADMIN FEATURES:
---------------
1. Admin Dashboard
   - Overview statistics (movies, bookings, revenue)
   - Quick action buttons
   - Recent bookings view

2. Movie Management
   - Add new movies with details
   - Edit existing movies
   - Delete movies
   - Add showtimes for movies
   - Manage movie status (Active/Inactive/Coming Soon)
   - Upload poster URLs

3. Pricing Management
   - View default pricing tiers
   - Bulk update prices for all showtimes of a movie
   - Individual showtime price updates
   - Filter showtimes by movie

4. Booking Tracker
   - View all customer bookings
   - Filter by booking status
   - Search by booking reference
   - View detailed invoices
   - Track revenue and statistics

==============================================================================
                            API ENDPOINTS
==============================================================================

MOVIES:
-------
GET    /api/movies           - Get all movies
GET    /api/movies/:id       - Get movie by ID
POST   /api/movies           - Create new movie
PUT    /api/movies/:id       - Update movie
DELETE /api/movies/:id       - Delete movie

SHOWTIMES:
----------
GET    /api/showtimes                - Get all showtimes
GET    /api/showtimes/:id            - Get showtime by ID
GET    /api/showtimes/movie/:movieId - Get showtimes for movie
POST   /api/showtimes                - Create showtime
PUT    /api/showtimes/:id            - Update showtime
DELETE /api/showtimes/:id            - Delete showtime

BOOKINGS:
---------
GET    /api/bookings             - Get all bookings
GET    /api/bookings/:id         - Get booking by ID
GET    /api/bookings/user/:userId - Get user bookings
POST   /api/bookings             - Create booking
PUT    /api/bookings/:id/cancel  - Cancel booking
GET    /api/bookings/:id/invoice - Get booking invoice

USERS:
------
GET    /api/users      - Get all users
GET    /api/users/:id  - Get user by ID
POST   /api/users      - Create user
PUT    /api/users/:id  - Update user

PRICING:
--------
GET    /api/pricing                  - Get default pricing
PUT    /api/pricing/showtime/:id     - Update showtime price
POST   /api/pricing/bulk-update      - Bulk update prices for movie

==============================================================================
                            TECHNOLOGY STACK
==============================================================================

FRONTEND:
---------
- Angular 20.0.0
- TypeScript 5.8.2
- Reactive Forms
- HttpClient
- Router
- Standalone Components

BACKEND:
--------
- Node.js
- Express.js 4.18.2
- MongoDB
- Mongoose 7.5.0
- CORS
- Body Parser

DATABASE:
---------
- MongoDB
- Database Name: cinema_booking
- Collections: users, movies, showtimes, bookings, invoices

==============================================================================
                            DESIGN SYSTEM
==============================================================================

COLOR PALETTE:
--------------
Primary Red:   #c41e3a (Cinema theme)
Gold:          #d4af37 (Premium accents)
Black:         #000 (Background)
Dark Gray:     #1a1a1a (Cards/Containers)
Light Gray:    #ccc (Text)
Success:       #22c55e (Confirmed)
Error:         #ef4444 (Cancelled)
Warning:       #eab308 (Pending)

TYPOGRAPHY:
-----------
Font Family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
Headings: Bold (700)
Body: Regular

SPACING:
--------
Grid Gap: 1.5rem - 2rem
Padding: 1.5rem - 2rem
Border Radius: 8px - 12px
Border: 2px solid

EFFECTS:
--------
- Hover animations with translateY(-4px)
- Box shadows for depth
- Gradient backgrounds
- Smooth transitions (0.3s ease)
- Responsive design with breakpoints

==============================================================================
                        QUICK START COMMANDS
==============================================================================

# One-line command to create backend directory structure:
mkdir -p backend/models backend/routes

# Install all dependencies (run from project root):
npm install && cd backend && npm install && cd ..

# Start everything (run in separate terminals):
Terminal 1: cd backend && node server.js
Terminal 2: npm start

==============================================================================
                            DATABASE SCHEMA
==============================================================================

USER SCHEMA:
------------
{
  name: String (required),
  email: String (required, unique),
  phone: String (required),
  role: String (customer/admin, default: customer),
  createdAt: Date
}

MOVIE SCHEMA:
-------------
{
  title: String (required),
  description: String (required),
  genre: String (required),
  duration: Number (required, in minutes),
  language: String (required),
  releaseDate: Date (required),
  posterUrl: String (default: Pexels stock photo),
  rating: String (default: PG-13),
  status: String (active/inactive/coming-soon),
  createdAt: Date
}

SHOWTIME SCHEMA:
----------------
{
  movieId: ObjectId (ref: Movie, required),
  screen: String (required),
  date: Date (required),
  time: String (required),
  totalSeats: Number (default: 100),
  availableSeats: Number (default: 100),
  bookedSeats: Array [{seatNumber: String, row: String}],
  price: Number (required),
  createdAt: Date
}

BOOKING SCHEMA:
---------------
{
  userId: ObjectId (ref: User, required),
  showtimeId: ObjectId (ref: Showtime, required),
  movieId: ObjectId (ref: Movie, required),
  seats: Array [{seatNumber: String, row: String}],
  totalAmount: Number (required),
  bookingDate: Date (default: now),
  status: String (confirmed/cancelled/pending),
  bookingReference: String (required, unique)
}

INVOICE SCHEMA:
---------------
{
  bookingId: ObjectId (ref: Booking, required),
  userId: ObjectId (ref: User, required),
  invoiceNumber: String (required, unique),
  totalAmount: Number (required),
  tax: Number (5% of total),
  serviceCharge: Number (fixed: 20),
  grandTotal: Number (required),
  issueDate: Date (default: now),
  paymentStatus: String (paid/pending/refunded)
}

==============================================================================
                        TESTING THE APPLICATION
==============================================================================

1. Navigate to http://localhost:4200
2. Click "Browse Movies" for customer interface
3. Click "Admin Portal" for admin interface

SAMPLE WORKFLOW:
----------------
1. Admin: Add movies and showtimes
2. Customer: Browse movies
3. Customer: Select movie and showtime
4. Customer: Choose seats from interactive seat map
5. Customer: Enter details and confirm booking
6. Customer: View booking confirmation and invoice
7. Admin: Monitor all bookings in tracker
8. Admin: Update pricing as needed

==============================================================================
                            SUPPORT & NOTES
==============================================================================

- Ensure MongoDB is running before starting the application
- Backend must be running for frontend to function properly
- Default port 3000 for backend, 4200 for frontend
- All API requests from frontend go to http://localhost:3000
- Responsive design works on desktop, tablet, and mobile
- Cinema theme: Dark backgrounds with red and gold accents
- Stock photos from Pexels for movie posters

==============================================================================
                        BUILD FOR PRODUCTION
==============================================================================

To build the Angular application for production:

npm run build

The build artifacts will be stored in the dist/ directory.

==============================================================================

For any issues or questions, please check:
1. MongoDB connection status
2. Backend server logs
3. Browser console for frontend errors
4. Network tab to verify API calls

==============================================================================
