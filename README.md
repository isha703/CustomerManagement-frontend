<img width="1913" height="861" alt="image" src="https://github.com/user-attachments/assets/98550cff-31ec-4f53-b477-251398feaeed" />
This is the **frontend** for the Customer Management project.
Built with **React (TypeScript)** and **Tailwind CSS**.  
It integrates with a Spring Boot backend that performs OAuth2 (Google) authentication and exposes CRUD REST APIs for customer management.

---

## Features

- OAuth2 (Google) authentication via backend
- Display list of customers
- Create / Update / Delete customers (CRUD) via backend REST API
- Responsive UI with TailwindCSS
- Axios-based API client with authentication handling

---

## Prerequisites

- Node.js v18+ and npm or yarn installed
- Backend Spring Boot server running and accessible (see `BACKEND_URL` below)
- Google OAuth credentials configured for your backend (Client ID & Client Secret)

---

## Environment variables


This README assumes the **backend** (Spring Boot) handles the OAuth2 dance with Google and returns authenticated session or token to the frontend. Typical flow:

1. User clicks **Sign in with Google** on frontend.
2. Frontend redirects user to backend OAuth endpoint, e.g.:


Backend redirects to Google. After Google authenticates user, Google redirects back to backend callback.
3. Backend retrieves user info from Google, creates/updates local user, and then:
 Issues a JWT and redirects the browser back to the frontend with a  cookie containing the token, e.g.
  Backend stores session and sets an HttpOnly cookie. Frontend reads user info via `/api/me` and uses cookie automatically (more secure).
4. Frontend calls protected backend endpoints (CRUD) relying oon cookie.

**Make sure the backend CORS and redirect URIs are configured**:
- Redirect URI must match (e.g., `http://localhost:8080/login/oauth2/code/google` or backend-managed callback).
- If backend sets a cookie, ensure same-site / secure / domain are configured.

---

## How to use locally

### 1. Install dependencies
```bash
# Using npm
npm install


Example backend endpoints the frontend expects:

GET /oauth2/authorization/google — start OAuth flow (redirect)



GET /api/customers/data — get list of customers (protected)

POST /api/customers/add— create customer (protected)

PUT /api/customers/update/{id} — update customer (protected)

DELETE /api/customers/{id} — delete customer (protected)

GET /api/me — get profile of authenticated user (either by JWT or cookie)










