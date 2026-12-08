# ADR 0025 — Public hackathons, plain-user sign-up and teams you join

- **Status:** Accepted (2026-12-08)
- **Date:** 2026-12-07
- **Supersedes:** the PRD non-goal "a public opportunity marketplace" (§4.2) and
  FR-PLAT-02 as the first step after sign-up; ADR 0018's assumption that every signed-in person
  works inside a workspace.

## Context

Luna Space is private: signing up leads straight to creating a workspace, so every new person
becomes the owner of an empty space before they have seen anything useful. Hackathons live only
inside workspaces, and the team finder (ADR 0021) only reaches people who are already members.

We want Luna to compete with listing sites such as Unstop. Their weak spots are what happens
after "Register": teams move to WhatsApp, Discord and documents to actually build, finding
teammates is hard, and listings can be stale or unclear. Luna already has the part after
registering (project room, tasks, checklist, calendar, chat, private DMs). What it lacks is a
public front door.

## Decisions

### 1. Signing up makes you a plain user

- Sign-up asks only for your name and time zone. Nobody owns anything yet.
- A person with no workspace lands on **Explore** (`/explore`), not on onboarding. Creating a
  private workspace for a group of friends stays available ("New private space"), but it is no
  longer the first step.
- Routes split in two:
  - **User routes** (signed in, no workspace needed): Explore, a hackathon's page, the public
    team finder, your profile, notifications, settings, "New private space", invite links.
  - **Team routes** (inside a workspace, as today): dashboard, opportunities, projects, tasks,
    calendar, chat, notes, vault, search.
- `RequireWorkspace` guards only team routes and sends people without one to `/explore`.
  The app shell shows the user navigation when you are in no team, and the workspace switcher
  lists your teams and private spaces when you are.

### 2. A public list of hackathons ("listings")

- New table `public.listings`: one row per public hackathon, coding competition or innovation
  challenge. It holds the public facts (title, organizer, links, mode, location, eligibility,
  team size, fees, prizes, tracks, tags, dates) plus `status`
  (`pending` → `published` | `rejected`; `published` → `closed`), `submitted_by`,
  `reviewed_by`, `reviewed_at`. `listing_dates` mirrors `opportunity_dates` (date-only and timed
  values, never through `new Date()`).
- **This table has no `workspace_id`.** It is the deliberate exception to the AGENTS.md rule,
  because listings belong to everyone. RLS is still enabled (the coverage test keeps passing)
  and access is spelled out below.
- **Who adds listings:** any signed-in person can submit a link. The existing extraction fills in
  the details; the listing starts as `pending` and becomes public only after a platform admin
  approves it. Admins can also add listings directly. Organisers posting their own listings
  comes later.
- **Platform admins** are listed in `private.platform_admins (user_id)`, a table the API cannot
  reach. `private.is_platform_admin()` (security definer) checks it. Admins are added by a
  migration or by hand in SQL, never through the app.
- `official_url` is unique among non-rejected listings, so the same hackathon is not listed
  twice; a duplicate submission points to the existing listing.
- A listing closes automatically after its last deadline (the nightly `maintenance` function),
  so Explore never shows events that have ended. Admins can also close one by hand.
- No crawling: Luna only reads pages people paste (the PRD rule stays).

### 3. Teams are workspaces born from a listing

- **Form a team:** on a listing, "Start a team" calls `create_team(listing, name)`. It creates a
  workspace with you as owner, links it with `workspaces.listing_id`, caps `max_members` at the
  listing's `team_max` when known, and copies the listing into the team's opportunities (status
  _Planning_) with `opportunities.listing_id`. From there everything works as it does today.
- **One team per hackathon per person:** a person can be in at most one team for each listing
  (enforced in SQL).
- **Join a team:** "Ask to join" creates a row in `team_join_requests` (listing, team, person, a
  short message). The team's members see it and any member can accept or decline. Accepting
  calls `respond_join_request`, which adds the person under the same row lock and cap rules as
  invite links (ADR 0018). Invite links keep working as a shortcut.
- **What outsiders see of a team:** only `listing_teams(listing)`, a security definer function
  that returns team name, member count, open spots, the skills wanted and the owner's public
  card. No workspace data (tasks, chat, files, notes) is ever readable by non-members.
- Leaving a team uses the existing `leave_workspace`.

### 4. The team finder goes public per hackathon

- New table `listing_posts`: "I'm looking for a team" (free agent) or "We need N people"
  (recruiting, tied to your team), with skills (≤ 12) and a note (≤ 280). Open posts are visible
  to every signed-in person on that listing's page. Only the author can edit or close their
  post; closing is soft (no deletes).
- The existing workspace-level `team_posts` stay as they are for private spaces.

### 5. Public profile cards, only when you take part in public

- Today a profile is readable only by people who share a workspace with you. That stays.
- `public_profile_card(user)` (security definer) returns only display name, avatar, bio, skills
  and links, and only for someone who has an open listing post, owns a listed team, or has a
  pending join request with your team. Email, time zone and notification settings are never
  returned.

### 6. Saving a hackathon without a team

- `listing_saves (user_id, listing_id)` lets a plain user bookmark listings and get deadline
  reminders before they have a team. Saves are private to their owner.

### 7. Notifications that are not tied to a workspace

