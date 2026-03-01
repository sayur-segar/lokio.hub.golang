# Lokio Golang Hub

This repository contains Lokio templates for rapidly scaffolding and building standard components for Golang projects. It utilizes the Lokio CLI to generate boilerplates, allowing for a consistent, structured, and fast development workflow.

## Table of Contents
- [Overview](#overview)
- [Templates Available](#templates-available)
- [Prerequisites](#prerequisites)
- [Usage](#usage)
- [Folder Structure Generated](#folder-structure-generated)

## Overview

Lokio Hub for Golang provides generators specifically designed to build out common layers in a modern Golang API service. Whether you need a new API endpoint, database schema for `sqlc`, or basic service tests, this hub has the templates ready to accelerate your workflow.

By running `lokio` commands, these templates inject the structure into your project seamlessly.

## Templates Available

This hub supports the following template generators, as defined in the `configs.yaml`:

### 1. Project Api
Generates the core layers for a new API resource.
- **Generates:** Data Transfer Object (DTO), Repository, Service, and Handler.
- **Output:** 
  - `internal/dto/{name}.dto.go`
  - `internal/repository/{name}.repository.go`
  - `internal/service/{name}.service.go`
  - `internal/handler/{name}.handler.go`

### 2. Database Schema
Generates standalone SQL schema files for database setup and migration.
- **Generates:** Raw SQL schema.
- **Output:** `sql/schema/{name}.sql`

### 3. Database Queries
Generates standalone SQL queries designed for tools like `sqlc`.
- **Generates:** SQL queries file.
- **Output:** `sql/queries/{name}/{name}.sql`

### 4. Mapper
Generates a mapper function to convert between Database Models and DTOs.
- **Generates:** Data mapper.
- **Output:** `internal/mapper/{name}_mapper.go`

### 5. Routes
Generates Fiber sub-routes for a new resource.
- **Generates:** Route declarations.
- **Output:** `app/routes/sub/{name}_r.go`

### 6. Service Test
Generates a basic unit test skeleton for a service layer.
- **Generates:** Go test file.
- **Output:** `internal/service/{name}_test.go`

### 7. Domain Errors
Generates basic domain error variables and error handling configurations.
- **Generates:** Domain specific errors.
- **Output:** `internal/errors/{name}_errors.go`

## Prerequisites

- Go (Golang) installed on your system.
- Lokio CLI installed (`lokio.cli`).

## Usage

To use this hub, make sure your Lokio application is configured to point to it, or you manually pull standard templates from it using Lokio CLI. 

Example usage with the CLI:
1. **Initialize Lokio project**: Run `lokio init` in your target Golang directory.
2. **Generate a Resource**: Run the corresponding generation command. When prompted:
   ```bash
   ? Apa nama project/resource yang ingin kamu buat? [user, event, etc...]
   ```
   Provide the name of your schema/domain, e.g., `user`. The Lokio CLI will automatically convert the casing and output files appropriately based on the configurations.

## Folder Structure Generated

By leveraging all templates in a project, your Golang structure will begin to look like:

```text
.
├── app/
│   └── routes/
│       └── sub/
│           └── user_r.go              # Routes
├── internal/
│   ├── dto/
│   │   └── user.dto.go                # Project Api (DTO)
│   ├── errors/
│   │   └── user_errors.go             # Domain Errors
│   ├── handler/
│   │   └── user.handler.go            # Project Api (Handler)
│   ├── mapper/
│   │   └── user_mapper.go             # Mapper
│   ├── repository/
│   │   └── user.repository.go         # Project Api (Repository)
│   └── service/
│       ├── user.service.go            # Project Api (Service)
│       └── user_test.go               # Service Test
└── sql/
    ├── queries/
    │   └── user/
    │       └── user.sql               # Database Queries (for sqlc)
    └── schema/
        └── user.sql                   # Database Schema
```
