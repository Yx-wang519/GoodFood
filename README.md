# GoodFood

## Project Overview

GoodFood is a restaurant review platform that supports SMS-based authentication, restaurant ratings and reviews, coupon flash-sale (seckill) campaigns, nearby restaurant search, and food diary posting.

## Tech Stack
Tech Stack
  - Backend: Spring Boot, Spring MVC, MyBatis-Plus
  - Database: MySQL
  - Cache / MQ: Redis (Cache, Streams), Lua, Redisson
  - Infra: Nginx
  - Utilities: Lombok, Hutool
- Frontend: HTML / CSS / JavaScript, Vue 2, Element UI, Axios

## Key Features & Highlights

  - Implemented Redis-based session/token storage; built interceptors for login validation and token TTL refresh.
  - Applied the Cache-Aside pattern to maintain database–cache consistency.
  - Reduced database load by caching high-frequency data; mitigated cache penetration, breakdown, and avalanche scenarios.
  - Built flash-sale eligibility pre-check with Redis + Lua and prevented overselling with optimistic locking.
  - Enforced “one order per user” using Redis distributed locks in concurrent scenarios.
  - Used Redis Streams as a message queue to support asynchronous seckill order creation.
  - Implemented a like leaderboard with Redis ZSet and follow/mutual-follow features with Redis Set.
  - Added nearby restaurant search and distance-based ranking using Redis GEO.

## Project Structure
```text
.
├── config/                  # project configurations
│   ├── MvcConfig             # auth + token refresh interceptors
│   ├── MybatisConfig         # pagination plugin
│   ├── RedissonConfig        # Redisson singleton client
│   ├── WebExceptionAdvice    # global exception/response handling
│   └── ...                   # other config files
├── controller/               # RESTful APIs
├── dto/                      # request/response DTOs
├── entity/                   # DB-mapped POJOs
├── mapper/                   # MyBatis-Plus mappers
├── service/                  # business logic
└── utils/                    # shared utilities
    ├── CacheClient            # generic caching helper
    ├── RedisConstants         # Redis keys + TTL constants
    ├── RedisIdWorker          # Redis-based unique auto-increment ID generator
    ├── RedisTokenInterceptor  # token TTL refresh
    ├── SimpleRedisLock        # simple lock
    ├── UserHolder             # thread-local user context
    └── ...                    # other utility files

```
