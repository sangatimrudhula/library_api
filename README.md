This is a Rails 7 API-only application implementing a complete Library Book Borrowing System.
It includes borrowing flow, admin approval, return management, due dates, fines, search, validations, enums, and service-based business logic.

============================================================

1. PROJECT STRUCTURE
   ============================================================

library_api/
app/
controllers/
application_controller.rb
books_controller.rb
borrow_requests_controller.rb
models/
user.rb
book.rb
borrow_request.rb
services/
borrow_requests/
approve_service.rb
return_service.rb
fine_calculator.rb
config/
routes.rb
db/
migrate/
seeds.rb
schema.rb
Gemfile
README.md

============================================================
2. SETUP INSTRUCTIONS
=====================

1. Install Ruby 3.2.x
2. Install Rails
   gem install rails
3. Install dependencies
   bundle install
4. Setup database
   rails db:prepare
   rails db:seed
5. Start server
   rails s

Server runs at:
[http://localhost:3000](http://localhost:3000)

============================================================
3. DATABASE MODELS
==================

---

## User

Fields:

* name (string, required)
* email (string, required, unique)
* role (integer enum: student=0, admin=1)

Associations:

* has_many :borrow_requests

---

## Book

Fields:

* title (string, required)
* author (string, required)
* available_copies (integer, >= 0)

Associations:

* has_many :borrow_requests

---

## BorrowRequest

Fields:

* user_id (FK)
* book_id (FK)
* status (enum: requested=0, approved=1, returned=2)
* due_date (date)
* fine_amount (decimal, default: 0)

Associations:

* belongs_to :user
* belongs_to :book

============================================================
4. BUSINESS RULES
=================

1. A borrow request can be created only if available_copies > 0.

2. When admin approves a request:

   * status -> approved
   * available_copies -= 1
   * due_date = Date.today + 7 days (or whatever duration you implemented)

3. Return logic:

   * status -> returned
   * available_copies += 1
   * fine is calculated if return_date > due_date

4. Fine calculation example:

   * fine = (days overdue) * 10
   * (Your implementation values will be used.)

5. A user cannot borrow the same book again until the previous borrow is returned.

6. All API calls require:
   X-User-Id: <user_id>

============================================================
5. AUTHENTICATION (HEADER-BASED)
================================

Every API request must include:

X-User-Id: <id>

If missing:
{"error":"X-User-Id header is required"}

Roles:

* Admin = can approve and manage returns
* Student = can request books and return books

============================================================
6. API ENDPOINTS (+ ALL CURL COMMANDS)
======================================

Below commands work in **PowerShell** (use ` instead of ^).

---

1. GET ALL BOOKS

---

curl -X GET "[http://localhost:3000/books](http://localhost:3000/books)" `
-H "X-User-Id: 2"

Search:
curl -X GET "[http://localhost:3000/books?q=Harry](http://localhost:3000/books?q=Harry)" `
-H "X-User-Id: 2"

Pagination:
curl -X GET "[http://localhost:3000/books?page=1&per_page=5](http://localhost:3000/books?page=1&per_page=5)" `
-H "X-User-Id: 2"

---

2. CREATE BORROW REQUEST

---

curl -X POST "[http://localhost:3000/borrow_requests](http://localhost:3000/borrow_requests)" `  -H "Content-Type: application/json"`
-H "X-User-Id: 2" `
-d "{ "borrow_request": { "book_id": 1 } }"

Response includes:

* id
* status=requested
* due_date=null
* fine_amount=0

---

3. APPROVE REQUEST (ADMIN ONLY)

---

curl -X PATCH "[http://localhost:3000/borrow_requests/5/approve](http://localhost:3000/borrow_requests/5/approve)" `
-H "X-User-Id: 1"

Response includes:

* status=approved
* due_date set
* available_copies updated

---

4. RETURN BOOK (STUDENT)

---

curl -X PATCH "[http://localhost:3000/borrow_requests/5/return](http://localhost:3000/borrow_requests/5/return)" `
-H "X-User-Id: 2"

If overdue:
fine_amount will be returned in JSON.

---

5. CHECK FINE FOR ANY REQUEST

---

curl -X GET "[http://localhost:3000/borrow_requests/5](http://localhost:3000/borrow_requests/5)" `
-H "X-User-Id: 2"

Response:
{
"id": 5,
"status": "returned",
"due_date": "2025-01-01",
"fine_amount": 40
}

============================================================
7. DUE DATE + FINE SYSTEM DETAILS
=================================

---

## Due Date Assignment

When a request is approved:
due_date = Time.zone.today + 7.days
(this can be changed)

---

## Fine Calculation Logic

At return:

if return_date > due_date
days_overdue = (return_date - due_date).to_i
fine_amount = days_overdue * 10 (or whatever applied)
else
fine_amount = 0

This is handled inside:
services/borrow_requests/return_service.rb
services/borrow_requests/fine_calculator.rb

---

## Returned Response Example

{
"id": 7,
"book_id": 1,
"user_id": 2,
"status": "returned",
"due_date": "2025-01-30",
"fine_amount": 20
}

============================================================
8. TESTING FULL FLOW
====================

Step 1: List books
Step 2: Create request
Step 3: Approve as admin
Step 4: Return as student
Step 5: If late → fine displayed

You can view records:
rails c
BorrowRequest.all
Book.all
User.all

============================================================
9. SEED DATA SUMMARY
====================

Creates:

* 1 admin user (id=1)
* Multiple student users
* Books with available copies

============================================================
