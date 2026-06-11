# Smart Job Portal — Relational Database Schema

> **Role:** Senior Database Architect
> **Database:** PostgreSQL
> **Version:** 1.0.0

---

## Design Principles

- All primary keys use `UUID` for distributed-system safety and to avoid enumeration attacks.
- `created_at` and `updated_at` timestamps on every table for full audit trails.
- Soft deletes (`deleted_at`) on user-facing tables to preserve referential integrity.
- Passwords are **never** stored in plaintext — only bcrypt hashes.

---

## Table 1 — `users`

Stores all user accounts across all roles (students, employers, admins).

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | **PK**, NOT NULL, DEFAULT `gen_random_uuid()` | Unique user identifier |
| `email` | `VARCHAR(255)` | NOT NULL, UNIQUE | Login email address |
| `password_hash` | `VARCHAR(255)` | NOT NULL | bcrypt-hashed password |
| `role` | `ENUM('STUDENT','EMPLOYER','ADMIN')` | NOT NULL, DEFAULT `'STUDENT'` | User role |
| `full_name` | `VARCHAR(150)` | NOT NULL | Display name |
| `phone` | `VARCHAR(20)` | NULL | Optional contact number |
| `profile_picture_url` | `TEXT` | NULL | Avatar/profile image URL |
| `is_email_verified` | `BOOLEAN` | NOT NULL, DEFAULT `FALSE` | Email verification flag |
| `is_active` | `BOOLEAN` | NOT NULL, DEFAULT `TRUE` | Account active/suspended flag |
| `last_login_at` | `TIMESTAMP` | NULL | Timestamp of most recent login |
| `created_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record creation time |
| `updated_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record last update time |
| `deleted_at` | `TIMESTAMP` | NULL | Soft delete timestamp |

---

## Table 2 — `student_profiles`

Extended profile data for users with role `STUDENT`.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | **PK**, NOT NULL, DEFAULT `gen_random_uuid()` | Profile identifier |
| `user_id` | `UUID` | NOT NULL, UNIQUE, **FK → users(id)** | One-to-one link to users |
| `university` | `VARCHAR(200)` | NULL | University / institution name |
| `degree` | `VARCHAR(100)` | NULL | Degree type (e.g., B.Tech, MBA) |
| `major` | `VARCHAR(100)` | NULL | Field of study |
| `graduation_year` | `SMALLINT` | NULL | Expected/actual graduation year |
| `cgpa` | `NUMERIC(3,2)` | NULL | GPA/CGPA (e.g., 8.75) |
| `resume_url` | `TEXT` | NULL | URL to uploaded resume file |
| `linkedin_url` | `TEXT` | NULL | LinkedIn profile URL |
| `github_url` | `TEXT` | NULL | GitHub profile URL |
| `bio` | `TEXT` | NULL | Short personal bio |
| `created_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record creation time |
| `updated_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record last update time |

---

## Table 3 — `employer_profiles`

Extended profile data for users with role `EMPLOYER`.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | **PK**, NOT NULL, DEFAULT `gen_random_uuid()` | Profile identifier |
| `user_id` | `UUID` | NOT NULL, UNIQUE, **FK → users(id)** | One-to-one link to users |
| `company_name` | `VARCHAR(200)` | NOT NULL | Registered company name |
| `industry` | `VARCHAR(100)` | NULL | Industry sector |
| `company_size` | `ENUM('1-10','11-50','51-200','201-500','500+')` | NULL | Headcount range |
| `website_url` | `TEXT` | NULL | Company website |
| `logo_url` | `TEXT` | NULL | Company logo image URL |
| `description` | `TEXT` | NULL | About the company |
| `is_verified` | `BOOLEAN` | NOT NULL, DEFAULT `FALSE` | Admin-verified employer flag |
| `created_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record creation time |
| `updated_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record last update time |

---

## Table 4 — `categories`

Master taxonomy for job categorization (supports parent–child hierarchy).

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | **PK**, NOT NULL, DEFAULT `gen_random_uuid()` | Category identifier |
| `name` | `VARCHAR(100)` | NOT NULL, UNIQUE | Category display name (e.g., Engineering) |
| `slug` | `VARCHAR(100)` | NOT NULL, UNIQUE | URL-safe identifier (e.g., `engineering`) |
| `parent_id` | `UUID` | NULL, **FK → categories(id)** | Self-referencing FK for sub-categories |
| `description` | `TEXT` | NULL | Optional category description |
| `icon_url` | `TEXT` | NULL | Category icon for UI display |
| `is_active` | `BOOLEAN` | NOT NULL, DEFAULT `TRUE` | Whether category is visible |
| `sort_order` | `SMALLINT` | NOT NULL, DEFAULT `0` | Display ordering weight |
| `created_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record creation time |
| `updated_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record last update time |

---

## Table 5 — `skills`

