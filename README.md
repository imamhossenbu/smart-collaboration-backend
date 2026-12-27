# Smart Collaboration API

API for team project collaboration: projects, comments, dashboard and role-based access. NestJS, Prisma, PostgreSQL and Redis.

## Features

- JWT authentication and role guards
- Projects with members and milestones
- Tasks with status, priority and comments
- Activity log and notifications
- Dashboard statistics

## Tech stack

NestJS, TypeScript, Prisma, PostgreSQL, Upstash Redis, Zod

## Run locally

```bash
git clone https://github.com/imamhossenbu/smart-collaboration-backend.git
cd smart-collaboration-backend
npm install
```

Create a `.env` file with your own values:

```env
PORT=
DATABASE_URL=
JWT_SECRET=
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
```

Then start it:

```bash
npx prisma generate
npx prisma migrate dev
npm run start:dev
```

## API routes

`/api/v1/auth`, `/api/v1/users`, `/api/v1/projects`, `/api/v1/tasks`, `/api/v1/dashboard`, `/tasks/:taskId/comments` and `/notifications`.

## Related repositories

- [smart-collaboration-frontend](https://github.com/imamhossenbu/smart-collaboration-frontend): Project and task collaboration dashboard for teams and admins. Next.js, Redux Toolkit and Recharts.
