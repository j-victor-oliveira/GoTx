# GoTx
A high-performance digital wallet engine built in Go. Designed to process concurrent financial transfers with strict ACID compliance, ensuring zero data duplication through idempotency. Containerized with Docker for seamless deployment.

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/j-victor-oliveira/GoTx.git
cd GoTx
```

### 2. Set up environment variables
```bash
cp .env.example .env
```
Open `.env` and fill in your values before running the project.

### 3. Start the services
```bash
docker compose up -d
```