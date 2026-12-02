# Security Review — Task Manager API

> **Course:** مباحث ویژه  
> **Activity:** Chapter 6 — Security Review  
> **Project:** Task Manager API (Activities 3 & 4)  
> **Technology:** Node.js · Express · Docker  
> **Document Type:** Security Assessment & Recommended Controls

---

## Executive Summary

This document reviews the security requirements of the Task Manager API. It defines a role-based access control model for **Member**, **Manager**, and **Admin**, identifies sensitive API operations, and describes five security risks with practical mitigations.

The recommendations are intended for the next secured version of the API. They must not be interpreted as proof that authentication, authorization, or every listed route is already implemented.

### Assessment Scope

- Role and permission design (RBAC)
- Sensitive user and task operations
- Authentication and authorization risks
- Input validation and data protection
- Service availability and data persistence

### Key Findings

| Area | Assessment |
|---|---|
| Authentication | Must be enforced before protected operations |
| Role-based authorization | A server-side RBAC policy is required |
| Resource ownership | Must be checked for every user/task operation |
| Input handling | Validate types, formats, lengths, and allowed fields |
| Availability and persistence | Apply request limits and use durable storage with backups |

---

## 1. Role-Based Access Control (RBAC)

The access model follows the **Principle of Least Privilege**: each role receives only the permissions required for its responsibilities.

### Permission Matrix

| Operation | Admin | Manager | Member | Security Rule |
|---|:---:|:---:|:---:|---|
| View all users | ✅ | 🟡 | ❌ | Manager is limited to their assigned scope |
| View own profile | ✅ | ✅ | ✅ | Users may view their own profile |
| Create users | ✅ | 🟡 | ❌ | Manager only within an explicitly permitted scope |
| Edit own profile | ✅ | ✅ | ✅ | Sensitive fields must be protected |
| Delete user accounts | ✅ | 🟡 | ❌ | Manager requires explicit delegated permission |
| View all tasks | ✅ | 🟡 | ❌ | Member sees only tasks they are allowed to access |
| Create tasks | ✅ | ✅ | ✅ | Owner/creator identity is assigned by the server |
| Edit tasks | ✅ | 🟡 | 🟡 | Manager is scope-limited; Member needs task permission |
| Delete tasks | ✅ | 🟡 | 🟡 | Ownership and delegated permissions are checked |
| Change user roles | ✅ | ❌ | ❌ | Only Admin may change roles |

**Legend:** ✅ Allowed · 🟡 Allowed with restrictions · ❌ Denied

### Authorization Rules

1. Authentication identifies the caller; authorization decides what that caller may do.
2. Enforce permissions on the server for every protected request.
3. Check both the user's role and the ownership/scope of the requested resource.
4. Never trust a client-supplied `role`, `ownerId`, or permission field.
5. Hiding a button in the frontend is not an authorization control.

---

## 2. Sensitive Endpoint Audit

The following table describes security requirements for the Users and Tasks API resources. The paths are an **assessment model for the project**, not a claim that every route has been independently confirmed in the current source code.

| Method | Endpoint | Risk | Required Security Control |
|---|---|:---:|---|
| GET | `/api/users` | High | Restrict to Manager/Admin; return only necessary user fields |
| GET | `/api/users/:id` | Medium | Verify account ownership or administrative permission |
| POST | `/api/users` | Medium | Validate registration data; restrict privileged account creation |
| PUT/PATCH | `/api/users/:id` | High | Check ownership; block unauthorized changes to role and privilege fields |
| DELETE | `/api/users/:id` | High | Restrict deletion; record administrative actions |
| GET | `/api/users/:id/tasks` | Medium | Verify access to the requested user's task list |
| GET | `/api/tasks` | Medium | Filter results on the server according to role and ownership |
| GET | `/api/tasks/:id` | Medium | Verify permission to read the selected task |
| POST | `/api/tasks` | Medium | Derive creator/owner from authenticated identity |
| PUT/PATCH | `/api/tasks/:id` | High | Check task ownership/scope and allowed update fields |
| DELETE | `/api/tasks/:id` | High | Verify delete permission and log sensitive actions |

### Endpoint Security Checklist

- Authenticate requests before protected business logic runs.
- Treat an existing or valid ID as different from permission to access that resource.
- Use field allow-lists to prevent mass assignment.
- Do not expose passwords, tokens, secrets, or unnecessary internal data in responses.
- Return an appropriate authorization response, such as `403 Forbidden`, when access is denied.

