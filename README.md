# Vehicle Rental System Database Design
## Project Overview 

This project is a simple Vehicle Rental System designed to manage users, 
vehicles, and bookings. It stores user details, vehicle information, and rental 
bookings in a structured database.

The system uses proper database relationships to connect users and 
vehicles through bookings.

### Users table
- Store users information: user_id, name, email, phone, role
- Email is unique
- user_id is primary key

### Vehicle table
- Stores vehicle data: vehicle_id, name, type, model, registration_number, rental_price, status
- registration_number is unique
- vehicle is primary key

### Bookings table
- Stores bookings data: booking_id, user_id, vehicle_id, start_date, end_date, status, total_cost
- user_id and vehicle_id link to users and vehicle table
- booking_id is primary key

### Relationships:
- One-to-Many: Users → Bookings
  One user can have many bookings, and each booking belongs to one user.
- Many-to-One: Bookings → Vehicles
  Many bookings can reference the same vehicle.
- One-to-One (Logical):
  Each booking connects exactly one user and one vehicle.

The project demonstrates the use of primary keys, foreign keys, and SQL 
queries to support basic vehicle rental operations.


## SQL Queries & Solutions

### Query 1: Retrieve booking information along with Customer name and Vehicle name using join.

```sql
SELECT 
    b.booking_id,
    u.name AS customer_name,
    v.name AS vehicle_name,
    b.start_date,
    b.end_date,
    b.status
FROM bookings b
INNER JOIN users u 
    ON b.user_id = u.user_id
INNER JOIN vehicles v 
    ON b.vehicle_id = v.vehicle_id;
```

### Query 2: Find all vehicles that have never been booked.

```sql
SELECT 
    v.vehicle_id,
    v.name,
    v.type,
    v.model,
    v.registration_number,
    v.rental_price,
    v.status
FROM vehicles v
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings b
    WHERE b.vehicle_id = v.vehicle_id
);
```

### Query 3: Retrieve all available vehicles of a specific type (e.g. cars).

```sql
SELECT 
    vehicle_id,
    name,
    type,
    model,
    registration_number,
    rental_price,
    status
FROM vehicles
WHERE type = 'car'
AND status = 'available';
```

### Query 4: Find the total number of bookings for each vehicle and display only those vehicles that have more than 2 bookings.

```sql
SELECT 
    v.name AS vehicle_name,
    COUNT(b.booking_id) AS total_bookings
FROM vehicles v
INNER JOIN bookings b
    ON v.vehicle_id = b.vehicle_id
GROUP BY v.name
HAVING COUNT(b.booking_id) > 2;
```