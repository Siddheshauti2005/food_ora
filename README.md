# Foodora — MERN Stack Food Ordering Prototype

Foodora is a food-discovery and ordering prototype designed to make it easier to discover restaurants, browse menus, select dishes, manage a cart and view a simulated order history. The application combines a React frontend with an Express and Node.js authentication API backed by MongoDB.

**Live frontend:** [Foodora](https://foodora-swart.vercel.app/)  
**Project status:** Existing application; assessment review and runtime testing are pending.

> Foodora is a demonstration project, not a live food delivery service. Restaurant listings and menu data are samples; checkout does not send a real order or charge a payment.

## Features

- **User registration and login:** Register with a name, email and password, and authenticate using the backend REST API. Passwords are hashed with bcrypt and JWTs are returned after successful authentication.
- **Protected frontend routes:** React Router and an authentication context redirect unauthenticated visitors to the login page. Session data is retained in browser storage.
- **Restaurant discovery:** Sample restaurant listings, cuisine categories, location-based serviceability indicators, estimated distance and delivery time.
- **Menu browsing:** Restaurant details, collapsible menu categories, dish search and vegetarian filtering. A custom React hook retrieves menu data from bundled sample datasets.
- **Cart management:** Add dishes, change quantities, calculate order totals and restrict a basket to one restaurant at a time.
- **Simulated checkout and order history:** Create a demonstration order, clear the cart and display previous orders saved in browser local storage.
- **Location selection:** Address suggestions and browser geolocation with reverse geocoding via Nominatim (OpenStreetMap), with an optional Google Maps fallback.
- **Responsive UI:** Desktop navigation, mobile bottom navigation, animations and loading states.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 7, React Router, Tailwind CSS |
| UI and motion | Lucide React, Framer Motion |
| API client | Axios |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens, bcryptjs |
| Development | npm, ESLint, Git |
| Existing hosting | Vercel frontend; Render backend URL referenced in source |

## Architecture

```mermaid
flowchart TD
    U[User] --> R[React client / React Router]
    R --> A[AuthContext]
    A --> API[Express authentication REST API]
    API --> C[Authentication controllers]
    C --> M[(MongoDB / User model)]
    R --> D[Bundled restaurant and menu data]
    R --> L[LocationContext / Geocoding]
    R --> B[CartContext and demo order history]
    B --> S[Browser localStorage]
```

The API currently implements registration and login. The backend also contains a `Food` schema, but it is not connected to a food API route or used by the frontend. Restaurant and menu listings are bundled in the client, and cart/order data are kept in browser storage rather than MongoDB.

## Project structure

```text
Foodora/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── authController.js
│   ├── models/
│   │   ├── Food.js
│   │   └── User.js
│   ├── routes/
│   │   └── authRoutes.js
│   ├── index.js
│   ├── package.json
│   └── package-lock.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── Location/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   └── package-lock.json
├── .gitignore
└── README.md
```

## Local setup

### Prerequisites

- A compatible version of Node.js (Node.js 24 LTS is a suitable starting choice) and npm.
- An accessible MongoDB database for local testing.

Clone the repository after it has been published and open its root folder in a terminal. Create a fresh working copy without any old dependency directories or credentials.

### 1. Start the backend

```bash
cd backend
npm ci
```

Create a private `backend/.env` file using your own local development settings:

```dotenv
PORT=4000
MONGO_URI=mongodb://127.0.0.1:27017/foodora_dev
JWT_SECRET=replace_with_a_long_random_secret
```

Use a test database, not production data. Do not commit this environment file.

```bash
node index.js
```

The backend uses port `4000` by default. A request to `http://localhost:4000/` should return `API Working` when the server is running.

### 2. Start the frontend

In a second terminal, from the project root:

```bash
cd frontend
npm ci
npm run dev
```

Open the localhost URL displayed by Vite (typically `http://localhost:5173`).

**Important local development limitation:** `Login.jsx` and `Signup.jsx` currently send requests directly to the existing hosted backend. To test the local backend end to end, change those two authentication request URLs in a private development copy to `http://localhost:4000/api/auth/login` and `http://localhost:4000/api/auth/register`, respectively. The current source does not consume `VITE_API_URL` for those requests. A future improvement is to use a shared environment-configurable API client.

The frontend can optionally use `VITE_GOOGLE_MAPS_API_KEY` for its geocoding fallback. Leave it unset if not needed. If used, restrict the client-side key to its intended API and origins.

### 3. Build the frontend

```bash
cd frontend
npm run build
```

The production output is generated in `frontend/dist/`. The project also provides `npm run lint` for frontend linting.

## REST API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/` | Basic API health response |
| POST | `/api/auth/register` | Register a user, save a hashed password and return a JWT |
| POST | `/api/auth/login` | Validate credentials and return a JWT |

Example request bodies (fictional test data):

```json
{
  "name": "Demo User",
  "email": "demo@example.test",
  "password": "example-test-password"
}
```

Login uses `email` and `password`. Successful authentication responses include `success`, `token` and basic user identity fields. Duplicate registration and invalid credentials return errors. Never include a real password or JWT in screenshots, logs or documentation.

## Data models and storage

| Record | Storage | Fields / purpose |
| --- | --- | --- |
| User | MongoDB | Name, unique email, hashed password, timestamps |
| Food | Mongoose schema, currently unused by API | Name, description, price, image, category |
| Restaurant and menu | Bundled client data | Sample restaurants, categories and dishes |
| Cart and order history | Browser localStorage | Selected items, quantities, totals and simulated order history |
| Location and auth state | Browser localStorage | Location selection and frontend session state |

## Demonstration

[Open the existing Foodora frontend](https://foodora-swart.vercel.app/).

Suggested walkthrough using a test account:

1. Register or sign in.
2. Browse the sample restaurant listing and select a restaurant.
3. Search dishes and use the vegetarian filter.
4. Add dishes, change quantities and inspect the bill.
5. Complete the simulated checkout and view the order history.

Add original screenshots of the login, restaurant menu, cart and order history after completing the walkthrough. Use test data and remove any personally identifying data from screenshots.

## Testing and review

Static review of the provided source confirmed the authentication endpoints, user schema, cart logic, menu filtering and browser-based order history. A syntax-only check passed for all six backend JavaScript source files. This is not a runtime, database, end-to-end or deployment test.

The backend currently has no implemented automated test script. Run the following checks in an isolated test environment and record the observed results before submission.

| Test | Expected behavior | Actual result |
| --- | --- | --- |
| Register an unused test email | Account is created; stored password is hashed | Not run |
| Register the same email twice | Duplicate-user error | Not run |
| Log in with valid credentials | JWT returned and home page opens | Not run |
| Log in with an incorrect password | Error shown; no successful session | Not run |
| Access protected page while logged out | Redirect to login | Not run |
| Search dishes and enable vegetarian filter | Matching dishes are displayed | Not run |
| Add a dish and change quantity | Cart and total update | Not run |
| Select a different restaurant with a full cart | New-basket confirmation is shown | Not run |
| Simulated checkout | Order saved locally and cart cleared | Not run |
| Refresh order history | Local order history is retained | Not run |
| Deny browser location access | A location error is displayed | Not run |

## AI development experience — Code0

Foodora was developed before this assessment. Code0 usage has not yet been verified or recorded. Use the [Code0 VS Code extension](https://marketplace.visualstudio.com/items?itemName=frigga.code0) to review the existing code, then complete the log below using only activities actually performed, independent checks actually completed and observed outcomes. Reviewing existing code does not require adding new functionality.

| Proposed review activity | Code0 assistance received | Independent verification | Final outcome |
| --- | --- | --- | --- |
| React routing and authentication context | Pending | Pending | Pending |
| Express registration and login APIs | Pending | Pending | Pending |
| MongoDB schema and connection | Pending | Pending | Pending |
| Cart and simulated checkout workflows | Pending | Pending | Pending |
| Validation, error handling and testing | Pending | Pending | Pending |

## Known limitations

- Foodora is a prototype: there is no real payment processing, restaurant dispatch or live delivery tracking.
- Authenticated account records are database-backed; menu, cart and order functionality are not backed by server-side CRUD endpoints.
- The `Food` model is not wired to a route; there is no server-side order model or order API.
- Restaurant listings, pricing and offers are illustrative. Delivery estimates are approximate and not real routing or dispatch data.
- The profile page uses hardcoded sample information; its edit button is not connected to an update API. Replace all personal information with clearly fictional placeholders before publishing the source.
- Order history and cart data are not isolated by authenticated user account. Demo orders are immediately marked delivered; the order status display contains a duplicate/incorrect label.
- Route protection checks browser authentication state; token expiration and authorization are not validated by middleware on protected backend resources.
- Backend validation and error handling are basic; comprehensive input validation, rate limiting and production-ready security controls are not implemented.
- The existing API URL is hardcoded in frontend authentication pages, and the restaurant sort-selection UI does not fully implement sorting options.
- The working tree may include environment files, old Git metadata and installed dependencies. Do not publish the ZIP as-is.

## Safe repository preparation

Commit source files, lockfiles, documentation and sanitized example environment files only. Exclude `node_modules/`, `dist/`, `.env` and other secret-bearing files. Review hardcoded personal information in the profile page and replace it with fictional data. If real credentials have been shared or committed previously, rotate them and verify that no secret-bearing Git history is published. Keep the demo and submitted source consistent.