- `notifications.workspace_id` becomes nullable, for personal notifications (your join request
  was accepted, a saved hackathon's deadline is near, your submission was approved). Policies:
  a row with a workspace is visible as today; a row without one is visible only to its
  recipient. Push and the notification centre handle both.

### 8. The Hackathon Radar reads listings

- The dashboard Radar shows published listings that match the team's interests and are still
  open, plus the team's own hackathons (ADR 0023, amended 2026-11-27). This gives it a real
  source without crawling.

## Access rules in plain language

| Table / function          | Who can see                                                                                                                   | Who can change                                                                                                                                 |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `listings`                | Everyone signed in sees published and closed listings. You also see your own pending or rejected submissions. Admins see all. | You can submit (always as `pending`, as yourself). Only admins approve, reject, edit or close, through security definer functions. No deletes. |
| `listing_dates`           | Same as its listing.                                                                                                          | Submitter while pending; admins.                                                                                                               |
| `listing_posts`           | Everyone signed in, for open posts on published listings.                                                                     | Only the author. Recruiting posts only by a member of the named team.                                                                          |
| `team_join_requests`      | The person asking, and members of that team.                                                                                  | The person asking can withdraw; team members can accept or decline.                                                                            |
| `listing_saves`           | Only you.                                                                                                                     | Only you.                                                                                                                                      |
| `listing_teams()`         | Everyone signed in; safe fields only.                                                                                         | Nobody (read-only).                                                                                                                            |
| `public_profile_card()`   | Everyone signed in, only for people taking part in public.                                                                    | Nobody (read-only).                                                                                                                            |
| `private.platform_admins` | Not reachable through the API.                                                                                                | Migrations or SQL only.                                                                                                                        |

Every new table gets explicit grants (`revoke all … from anon, authenticated`, then only what is
needed), pgTAP tests for a submitter, another user, an admin, a team member, a non-member and
anon, and `0000_rls_coverage` keeps passing. Anonymous (signed-out) browsing of Explore is
**not** part of this ADR; it can be added later for search engines.

## Delivery plan

Each step is one pull request of roughly < 400 changed lines (generated types excluded),
following migration → RLS → pgTAP → types → hooks → UI → e2e.

| #   | Pull request                                                       | Database                                                                                                                                                                                   | App                                                                                                       | Tests                                                                                                                  |
| --- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 1   | Specs: PRD §4.2, FR-PLAT-01/02, new FR-EXP-xx; Flow routes; Schema | —                                                                                                                                                                                          | —                                                                                                         | —                                                                                                                      |
| 2   | Listings and admins                                                | `…028_listings.sql`: `listings`, `listing_dates`, `listing_saves`, `private.platform_admins`, `is_platform_admin`, `submit_listing`, `review_listing`                                      | types only                                                                                                | pgTAP: who sees pending vs published, submit as yourself only, admin-only review, no deletes, duplicates refused       |
| 3   | Sign-up as a plain user                                            | —                                                                                                                                                                                          | onboarding without a workspace, route split, user shell, `/explore` placeholder, "New private space"      | unit + e2e: sign up lands on Explore; existing members unaffected                                                      |
| 4   | Explore and hackathon pages                                        | —                                                                                                                                                                                          | Explore list (filters: mode, deadline, prize, tags), listing page, Save, Radar reads listings             | unit + e2e: browse, filter, save                                                                                       |
| 5   | Submit and review                                                  | maintenance closes ended listings                                                                                                                                                          | paste a link → extraction → pending; "Share to Explore" on a private opportunity; `/admin/listings` queue | e2e: submit → admin approves → visible to others                                                                       |
| 6   | Teams                                                              | `…029_teams.sql`: `workspaces.listing_id`, `opportunities.listing_id`, `team_join_requests`, `create_team`, `respond_join_request`, `listing_teams`, nullable `notifications.workspace_id` | Start a team, Ask to join, requests inbox, accept/decline                                                 | pgTAP: non-members see no team data, caps under concurrency, one team per listing; e2e: two users form and join a team |
| 7   | Public team finder                                                 | `…030_listing_posts.sql`: `listing_posts`, `public_profile_card`                                                                                                                           | posts on the listing page, profile cards                                                                  | pgTAP: profile card fields and who can fetch it; e2e: post, find, ask to join                                          |

Rough effort: 3–4 weeks for two people, with steps 2 and 3 able to run side by side.

## Consequences

- New people see real hackathons within seconds of signing up instead of an empty workspace.
- Luna becomes a two-sided product: it needs a steady supply of good listings. Admin review
  keeps quality up but costs time each week.
- The public surface is new attack area: spam submissions (rate-limited through
  `rate_limit_events`, plus a report button later), scraping of profile cards (limited to
  people who chose to take part in public) and abuse in posts (280-character limit, author-only
  edits, admin close).
- Existing private workspaces and their data are unchanged. Existing private opportunities stay
  private unless someone chooses "Share to Explore".

## Answers to the open questions (2026-12-08)

1. **First platform admins:** the two founders' accounts, added by hand in SQL after
   `…028_listings.sql` is applied (no user ids in migrations or the repository).
2. **Signed-out browsing:** no. Explore is for signed-in people only at first; anonymous browsing
   for search engines can come later in its own ADR.
3. **What is listed:** team events only (hackathons, coding competitions, innovation
   challenges). Internships and scholarships stay private opportunities for now.
4. **Who accepts join requests:** any member of the team.
