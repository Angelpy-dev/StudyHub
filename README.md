# StudyHub
A real backend heavy project, idea by chatgpt, build by me
Perfect — then let’s slightly upgrade the project so you can properly practice:

* ✅ Authentication (login/register)
* ✅ Authorization (roles, ownership, permissions)
* ✅ JWT
* ✅ Refresh tokens
* ✅ Protected routes
* ✅ Role-based access control (RBAC)

We’ll evolve **StudyHub** into something more real-world.

---

# 🔐 Upgraded Project: StudyHub Pro (Auth + Authorization Focus)

You’ll implement:

* User registration
* Login with JWT
* Role-based permissions
* Resource ownership checks
* Admin-only routes
* Optional: refresh tokens

---

# 🗂 Updated Database Design

## 1️⃣ Users

```js
{
  _id: ObjectId,
  name: String,
  email: { type: String, unique: true },
  passwordHash: String,
  role: "student" | "admin",
  isVerified: Boolean,
  refreshTokens: [String], // optional
  createdAt: Date
}
```

---

## 2️⃣ Courses

```js
{
  _id: ObjectId,
  title: String,
  description: String,
  owner: ObjectId,        // user who created it
  members: [
    {
      user: ObjectId,
      role: "editor" | "viewer"
    }
  ],
  createdAt: Date
}
```

This allows:

* Owner (full control)
* Editors (modify notes/tasks)
* Viewers (read-only)

Great for practicing authorization logic.

---

## 3️⃣ Notes

```js
{
  _id: ObjectId,
  title: String,
  content: String,
  courseId: ObjectId,
  createdBy: ObjectId,
  visibility: "private" | "course",
  createdAt: Date,
  updatedAt: Date
}
```

---

# 🔐 Authentication Practice

## 🧾 Register

* Hash password (bcrypt)
* Save user
* Return JWT

## 🔑 Login

* Compare password
* Generate:

  * Access token (short expiry)
  * Refresh token (long expiry)

## 🔄 Refresh Token

* Verify refresh token
* Issue new access token

---

# 🛡 Authorization Scenarios to Practice

This is where the real learning happens 👇

---

## 1️⃣ Ownership Check

Only owner can:

* Delete course
* Add members
* Change course title

Logic example:

```js
if (course.owner.toString() !== req.user.id) {
   return res.status(403).json({ message: "Forbidden" })
}
```

---

## 2️⃣ Role-Based Access

Admin-only route:

```js
GET /api/admin/users
```

Middleware:

```js
if (req.user.role !== "admin") {
   return res.status(403).json({ message: "Admin only" })
}
```

---

## 3️⃣ Course Membership Authorization

Allow:

* Owner → full access
* Editor → modify notes
* Viewer → read only

You’ll practice:

* Checking embedded array membership
* Checking nested roles

---

## 4️⃣ Private vs Course Visibility

If note.visibility === "private":

* Only creator can see it

If "course":

* Any course member can see it

This forces you to combine:

* Ownership
* Role
* Membership

---

# 🔥 API Structure With Auth

## Public Routes

```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
```

## Protected Routes

```
GET    /api/courses
POST   /api/courses
PUT    /api/courses/:id
DELETE /api/courses/:id
```

Use middleware:

```
authMiddleware → attaches req.user
roleMiddleware → checks admin
ownershipMiddleware → checks owner
```

---

# 🧠 Advanced Practice Ideas

If you want to go deeper:

### ✅ 1. Token Blacklisting (Logout)

Store invalidated tokens in DB.

### ✅ 2. Email Verification

Add `verificationToken` to user.

### ✅ 3. Password Reset

Add reset token with expiration.

### ✅ 4. Rate Limiting

Prevent brute force login.

### ✅ 5. Soft Deletes

Add `isDeleted` field instead of deleting.

---

# 🏗 Architecture Practice

Structure your backend like:

```
controllers/
services/
middlewares/
models/
routes/
utils/
```

Separate:

* Auth logic
* Business logic
* DB logic
* Authorization logic

This is real-world backend structure.

---

# 🎯 What You’ll Actually Learn

By building this properly you’ll understand:

* JWT deeply
* Stateless authentication
* Role-based access control
* Ownership-based authorization
* MongoDB references vs embedding
* Security best practices
* Middleware chaining
* Clean API structure

---

If you tell me:

* What stack? (Node/Express? Nest? Django? FastAPI?)
* Beginner / intermediate level?

I can give you:

* A step-by-step build roadmap
* Or a full production-style folder structure
* Or example middleware implementations
