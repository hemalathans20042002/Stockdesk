# Stockdesk
Stockdesk is used ordering and managing the products based on the availbility

StockDesk: inventory and order management
Stack: Java 17, Spring Boot 3, Spring Data JPA, MySQL 8, Angular 18.

Features
Dashboard: revenue, stock value, top sellers, low stock
Suppliers and restock purchases that increase stock
Product cards with images
JWT login and registration, BCrypt password hashing
Roles: the first account is ADMIN (can delete products), later accounts are STAFF
Product create, search, edit and soft delete, with low-stock highlighting
Multi-item orders with transactional stock deduction
Order completion or cancellation (cancelling restores stock)
Optimistic locking on products, request validation, summary counts
Run
Needs JDK 17, Maven, Node 20 and MySQL 8.

cd backend
DB_USER=root DB_PASSWORD=yourpassword mvn spring-boot:run

cd frontend
npm install
npm start
Open http://localhost:4200. The database is created automatically. On Windows PowerShell, set $env:DB_PASSWORD="yourpassword" first, then run mvn.

API
All paths except /api/auth/** need the header Authorization: Bearer <token>. POST /api/auth/register and /api/auth/login take {"username", "password"}.



Method	Path	Purpose
GET, POST	/api/products	search, create
PUT, DELETE	/api/products/{id}	update, soft delete
GET, POST	/api/orders	list, place
PATCH	/api/orders/{id}?status=	complete or cancel
GET	/api/summary	counts
