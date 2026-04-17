# Internal Portal - Profile API

A Go REST API server that retrieves student/member profiles from Apache Cassandra.

## Features

- REST endpoint to fetch user profiles by name
- Comprehensive profile data: name, roll number, email, GitHub, role, skills, interests, achievements, projects
- JSON response format

## Tech Stack

- Go
- Apache Cassandra (gocql driver)
- net/http

## API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/profile?name={name}` | Fetch a user profile |

## Getting Started

```bash
git clone https://github.com/dhayanand-ss/Internal_portal_1.git
cd Internal_portal_1
go run main.go
```

Requires Cassandra running on `127.0.0.1:9042` with keyspace `my_app`.
