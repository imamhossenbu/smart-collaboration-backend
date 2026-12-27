<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Smart Collaboration API cover with a sample of its code">

# Smart Collaboration API

**API for team project collaboration: projects, comments, dashboard and role-based access**

<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">

<a href="https://github.com/imamhossenbu/smart-collaboration-frontend"><b>smart-collaboration-frontend</b></a>

</div>

---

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
