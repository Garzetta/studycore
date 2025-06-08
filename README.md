# StudyCore - Cloud Computing Final Project

> **Multi-Container Microservices Application with 6+ Containers**

A comprehensive study management platform demonstrating **cloud computing principles** through containerized microservices architecture with **6 containers** for distributed application deployment.

## 🏗️ Container Architecture (6 Containers)

This application consists of **6 containers** meeting the cloud computing requirement:

| Container | Service | Port | Technology | Purpose |
|-----------|---------|------|------------|---------|
| 1. **mongo** | Database | 27017 | MongoDB | Data persistence layer |
| 2. **frontend** | Web UI | 3000 | React.js | User interface |
| 3. **tasks-api** | Task Service | 5001 | Node.js/Express | Task management API |
| 4. **pomodoro-api** | Timer Service | 5002 | Node.js/Express | Pomodoro timer API |
| 5. **notes-api** | Notes Service | 5003 | Node.js/Express | Note-taking API |
| 6. **habits-api** | Habits Service | 5004 | Node.js/Express | Habit tracking API |

## 🌐 Cloud Computing Concepts Demonstrated

### 1. **Containerization & Orchestration**
- **Docker**: Each service runs in isolated containers
- **Docker Compose**: Container orchestration and service discovery
- **Multi-container deployment**: 6 containers working together

### 2. **Microservices Architecture**
- **Service Decomposition**: Separate containers for different business functions
- **Independent Scaling**: Each service can scale independently
- **Fault Isolation**: Failure in one service doesn't affect others
- **Technology Diversity**: Different services can use different tech stacks

### 3. **Distributed Systems**
- **Service Communication**: Inter-container networking
- **Data Distribution**: Shared database across multiple services
- **Load Distribution**: Multiple API services handling different domains

### 4. **Cloud-Native Patterns**
- **Stateless Services**: API containers are stateless
- **External Configuration**: Environment variables for configuration
- **Health Checks**: Container health monitoring
- **Service Discovery**: Container name-based service resolution

## 📁 Project Structure

```
studycore/                        # Root directory
├── docker-compose.yml           # Container orchestration (6 containers)
├── frontend/                    # React.js frontend container
│   ├── Dockerfile
│   ├── src/
│   └── package.json
├── tasks-api/                   # Task management microservice
│   ├── Dockerfile
│   ├── server.js
│   └── package.json
├── pomodoro-api/               # Pomodoro timer microservice
│   ├── Dockerfile
│   ├── server.js
│   └── package.json
├── notes-api/                  # Notes management microservice
│   ├── Dockerfile
│   ├── server.js
│   └── package.json
├── habits-api/                 # Habits tracking microservice
│   ├── Dockerfile
│   ├── server.js
│   └── package.json
└── README.md                   # This file
```

## 🚀 Quick Start (Multi-Container Deployment)

### Prerequisites
- Docker Desktop
- Docker Compose
- Git

### Deploy All 6 Containers
```bash
# Clone the repository
git clone https://github.com/Garzetta/studycore.git
cd studycore

# Start all 6 containers simultaneously
docker-compose up -d

# Verify all containers are running
docker-compose ps
```

### Access the Distributed Application
- **Frontend**: http://localhost:3000
- **Tasks API**: http://localhost:5001
- **Pomodoro API**: http://localhost:5002  
- **Notes API**: http://localhost:5003
- **Habits API**: http://localhost:5004
- **MongoDB**: localhost:27017

## 📊 Container Resource Monitoring

Monitor your 6 containers:
```bash
# View container status
docker-compose ps

# View container logs
docker-compose logs [service-name]

# View resource usage
docker stats

# Scale specific services
docker-compose up -d --scale tasks-api=3
```

### Manual Setup
1. Install dependencies for each service:
   ```bash
   # Frontend
   cd frontend && npm install
   
   # Each API service
   cd habits-api && npm install
   cd ../notes-api && npm install
   cd ../pomodoro-api && npm install
   cd ../tasks-api && npm install
   ```

2. Start each service in separate terminals:
   ```bash
   # Frontend
   cd frontend && npm start
   
   # API services
   cd habits-api && npm start
   cd notes-api && npm start
   cd pomodoro-api && npm start
   cd tasks-api && npm start
   ```

