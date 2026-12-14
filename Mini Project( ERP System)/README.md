# Smart-Class-Tracker

A full-stack, AI-driven educational Enterprise Resource Planning (ERP) and smart classroom platform built with **Next.js (App Router)**, **React 19**, **Tailwind CSS 4**, **Prisma ORM**, **MongoDB Atlas**, and **Groq AI**. Developed as a college mini-project.

## Overview

Smart-Class-Tracker unifies institutional management, academic tracking, and predictive student analytics into a single role-based web application. Instead of relying on fragmented record-keeping, the platform supports distinct workflows for administrators, instructors, and students while integrating low-latency AI learning assistance and early intervention insights.

## Key Features

* **Role-Based Portals (RBAC)**
  * **Admin Portal:** Full CRUD operations across students, courses, departments, and semesters, paired with real-time institutional statistics cards.
  * **Teacher / Instructor Portal:** Tools for daily attendance management, uploading Markdown/PDF lecture materials, creating assignments, aggregating submissions with automated preliminary sorting, managing active classes, and assigning final marks.
  * **Student Portal:** Dashboard for tracking real-time attendance percentages, schedules, and grades, downloading materials, submitting assignments, and using built-in AI learning tools.
* **AI Learning & Predictive Analytics (Groq AI)**
  * **AI Doubt Assistant & Study Aids:** Low-latency academic Q&A (using Groq / Mixtral-8x7b), structured lecture note summaries, and automated revision quizzes.
  * **At-Risk Student Detection:** Evaluates attendance thresholds, assignment completion rates, and quiz scores via Next.js API routes to flag at-risk students before formal exams.
* **Security & Data Integrity**
  * **Authentication & Validation:** JWT sessions stored in HTTP-only cookies to help mitigate XSS and CSRF risks, role-based routing via centralized middleware, and **Zod** validation across 35+ protected API endpoints.
  * **Database Layer:** **Prisma ORM** with **MongoDB Atlas** for type-safe schemas, indexed queries, and flexible academic mappings.

## Tech Stack

* **Frontend:** React 19, Next.js (App Router), Tailwind CSS 4
* **Backend & APIs:** Next.js API Routes, JWT (HTTP-only cookies), Zod
* **Database & ORM:** MongoDB Atlas, Prisma ORM
* **AI Platform:** Groq AI (including Mixtral-8x7b)

## Project Structure
Find out about the project in this GitHub repo: https://github.com/Dexter0013/Smart-Class-Tracker/tree/main/erpsys-nextjs
