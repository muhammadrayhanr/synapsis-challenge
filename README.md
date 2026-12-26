# Gorest Forum

A forum for reading and writing posts, commenting, and managing users, backed by the public [GoRest API](https://gorest.co.in). I built it to learn Zustand and Ant Design.

**[Live demo](https://synapsis-rayhan.vercel.app)**

![Gorest Forum screenshot](https://raw.githubusercontent.com/muhammadrayhanr/minimalist-portofolio/main/public/assets/gorest-forum.png)

## Features

- Post list, post detail and comments
- Create and delete posts
- Create, edit and delete users
- Form validation with React Hook Form and Yup

## Built with

Next.js 13, TypeScript, Ant Design, Tailwind CSS, TanStack Query, Zustand

## Run it locally

Create `.env.local` with a GoRest access token:

```env
NEXT_PUBLIC_GOREST_TOKEN=
```

Then install and start the app:

```bash
npm install
npm run dev
```
