# VideoTube: Backend-Focused Video-Sharing Platform

VideoTube is a full-stack video-sharing platform with a focus on backend engineering. Built using **Node.js, Express.js, MongoDB, Redis, and React**, it includes **40+ REST API endpoints** for authentication, video management, social interactions, playlists, and creator analytics.

The project focuses on API design, authentication and authorization, database aggregation, Redis-backed rate limiting, and performance testing under concurrent load.

## Live Demo & API Documentation

- [Live Frontend](https://videotube-ojjt.onrender.com/)
- [Live Backend](https://video-platform-backend-z1p6.onrender.com/)
- [API Documentation: Postman](https://documenter.getpostman.com/view/54475238/2sBYHQ23Go)
- [Postman Collection](./postman/video-backend.postman_collection.json)

> Hosted on Render's free tier. The first request after inactivity may take around 60 seconds due to cold starts.

## Features

### Authentication & Authorization

- JWT-based authentication using access and refresh tokens, with protected routes and HTTP-only cookies.
- Password hashing with bcrypt, session management, and logout.
- Resource ownership checks for protected update and delete operations.
- User registration, profile management, password updates, and channel information.
- Email verification using Redis-backed 6-digit OTPs with a 5-minute TTL and Resend for email delivery.

> Email verification is implemented. Testing delivery to arbitrary email addresses is pending verification of a Resend sending domain.

### Redis-Based API Rate Limiting

Implemented a custom **Sliding Window Log** rate limiter using Redis Sorted Sets and atomic Lua scripting.

- Global limit: 100 requests per IP per rolling 60 seconds.
- Users-route limit: 7 requests per IP per rolling 60 seconds (in addition to the global limit).
- Uses `ZREMRANGEBYSCORE`, `ZCARD`, and `ZADD` to remove expired entries, count requests, and record allowed requests in a single atomic operation.
- Prevents race conditions within the rate-limiting operation and fixed-window boundary bursts.
- Returns HTTP `429 Too Many Requests` when the limit is exceeded.

### Video & Media Management

- Video, thumbnail, avatar, and cover-image uploads using Multer and Cloudinary.
- Video publishing, metadata updates, deletion, and publish-status toggling.
- Video feed with server-side pagination, search, and dynamic sorting.
- Video view tracking and user watch history.

### Social & Community Features

- CRUD operations for comments, tweets, and playlists.
- Like and unlike videos, comments, and tweets.
- Channel subscriptions, subscriber lists, and subscribed channels.
- Playlist management, including adding and removing videos.

### Database & Creator Analytics

- MongoDB data modeling and schema design using Mongoose.
- Multi-stage aggregation pipelines using operators such as `$lookup`, `$match`, `$project`, and `$size` to retrieve related data.
- Creator dashboard with total views, videos, and likes, alongside channel information.
- Aggregated channel profiles and watch-history queries.

### Backend Architecture

- 40+ REST API endpoints organized into modular Express routers, controllers, models, middleware, and utilities.
- Reusable authentication, file-upload, and rate-limiting middleware.
- Centralized error handling and consistent API responses using `ApiError`, `ApiResponse`, and `asyncHandler`.
- Health-check endpoint, environment-based configuration, and interactive Postman documentation.

## Performance & Load Testing (Grafana k6)

Load-tested the application locally against MongoDB Atlas using a 90-second ramping workload (0 → 20 → 50 → 100 virtual users), reaching 100 peak concurrent virtual users (VUs).

The rate-limit thresholds were temporarily raised to avoid throttling the benchmark traffic while keeping the Redis Lua rate-limiting middleware active.

| Metric | Result |
| --- | ---: |
| Peak concurrent virtual users | 100 |
| Total HTTP requests | 5,421 |
| Average throughput | 59.44 req/s |
| HTTP request failure rate | 0.00% |
| Checks passed | 5,420 / 5,420 |

### Endpoint Latency

| Endpoint | Median (p50) | Average | p95 |
| --- | ---: | ---: | ---: |
| `GET /api/v1/healthcheck` | 16.14 ms | 31.91 ms | 100.85 ms |
| `GET /api/v1/videos/` | 880.52 ms | 663.67 ms | 1,785.45 ms |
| `GET /api/v1/users/history` | 910.24 ms | 655.62 ms | 1,101.66 ms |
| `GET /api/v1/dashboard/stats` | 966.89 ms | 844.81 ms | 1,967.72 ms |

### Performance Findings

The health-check endpoint maintained a median response time of 16.14 ms during the test, including the Redis rate-limiting middleware and without a MongoDB query.

Database-backed endpoints had higher response times, indicating that remote database access and aggregation queries are areas worth profiling and optimizing. The next planned improvement is Redis response caching for frequently accessed data, followed by comparative load testing.

These results represent the tested workload and environment, not production capacity. The latency figures are measured across the test, not exclusively at peak concurrency.

## Tech Stack

| Category | Technologies |
| --- | --- |
| Backend | Node.js, Express.js |
| Database & ODM | MongoDB, MongoDB Atlas, Mongoose |
| Rate Limiting & OTP | Redis, ioredis, Lua scripting |
| Authentication | JWT, bcrypt |
| Media & Email | Multer, Cloudinary, Resend |
| Frontend | React, Vite, Tailwind CSS |
| API & Performance Testing | Postman, Grafana k6 |
| Deployment & Development | Render, Docker Compose, Git, GitHub |

## Project Structure

```text
video-platform-backend/
├── src/
│   ├── controllers/    
│   ├── middlewares/  
│   ├── models/    
│   ├── routes/   
│   ├── utils/          
│   ├── db/        
│   ├── app.js
│   └── index.js
├── frontend/    
├── postman/        
├── docker-compose.yml
└── package.json
```

## Local Setup

Clone the repository and install dependencies:

```bash
git clone https://github.com/krishnaraipuria/video-platform-backend.git
cd video-platform-backend
npm install
```

Create a `.env` file in the project root:

```env
PORT=8000
MONGODB_URI=your_mongodb_connection_string
CORS_ORIGIN=your_allowed_origin
ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=your_access_token_expiry
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
REDIS_URL=your_redis_connection_url
RESEND_API_KEY=your_resend_key
```

Start the backend:

```bash
npm run dev
```

## Frontend

The frontend is built with React, Vite, and Tailwind CSS.

[UI Design Reference-Figma Community](https://www.figma.com/design/mUE4mzxkNjauvVl0jKThbZ/YouTube-UI-Clone-Design--Community-?t=52qqHqHG73EpiFzT-0)

## Future Improvements

- Redis response caching with cache invalidation.
- Automated API and rate-limiter tests.
- Database query profiling and aggregation optimization.
- Comparative k6 benchmarks after performance improvements.