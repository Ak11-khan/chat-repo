# Laravel Realtime Chat

A one-to-one chat app built with Laravel. Messages appear instantly without refreshing the page, and each user shows as online or offline in real time.

I built this as a practice project to learn real-time features in Laravel (broadcasting, presence channels and WebSockets).

![Chat screen](docs/screenshots/chat.png)

## Features

- **Live 1-on-1 chat.** New messages arrive instantly through Laravel Echo and Pusher.
- **Online / offline status.** A presence channel shows who is online right now.
- **User search.** Find a person in the list as you type.
- **Groups.** Create a group with a name, an image and a member limit.
- **Login and register.** Built with Laravel Breeze.

## Screenshots

*Screens shown with demo data.*

| Users list | Groups |
|---|---|
| ![Users list](docs/screenshots/users-list.png) | ![Groups](docs/screenshots/groups.png) |

## Tech stack

- **Backend:** Laravel 10, PHP 8.1, MySQL
- **Real-time:** Laravel Broadcasting, Laravel Echo, Pusher (`beyondcode/laravel-websockets` is also installed)
- **Frontend:** Blade, jQuery, Bootstrap 5, Tailwind CSS, Alpine.js
- **Build:** Laravel Mix

## Run it locally

```bash
git clone https://github.com/Ak11-khan/laravel-realtime-chat.git
cd laravel-realtime-chat

composer install
npm install

cp .env.example .env
php artisan key:generate
```

In `.env`, set your database and your own Pusher app details:

```
DB_DATABASE=chat_app
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_DRIVER=pusher
PUSHER_APP_ID=your-app-id
PUSHER_APP_KEY=your-key
PUSHER_APP_SECRET=your-secret
PUSHER_APP_CLUSTER=your-cluster
```

Then:

```bash
php artisan migrate
npm run dev
php artisan serve
```

Open http://localhost:8000, register two users in two different browsers, and start chatting.

## Project structure

| Path | What it holds |
|---|---|
| `app/Events/MessageEvent.php` | Broadcasts a new chat message |
| `app/Events/UserStatusEvent.php` | Broadcasts online / offline status |
| `app/Http/Controllers/UserController.php` | Dashboard, chats, search and groups |
| `resources/js/custom.js` | Chat screen logic (send, load, listen) |
| `routes/channels.php` | Who may join each broadcast channel |
| `websocket-server/` | Early experiment with a separate WebSocket server (Laravel 11) |

## Status

This is a learning project and not finished. Next ideas: message timestamps, profile pictures in chat bubbles, and group messaging.
