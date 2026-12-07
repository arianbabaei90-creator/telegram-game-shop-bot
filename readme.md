# Game Account Listing Telegram Bot 🎮🤖

A fully-featured Telegram bot designed for users to buy, sell, and list game accounts securely. Built with scalability and clean UX in mind.

## 🎯 Key Features
- **User Management:** Secure registration and profile management.
- **Listing System:** Users can create, edit, and delete their game account listings (with images and descriptions).
- **Admin Panel:** A comprehensive dashboard for admins to review, approve, or reject listings, manage users, and broadcast messages.
- **Search & Filter:** Advanced filtering for users to find specific games or account tiers.
- **State Management:** Smooth user experience using `Aiogram` FSM (Finite State Machine) for multi-step form submissions.

## 🛠 Tech Stack
- **Framework:** `Aiogram 3.x` (Asynchronous Telegram Bot framework)
- **Database:** PostgreSQL (using asyncpg/SQLAlchemy)
- **Architecture:** Modular structure (Handlers, Keyboards, Database, Filters)
- **Deployment:** Dockerized for easy deployment on any VPS.

## 🗄 Database Schema
- `users`: Stores Telegram ID, username, and role.
- `listings`: Stores game details, price, account level, and media files.
- `transactions`: Tracks payment status and history (if applicable).

## 🚀 Running the Bot
1. Add your `BOT_TOKEN` and `DB_URL` to the `.env` file.
2. Run using Docker: `docker-compose up -d`
3. Or run locally: `python main.py`