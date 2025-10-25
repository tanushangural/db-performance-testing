# Database Performance Testing

A comprehensive performance testing setup for database applications using Docker, K6, and Node.js. Currently optimized for Microsoft SQL Server with extensible architecture for other databases.

## 📋 Overview

This project provides a complete testing environment for evaluating database performance under various load conditions, with current focus on MSSQL. It includes:

- **HR Portal Service**: A Node.js Express application that connects to MSSQL
- **K6 Load Testing**: Automated performance testing with configurable scenarios
- **Docker Compose**: Containerized environment for consistent testing
- **New Relic Integration**: Application performance monitoring

## 🏗️ Architecture

```
db-perf/
├── docker-compose.yml          # Main orchestration file
├── cleanup.sh                  # Environment cleanup script
├── .env                        # Environment variables
├── services/
│   └── hr/                     # HR Portal application
│       ├── Dockerfile
│       ├── package.json
│       └── src/
│           └── app.js          # Express server
└── k6/
    └── scripts/
        └── load-test.js        # K6 performance tests
```

## 🚀 Quick Start

### Prerequisites

- Docker and Docker Compose
- Database server (MSSQL Server supported, extensible for others)
- Git

### Setup

1. **Clone the repository**
   ```bash
   git clone git@github.com:tanushangural/db-performance-testing.git
   cd db-performance-testing
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your database connection details
   ```

3. **Start the services**
   ```bash
   docker-compose up -d
   ```

4. **Run performance tests**
   ```bash
   docker-compose run k6
   ```

## ⚙️ Configuration

### Environment Variables

Create a `.env` file with the following variables:

```env
# Database Configuration (MSSQL)
MSSQL_HOST=your-mssql-host
MSSQL_USER=your-username
MSSQL_SA_PASSWORD=your-password
MSSQL_DB=your-database

# Application Configuration
HR_PORTAL_PORT=3000
HR_PORTAL_URL=http://hr-portal:3000

# New Relic (Optional)
NEW_RELIC_LICENSE_KEY=your-license-key
```

### Load Testing Configuration

The K6 load testing is configured in `k6/scripts/load-test.js`:

- **Virtual Users**: Configurable ramping from 50 to 55 VUs
- **Duration**: 2-minute stages for gradual load increase/decrease
- **Scenarios**: Multiple test scenarios for different endpoints

## 📊 Performance Testing

### Test Scenarios

The load tests include:

1. **Ramping Load Test**: Gradually increases load to test system limits
2. **Sustained Load**: Maintains steady load for endurance testing
3. **Spike Testing**: Sudden load increases to test resilience

### Monitoring

- **Application Metrics**: New Relic integration for detailed performance insights
- **Container Resources**: Memory limits (5GB max, 3GB reserved)
- **Logging**: JSON file logging with rotation (10MB max, 3 files)

## 🔧 Development

### HR Portal Service

The HR Portal is a Node.js Express application with:

- MSSQL database connectivity
- Connection retry logic (10 retries, exponential backoff)
- Health checks for Docker Compose dependencies
- New Relic APM integration

### Running Locally

```bash
# Start only the HR Portal
docker-compose up hr-portal

# Run K6 tests against local instance
docker-compose run k6 run /scripts/load-test.js
```

## 🧹 Cleanup

Use the provided cleanup script to remove containers and volumes:

```bash
./cleanup.sh
```

## 📈 Performance Metrics

Key metrics to monitor:

- **Response Time**: Average, 95th percentile
- **Throughput**: Requests per second
- **Error Rate**: Failed requests percentage
- **Database Connections**: Active connections and pool usage
- **Memory Usage**: Application and container memory consumption

## 🛠️ Troubleshooting

### Common Issues

1. **Database Connection Failures**
   - Verify MSSQL server is accessible
   - Check environment variables in `.env`
   - Ensure firewall allows connections

2. **Container Memory Issues**
   - Adjust memory limits in `docker-compose.yml`
   - Monitor container resource usage

3. **K6 Test Failures**
   - Verify HR_PORTAL_URL is correct
   - Check if hr-portal service is healthy

### Logs

View application logs:
```bash
docker-compose logs hr-portal
docker-compose logs k6
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Related Resources

- [K6 Documentation](https://k6.io/docs/)
- [MSSQL Node.js Driver](https://www.npmjs.com/package/mssql)
- [Docker Compose Reference](https://docs.docker.com/compose/)
- [New Relic APM](https://docs.newrelic.com/docs/apm/)

## 🚀 Future Enhancements

- Support for PostgreSQL
- Support for MySQL
- MongoDB performance testing
- Multi-database comparison tools