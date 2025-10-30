1. Setup Environment
   o Install JDK, Maven, MySQL/Postgres, and Postman.
   o Create databases for each service: customerdb, accountsdb, depositdb, transferdb, forexdb, loidb, and
   paymentsdb.
2. Develop Microservices
   o Customer Service (8081): Manage customer records (create, view, update, delete).
   o Account Service (8082): Manage accounts (open account, credit, debit, fetch details).
   o Deposit Service (8084): Manage deposits (create deposit, view deposits, check maturity).
   o Transfer Service (8083): Handle fund transfers (create transfer, fetch transfers).
   o Forex Service (8085): Manage currency exchange (create rates, convert currency).

o Letter of Intent Service (8086): Manage loan intents (create, submit, approve, reject).
o Payments Service (8087): Handle bulk payments (create batches, process payments). 3. Configure Databases
o Define datasource and Hibernate properties for each service in application.properties.
o Ensure unique ports are assigned: 8081–8087. 4. Run Applications
o Start each service with mvn spring-boot:run.
o Verify services are up and accessible at their respective ports. 5. API Endpoints
o Customer Service (8081):
▪ POST /customers → Create Customer
▪ GET /customers → Get All Customers
▪ GET /customers/{id} → Get Customer by ID
▪ PUT /customers/{id} → Update Customer
▪ DELETE /customers/{id} → Delete Customer
o Account Service (8082):
▪ POST /accounts → Open Account
▪ GET /accounts → Get Accounts
▪ GET /accounts/{id} → Get Account by ID
▪ POST /accounts/{id}/credit → Credit Account
▪ POST /accounts/{id}/debit → Debit Account
o Deposit Service (8084):
▪ POST /deposits → Create Deposit
▪ GET /deposits → Get Deposits
▪ GET /deposits/{id} → Get Deposit by ID
▪ GET /deposits/{id}/maturity → Get Deposit Maturity
o Transfer Service (8083):
▪ POST /transfers → Make Transfer
▪ GET /transfers → Get Transfers
▪ GET /transfers/{id} → Get Transfer by ID
o Forex Service (8085):
▪ POST /forex/rates → Create Rate
▪ GET /forex/convert → Convert Currency
o Letter of Intent Service (8086):
▪ POST /loi → Create LOI

▪ GET /loi → Get LOIs
▪ GET /loi/{id} → Get LOI by ID
▪ POST /loi/{id}/submit → Submit LOI
▪ POST /loi/{id}/approve → Approve LOI
▪ POST /loi/{id}/reject → Reject LOI
o Payments Service (8087):
▪ POST /payments → Create Payment Batch
▪ GET /payments → Get Payment Batches
▪ POST /payments/{id}/process → Process Payment Batch

6. Testing with Postman
   o Import all API endpoints into Postman.
   o Send HTTP requests to verify CRUD operations and workflows.
   o Validate data persistence in corresponding databases.
"# Forex-Bank" 