## 📋 Features

### 🎯 Habits Tracking
- Create and manage daily habits
- Track completion streaks
- View progress analytics
- Set reminders and goals

### 📝 Notes Management
- Create, edit, and organize notes
- Rich text formatting
- Category and tag system
- Search functionality

### 🍅 Pomodoro Timer
- Customizable work/break intervals
- Task-specific time tracking
- Productivity statistics
- Session history

### ✅ Task Management
- Create and organize tasks
- Set deadlines and priorities
- Project grouping
- Progress tracking

## 🎓 Cloud Computing Final Project Requirements

### ✅ **Requirement Met: More Than 5 Containers**

This application successfully demonstrates:

| Requirement | Implementation | Status |
|-------------|----------------|---------|
| **> 5 Containers** | **6 Containers** (mongo, frontend, tasks-api, pomodoro-api, notes-api, habits-api) | ✅ **PASSED** |
| **Container Orchestration** | Docker Compose with service dependencies | ✅ **IMPLEMENTED** |
| **Distributed Architecture** | Microservices communicating via network | ✅ **IMPLEMENTED** |
| **Data Persistence** | MongoDB container with volume mounting | ✅ **IMPLEMENTED** |
| **Service Discovery** | Container name-based service resolution | ✅ **IMPLEMENTED** |

### Academic Demonstration Points:

1. **Multi-Container Orchestration**: 6 containers working together
2. **Microservices Pattern**: Each business domain has its own service
3. **Database Integration**: Shared MongoDB across all services  
4. **Network Communication**: Inter-container service communication
5. **Volume Management**: Persistent data storage
6. **Environment Configuration**: Containerized configuration management
7. **Service Dependencies**: Proper container startup ordering
8. **Port Management**: Multiple services on different ports
9. **Resource Isolation**: Each service runs in isolated containers
10. **Scalability Design**: Ready for horizontal scaling

## 🔧 Development

### Environment Variables
Copy the example environment file and fill in your values:

```bash
cp .env.example .env
```

Edit `.env` with your actual MongoDB Atlas credentials and other configuration:

```env
# Required: MongoDB Atlas connection string
MONGODB_URI=mongodb+srv://your-username:your-password@your-cluster.mongodb.net/studycore?retryWrites=true&w=majority&appName=your-cluster

# Optional: JWT secret for authentication
JWT_SECRET=your-super-secret-jwt-key

# Environment
NODE_ENV=development
```

**⚠️ Important**: Never commit your `.env` file to version control. It contains sensitive credentials.

### API Documentation
Each API service includes:
- RESTful endpoints
- Request/response schemas
- Authentication middleware
- Error handling

### Testing
Run tests for each service:
```bash
cd [service-directory]
npm test
```

## ☁️ Cloud Computing Architecture

This project demonstrates modern **cloud-native architecture** with the following cloud services:

### MongoDB Atlas (Database-as-a-Service)
- **Cloud Provider**: MongoDB Atlas on AWS/GCP/Azure
- **Features**: 
  - Automatic scaling and backup
  - Global cluster distribution
  - Built-in security and monitoring
  - Serverless database capabilities
- **Connection**: All microservices connect to the same cloud cluster
- **Data Isolation**: Each service uses separate collections

### Microservices Cloud Deployment
- **Containerization**: Docker containers for consistent deployment
- **Service Orchestration**: Docker Compose for local development
- **Cloud-Ready**: Prepared for deployment on AWS/GCP/Azure
- **Scalability**: Each service can be scaled independently

### Cloud Computing Benefits Demonstrated:
1. **Scalability**: MongoDB Atlas auto-scales based on demand
2. **Reliability**: Cloud database with 99.9% uptime SLA
3. **Global Distribution**: Data replicated across multiple regions
4. **Managed Infrastructure**: No database server management required
5. **Cost Efficiency**: Pay-as-you-use pricing model

Each API service connects to the same MongoDB Atlas cluster but uses different collections for data isolation.

The project includes Docker configuration for easy deployment:
- Individual Dockerfiles for each service
- Docker Compose for orchestration
- Environment-specific configurations

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

**Built with ❤️ for productive studying**