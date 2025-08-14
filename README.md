# Movies Project

This repository contains the source code for the Movies project, developed as a bachelor's thesis. The project is a movie recommendation system split into three main components: a Spring Boot backend, a FastAPI backend, and an Android application. Below is an overview of each component, their technologies, and their roles in the system.

## Project Overview

The Movies project is designed to provide movie recommendations based on user input and preferences. It leverages modern technologies for secure data access, efficient recommendation processing, and a user-friendly mobile interface. The system consists of:

1. **Spring Boot Backend**: Manages secure data access, user authentication, and core application logic.
2. **FastAPI Backend**: Handles movie recommendation logic using a preprocessed, indexed database and an LLM (Llama2).
3. **Android App**: Provides a user interface for interacting with the recommendation system.

## Components

### 1. Spring Boot Backend
The Spring Boot application serves as the primary backend for managing data and user authentication.

- **Technologies**:
  - **Spring Boot**: Core framework for building the backend.
  - **MySQL**: Database for storing movie and user data.
  - **Spring Security**: Ensures secure data access with a JWT (JSON Web Token) filter.
  - **OAuth2**: Supports Google Sign-In for user authentication.
  - **Spring Data JPA**: Simplifies database operations with an ORM layer.
  - **MVC Architecture**: Organizes the application into Model, View, and Controller layers.

- **Functionality**:
  - Manages user authentication and authorization.
  - Provides RESTful APIs for interacting with the MySQL database.
  - Ensures secure data access through JWT-based authentication and OAuth2.

### 2. FastAPI Backend
The FastAPI application is responsible for movie recommendation functionality, leveraging a preprocessed database and an LLM.

- **Technologies**:
  - **FastAPI**: A high-performance Python framework for building APIs.
  - **Pandas**: Used in `preprocess.py` to clean and preprocess the movie database (not part of the backend's runtime functionality).
  - **FAISS**: Creates an indexed database for efficient similarity searches.
  - **Llama2 LLM**: Generates movie recommendations based on input parameters.

- **Functionality**:
  - Preprocesses the movie database using `preprocess.py` to prepare data for indexing.
  - Uses FAISS to create an indexed database for fast retrieval of similar movies.
  - Exposes a single endpoint that returns a list of similar movies based on user-provided parameters.
  - Integrates Llama2 for intelligent movie recommendation generation.

### 3. Android App
The Android application provides a user-friendly interface for interacting with the recommendation system.

- **Technologies**:
  - **Jetpack Compose**: Modern Android UI toolkit for building the user interface.
  - **Dagger Hilt**: Dependency injection framework for managing dependencies.
  - **MVVM Architecture**: Organizes the app into Model, View, and ViewModel components.
  - **Kotlin Coroutines**: Handles asynchronous programming for smooth performance.
  - **Retrofit**: Facilitates HTTP requests to communicate with the Spring Boot and FastAPI backends.

- **Functionality**:
  - Displays movie recommendations to the user.
  - Communicates with the Spring Boot backend for user authentication and data retrieval.
  - Queries the FastAPI backend to fetch similar movie recommendations.
  - Provides a responsive and modern UI for a seamless user experience.

## Project Purpose
This project was developed as part of a bachelor's thesis to demonstrate the integration of modern backend and mobile technologies for building a scalable, secure, and user-friendly movie recommendation system.

## App Demo:
https://youtu.be/X0rAU5n4UrA

## Setup and Installation
*ToDo*
