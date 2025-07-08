## Frontend Implementation

The UniMovePM Cloud frontend is built with **React**, **TypeScript**, and **Vite**, using **Tailwind CSS** for styling. The app is structured with reusable components and React Context for state management.

### Routing

Routing is managed with **React Router v6**.  
Main routes are defined in `src/Router.tsx`:

- `/` — Dashboard (protected)
- `/visualization/:date/:title` — Visualization page (protected)
- `/error` — Error page

All protected routes use a `ProtectedRoute` component that checks authentication. If the user is not authenticated, they are redirected to `/error`.

**Example:**
```tsx
<Route
  path="/"
  element={
    <ProtectedRoute>
      <App />
    </ProtectedRoute>
  }
/>
```

### Login Logic

Authentication uses **AWS Cognito**.  
The login flow works as follows:

1. **Token Extraction:**  
   On app load, the `AuthProvider` checks for an `id_token` in the URL hash (after Cognito redirects back). If found, it stores the token in `localStorage` and clears the hash.

2. **Token Validation:**  
   If no token is present in the URL, it checks `localStorage`. If a token exists, its expiration is validated. If expired, the user is redirected to the Cognito login page.

3. **ProtectedRoute:**  
   All main pages use the `ProtectedRoute` component, which checks for a valid token in the `AuthContext`. If not authenticated, the user is redirected to `/error`.

4. **Logout:**  
   The logout button in the navbar clears the token from `localStorage` and redirects the user to the Cognito login page.

**Relevant code:**
```tsx
// src/Contexts/AuthProvider.tsx
function getIdTokenFromUrl(): string | null {
  // Extracts id_token from URL hash after Cognito login
}

function getTokenExpiration(token: string): number | null {
  // Decodes JWT and returns expiration
}

export const AuthProvider = ({ children }) => {
  // On mount, checks for token in URL or localStorage, validates expiration,
  // and sets up auto-logout when the token expires.
};
```
