# Authentication & Authorization in MOH Connect

> **Who is this for?** Anyone new to the project, including interns. You don't need to know
> Spring Security, because we don't use it. Everything here is plain Spring Boot + a small JWT
> library, and every piece of code mentioned below is in this repo.

---

## Table of contents

1. [The two words, in plain English](#1-the-two-words-in-plain-english)
2. [The big picture (one request, start to finish)](#2-the-big-picture-one-request-start-to-finish)
3. [Users and roles](#3-users-and-roles)
4. [Authentication: logging in](#4-authentication-logging-in)
5. [The JWT token](#5-the-jwt-token)
6. [Checking the token on every request (`JwtAuthenticationFilter`)](#6-checking-the-token-on-every-request-jwtauthenticationfilter)
7. [Authorization level 1: role check (`@RequireRoles`)](#7-authorization-level-1-role-check-requireroles)
8. [Authorization level 2: "is this YOUR record?" (ownership / PHM area)](#8-authorization-level-2-is-this-your-record-ownership--phm-area)
9. [The frontend side (React / OHM)](#9-the-frontend-side-react--ohm)
10. [Audit logging](#10-audit-logging)
11. [HTTP status codes cheat-sheet](#11-http-status-codes-cheat-sheet)
12. [How-to recipes](#12-how-to-recipes)
13. [Try it yourself with curl](#13-try-it-yourself-with-curl)
14. [Known limitations / TODO](#14-known-limitations--todo)
15. [File map](#15-file-map)

---

## 1. The two words, in plain English

| Word | Question it answers | Real-life example |
|---|---|---|
| **Authentication** (AuthN) | *"Who are you?"* | Showing your ID card at the hospital gate. |
| **Authorization** (AuthZ) | *"What are you allowed to do?"* | Your ID says "Midwife", so you can enter the ward, but not the pharmacy store room. |

In MOH Connect:

- **Authentication** = logging in with username/email/NIC + password and getting a **JWT token**.
- **Authorization** happens in **two levels**:
  1. **Role check**: "Is a `MOTHER` allowed to call this endpoint at all?"
  2. **Ownership check**: "OK, a `MIDWIFE` can view mother records, but is *this* mother in *her* PHM area?"

---

## 2. The big picture (one request, start to finish)

Base URL of the backend: `http://localhost:8082/api/v1/moh-backend`
(port `8082` and context path `/api/v1/moh-backend` come from `application.properties`).

```
 ┌──────────────┐  1. POST /auth/login {email, password}
 │  React app   │ ─────────────────────────────────────────────►  AuthController → AuthService
 │   (OHM)      │ ◄─────────────────────────────────────────────  2. { token: "eyJ...", role: "MIDWIFE", ... }
 │              │
 │  saves token │  3. GET /mother-records/15
 │ localStorage │     Authorization: Bearer eyJ...
 └──────┬───────┘
        │
        ▼
 ┌─────────────────────────────────────────────────────────────────────────────┐
 │ Spring Boot backend                                                         │
 │                                                                             │
 │  ① JwtAuthenticationFilter   → Is there a valid token?        no → 401      │
 │        puts moh.userId + moh.role on the request                            │
 │                                                                             │
 │  ② RoleAuthorizationInterceptor → Does @RequireRoles allow     no → 403     │
 │        this role on this endpoint?                                          │
 │                                                                             │
 │  ③ Controller → Service: assertCanAccess...()                  no → 403     │
 │        Is this record yours / in your PHM area?                             │
 │                                                                             │
 │  ④ Business logic runs, response returned                         200 ✅    │
 │                                                                             │
 │  ⑤ AuditLogInterceptor → records who changed what (POST/PUT/DELETE)         │
 └─────────────────────────────────────────────────────────────────────────────┘
```

Keep this picture in mind; the rest of this document explains each box.

---

## 3. Users and roles

Every person who can log in has **one row in the `USER` table** (`model/User.java`):

| Column | Meaning |
|---|---|
| `user_id` | Primary key, goes inside the token |
| `username` | Login name |
| `email` | Login email |
| `password_hash` | **Never** the real password, only a hash (see §4) |
| `role` | One of the 4 roles below |
| `is_active` | `false` = blocked from logging in |

The 4 roles are defined in `Enum/UserRole.java`:

| Role | Who | Typical things they do |
|---|---|---|
| `ADMIN` | MOH system admin | Manage users, PHM areas, vaccine schedules, triposha stock |
| `MIDWIFE` | Public Health Midwife (PHM) | Register mothers/babies, add visit records, vaccinations, *only in her PHM area* |
| `DOCTOR` | MOH doctor | Review mother records (approve/flag), clinic sessions |
| `MOTHER` | Pregnant mother / parent | View *her own* records, her babies, request visits |

A `USER` row is only the login account. The **profile** lives in a separate table linked by `user_id`:

```
USER (user_id=42, role=MIDWIFE)  ──►  MIDWIFE (midwife_id=7, user_id=42, phm_area_id=3, name="K. Perera")
USER (user_id=55, role=MOTHER)   ──►  MOTHER  (mother_id=120, user_id=55, nic="199512345678", phm_area_id=3)
USER (user_id=60, role=DOCTOR)   ──►  DOCTOR  (doctor_id=2, user_id=60, license_number=..., phm_area_id=3)
```

> 💡 **Important:** `userId` (login account) and `midwifeId` / `motherId` / `doctorId` (profile)
> are **different numbers**. The token contains `userId`; the code looks up the profile when it needs it.

---

## 4. Authentication: logging in

### 4.1 The endpoint

`POST /auth/login` in `controller/AuthController.java` calls `AuthService.login()`.

Request body (`AuthDtos.LoginRequest`):

```json
{
  "email": "midwife.kamala@moh.lk",
  "password": "MySecret@123"
}
```

> The field is called `email`, but you can type **any of these three** in it:
> 1. an **email** → `midwife.kamala@moh.lk`
> 2. a **username** → `kamala_p`
> 3. a **mother's NIC** → `199512345678` (so mothers can log in with their ID card number)

### 4.2 What `AuthService.login()` does, step by step

```java
// 1. Find the user: try email → then username → then mother's NIC
Optional<User> userOpt = userRepo.findByEmail(identifier);
if (userOpt.isEmpty()) userOpt = userRepo.findByUsername(identifier);
if (userOpt.isEmpty()) userOpt = motherRepo.findByNic(identifier).map(Mother::getUser);

// 2. Check the password against the stored hash
if (!hashService.matches(req.password, user.getPasswordHash())) → "Invalid credentials"

// 3. Block deactivated accounts
if (Boolean.FALSE.equals(user.getIsActive())) → "User is inactive"

// 4. Create a JWT token
String token = jwtService.issueToken(user.getUserId(), user.getEmail(), user.getRole().name());

// 5. Add profile info (name, staffId, PHM area) depending on the role
```

### 4.3 The response (`AuthDtos.AuthResponse`)

Example for a midwife:

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoiTUlEV0lGRSIsInVzZXJJZCI6NDIs...",
  "userId": 42,
  "username": "kamala_p",
  "role": "MIDWIFE",
  "name": "K. Perera",
  "staffId": 7,
  "phmAreaId": 3,
  "phmAreaName": "Maharagama North",
  "licenseNumber": null
}
```

- `staffId` = `midwife_id` for midwives, `doctor_id` for doctors, `mother_id` for mothers.
- `licenseNumber` is only filled for doctors.

### 4.4 How passwords are stored (`util/PasswordHashService.java`)

We **never store the real password**. We store a **hash**, a one-way scrambled version.

- **New passwords** → hashed with **BCrypt** (slow, salted, industry standard).
  Example stored value: `$2a$10$N9qo8uLOickgx2ZMRZoMye...`
- **Old accounts** may still have an unsalted **SHA-256** hash (64 hex chars). `matches()` supports both:

```java
public boolean matches(String plain, String storedHash) {
    if (storedHash.startsWith("$2a$") || storedHash.startsWith("$2b$") || storedHash.startsWith("$2y$")) {
        return bcrypt.matches(plain, storedHash);           // modern accounts
    }
    return hashSha256(plain).equalsIgnoreCase(storedHash);  // legacy accounts
}
```

So when a user logs in, we hash what they typed and compare it with the stored hash.
We can't "decrypt" a hash, which is why **we can't tell anyone their password, only reset it.**

### 4.5 Registration

`POST /auth/register` (public) creates a `USER` row plus, for doctors/midwives, the profile row:

```json
{
  "username": "kamala_p",
  "email": "midwife.kamala@moh.lk",
  "password": "MySecret@123",
  "role": "MIDWIFE",
  "midwifeDetails": {
    "name": "K. Perera",
    "phmAreaId": 3,
    "contactNumber": "0771234567",
    "qualifications": "Diploma in Midwifery"
  }
}
```

Rules enforced in `AuthService.register()`:
- username and email must be unique
- `DOCTOR` requires `doctorDetails` (and a unique `licenseNumber`)
- `MIDWIFE` requires `midwifeDetails`
- `phmAreaId` must exist
- password: 6–30 chars (`@Size` on the DTO)

It returns the same `AuthResponse` as login, so the user is logged in straight away.

> ⚠️ See [§14](#14-known-limitations--todo): register currently trusts the `role` field from the request.

---

## 5. The JWT token

### 5.1 What is a JWT?

A **JSON Web Token** is a string with three parts separated by dots:

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiJtaWR3aWZlLmthbWFsYUBtb2gubGsiLCJ1c2VySWQiOjQyLCJyb2xlIjoiTUlEV0lGRSJ9 . Xk3f9a...
      HEADER                                     PAYLOAD (claims)                                          SIGNATURE
```

If you paste the token into <https://jwt.io>, the **payload** decodes to something like:

```json
{
  "sub": "midwife.kamala@moh.lk",
  "userId": 42,
  "email": "midwife.kamala@moh.lk",
  "role": "MIDWIFE",
  "iat": 1760428800,
  "exp": 1760515200
}
```

| Claim | Meaning |
|---|---|
| `sub` | subject = the user's email |
| `userId` | `USER.user_id` |
| `role` | `ADMIN` / `MIDWIFE` / `DOCTOR` / `MOTHER` |
| `iat` | issued-at time (Unix seconds) |
| `exp` | expiry time. After this the token is rejected |

### 5.2 "Anyone can decode it, so why is it safe?"

Good question! The payload is only **Base64-encoded, not encrypted**, so anyone *can read it*.
The safety comes from the **signature**:

- The server signs the token with a **secret key** (HMAC-SHA256).
- If someone edits the payload (e.g. changes `"role":"MOTHER"` to `"role":"ADMIN"`), the signature
  no longer matches and `jwtService.isValid()` returns `false` → **401**.
- Only the server knows the secret, so only the server can create valid tokens.

> 🔒 Rule: **never put secrets (passwords, NIC, medical data) in the token**, because it is readable.

### 5.3 Where it's configured

`MOH_Connect_Backend/src/main/resources/application.properties`:

```properties
app.jwt.secret-base64=...        # the signing key (Base64)
app.jwt.ttl-millis=86400000      # lifetime = 24 hours
```

`util/JwtService.java` has the helpers:

| Method | What it does |
|---|---|
| `issueToken(userId, email, role)` | Creates a signed token valid for 24h |
| `isValid(token)` | `true` if signature OK **and** not expired |
| `getUserId(token)` | Reads the `userId` claim |
| `getRole(token)` | Reads the `role` claim |

### 5.4 Stateless = no sessions on the server

The server **does not remember** who is logged in. Each request carries its token, and the server
just verifies it. That's why:
- "Logout" only means **the frontend deletes the token** (§9).
- After 24 hours the token expires and the user must log in again.

---

## 6. Checking the token on every request (`JwtAuthenticationFilter`)

File: `config/JwtAuthenticationFilter.java`

A **filter** runs **before** any controller. It's like a security guard at the door.

### 6.1 Public paths (no token needed)

```java
boolean isPublicGet = "GET".equalsIgnoreCase(request.getMethod()) && (
        path.startsWith("/phm-areas")
        || path.startsWith("/session-types")
        || path.startsWith("/section-types")
        || path.startsWith("/vaccine-schedules"));

if ("OPTIONS".equalsIgnoreCase(request.getMethod())   // CORS pre-flight from the browser
        || "/auth/login".equals(path)
        || "/auth/register".equals(path)
        || "/".equals(path) || path.isEmpty()
        || isPublicGet) {
    ... let it through
}
```

Why are these public?
- **Login/register:** you don't have a token yet!
- **`GET /phm-areas`:** the registration form needs the PHM area dropdown before login.
- **Vaccine schedules, session/section types:** reference data, nothing personal.
- **`OPTIONS`:** browsers send this automatically before cross-origin requests (CORS).

> Note: only **GET** is public. `POST /phm-areas` (creating an area) still needs a token.

### 6.2 Every other path

```java
String authorization = request.getHeader("Authorization");
if (authorization == null || !authorization.startsWith("Bearer "))  → 401 "Missing Bearer token"

String token = authorization.substring("Bearer ".length()).trim();
if (!jwtService.isValid(token))                                     → 401 "Invalid or expired token"

if (userId == null || role == null || role.isBlank())               → 401 "Token is missing required claims"

// ✅ Valid: remember who is calling, for the rest of this request
request.setAttribute("moh.userId", userId);   // e.g. 42
request.setAttribute("moh.role",   role);     // e.g. "MIDWIFE"
filterChain.doFilter(request, response);
```

The two **request attributes** `moh.userId` and `moh.role` are the key outputs. Everything after
this point (role check, ownership check, audit log) reads them. The constants are
`JwtAuthenticationFilter.USER_ID_ATTRIBUTE` and `JwtAuthenticationFilter.ROLE_ATTRIBUTE`.

> 🔑 Controllers must **never** trust a `userId` or `role` sent in the request body/params for
> security decisions. Always use the attributes the filter set from the signed token.

---

## 7. Authorization level 1: role check (`@RequireRoles`)

### 7.1 The annotation

`config/RequireRoles.java` is our own tiny annotation:

```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface RequireRoles {
    String[] value();
}
```

You put it on a controller method (or on the whole controller class) to say *which roles may call it*.

### 7.2 Real examples from our controllers

```java
// controller/MotherRecordController.java
@PostMapping
@RequireRoles({"MIDWIFE", "DOCTOR"})                // mothers can't create clinical records
public ResponseEntity<?> createMotherRecord(...)

@GetMapping("/{id}")
@RequireRoles({"MIDWIFE", "DOCTOR", "MOTHER"})      // a mother can VIEW a record (if it's hers, see §8)
public ResponseEntity<?> getMotherRecordById(...)

@GetMapping("/review-queue")
@RequireRoles({"DOCTOR", "MIDWIFE"})                // the ANC review workflow
public ResponseEntity<?> getReviewQueue(...)

// controller/AuthController.java
@GetMapping("/midwives")
@RequireRoles("ADMIN")                              // only admins list/manage users
public ResponseEntity<...> getAllMidwives()
```

### 7.3 Who enforces it: `RoleAuthorizationInterceptor`

File: `config/RoleAuthorizationInterceptor.java`, registered for all paths in `config/WebConfig.java`.

An **interceptor** runs after the filter, right before the controller method. It knows *which*
method is about to run, so it can read its annotation:

```java
RequireRoles required = findAnnotation(method, RequireRoles.class);   // method level first
if (required == null) required = findAnnotation(controllerClass, RequireRoles.class); // then class level
if (required == null) return true;            // no annotation → any logged-in user may call it

String role = (String) request.getAttribute("moh.role");   // set by the JWT filter
boolean allowed = role != null && Arrays.stream(required.value())
        .anyMatch(expected -> expected.equalsIgnoreCase(role));

if (!allowed) → 403 {"error":"Insufficient role"}
```

### 7.4 Example

| Who calls `POST /mother-records?pregnancyId=10` | Result |
|---|---|
| No token | **401** from the filter (never reaches the interceptor) |
| `MOTHER` token | **403** `Insufficient role` (`MOTHER` isn't in `{"MIDWIFE","DOCTOR"}`) |
| `MIDWIFE` token | Passes level 1 → goes on to the ownership check (§8) |

> ⚠️ **No annotation = open to every logged-in user**, including mothers. Always add
> `@RequireRoles` to new endpoints (see [§12](#12-how-to-recipes)).

---

## 8. Authorization level 2: "is this YOUR record?" (ownership / PHM area)

The role check alone isn't enough. Example:

> Midwife Kamala (PHM area **3**, Maharagama North) has role `MIDWIFE`, so she passes `@RequireRoles`
> on `GET /mother-records/{id}`. But should she see a mother from PHM area **9**, in another district?
> **No.**

This finer check lives in the **service layer**, because only the service loads the record and knows
which mother / area it belongs to.

### 8.1 How the controller passes "who is calling" to the service

```java
// controller/MotherRecordController.java
MotherRecord record = motherRecordService.getMotherRecordById(id,
        (Integer) request.getAttribute("moh.userId"),   // 42
        (String)  request.getAttribute("moh.role"));    // "MIDWIFE"
```

### 8.2 The check itself

`PregnancyService.assertCanAccessMother(...)` (similar ones exist in `BabyService`,
`BabyRecordService`, `BabyVaccinationService`, etc.):

```java
public void assertCanAccessMother(Mother mother, Integer userId, String role) {
    if ("MOTHER".equalsIgnoreCase(role)) {
        // A mother may only see HER OWN data
        if (mother.getUser() == null || !userId.equals(mother.getUser().getUserId())) {
            throw new IllegalStateException("Mothers can only access their own records");
        }
        return;
    }
    if ("MIDWIFE".equalsIgnoreCase(role)) {
        // A midwife may only see mothers in HER PHM area
        Integer areaId = midwifeRepository.findByUser_UserId(userId)
                .orElseThrow(() -> new IllegalStateException("Midwife not found"))
                .getPhmArea().getPhmAreaId();
        if (mother.getPhmArea() == null || !areaId.equals(mother.getPhmArea().getPhmAreaId())) {
            throw new IllegalStateException("Midwives can only access mothers in their PHM area");
        }
    }
    // DOCTOR and ADMIN: no extra restriction
}
```

### 8.3 The rules in one table

| Role | Can access a mother/baby record when... |
|---|---|
| `MOTHER` | the record belongs to **her** (`mother.user_id == token.userId`) |
| `MIDWIFE` | the mother is in **her PHM area** (`mother.phm_area_id == midwife.phm_area_id`) |
| `DOCTOR` | always (no area restriction today) |
| `ADMIN` | always |

For **babies**, the check goes through the baby's mother: `baby → motherId → same rules as above`.

### 8.4 Walk-through example

Setup:
- Mother **Nimali** → `mother_id=120`, `user_id=55`, `phm_area_id=3`
- Mother **Sunethra** → `mother_id=121`, `user_id=56`, `phm_area_id=9`
- Midwife **Kamala** → `user_id=42`, `phm_area_id=3`

| Request | Token | Result | Why |
|---|---|---|---|
| View Nimali's record | Nimali (55, MOTHER) | ✅ 200 | her own |
| View Sunethra's record | Nimali (55, MOTHER) | ❌ 403 | "Mothers can only access their own records" |
| View Nimali's record | Kamala (42, MIDWIFE) | ✅ 200 | same area (3 = 3) |
| View Sunethra's record | Kamala (42, MIDWIFE) | ❌ 403 | "Midwives can only access mothers in their PHM area" (3 ≠ 9) |
| View Sunethra's record | any DOCTOR | ✅ 200 | doctors not area-restricted |

The service throws `IllegalStateException`, and the controller catches it and returns **403**
(some older endpoints map it to 400/404; check the controller).

### 8.5 "List" endpoints filter instead of throwing

For lists (e.g. the doctor's review queue, a midwife's mothers), the service usually **filters by the
caller's PHM area** in the query instead of throwing. Example from `MotherRecordController`:

```java
/**
 * Doctor: records waiting for review in their PHM area (default status SUBMITTED).
 * Midwife: records the doctor flagged in their PHM area (default status FLAGGED).
 */
@GetMapping("/review-queue")
```

---

## 9. The frontend side (React / OHM)

Folder: `OHM/src`

### 9.1 Logging in & storing the token: `context/AuthContext.js`

```js
const login = async (email, password) => {
  const data = await authAPI.login(email, password);      // POST /auth/login
  const { token: jwt, ...userInfo } = data;
  localStorage.setItem('token', jwt);                      // the JWT
  localStorage.setItem('user', JSON.stringify(userInfo));  // role, name, phmAreaName...
  saveAuthSession({ ...data, loginTime: new Date().toISOString() }); // legacy key moh.auth.session
  setToken(jwt);
  setUser(userInfo);
  return data;
};
```

- On page refresh, `AuthProvider` reads `token` and `user` back from `localStorage`, so you stay logged in.
- Any component can do `const { user, isAuthenticated, logout } = useAuth();`

### 9.2 Logging out

```js
const logout = () => {
  clearAuthSession();   // removes 'token', 'user', 'moh.auth.session' from localStorage
  setToken(null);
  setUser(null);
};
```

There is no backend call. Because tokens are stateless (§5.4), deleting the token **is** the logout.

### 9.3 Sending the token with every API call: `services/api.js`

```js
const API_BASE_URL = process.env.REACT_APP_API_BASE_URL || "http://localhost:8082/api/v1/moh-backend";
const getToken = () => localStorage.getItem("token");

const headers = (json = true) => {
  const h = {};
  const token = getToken();
  if (token) h["Authorization"] = `Bearer ${token}`;   // ← this is what the filter checks
  if (json) h["Content-Type"] = "application/json";
  return h;
};
```

Errors from the backend (`{"error": "Insufficient role"}`, etc.) are turned into a readable message by
`handleResponse()`.

### 9.4 Protecting pages: `ProtectedRoute` in `App.js`

```jsx
const roleHome = {
  ADMIN:   "/admin/dashboard",
  MIDWIFE: "/midwife/dashboard",
  DOCTOR:  "/doctor/dashboard",
  MOTHER:  "/mother/dashboard",
};

const ProtectedRoute = ({ roles, children }) => {
  const { user, loading, isAuthenticated } = useAuth();
  if (loading) return <div>Loading session...</div>;
  if (!isAuthenticated) return <Navigate to="/" replace />;           // not logged in → landing page
  const role = user?.role?.toUpperCase();
  if (roles && !roles.includes(role)) {
    return <Navigate to={roleHome[role] || "/"} replace />;           // wrong role → your own dashboard
  }
  return children;
};

// usage
<Route path="/midwife/dashboard"
       element={<ProtectedRoute roles={["MIDWIFE"]}><MidwifeDashboard /></ProtectedRoute>} />
```

Example: a mother who types `/admin/dashboard` in the address bar gets redirected to `/mother/dashboard`.

> 🚨 **Very important concept:** frontend checks are **only for user experience**. Anyone can open
> DevTools, edit `localStorage`, or call the API directly with Postman/curl. **Real security is always
> the backend** (§6–§8). If you hide a button in React, still make sure the endpoint has
> `@RequireRoles` and an ownership check.

---

## 10. Audit logging

File: `config/AuditLogInterceptor.java` (uses `AuditLogService`)

After every **mutation** (`POST`, `PUT`, `PATCH`, `DELETE`) finishes, the interceptor records who did it
(using `moh.userId` / `moh.role` from the token), what endpoint was called and the outcome. This answers
"*who changed this mother's record?*". It's not a security gate itself, but it relies on authentication
being in place.

---

## 11. HTTP status codes cheat-sheet

| Code | Meaning in our system | Typical cause | Who returns it |
|---|---|---|---|
| **401 Unauthorized** | "I don't know who you are" | No token, bad token, expired token (>24h) | `JwtAuthenticationFilter` |
| **403 Forbidden** | "I know who you are, but you can't do this" | Wrong role, or not your record / not your PHM area | `RoleAuthorizationInterceptor` / service checks |
| **400 Bad Request** | Bad input, including wrong password on login | `IllegalArgumentException` | `GlobalExceptionHandler` / controllers |
| **200 / 201 / 204** | Success | | |

Debug tip: **401 → check the token** (is it sent? expired?). **403 → check the role / PHM area.**

---

## 12. How-to recipes

### 12.1 Adding a new protected endpoint

```java
@GetMapping("/{id}/growth-summary")
@RequireRoles({"MIDWIFE", "DOCTOR", "MOTHER"})                 // ① level 1: role
public ResponseEntity<?> getGrowthSummary(@PathVariable Integer id, HttpServletRequest request) {
    Integer userId = (Integer) request.getAttribute(JwtAuthenticationFilter.USER_ID_ATTRIBUTE);
    String role    = (String)  request.getAttribute(JwtAuthenticationFilter.ROLE_ATTRIBUTE);
    try {
        return ResponseEntity.ok(babyService.getGrowthSummary(id, userId, role)); // ② pass caller to service
    } catch (IllegalStateException e) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN).body(e.getMessage());
    }
}

// in the service
public GrowthSummary getGrowthSummary(Integer babyId, Integer userId, String role) {
    Baby baby = babyRepository.findById(babyId).orElseThrow(...);
    assertCanAccessMother(baby.getMotherId(), userId, role);    // ③ level 2: ownership / area
    ...
}
```

Checklist:
- [ ] `@RequireRoles` with the **smallest** set of roles that need it
- [ ] Take `userId`/`role` from **request attributes**, never from the body or query params
- [ ] Call the matching `assertCanAccess...` method in the service for any mother/baby data
- [ ] Return **403** for access-denied errors
- [ ] If the page is new in React, wrap the route in `<ProtectedRoute roles={[...]}>`

### 12.2 Making an endpoint public

Only for non-personal reference data. Add it to the `isPublicGet` list in `JwtAuthenticationFilter`.
Think twice before doing this, and get it reviewed.

### 12.3 Adding a new role

1. Add it to `Enum/UserRole.java` (and the DB enum/column; see the DB schema change process).
2. Add it to the relevant `@RequireRoles(...)` lists.
3. Decide its rules in the `assertCanAccess...` methods (the default is **no restriction**, so be careful!).
4. Add a `roleHome` entry and routes in `App.js`.

---

## 13. Try it yourself with curl

```bash
BASE=http://localhost:8082/api/v1/moh-backend

# 1) Log in (use any test account you have)
curl -s -X POST $BASE/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"<username-or-email>","password":"<password>"}'
# → copy the "token" value

TOKEN=eyJhbGciOi...

# 2) Public endpoint: works without a token
curl -s $BASE/phm-areas

# 3) Protected endpoint without a token → 401 {"error":"Missing Bearer token"}
curl -i $BASE/auth/midwives

# 4) Same endpoint with a non-admin token → 403 {"error":"Insufficient role"}
curl -i $BASE/auth/midwives -H "Authorization: Bearer $TOKEN"

# 5) With an ADMIN token → 200 + list of midwives
```

You can also paste `$TOKEN` into <https://jwt.io> to see the `userId`, `role` and `exp` inside it
(only do this with **local/test** tokens).

---

## 14. Known limitations / TODO

Be aware of these. They're known, and some are planned for later:

| # | Issue | Risk | Suggested fix |
|---|---|---|---|
| 1 | `POST /auth/register` is public **and** accepts any `role`, including `ADMIN` | Anyone could create an admin account | Allow only `MOTHER` self-registration; make staff/admin creation `@RequireRoles("ADMIN")` |
| 2 | Some controllers have **no** `@RequireRoles` (`SectionController`, `NotificationTypeController`, `GrowthStandardController`, parts of `PhmAreaController`, `SessionTypeController`, `VaccineScheduleController`) | Any logged-in user (even a mother) can call them, writes included | Add annotations, e.g. `ADMIN` for writes |
| 3 | Doctors aren't restricted to their PHM area | Doctor can see all mothers | Clinical/policy decision; add a `DOCTOR` branch to the `assertCanAccess...` methods if needed |
| 4 | JWT secret is in `application.properties` | Anyone with the repo can forge tokens | Move to an environment variable / secret store before production |
| 5 | Tokens can't be revoked; deactivating a user doesn't kill an existing token | Up to 24h of access after deactivation | Shorter TTL + refresh tokens, or check `is_active` in the filter |
| 6 | Legacy SHA-256 password hashes are still accepted | Weak hashes for old accounts | Re-hash to BCrypt on successful login |
| 7 | CORS only allows `localhost:3000` and `localhost:3002` (`WebConfig`) | Production frontend will be blocked | Add the production origin |
| 8 | Token is stored in `localStorage` | Readable by an XSS attack | Keep the UI XSS-free (React escapes by default; avoid `dangerouslySetInnerHTML`) |

---

## 15. File map

### Backend: `MOH_Connect_Backend/src/main/java/com/moh/moh_backend/`

| File | Role in auth |
|---|---|
| `controller/AuthController.java` | `/auth/login`, `/auth/register`, admin user management |
| `service/AuthService.java` | Login/register logic, builds the auth response |
| `dto/AuthDtos.java` | `LoginRequest`, `RegisterRequest`, `AuthResponse`, `UserResponse` |
| `util/JwtService.java` | Create / validate / read JWTs |
| `util/PasswordHashService.java` | BCrypt (+ legacy SHA-256) hashing |
| `config/JwtAuthenticationFilter.java` | **AuthN**: checks the token on every request, sets `moh.userId` / `moh.role` |
| `config/RequireRoles.java` | The `@RequireRoles` annotation |
| `config/RoleAuthorizationInterceptor.java` | **AuthZ level 1**: enforces `@RequireRoles` |
| `config/WebConfig.java` | Registers interceptors + CORS |
| `config/AuditLogInterceptor.java` | Logs who changed what |
| `service/PregnancyService.java`, `BabyService.java`, `BabyRecordService.java`, `BabyVaccinationService.java`, ... | **AuthZ level 2**: `assertCanAccess...` ownership / PHM-area checks |
| `Enum/UserRole.java` | `ADMIN`, `MIDWIFE`, `DOCTOR`, `MOTHER` |
| `resources/application.properties` | `app.jwt.secret-base64`, `app.jwt.ttl-millis` |

### Frontend: `OHM/src/`

| File | Role in auth |
|---|---|
| `context/AuthContext.js` | `login()`, `logout()`, `useAuth()`, restores the session on refresh |
| `services/authApi.js` | Save/clear the session in `localStorage` |
| `services/api.js` | Adds `Authorization: Bearer <token>` to every request |
| `App.js` | `ProtectedRoute` + `roleHome` redirects |

---

**One-sentence summary:** you log in → get a signed JWT (userId + role, valid 24h) → the React app
sends it on every request → `JwtAuthenticationFilter` verifies it (else **401**) →
`@RequireRoles` checks your role (else **403**) → the service checks the record is yours or in your
PHM area (else **403**) → the request runs and is audit-logged.

