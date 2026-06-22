# Smart Job Portal — Product Requirements

> **Role:** Senior Employee Manager
> **Document Type:** Product Requirements
> **Version:** 1.0.0
> **Status:** Draft

---

## 1. Core Objective

The **Smart Job Portal** is a web-based platform designed to bridge the gap between students seeking employment opportunities and employers looking for fresh talent. The system enables students to discover, apply for, and track job and internship opportunities — while giving employers a streamlined pipeline to post, manage, and evaluate candidates. The portal leverages intelligent categorization and personalized recommendations to surface the most relevant opportunities for each student's profile, skills, and career aspirations.

---

## 2. Target Audience

| Segment | Description |
|---|---|
| **Primary — Students** | Undergraduate and postgraduate students actively seeking internships, part-time jobs, or full-time placements. Includes fresh graduates within 1 year of graduation. |
| **Secondary — Employers** | Companies, startups, and organizations posting job listings and internship openings targeted at student talent. |
| **Tertiary — Placement Officers** | University career cell coordinators who oversee student applications, approve postings, and generate placement reports. |

---

## 3. Core Features

### 3.1 Authentication & User Management

- **Student Registration & Login** — Email/password registration with optional OAuth (Google, LinkedIn). Students complete a profile with education details, skills, resume, and career interests.
- **Employer Registration & Login** — Company account creation with domain-verified email and profile (company name, industry, size, description).
- **Role-Based Access Control (RBAC)** — Three roles: `STUDENT`, `EMPLOYER`, `ADMIN`. Each role has scoped permissions across the portal.
- **Email Verification** — Mandatory email verification before account activation.
- **Password Reset** — Secure token-based password reset via email.
- **Session Management** — JWT-based stateless authentication with token refresh and expiry.
- **Admin Panel** — Super-admin dashboard to manage users, approve employer accounts, and moderate listings.

### 3.2 Job Creation & Posting

- **Job Listing Creation (Employer)** — Employers can create listings with: title, description, responsibilities, required skills, location, job type, salary range, application deadline, and number of openings.
- **Draft & Publish Workflow** — Listings can be saved as drafts before publishing. Admins can require approval before a listing goes live.
- **Listing Management** — Employers can edit, pause, reactivate, or close listings at any time.
- **Application Tracking** — Employers view all applications per listing, update application statuses (`APPLIED → SHORTLISTED → INTERVIEWED → OFFERED → REJECTED`), and communicate with candidates.
- **Job Expiry** — Listings automatically close after their deadline; employers are notified.

### 3.3 Categorization & Discovery

- **Category Taxonomy** — Jobs are tagged with a primary category (e.g., Engineering, Marketing, Finance, Design) and one or more sub-categories (e.g., Frontend Development, Digital Marketing).
- **Skill-Based Tagging** — Each listing is tagged with required and preferred skills drawn from a standardized skills library (e.g., Python, React, SQL, Communication).
- **Job Type Filter** — Listings classified by type: `INTERNSHIP`, `PART_TIME`, `FULL_TIME`, `CONTRACT`, `REMOTE`.
- **Smart Search** — Full-text search across titles, descriptions, and tags with auto-suggest.
- **Personalized Feed** — Algorithm-driven job recommendations based on student's profile, applied skills, saved jobs, and browsing history.
- **Saved Jobs / Wishlist** — Students can bookmark listings for later review.
- **Advanced Filters** — Filter by location, salary range, job type, category, experience level, and posting date.

---

*Smart Job Portal — Requirements v1.0.0*
