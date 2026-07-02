# QuickBite: Cafeteria Pre-Order & Pickup Alert App

QuickBite is a web-based, mobile-responsive cafeteria pre-ordering and pickup management system developed for the Polytechnic University of the Philippines (PUP). The application aims to reduce long queues, prevent overselling, and improve the overall dining experience by allowing customers to pre-order meals and schedule pickup times while providing vendors with efficient order and inventory management tools.

---

## About the Project

The PUP cafeteria experiences heavy congestion during peak hours, resulting in long waiting times, overcrowding, and inventory management challenges. QuickBite addresses these issues by providing a centralized digital platform that connects customers and vendors in real time.

The system enables customers to browse available menus, reserve meals before arriving at the cafeteria, receive live order updates, and pick up their food during their selected time slot. Meanwhile, vendors can efficiently manage incoming orders, inventory, and daily sales through an intuitive dashboard.

---

## Features

### Customer Features

- Browse available cafeteria menus
- Pre-order meals before arriving
- Reserve preferred pickup time slots
- Track order status in real time:
  - Pending
  - Preparing
  - Ready for Pickup
  - Received
- Secure inventory reservation to prevent overselling

### Vendor Features

- Vendor dashboard for order management
- Cook Mode for batch meal preparation
- Menu management
- Inventory management
- Pause or resume ordering
- Generate daily sales and order reports
- View top-selling menu items

### System Features

- Public Queue Board displaying ready orders
- Real-time updates using Supabase Realtime
- User authentication
- Responsive design for desktop and mobile devices

---

## Technology Stack

### Frontend

- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- shadcn/ui
- Radix UI
- Lucide React

### Backend

- Node.js
- Supabase
  - Authentication
  - Database
  - Realtime
- PostgreSQL

---

## Project Structure

```text
QuickBite/
├── app/
├── components/
├── lib/
├── public/
├── styles/
├── supabase/
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites

Before running the project, make sure you have the following installed:

- Node.js (LTS version)
- npm
- Git

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/railley02/QuickBite.git
```

### 2. Navigate to the project directory

```bash
cd QuickBite
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env.local` file in the project root and add the following:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Replace the values above with your own Supabase project credentials.

### 5. Start the development server

```bash
npm run dev
```

Open your browser and navigate to:

```
http://localhost:3000
```

---


## Project Objectives

- Reduce cafeteria congestion during peak hours
- Minimize customer waiting time
- Prevent food overselling through real-time inventory control
- Improve inventory monitoring for vendors
- Streamline cafeteria operations
- Provide a modern and efficient ordering experience for the PUP community

---

## Development Team


- Railley N. Nieles - Backend
- Maria Agatha Cristie A. de Leon - Frontend
- Clark Khaylle H. Lopez - Backend
- Christina Jane B. Valdemoro - UI/UX & Frontend