---

## 3. Security Risks & Mitigations

### Risk 1 — Missing Authentication / Unauthorized Access

**Description:** If the API does not verify the identity of the requester, an unauthorized party may be able to call protected user or task operations.

**Mitigations:**
- Implement a secure registration and login flow.
- Use a secure session or a validated access token such as JWT.
- Verify credentials in authentication middleware before protected routes execute.
- Use HTTPS in production.
- Reject requests with missing, invalid, or expired credentials.

### Risk 2 — IDOR / Broken Object Level Authorization

**Description:** A user may change a User or Task identifier in a request and attempt to access another person's resource.

**Mitigations:**
- Check resource ownership on the server for every read, update, and delete operation.
- Restrict Member results to resources they are permitted to access.
- Enforce Manager team/project scope.
- Test authorization separately for each operation.
- Deny access when ownership or delegated permission cannot be established.

### Risk 3 — Privilege Escalation

**Description:** If the API accepts a role or privilege value directly from an untrusted request, a Member may attempt to obtain Manager or Admin permissions.

**Mitigations:**
- Store role assignments in trusted server-side data.
- Derive the caller's role from a verified session or signed token.
- Prevent public profile-update endpoints from modifying the `role` field.
- Allow only Admin to change roles.
- Apply role checks in server-side middleware or the authorization layer.

### Risk 4 — Input Validation / Injection / Mass Assignment

**Description:** Invalid or unexpected input may cause application errors, unintended data changes, or injection vulnerabilities.

**Mitigations:**
- Validate input type, format, length, and allowed values.
- Define an allow-list of accepted fields for each endpoint.
- Validate identifiers and task status/priority values.
- Use parameterized database queries or a safe ORM if a database is used.
- Return safe error messages without exposing internal implementation details.

### Risk 5 — Information Disclosure / Denial of Service / Data Loss

**Description:** Sensitive data in API responses or logs may be exposed. Excessive or oversized requests may consume service resources. In-memory data may also be lost when the process restarts.

**Mitigations:**
- Exclude passwords, tokens, and secrets from responses and logs.
- Use security headers, for example through Helmet.
- Apply rate limiting and request-body size limits.
- Monitor unusual traffic and application errors.
- Keep secrets and environment configuration outside source code.
- Use durable storage and maintain backups when persistent data is required.

---

## 4. Existing Controls and Remaining Work

The table below records the previously reported project controls. These statuses should be confirmed against the current source code before being treated as a verified implementation audit.

| Security Control | Previously Reported Status | Follow-up |
|---|---|---|
| Input and allowed-field validation | Reported as implemented | Recheck validation on every route |
| UUID format validation | Reported as implemented | Confirm all relevant identifiers are checked |
| JSON body limit (100 KB) | Reported as implemented | Confirm parser configuration |
| Rate limiting (100 requests / 15 minutes) | Reported as implemented | Review route coverage and production settings |
| Helmet security headers | Reported as implemented | Confirm middleware configuration |
| Disable `X-Powered-By` | Reported as implemented | Confirm Express configuration |
| User authentication | Not confirmed as implemented | Implement and test |
| Role-based access control | Not confirmed as implemented | Implement and test |
| Resource ownership checks | Requires verification/completion | Add object-level authorization tests |
| Persistent database and backups | In-memory storage was previously reported | Confirm current storage and backup strategy |

---

## 5. Recommended Verification Tests

Before considering the API secured, test at least the following cases:

| Test ID | Scenario | Expected Result |
|---|---|---|
| SEC-01 | Request a protected endpoint without credentials | Request is rejected |
| SEC-02 | Member requests another user's private resource | Access is denied |
| SEC-03 | Member attempts to change their role to Admin | Role change is rejected |
| SEC-04 | Request contains an unexpected or disallowed field | Field is rejected or safely ignored |
| SEC-05 | Client exceeds configured request limits | Further requests are limited |

---

## 6. Conclusion

This review defines the access policy for Member, Manager, and Admin, identifies sensitive Users and Tasks operations, and describes five major security risks with corresponding mitigations.

The most important requirements for a safer API are server-side authentication, role-based authorization, resource ownership checks, strict input validation, and protection against excessive requests and data loss.

**Final assessment:** Authentication alone is not sufficient. Every sensitive operation must also verify the caller's role, the requested resource's ownership/scope, and the validity of the submitted data.

---

**Course:** مباحث ویژه  
**Activity:** Chapter 6 — Security Review
