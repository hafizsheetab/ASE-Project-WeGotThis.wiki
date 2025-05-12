
## 1. Overview  
A single Express/Node.js service exposing grouped routes for three modules—Authentication, Offer, and User—backed by Redis, and S3 (via LocalStack).

## 2. Modules & Routing  
- `/api/authentication` → User login, registration, resetPassward 
- `/api/offer`          → Create, list, update, delete offers ; add, accept, reject, complete, review requests
- `/api/user`           → User profile retrieval & management  

Each module is organized under `api/`, `controllers/`, `swagger/`, `validation/`, and uses shared `middlewares/` for logging, error handling, and auth checks.

## Backend Architecture
<p align="center">
  <img src="https://raw.githubusercontent.com/hafizsheetab/ASE-Project-WeGotThis/master/docs/architecture/Backend.png"/>
</p>


## Frontend Architecture
<p align="center">
  <img src="https://raw.githubusercontent.com/hafizsheetab/ASE-Project-WeGotThis/master/docs/architecture/Frontend.png"/>
</p>