Standardized skills library used for tagging both jobs and student profiles.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | **PK**, NOT NULL, DEFAULT `gen_random_uuid()` | Skill identifier |
| `name` | `VARCHAR(100)` | NOT NULL, UNIQUE | Skill name (e.g., Python, React) |
| `slug` | `VARCHAR(100)` | NOT NULL, UNIQUE | URL-safe slug |
| `category_id` | `UUID` | NULL, **FK → categories(id)** | Skill's parent category |
| `created_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record creation time |

---

## Table 6 — `job_listings`

Core table for all job and internship postings.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | **PK**, NOT NULL, DEFAULT `gen_random_uuid()` | Listing identifier |
| `employer_id` | `UUID` | NOT NULL, **FK → users(id)** | Posting employer (user) |
| `category_id` | `UUID` | NOT NULL, **FK → categories(id)** | Primary job category |
| `title` | `VARCHAR(200)` | NOT NULL | Job title |
| `description` | `TEXT` | NOT NULL | Full job description |
| `responsibilities` | `TEXT` | NULL | Key responsibilities |
| `requirements` | `TEXT` | NULL | Qualifications and requirements |
| `location` | `VARCHAR(200)` | NULL | City / State / Remote |
| `job_type` | `ENUM('INTERNSHIP','PART_TIME','FULL_TIME','CONTRACT','REMOTE')` | NOT NULL | Employment type |
| `salary_min` | `NUMERIC(12,2)` | NULL | Minimum salary (annual) |
| `salary_max` | `NUMERIC(12,2)` | NULL | Maximum salary (annual) |
| `openings_count` | `SMALLINT` | NOT NULL, DEFAULT `1` | Number of open positions |
| `experience_level` | `ENUM('ENTRY','MID','SENIOR','ANY')` | NOT NULL, DEFAULT `'ANY'` | Required experience level |
| `status` | `ENUM('DRAFT','PENDING_REVIEW','ACTIVE','PAUSED','CLOSED','REJECTED')` | NOT NULL, DEFAULT `'DRAFT'` | Listing lifecycle state |
| `application_deadline` | `DATE` | NULL | Last date to apply |
| `published_at` | `TIMESTAMP` | NULL | When listing went live |
| `created_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record creation time |
| `updated_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Record last update time |
| `deleted_at` | `TIMESTAMP` | NULL | Soft delete timestamp |

---

## Table 7 — `job_skills`

Junction table linking job listings to required/preferred skills (many-to-many).

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `job_id` | `UUID` | NOT NULL, **FK → job_listings(id)** | Reference to job listing |
| `skill_id` | `UUID` | NOT NULL, **FK → skills(id)** | Reference to skill |
| `is_required` | `BOOLEAN` | NOT NULL, DEFAULT `TRUE` | `TRUE` = required, `FALSE` = preferred |

> **PK:** Composite `(job_id, skill_id)`

---

## Table 8 — `student_skills`

Junction table linking students to their skills (many-to-many).

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `student_id` | `UUID` | NOT NULL, **FK → users(id)** | Reference to student user |
| `skill_id` | `UUID` | NOT NULL, **FK → skills(id)** | Reference to skill |
| `proficiency` | `ENUM('BEGINNER','INTERMEDIATE','ADVANCED','EXPERT')` | NULL | Self-assessed skill level |

> **PK:** Composite `(student_id, skill_id)`

---

## Table 9 — `applications`

Tracks student applications to job listings.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | `UUID` | **PK**, NOT NULL, DEFAULT `gen_random_uuid()` | Application identifier |
| `job_id` | `UUID` | NOT NULL, **FK → job_listings(id)** | Applied job listing |
| `student_id` | `UUID` | NOT NULL, **FK → users(id)** | Applying student |
| `cover_letter` | `TEXT` | NULL | Optional cover letter text |
| `resume_url` | `TEXT` | NULL | Resume submitted with application |
| `status` | `ENUM('APPLIED','SHORTLISTED','INTERVIEWED','OFFERED','REJECTED','WITHDRAWN')` | NOT NULL, DEFAULT `'APPLIED'` | Application pipeline stage |
| `employer_notes` | `TEXT` | NULL | Internal notes by employer (not visible to student) |
| `applied_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Application submission time |
| `updated_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | Last status update time |

> **UNIQUE:** `(job_id, student_id)` — prevents duplicate applications.

---

## Table 10 — `saved_jobs`

Tracks jobs bookmarked/wishlisted by students.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `student_id` | `UUID` | NOT NULL, **FK → users(id)** | Student who saved the job |
| `job_id` | `UUID` | NOT NULL, **FK → job_listings(id)** | Saved job listing |
| `saved_at` | `TIMESTAMP` | NOT NULL, DEFAULT `NOW()` | When the job was saved |

> **PK:** Composite `(student_id, job_id)`

---

## Entity Relationship Summary

```
users
  ├── 1:1 ──► student_profiles
  ├── 1:1 ──► employer_profiles
  ├── 1:N ──► job_listings      (as employer)
  ├── 1:N ──► applications      (as student)
  ├── M:N ──► skills             via student_skills
  └── M:N ──► job_listings       via saved_jobs

categories
  ├── self-ref (parent_id)       (sub-categories)
  ├── 1:N ──► job_listings
  └── 1:N ──► skills

job_listings
  ├── M:N ──► skills             via job_skills
  └── 1:N ──► applications
```

---

*Smart Job Portal — Database Schema v1.0.0*
