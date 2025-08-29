# Overview

This is a Request Header Parser Microservice built with Node.js and Express as part of freeCodeCamp's APIs and Microservices curriculum. The microservice is designed to parse and return information about client request headers, specifically extracting IP address, language preferences, and user agent software information. The project serves as a foundational example of building RESTful APIs and handling HTTP request data.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Backend Framework
The application uses **Express.js** as the web framework, chosen for its simplicity and widespread adoption in Node.js development. Express provides robust routing capabilities and middleware support, making it ideal for building lightweight microservices.

## Server Configuration
- **Port Management**: Uses environment variables (PORT) with fallback to port 3000 for local development
- **Static File Serving**: Configured to serve static assets from the `public` directory
- **View Engine**: Uses plain HTML files served from the `views` directory without a template engine

## Cross-Origin Resource Sharing (CORS)
Implements CORS middleware to enable remote testing by freeCodeCamp's testing infrastructure. The configuration includes `optionsSuccessStatus: 200` to handle legacy browsers that have issues with 204 status codes.

## API Design
- **RESTful Structure**: Follows REST conventions with `/api/` prefix for API endpoints
- **JSON Response Format**: All API responses return JSON data
- **Example Endpoint**: Includes a basic `/api/hello` endpoint demonstrating the API structure

## Request Processing
The microservice is designed to extract and parse HTTP request headers to provide:
- Client IP address information
- Language preferences from Accept-Language header
- User agent software details

## Environment Configuration
Uses **dotenv** for environment variable management, allowing for different configurations between development and production environments without hardcoding sensitive values.

# External Dependencies

## Core Dependencies
- **Express.js (^4.18.1)**: Web application framework for Node.js
- **CORS (^2.8.1)**: Cross-Origin Resource Sharing middleware for Express
- **dotenv (^8.2.0)**: Environment variable loader from .env files

## Development Tools
- **Node.js**: Runtime environment for executing JavaScript server-side
- **NPM**: Package manager for dependency management

## Hosting Requirements
- Compatible with platforms that support Node.js applications
- Requires environment variable support for PORT configuration
- No database dependencies - stateless microservice design