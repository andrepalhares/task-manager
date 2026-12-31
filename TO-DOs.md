# TO-DOs

Goal: turn this repo into a skeleton I can reuse for future job-application challenges.

Nothing here has been started. Items marked **(mine)** are my original ideas. The rest are suggestions from an analysis of the repo on 31 December 2026. Versions and advisories will go stale, so check them again before starting an item.

## Suggested order

1. [Quick fixes](#1-quick-fixes) and a CI pipeline, so later changes have a safety net
2. [Version upgrades](#2-upgrade-net-react-and-dependencies-mine)
3. [MongoDB to SQL Server](#3-replace-mongodb-with-sql-server-mine)
4. [New component library](#4-replace-the-ui-components-mine)
5. [Social login](#5-social-login-mine), which needs the new user tables and the new login screen
6. [Challenge research](#6-research-what-companies-ask-for-mine) and [messaging](#7-messaging-and-other-advanced-features-mine)
7. [Turn it into a template](#8-turn-the-repo-into-a-template)

## Decisions to make

| Decision | Suggestion | Why |
| --- | --- | --- |
| .NET 10 or 11 | .NET 11 | .NET 10 is LTS and 11 is STS, but both are supported until 14 November 2028. Stay on 10 if a challenge asks for LTS. |
| Data access | EF Core, behind the existing repository interfaces | It is the common default. The original exercise banned EF Core, Dapper and MediatR, so keep the interfaces to make swapping easy. |
| Component library | Base UI, styled with the existing Tailwind theme | See section 4. |
| Third login provider | Google, Facebook, then Apple | See section 5. Apple needs a paid account. |
| Messaging library | Wolverine or Rebus on RabbitMQ | Both are MIT licensed. MassTransit 9 needs a licence key. |

## 1. Quick fixes

Bugs and leftovers found in the current code.

- [ ] **Login is case-sensitive on email.** `User.cs` saves emails trimmed and in lowercase, but `LoginUserUseCase` searches with whatever was typed, so `Admin@taskmanager.com` is not found. Normalise in one place and add a test.
- [ ] **Login reveals which emails are registered.** It returns "User not found" or "Invalid password". Return one generic message for both.
- [ ] **The JWT signing key is committed** in both `appsettings` files of this public repo. Move it to user secrets or environment variables, and generate a new one.
- [ ] **The demo user is seeded in every environment.** `Program.cs` always runs `DataSeeder`, which creates an account whose password is in the README. Limit it to Development.
- [ ] Fix the 5 errors from `npm run lint`: two `setState` calls inside effects (`TasksPage.tsx`, `TaskFormModal.tsx`) and three fast-refresh export errors (`AuthContext.tsx`, `TaskForm.tsx`).
- [ ] Delete dead files and settings: `MongoHealthCheck.cs` is empty, `TaskDto` is only used by its own tests, and `mongodb.env` is not used by `docker-compose.yaml`.
- [ ] Remove unused test packages: `Moq` and `FluentAssertions` are referenced in one project each and never used.
- [ ] Use `npm ci` instead of `npm install` in the frontend Dockerfile, and add `.dockerignore` files.
- [ ] Add GitHub Actions: build, lint and test both apps on every pull request. There is no CI today.

## 2. Upgrade .NET, React and dependencies (mine)

The project is less outdated than expected: it already uses .NET 10 and React 19. The backend's 111 tests and the frontend's 25 tests pass today.

**Backend**

| Package | Now | Latest | Note |
| --- | --- | --- | --- |
| .NET | 10 | 11.0.1 | See decisions above |
| `xunit` | 2.9.3 | `xunit.v3` 4.0.4 | **The only NuGet package here marked deprecated.** It is replaced by a new package |
| `Swashbuckle.AspNetCore` | 9.0.6 | 11.0.1 | Or replace it with the built-in `Microsoft.AspNetCore.OpenApi` |
| `System.IdentityModel.Tokens.Jwt` | 8.1.2 | 8.26.0 | Consider moving to `Microsoft.IdentityModel.JsonWebTokens` |
| `Microsoft.NET.Test.Sdk` | 17.14.1 | 18.13.0 | Major |
| `NSubstitute` | 5.3.0 | 6.2.0 | Major |
| `coverlet.collector` | 6.0.4 | 10.1.1 | Major |
| `FluentAssertions` | 8.9.0 | remove | Unused, and version 8 is paid for commercial use |

NuGet reports no known vulnerabilities.

**Frontend**

| Package | Now | Latest | Note |
| --- | --- | --- | --- |
| Node (Dockerfile) | 20 | 24 or 26 LTS | **Node 20 reached end of life in April 2026.** Vitest 5 and React Router 8 need 22 or later |
| `vitest` | 1.6.0 | 5.1.2 | Four majors behind, with a critical advisory |
| `react-router-dom` | 7.15.0 | `react-router` 8.5.5 | **Package removed in v8.** Import from `react-router` instead |
| `react`, `react-dom` | 19.2.6 | 19.3.1 | Router 8 needs 19.2.7 or later, so do this first |
| `typescript` | 6.0.3 | 7.1.2 | **Wait.** `typescript-eslint` still needs TypeScript below 6.1 |
| `@testing-library/jest-dom` | 6.9.1 | 8.0.0 | Major |
| `vite`, `axios` | 8.0.10, 1.16.0 | 8.4.6, 1.23.0 | Minor updates that fix advisories |

- [ ] Clear the `npm audit` findings: 31 in total (4 critical, 12 high). Only 5 affect packages shipped to users, and the critical ones are all in development tools.
- [ ] Do the upgrades above, one major at a time.
- [ ] Use central package management (`Directory.Packages.props`) so each NuGet version is set once.
- [ ] Set up the recurring dependency agent. Suggested scope: run monthly, list deprecated, vulnerable and end-of-life packages plus licence changes, and open one pull request per major upgrade.
- [ ] Consider Dependabot or Renovate for routine minor updates, leaving the agent for majors and deprecations.

## 3. Replace MongoDB with SQL Server (mine)

The architecture helps here: MongoDB is mostly contained in the Infrastructure project, behind `IUserRepository` and `ITaskRepository`.

- [ ] Replace the `mongo:7` service with `mcr.microsoft.com/mssql/server:2025-latest`, including a health check. The image is x64 only, so Apple silicon Macs run it under emulation.
- [ ] Add a `DbContext`, entity mappings and migrations for users and tasks.
- [ ] Keep the current rules: a unique index on email and an index on `(UserId, CreatedAt DESC)`.
- [ ] Rewrite both repositories. `UserRepository` must turn SQL Server's duplicate-key error into `EmailAlreadyTakenException`.
- [ ] Add a foreign key from tasks to users, and a `rowversion` column so two simultaneous edits don't overwrite each other.
- [ ] Remove `MongoDB.Driver`, `SharpCompress`, `Snappier`, `MongoInitialization.cs` and the Mongo configuration classes.
- [ ] Add repository integration tests against a real SQL Server using Testcontainers. The repositories have no tests today.
- [ ] Add `/health` endpoints that check the database.
- [ ] Update the README, which describes MongoDB in several places.

## 4. Replace the UI components (mine)

Two corrections to the starting assumption:

- This repo doesn't use Material UI. Its components (`Button`, `Modal`, `Input` and others) are handwritten with Tailwind.
- Material UI isn't legacy. Version 9.6.0 came out in November 2026. Wanting a different look is still a good reason to avoid it.

| Option | Good for | Watch out for |
| --- | --- | --- |
| **Base UI** (suggested) | Unstyled and accessible, from the teams behind Radix and Material UI. Works with Tailwind, so the look stays mine | I have to design the styles |
| React Aria Components | Strong accessibility, also unstyled | More code per component |
| Mantine | Fastest route to a complete UI | Brings its own look and styling system |
| shadcn/ui | Popular and quick to start | Its default look is widely used by AI code generators (Claude's judgement), so it needs heavy restyling |

- [ ] Choose the library by building the same screen (task list plus edit modal) in the top two.
- [ ] Define a small visual identity first: one typeface, spacing, corner radius and the existing colour palette. This matters more than the library for not looking generated.
- [ ] Replace `Modal` first. It doesn't trap keyboard focus or return it on close, which the library handles.
- [ ] Add dark mode, loading skeletons and proper empty and error states.
- [ ] Bring back the visible scrollbar, which `index.css` hides on the whole page.

## 5. Social login (mine)

**Which three:** the first guess holds up. One [survey of 4 million websites](https://wmtips.com/technologies/authentication) puts Google first, then Facebook, then Apple. Another [survey of 289 apps](https://lazyweb.com/research/how-many-apps-offer-sign-in-with-google) has the same three, with Apple (44%) ahead of Facebook (22%). Rankings vary by source, but Google is the safe first choice.

**Apple's catch:** it needs a paid Apple Developer membership ($99 a year) and [doesn't accept `localhost`](https://developer.apple.com/documentation/signinwithapplerestapi/request-an-authorization-to-the-sign-in-with-apple-server.) as a return address. For a project that reviewers run locally, Microsoft or GitHub may be a more practical third option.

- [ ] Add Google first, end to end, then the other two.
- [ ] Turn each provider on only when its keys are configured, so a reviewer can run the project without any.
- [ ] Decide between ASP.NET Core Identity and extending the current custom login. Identity already covers external logins, lockout and password reset.
- [ ] Allow users without a password. `User` currently requires a password hash.
- [ ] Add a table linking users to providers, so one person can use several.
- [ ] Define what happens when a social login matches an existing email. Only link accounts when the provider has verified the email.
- [ ] Move the token from `localStorage` to an `HttpOnly` cookie, with CSRF protection.
- [ ] Add refresh tokens. Sessions currently end after 60 minutes.
- [ ] Add rate limiting to login and registration.
- [ ] Add a `/me` endpoint so the frontend stops decoding the token.
- [ ] Later: email confirmation and password reset.

## 6. Research what companies ask for (mine)

This was only a light first look, so treat it as a starting point. Irish evidence is mostly anecdotal, and some of it is years old.

**What turned up**

- On r/DevelEire, developers describe [mostly small CRUD or REST apps](https://reddit.com/r/DevelEire/comments/xk37bx/companies_that_require_takehome_assignments), fixing broken code and tests, or an ATM app. One was asked for a [React list with filtering and pagination](https://reddit.com/r/DevelEire/comments/szo5ie/how_much_time_do_you_spend_on_take_home), and another to deploy to AWS with CI.
- A [.NET full-stack example](https://github.com/richardfundo/take-home-test) from outside Ireland asks for an API, a frontend, tests, Docker and a README, with structured logging, authentication and GitHub Actions as bonuses.
- [Intercom reportedly](https://techprep.app/blog/intercom-interview-process) has candidates extend a small starter app and then pair on it live.
- Of 10 Irish .NET job ads with readable descriptions, 7 mention SQL, 3 Azure, 3 AWS, 3 Angular, 1 React and 1 messaging. That supports the SQL Server move, and suggests cloud skills matter more than messaging. The sample is too small to be sure.

**To do**

- [ ] Collect 20 to 30 real challenges, focusing on Ireland and .NET, and record the company, date, task, time limit and marking criteria.
- [ ] Repeat the job-ad count with 100 or more full descriptions.
- [ ] Rank the requested features and use that to reorder section 7.
- [ ] Practise extending this project live, since several companies follow up that way.

## 7. Messaging and other advanced features (mine)

Keep each one optional and easy to remove. Reviewers can mark a simple challenge down for being overbuilt.

- [ ] **Messaging:** publish an event when a task is completed or nearly due, and have a separate worker send a notification. Use RabbitMQ in Docker.
- [ ] Add the outbox pattern, retries and a dead-letter queue. These are what interviewers are likely to ask about.
- [ ] **Avoid MassTransit by default.** Version 9 [needs a licence key](https://massient.com), and support for the free version 8 ends on 31 December 2026.
- [ ] **Real-time updates:** show those notifications in the browser with SignalR.
- [ ] **Observability:** structured logs and OpenTelemetry traces across the API, queue and worker.
- [ ] **Caching:** `HybridCache`, with Redis as an option.
- [ ] **Cloud:** one-command deployment to Azure, plus a live demo link.
- [ ] **AI feature:** something small and useful, such as turning a sentence into a task.

**Features the current app is missing**

- [ ] Filter, search and sort tasks. The API only supports a page number.
- [ ] Replace the hand-written loading code with TanStack Query, and forms with React Hook Form and Zod.
- [ ] Add frontend tests that click and type. None of the 25 current tests interacts with the page; they almost all just compare snapshots.
- [ ] Add API integration tests with `WebApplicationFactory`, and one Playwright test covering login and creating a task.
- [ ] Generate the TypeScript API types from the OpenAPI document.

## 8. Turn the repo into a template

- [ ] **Remove the original company's material.** The exercise PDF and the company's name are in this public repo. Start the template from a new repo, because deleting the file here leaves it in the git history.
- [ ] Separate the reusable parts (login, errors, pagination, tests, Docker) from the task example, so the example is easy to replace.
- [ ] Mark it as a GitHub template, or make it a `dotnet new` template that renames `TaskManager` everywhere.
- [ ] Write a README template with setup, decisions, trade-offs and "what I'd do with more time".
- [ ] Add short decision records (ADRs) to use as interview talking points.
- [ ] Turn `GENAI.md` into a reusable format, since this exercise marked AI use explicitly.
- [ ] Add a `CLAUDE.md` with the project's conventions.
- [ ] Check that a new clone runs with one command, and time it.
