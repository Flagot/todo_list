# Todo List App

A beautiful and modern todo list application built with Next.js, TypeScript, and Tailwind CSS.

## Features

- ✨ Add new todos
- ✅ Mark todos as complete/incomplete
- 🗑️ Delete todos
- 🧹 Clear all completed todos
- 💾 Automatic localStorage persistence
- 🌙 Dark mode support
- 📱 Responsive design
- 🎨 Modern, beautiful UI

## Getting Started

First, install the dependencies:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Build for Production

```bash
npm run build
npm start
```

## Tech Stack

- **Next.js 14** - React framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **localStorage** - Data persistence

## Project Structure

```
todo_list/
├── app/
│   ├── layout.tsx      # Root layout
│   ├── page.tsx        # Main page with todo logic
│   └── globals.css     # Global styles
├── components/
│   ├── AddTodo.tsx     # Add todo form
│   ├── TodoList.tsx    # Todo list container
│   └── TodoItem.tsx    # Individual todo item
└── package.json
```

