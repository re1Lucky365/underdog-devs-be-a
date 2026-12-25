47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.
# Underdog Devs

## Product Mission and Goals

Underdog Devs is a group of software developers supporting the formerly incarcerated & disadvantaged in their transition into the software industry.

## Getting Started

The base technologies are JavaScript, HTML and CSS. The frontend leverages [React](https://reactjs.org/), the backend uses [Express](https://expressjs.com/) and [PostgreSQL](https://www.postgresql.org/), the server runs on [Heroku](https://www.heroku.com/), and the authentication workflow runs on [Okta](https://developer.okta.com/okta-sdk-nodejs/jsdocs/).

### Developer Instructions

1. From the backend directory, in your terminal:
   1. Create an environment file (.env) and populate the environment variables (Migrate/Seed your local database)
   1. Make sure the `.env` is in your `.gitignore`
   1. Follow the [Lambda instructions](https://docs.labs.lambdaschool.com/api/#setup-postgres) to set up the local PostgreSQL database
      - In addition, create a 'test' database (for use in integration testing), and set the `TESTING_DATABASE_URL` environment variable, following the format of the `DATABASE_URL` variable, inside of your `.env` file to configure your connection to it. For reference this format is: `postgresql://USERNAME:PASSWORD@localhost:8080/DATABASE_NAME`
   1. Download the server dependencies by running `npm install`
   1. Migrate your tables by running `npm run knex migrate:latest`
   1. Seed your tables by running `npm run knex seed:run`
   1. Start up the server by running `npm run watch:dev`
1. From the frontend directory in your terminal:
   1. Download the frontend dependencies by running `npm install`
   1. Start up the app by running `npm start`

## Database Design

[DB Designer](https://dbdesigner.page.link/TpVFGQTXgwyFKyDg8)

[Whimsical Relational Database Design](https://whimsical.com/relationship-tables-and-api-s-backend-3TEHn4ZVYCjj6CKHua8BB8)

# Endpoints

## Response Codes

[Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#server_error_responses)
Please see [this file](./__tests__/README.md) for more info.

## Status

| Method | Endpoint | Request Body | Returns                    |
| ------ | -------- | ------------ | -------------------------- |
| GET    | `/`      | -            | `{ api: "up", timestamp }` |

## User Authorization

###### Except for non-logged in features, users must be logged in to access all endpoints

| User       | Authorization                   |
| ---------- | ------------------------------- |
| SuperAdmin | `only SuperAdmin can access`    |
| Admin      | `only admin and up can access`  |
| Mentor     | `only mentor and up can access` |
|            | `Anyone has access`             |

## Profiles

###### Reference profile schema:

    {
        "profile_id": "00ulzfj6nX72gu3Nh4d6",
        "email": "email@email.mail",
        "first_name":"John",
        "last_name":"Doe",
        "location": "Sedona, Arizona",
        "company": "Unemployed",
        "tech_stack": ["react", "msPaint"],
        "role_id": 3,
        "created_at": "2022-03-30T23:36:21.053Z",
        "updated_at": "2022-03-30T23:36:21.053Z",
        "is_active": true,
        "progress_status": null,
        "attendance_rate": 0.4689,
        "progress_id": null
    }

| Method | Endpoint                     | Required Request Body | Returns                                      | User Auth    |  DS API? |
| ------ | ---------------------------- | --------------------- | -------------------------------------------- | ------------ | -------- |
| GET    | `/profile`                   | -                     | `get all profiles`                           | `Admin`      |  false   |
| GET    | `/profile/:id`               | -                     | `get profile by id`                          | `Admin`      |  false   |
| GET    | `/profile/current_user`      | -                     | `get current profile`                        |              |  false   |
| POST   | `/profile`                   | `first/last, email`   | `create new profile`                         |              |  false   |
| PUT    | `/profile/`                  |                       | `update current profile`                     |              |  false   |
| PUT    | `/profile/:id`               |                       | `update a profile by profile id`             | `Admin`      |  false   |
| PUT    | `/profile/roles`             | `role`                | `update a profiles role`                     | `Admin`      |  false   |
| PUT    | `/profile/is_active/:id`     | -                     | `activates/deactivates a profile`            | `SuperAdmin` |  false   |
| POST   | `/profile/mentor/information`| -                     | `mentor name, city, state, and availability` |              |  true    |
| POST   | `/profile/mentee/information`| -                     | `mentee name, city, state` |              |  true    |
| POST   | `/profile/availability/:profile_id` | `accepting_new_mentees` | `update availability status`      | `User`       |

## Applications / Mentee-Mentor Intakes

###### Application schema:

    {
        "application_id": 1,
        "position": "4",
        "profile_id": "10",
        "approved": false,
        "created_at": "2021-11-01T17:59:02.023Z",
        "application_notes":"Notes about applicant",
    }

###### Mentor intake schema:

    {
        "profile_id": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "user@example.com",
        "country": "string",
        "state": "string",
        "city": "string",
        "current_company": "string",
        "current_position": "string",
        "tech_stack": [
            "string"
        ],
        "job_help": true,
        "industry_knowledge": true,
        "pair_programming": true,
        "commitment": true,
        "referred_by": "string",
        "other_info": "string",
        "validate_status": "pending",
        "is_active": false,
        "accepting_new_mentees": false
    }

###### Mentee intake schema:

    {
        "profile_id": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "user@example.com",
        "country": "string",
        "state": "string",
        "city": "string",
        "formerly_incarcerated": true,
        "underrepresented_group": true,
        "low_income": true,
        "convictions": "string",
        "tech_stack": "string",
        "job_help": true,
        "pair_programming": true,
        "referred_by": "string",
        "other_info": "string",
        "validate_status": "approved",
        "is_active": true,
        "in_project_underdog": true
    }

| Method | Endpoint                        | Required Request Body                                                            | Returns                                                          | User Auth |
| ------ | ------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------- | --------- |
| GET    | `/application/`                 | -                                                                                | `gets all pending applications`                                  | `Admin`   |
| GET    | `/application/:role`            | -`mentor or mentee (req.param)`                                                  | `gets all pending applications filtered by role`                 | `Admin`   |
| GET    | `/application/profileId/:id`    | -`profile id (req.param)`                                                        | `gets pending application by profile id`                         | `Admin`   |
| POST   | `/application/new/:role`        | -`mentor or mentee (req.param)`, `sign-up form data(mentor/mentee intake)`       | `stores intake data & creates new pending application`           |           |
| PUT    | `/update-validate_status/:profile_id`      | -`position (role)`, `validate_status`,                           | `create profile and update application to approved: true`   | `Admin`   |
| PUT    | `/application/register/:id`     | -`profile_id (req.param)`                                                        | `registers user to okta & updates application to approved: true` | `Admin`   |
| PUT    | `/application/update-notes/:id` | -`application_id (req.param)` , `application_notes (req.body.application_notes)` | `updates note field on application ticket`                       | `Admin`   |
| PUT    | `/application/intake/:role/:id` | -`role (req.param)` , `profile_id (req.param)`                                   | `get mentor or mentee intake data from DS database`              | `Admin`   |

## Application - Matching Mentors and Mentees

###### Application schema:

    {
        "application_id": 2,
        "created_at": "2022-01-13T20:44:31.827Z",
        "first_name": "User",
        "last_name": "8",
        "profile_id": "00u13oned0U8XP8Mb4x7",
        "role_name": "mentee"
    }

## Assignments - Matching Mentors and Mentees

###### Assignments schema:

    {
        "assignment_id": 1,
        "mentor_id": "7",
        "mentee_id": "10"
    }

###### Mentor's mentees schema and vice versa:

    {
        "assignment_id": 1,
        "mentee_id": "10",
        "email": "llama0010@maildrop.cc",
        "first_name": "User",
        "last_name": "10",
        "role_id": 4,
        "created_at": "2021-11-01T17:59:02.023Z",
        "pending": true
    }

| Method | Endpoint                      | Required Request Body      | Returns                                               | User Auth |
| ------ | ----------------------------- | -------------------------- | ----------------------------------------------------- | --------- |
| GET    | `/assignments`                | -                          | `get all assignments`                                 | `Admin`   |
| GET    | `/assignments/:assignment_id` | -                          | `get assignment by assignment id`                     | `Admin`   |
| GET    | `/assignments/mentor/:id`     | -                          | `get all the mentees a mentor has by the mentor's id` | `Admin`   |
| GET    | `/assignments/mentee/:id`     | -                          | `get all the mentors a mentee has by the mentee's id` | `Admin`   |
| GET    | `/assignments/mymentors`      | -                          | `get all the mentors the current user has`            |           |
| GET    | `/assignments/mymentees`      | -                          | `get all the mentees the current user has`            |           |
| POST   | `/assignments`                | `mentor_id`,`mentee_id`    | `create a new assignment between a mentor and mentee` | `Admin`   |
| PUT    | `/assignments/:id`            | `mentor_id` or `mentee_id` | `update a assignment by assignment id,`               | `Admin`   |
| DELETE | `/assignments/:id`            | -                          | `delete assignment by assignment_id`                  | `Admin`   |

## Meetings

###### Meetings schema:

    {
        meeting_id: 2,
        created_at: 2022-03-12T00:42:20.382Z,
        updated_at: 2022-03-12T00:42:20.382Z,
        meeting_topic: 'lorem dipz um',
        meeting_start_date: 1640353440,
        meeting_end_date: 1640354210,
        host_id: '7',
        attendee_id: '00ultx74kMUmEW8054x6',
        meeting_notes: 'Remember to bring a smile',
        meeting_missed: 'Pending'
    }

| Method | Endpoint                        | Required Request Body                                                             | Returns                                           | User Auth |
| ------ | ------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------- | --------- |
| GET    | `/meetings`                     | -                                                                                 | `get all meetings`                                | `Admin`   |
| GET    | `/meetings/:meeting_id`         | -                                                                                 | `get meeting by meeting id`                       | `Admin`   |
| GET    | `/meetings/profile/:profile_id` | -                                                                                 | `get all the meetings a profile_id has scheduled` | `Admin`   |
| GET    | `/meetings/my-meetings`         | -                                                                                 | `get all the meetings the current user has`       |           |
| POST   | `/meetings`                     | `meeting_topic`,`meeting_date`, `meeting_time`,`host_id`,`attendee_id`,           | `create a new meeting`                            | `Mentor`  |
| PUT    | `/meetings/:meeting_id`         | `meeting_topic` or `meeting_date` or `meeting_time` or `host_id` or `attendee_id` | `update a meeting by meeting_id,`                 | `Mentor`  |
| DELETE | `/meetings/:meeting_id`         | -                                                                                 | `delete meeting by meeting_id`                    | `Mentor`  |

## Resources

###### Resources schema:

    {
        "resource_id": 1,
        "created_at": "2021-11-12T19:50:44.914Z",
        "updated_at": "2021-11-12T19:50:44.914Z",
        "resource_name": "MacBook Pro 2020",
        "category": "Computers",
        "condition": "Excellent",
        "assigned": true,
        "current_assignee": "9",
        "previous_assignee": "7",
        "monetary_value": "1000$",
        "deductible_donation": true
    }

| Method | Endpoint                  | URL Parameters                                          | Required Request Body                  | Returns                                    | User Auth |
| ------ | ------------------------- | ------------------------------------------------------- | -------------------------------------- | ------------------------------------------ | --------- |
| GET    | `/resources`              | Allows Querying (i.e. `/resources?condition=Excellent`) | -                                      | `get all resources`                        |           |
| GET    | `/resources/:resource_id` | `resource_id` (required) must be an integer value       | -                                      | `get a resource by resource_id`            |           |
| POST   | `/resources`              |                                                         | `resource_name`,`category`,`condition` | `add a new resource to the db`             | `Admin`   |
| PUT    | `/resources/:resource_id` | `resource_id` (required) must be an integer value       | `resource_name`,`category`,`condition` | `update a resource by resource_id,`        | `Admin`   |
| DELETE | `/resources/:resource_id` | `resource_id` (required) must be an integer value       | -                                      | `delete a resource by resource_id from db` | `Admin`   |

## Resource Tickets

###### Resource tickets is the management system for Mentors/Admin to communicate about a specific resource. (Requests, Recommendations, etc.)

###### Resource Ticket schema:

    {
        "resource_ticket_id": 1,
        "created_at": "2021-11-12T19:50:44.916Z",
        "updated_at": "2021-11-12T19:50:44.916Z",
        "submitted_by": "7",
        "pertains_to": "Elon Musk",
        "message": "Elon deserves to have the 2020 MacBook Pro. Of all the mentees I have, I think he has the most potential."
    }

| Method | Endpoint                                | Required Request Body | Returns                                  | User Auth |
| ------ | --------------------------------------- | --------------------- | ---------------------------------------- | --------- |
| GET    | `/resource-tickets`                     | -                     | `get all resource tickets`               | `Admin`   |
| GET    | `/resource-tickets/:resource_ticket_id` | -                     | `get a ticket by it id`                  | `Admin`   |
| GET    | `/resource-tickets/mytickets`           | -                     | `get all the current user's tickets`     |           |
| POST   | `/resource-tickets`                     | `message`             | `create a new ticket`                    | `Mentor`  |
| PUT    | `/resource-tickets/:resource_id`        | `message`             | `update a ticket by resource_ticket_id,` | `Mentor`  |
| DELETE | `/resource-tickets/:resource_id`        | -                     | `delete a ticket by resource_id from db` | `Mentor`  |

###### Actions Tickets schema:

    {
        "action_ticket_id": 2,
        "submitted_by": "11",
        "subject_id": "00u13oned0U8XP8Mb4x7",
        "issue": "My mentor isn't really helping me learn, could I seek reassignment?",
        "comments": null,
        "pending": true,
        "resolved": true,
        "strike": false,
        "created_at": "2021-12-07T17:08:00.987Z",
        "updated_at": "2021-12-07T17:08:00.987Z"
    }

| Method | Endpoint               | Required Request Body                 | Returns                       | User Auth |
| ------ | ---------------------- | ------------------------------------- | ----------------------------- | --------- |
| GET    | `/actions`             | -                                     | `get all actions tickets`     | -         |
| GET    | `/actions/:actions_id` | -                                     | `get an actions ticket by id` | -         |
| POST   | `/actions`             | `submitted_by`, `subject_id`, `issue` | `create a new actions ticket` | -         |
| PUT    | `/actions/:actions_id` | -                                     | `update an actions ticket`    | -         |

###### Roles schema:

    {
        "profile_id": 2,
        "role_id": 4 (from 2 to 5)
    }

| Method | Endpoint             | Required Request Body | Returns                            | User Auth |
| ------ | -------------------- | --------------------- | ---------------------------------- | --------- |
| GET    | `/roles`             | -                     | `get all available roles`          | `admin`   |
| GET    | `/roles/:profile_id` | -                     | `get a specific profile's role_id` | -         |
| PUT    | `/roles/:profile_id` | `role_id`             | `update a profile's role`          | `admin`   |

###### Role Ticket Schema:

    {
        "role_ticket_id": 1,
        "submitted_by": "00ulthapbErVUwVJy4x6",
        "subject_id": "00ulthapbErVUwVJy4x6",
        "requested_role": 1,
        "approved_by": "00ulthapbErVUwVJy4x6",
        "comments": "This is my 1st dummy data comment",
        "pending": true,
        "resolved": false,
        "created_at": "2022-01-25T20:33:26.119Z",
        "updated_at": "2022-01-25T20:33:26.119Z"
    }

| Method | Endpoint                        | Required Request Body                          | Returns                       | User Auth |
| ------ | ------------------------------- | ---------------------------------------------- | ----------------------------- | --------- |
| GET    | `/role-tickets`                 | -                                              | `get all role tickets`        | `admin`   |
| GET    | `/role-tickets/:role_ticket_id` | -                                              | `get a specific role ticket`  | `admin`   |
| POST   | `/role-tickets`                 | `submitted_by`, `subject_id`, `requested_role` | `create a new role ticket`    |           |
| PUT    | `/role-tickets/:role_ticket_id` | -                                              | `updates a role ticket by id` |           |
| DELETE | `/role-tickets/:role_ticket_id` | -                                              | `delete a role ticket by id`  |           |

###### Progress schema:

    {
        "profile_id": 2,
        "progress_id": 4 (from 1 to 5)
    }

| Method | Endpoint                | Required Request Body | Returns                                     | User Auth |
| ------ | ----------------------- | --------------------- | ------------------------------------------- | --------- |
| GET    | `/progress`             | -                     | `get all available progress tags`           | `mentor`  |
| GET    | `/progress/:profile_id` | -                     | `get a specific profile's current progress` | -         |
| PUT    | `/progress/:profile_id` | `progress_id`         | `update a profile's progress`               | `admin`   |

###### Notes schema:

    {
        "note_id": 1 (PK, integer, automatically generated),
        "created_by": profile_id of note creator(FK),
        "content_type": type here,
        "status": ["in progress", "resolved", "no action needed", "escalated"]
        "content": note text,
        "level": low medium or high,
        "visible_to_admin": true,
        "visible_to_mentor": true,
        "visible_to_mentee": false,
        "mentor_id": profile_id of mentor(FK),
        "mentee_id": profile_id of mentee(FK),
        "created_at": timestamp with time zone (automatically generated),
        "updated_at": timestamp with time zone (automatically generated)
    }

| Method | Endpoint                   | Required Request Body | Returns                  | User Auth |
| ------ | -------------------------- | --------------------- | ------------------------ | --------- |
| GET    | `/notes`                   | -                     | `get all notes`          | -         |
| GET    | `/notes/:note_id`          | `note_id`(params)     | `get note by note_id`    | -         |
| GET    | `/notes/mentee/:mentee_id` | `mentee_id`(params)   | `get notes by mentee_id` | -         |
| POST   | `/notes`                   | `created_by`,         | `newly created note`     | -         |

                                                 `content_type`,
                                                 `status`,
                                                 `content`,
                                                 `level`,
                                                 `visible_to_admin`,
                                                 `visible_to_mentor`,
                                                 `visible_to_mentee`,
                                                 `mentor_id`,
                                                 `mentee_id`                                           | `added note`                      | -         |

| PUT | `/notes/:note_id` | `note_id`(params), `status, content, and/or level` | `updated note` | - |
| DELETE | `/notes/:note_id` | `note_id`(params) | `remove note by note_id` | - |
