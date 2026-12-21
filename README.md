# ServiceStart

ServiceStart is a multi-tenant platform for nonprofits to manage members, volunteers, events, forms, and communications. Organizations share one codebase and infrastructure, with their own data, branding, and enabled features. ServiceStart is a rebuild of [Voluntrack](https://github.com/GTBitsOfGood/VolunTrack). See the [project Notion](https://www.notion.so/gtbitsofgood/ServiceStart-2efbd5d1ba1580568e70f31b65a81f28).

[![Netlify Status](https://api.netlify.com/api/v1/badges/4c02de3a-8a0a-45e0-8282-349cc70f0705/deploy-status)](https://app.netlify.com/projects/servicestart/deploys)

## Stack

- React: Frontend framework
- Next.js: Backend framework and server-side rendering
- Tailwind CSS: Styling
- Netlify: Hosting and deployment
- PNPM: Package management
- ESLint: Linting
- Prettier: Code formatting
- [Vitest](https://vitest.dev/): Testing
- Unit tests use `*.test.ts` and `*.test.tsx` files. E2E tests use `*.spec.ts` files.
- [Playwright](https://playwright.dev/): E2E testing
- [Drizzle ORM](https://orm.drizzle.team/): Database ORM
- PostgreSQL: Database
- [BetterAuth](https://www.better-auth.com/): Authentication
- [BoG Design System](https://github.com/GTBitsOfGood/design-system): UI components
- [Zod](https://zod.dev/): Schema validation
- [Hono](https://hono.dev/): API and RPC framework

## Getting Started

Use Node.js 22 (22.13 or later) and pnpm 10.17.1 (`npm install -g pnpm@10.17.1`). Install Git, OpenSSL, and Docker Desktop with Docker Compose v2 supporting `watch` and optional `env_file` entries. Keep Docker running. The scripts use a POSIX shell. On Windows, use WSL2 with Docker Desktop integration.

1. Clone and install dependencies:

   ```bash
   git clone https://github.com/GTBitsOfGood/servicestart.git
   cd servicestart
   pnpm install
   ```

2. Configure the environment:

   ```bash
   cp .env.template .env
   openssl rand -base64 32
   ```

   Put the generated value in `BETTER_AUTH_SECRET`. The other template defaults support local PostgreSQL, local file storage, and **simulated email**. `JUNO_API_KEY` is generated below. Each variable's comment explains when it is required; Azure/file-provider credentials are unnecessary for local storage.

   For simulated email, use `SENDGRID_KEY=SG.test-sendgrid-key`. Juno's SDK requires the `SG` prefix even in simulation. If you already have a `.env`, replace a blank value or the old `test-key` placeholder manually; updating `.env.template` does not update `.env`.

3. Create PostgreSQL and wait until it accepts connections:

   ```bash
   pnpm run db:create
   docker exec servicestart-db pg_isready -h 127.0.0.1 -U dev -d postgres
   ```

   Repeat the readiness check until it reports “accepting connections.” For an existing container, use `pnpm run db:start` instead of creating it again.

4. Initialize Juno and provision its local API key:

   ```bash
   git submodule update --init --recursive
   RUN_MODE=reseed pnpm run juno:setup
   ```

   The setup script installs Juno's dependencies, starts its services, and writes the generated API key to `.env`. Use `RUN_MODE=reseed` for first-time setup. It resets Juno's local database and creates the test superadmin and seed project.

   ```bash
   pnpm run juno:stop
   ```

   This stops the setup containers so `pnpm run dev` can start Juno in its usual mode.

5. Apply the schema and create development data:

   ```bash
   pnpm run db:migrate
   pnpm run db:seed
   ```

   Seeding creates the default ServiceStart organization, sample data, and accounts. Sign in with `owner@example.com` or `admin@example.com`, password `password123`. These credentials are for local development only.

   The regular seed includes [VolunteerStart and ApplicationStart development sites](docs/DEVELOPMENT_TENANTS.md),
   with separate accounts, themes, and fixtures for sprint reviews and feature testing.

6. Start the application:

   ```bash
   pnpm run dev
   ```

   Keep this terminal open. In another terminal, once Juno is ready, provision email:

   ```bash
   pnpm run email:setup
   ```

   Open <http://servicestart.lvh.me:3000> and sign in as `admin@example.com` with `password123`. Use the tenant hostname for sign-in. Invite a test address or send a member email to exercise the local flow. Default Juno uses `NODE_ENV=test` to simulate domain registration and sending, with test records that require no DNS changes.

For the Visionaries tenant, see [Visionaries development setup](docs/VISIONARIES_DEVELOPMENT.md)
for local URLs, branding defaults, and student/admin test accounts.

### Real email (team-assisted)

Ask an infrastructure maintainer for an approved SendGrid key and sender domain. Set `SENDGRID_KEY` and `EMAIL_SENDER_DOMAIN` in your local `.env`; the domain is the base domain, such as `example.org`, without a URL scheme or the `mail.` prefix. The app sends as `<org-slug>@mail.<domain>`.

Stop the running `dev` process, then run:

```bash
pnpm run juno:stop
pnpm run juno:start:email-live
```

Keep that terminal open. In a second terminal run `pnpm run email:setup`. Have the maintainer publish the returned DNS records and confirm domain authentication in SendGrid before sending. Do not repeatedly register a shared domain without consulting its maintainer. Actual staging DNS records and delivery results are tracked under [#256](https://github.com/GTBitsOfGood/servicestart/issues/256).

Start only the application and database, without restarting Juno in simulation mode:

```bash
pnpm run db:start
pnpm exec next dev
```

Invite an address you control from the seeded organization and confirm receipt, sender address, and a working invitation link. Real mode sends real messages: use only intended recipients. To restore simulation, stop these processes, run `pnpm run juno:stop`, restore the template's simulated email values, start `pnpm run dev`, and rerun `pnpm run email:setup`.

The preview workflow reads `EMAIL_SENDER_DOMAIN` from its GitHub Preview environment variables and `SENDGRID_KEY` from its secrets. It uses `setupOrg` for email and optional file-bucket provisioning. The workflow currently logs a warning if Juno rejects sender-domain registration. See [#342](https://github.com/GTBitsOfGood/servicestart/issues/342).

### Testing

Run `pnpm run test:config` for configuration and email regression checks without Docker or credentials. These checks also run as part of `pnpm test`.

Install PostgreSQL's `psql` client on your PATH. Unit tests use the checked-in `.env.test`, create isolated databases, and apply migrations automatically:

```bash
pnpm run db:test:create
docker exec servicestart-test-db pg_isready -h 127.0.0.1 -U test -d postgres
pnpm test
```

Wait for readiness before testing. On subsequent runs, `pnpm test` starts the existing container and stops it when the tests pass.

For browser tests, stop the local app on port 3000 so Playwright can start its own server. Create the test database with `pnpm run db:test:create` if you skipped that step above. Start the container and wait for readiness before migrating:

```bash
pnpm run db:test:start
docker exec servicestart-test-db pg_isready -h 127.0.0.1 -U test -d postgres
pnpm run db:test:migrate
pnpm run test:e2e
```

## Other Tools

- Dependabot is enabled and will submit PRs to update dependencies.
- PRs automatically create preview deployments on Netlify for easy UX testing.
- There's a pre-commit hook for Prettier. If you get an error when committing, click "Show command output" in the popup to see the issue.
- Use `pnpm run db:view` to open Drizzle Studio and view the database schema and contents.
- Use the `buildTestUser` function in `tests/unit/testUtils.ts` to get a user that you can use for API endpoints in tests.
- Use `pnpx bog-cli design edit` to configure the BoG design system.
- Run scripts in the `scripts` folder with `pnpm exec tsx --tsconfig tsconfig.scripts.json <script-name>` (the tsconfig stubs `server-only`, which services import).
- Set the `DB_URL` environment variable on GitHub. For the preview environment, leave out the `/database-name` part so that the workflow can create databases for each PR.

## Docs & Writeups

- [Architecture](docs/ARCHITECTURE.md) covers multitenancy, feature boundaries, and how forms are stored.
- [Database infrastructure](docs/DB_INFRA.md) covers migrations and preview databases.
- [EM handoff](docs/EM_HANDOFF.md) is the starting point for the incoming engineering manager.

## Debugging

- The db docker containers run on `5432` and `5433`, so if there is a program already using those ports, then it will fail to start these containers.
- If juno set up is hanging, it could just mean the juno containers are hanging, so just stop it and retry the set up.
