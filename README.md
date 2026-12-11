# SoulSpace Laravel API

This Laravel API serves the [SoulSpace Android app](https://github.com/widianapw/soulspace-android). It manages accounts, Sanctum access tokens, the directory, and chat history.

## Run locally

Install PHP 8.1 or newer, Composer, and a database. The commands below use SQLite for local development. After copying the environment file, set `DB_CONNECTION=sqlite` and remove `DB_DATABASE` so Laravel uses `database/database.sqlite`.

```bash
composer install
cp .env.example .env
# Set DB_CONNECTION and remove DB_DATABASE as described above.
touch database/database.sqlite
php artisan key:generate
php artisan migrate
php artisan serve
```

The local API is at `http://127.0.0.1:8000/api/`. To use the chat endpoints, configure your Firebase project credentials and Realtime Database URL with `FIREBASE_CREDENTIALS` and `FIREBASE_DATABASE_URL`. Populate the directory with test records to use its listing and routing features.

## API routes

| Method and path | Purpose |
| --- | --- |
| `POST /api/register` | Create an account and return an access token. |
| `POST /api/login` | Sign in and return an access token. |
| `GET /api/user` | Return the signed-in user. |
| `GET /api/psychologist` | List directory entries. |
| `GET /api/psychologist/route` | Retrieve routing data for a directory entry. |
| `GET /api/chat` | Read the signed-in user’s chat history. |
| `POST /api/chat` | Add a message. |
| `POST /api/chat/reset` | Clear the signed-in user’s chat history. |

Send `Accept: application/json` on API requests. Routes other than registration and login require `Authorization: Bearer <token>`.
