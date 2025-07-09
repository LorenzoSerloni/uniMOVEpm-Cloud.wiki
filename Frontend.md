## Frontend Implementation

The UniMovePM Cloud frontend is built with **React**, **TypeScript**, and **Vite**, using **Tailwind CSS** for styling. The app is structured with reusable components and React Context for state management.

### Routing

Routing is managed with **React Router v6**.  
Main routes are defined in `src/Router.tsx`:

- `/` — Dashboard (protected)
- `/visualization/:date/:title` — Visualization page (protected)
- `/error` — Error page

All protected routes use a `ProtectedRoute` component that checks authentication. If the user is not authenticated, they are redirected to `/error`.

**Routing Logic:**
```tsx
    <Routes>
      <Route
        path="/"
        element={
          <ProtectedRoute>
            <App />
          </ProtectedRoute>
        }
      />
      <Route
        path="/visualization/:date/:title"
        element={
          <ProtectedRoute>
            <Visualization />
          </ProtectedRoute>
        }
      />
      <Route path="/error" element={<ErrorPage />} />
    </Routes>
```

### Login Logic

Authentication uses **AWS Cognito**.  
The login flow works as follows:

1. **Token Extraction:**  
   On app load, the `AuthProvider` checks for an `id_token` in the URL query parameters (after Cognito redirects back). If found, it stores the token in `localStorage` to prevent the User from authenticate again if not needed.

2. **Token Validation:**  
   If no token is present in the URL, it checks `localStorage`. If a token exists, its expiration is validated. If expired, the user is redirected to the Cognito login page to get a new token.

3. **ProtectedRoute:**  
   All main pages use the `ProtectedRoute` component, which checks for a valid token in the `AuthContext`. If not authenticated, the user is redirected to `/error`.

4. **Logout:**  
   The logout button in the navbar clears the token from `localStorage` and redirects the user to the Cognito login page.

**Code Implementation:**
```tsx
// src/Contexts/AuthProvider.tsx

// Extracts id_token from the URL hash after Cognito login redirect
function getIdTokenFromUrl(): string | null {
  const hash = window.location.hash;
  if (!hash) return null;
  const params = new URLSearchParams(hash.replace(/^#/, ""));
  return params.get("id_token");
}

// Decodes JWT and returns the expiration timestamp (in ms)
function getTokenExpiration(token: string): number | null {
  try {
    const payload = JSON.parse(atob(token.split(".")[1]));
    return payload.exp ? payload.exp * 1000 : null;
  } catch {
    return null;
  }
}

export const AuthProvider = ({ children }: { children: ReactNode }) => {
  const [idToken, setIdToken] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);
  const navigate = useNavigate();
  const location = useLocation();

  // On mount, check for token in URL or localStorage, validate expiration,
  // and set up auto-logout when the token expires.
  useEffect(() => {
    let token = getIdTokenFromUrl();
    if (token) {
      // If token is in URL, store it and clear the hash
      localStorage.setItem("id_token", token);
      setIdToken(token);
      window.location.hash = "";
      // Redirect to dashboard if not already there
      if (location.pathname !== "/") {
        navigate("/");
      }
      setLoading(false);
    } else {
      // Otherwise, check for token in localStorage
      token = localStorage.getItem("id_token");
      if (token) {
        const exp = getTokenExpiration(token);
        // If token is expired, remove and redirect to login
        if (exp && Date.now() > exp) {
          localStorage.removeItem("id_token");
          redirectToLogin();
          return;
        }
        setIdToken(token);
        setLoading(false);

        // Set timeout to auto-logout when token expires
        if (exp) {
          const timeout = exp - Date.now();
          if (timeout > 0) {
            setTimeout(() => {
              localStorage.removeItem("id_token");
              redirectToLogin();
            }, timeout);
          } else {
            localStorage.removeItem("id_token");
            redirectToLogin();
          }
        }
      } else {
        // No token found, redirect to login
        redirectToLogin();
      }
    }
  }, []);

  // Memoized context value with logout function
  const value = useMemo(
    () => ({
      idToken,
      logout: () => {
        localStorage.removeItem("id_token");
        redirectToLogin();
      },
    }),
    [idToken]
  );

  // Show loading indicator while checking authentication
  if (loading) {
    return <div>Loading...</div>;
  }

  // Provide authentication context to children
  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};
```

```
