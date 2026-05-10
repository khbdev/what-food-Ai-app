# 🍽️ What Food AI

An AI-powered food recommendation system built with Go and microservices architecture. The system recommends meals based on user preferences, calculates nutritional values per portion, and provides AI-generated preparation steps — all with smart Redis caching for performance.

---

## 🚀 Features

- 🔍 **Smart food filtering** — by country, meal time, max kcal, and portion count
- 🤖 **AI-generated content** — preparation steps, descriptions, and nutritional breakdown
- ⚡ **Redis caching** — AI responses cached by food type+ID, no redundant API calls
- 📊 **Nutrition tracking** — kcal, protein, fat, carbs per selection stored via Statistics Service
- 🔔 **Notifications & Mail** — user communication services
- 🔐 **Auth Service** — secure user authentication
- 🌐 **API Gateway** — single entry point for all client requests

---

## 🏗️ Architecture

The system consists of 9 microservices communicating via **gRPC**:

```
Client
  └── API Gateway
        ├── Auth Service
        ├── Mail Service
        │     ├── Food Service       → returns matching food items
        │     ├── AI Service         → generates steps + nutritional info
        │     ├── Redis Cache        → caches AI responses (type+ID key)
        │     └── Statistics Service → stores nutritional data
        ├── User Service
        ├── User-Product Service
        └── Notification Service
```

### Flow 1 — Get Food List
User sends `country`, `meal_time`, `max_kcal`, `portions` → API Gateway → Food Service returns 10 matching food items.

### Flow 2 — Select Item (First Time)
User selects a food item → AI Service generates preparation steps + description → response saved to Redis → Statistics Service records nutritional data.

### Flow 3 — Cache Hit (Repeated Request)
Same food type+ID requested → Redis returns cached response instantly → Food Service and AI Service are not called.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Go (Golang) |
| Communication | gRPC |
| Caching | Redis (TTL-based) |
| Architecture | Microservices, Clean Architecture |
| Auth | JWT |
| Notification | Mail Service, Notification Service |
| DevOps | Docker, Docker Compose |

---

## 📁 Project Structure

```
what-food-Ai/
├── api-gateway/
├── auth-service/
├── ai-service/
├── food-service/
├── mail-service/
├── notifaction-service/
├── analytics-service/
├── user-service/
├── user-product-service/
├── microservice_flow.pdf
└── auto.sh
```

---

## ⚙️ Getting Started

### Prerequisites
- Go 1.21+
- Docker & Docker Compose
- Redis

---

## 👤 Author

**Azizbek Xasanov** — Backend Developer  
📧 khbcoder@gmail.com  
🔗 [GitHub](https://github.com/khbdev)

---

> 🚧 **Status:** Active development — v1.0 released