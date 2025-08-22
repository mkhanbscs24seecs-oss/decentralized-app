# Event Management System in C++

This is a console-based **Event Management System** written in C++ that allows users to manage events, book events, view available events, search users, and calculate event costings. It also provides guest summaries and handles payments.

---

## Features

1. **Manage Events**
   - Add new events
   - Search for events
   - Delete events (via booking/checkout)

2. **Book Events**
   - Enter user details
   - Booking ID
   - Advance payment

3. **View Event Information**
   - List all available and booked events

4. **Search User**
   - Find user by name
   - Display event details

5. **Event Costings**
   - Calculates total cost including staff, food, lighting, parking, and VAT
   - Shows advance payment required
   - Allows payment via account deposit

6. **Guest Summary & About Us**
   - Shows all booked events with guest details
   - Information about the event management company

---

## Classes

### 1. `User`
Holds information about the user:
- `name`
- `address`
- `id`
- `phone`
- `date`
- `payment_advance`
- `booking_id`

### 2. `Event`
Handles event-related data:
- `time`
- `stype`
- `ven` (venue)
- `gs` (guest count)
- `EventNumber`
- `cost`
- `info` (booking status)
- `usr` (User object)

Functions:
- `addEvent(int)` - Add a new event
- `searchEvent(int)` - Search an event
- `deleteEvent(int)` - Delete an event
- `displayEvent(Event)` - Display event details

### 3. `EventMen`
Inherits from `Event` and handles event operations:
- `checkIn()` - Book an event for a user
- `getAvailEvent()` - Show available events
- `searchUser(char*)` - Search user details
- `checkOut(int)` - Checkout an event and process payment
- `GuestSummary(char*)` - Show guest summary and About Us info

### 4. `Account`
Handles payment functionality:
- `acc_no` - Account number
- `amount` - Payment amount
- `deposit(int)` - Process payment for the event

---

## How to Use

1. **Compile the Program**
```bash
g++ main.cpp -o EventManagement
