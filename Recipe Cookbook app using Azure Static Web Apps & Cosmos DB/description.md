# ☁️ Serverless Recipe Cookbook — Azure Cloud Project

<p align="center">
  <strong>Build your first serverless full-stack application using Microsoft Azure!</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Architecture-Serverless-6A5ACD" />
  <img src="https://img.shields.io/badge/Level-Beginner-2EA44F" />
  <img src="https://img.shields.io/badge/Project-Hands--On-orange" />
</p>

## 📌 Project Overview

Imagine launching an online recipe cookbook where users can browse, search, and explore their favorite recipes.

Your application needs to be fast, responsive, scalable, and capable of efficiently storing and retrieving data.

However, there's one important requirement: **you don't want to manage servers or infrastructure.**

This is where Azure Serverless Architecture comes in!

In this hands-on project, we'll build a serverless full-stack application using Microsoft Azure services, connecting a frontend, backend API, and cloud database into one working solution.

## 🎯 Project Objectives

By completing this project, you will learn how to:

- Deploy and host frontend applications using Azure Static Web Apps.
- Develop serverless backend APIs using Azure Functions.
- Store and retrieve application data using Azure Cosmos DB (NoSQL).
- Integrate frontend applications with backend APIs.
- Establish communication between cloud services.
- Test and validate an end-to-end serverless application.
- Understand the fundamentals of cloud-native architecture.

## 🏗️ Solution Architecture

Our application follows a decoupled, serverless architecture consisting of three primary components:

| Component | Azure Service | Responsibility |
|---|---|---|
| Frontend | Azure Static Web Apps | Hosts the web application |
| Backend | Azure Functions | Processes API requests and business logic |
| Database | Azure Cosmos DB | Stores and retrieves recipe data |

### 🔄 Application Workflow

1. A user accesses the recipe cookbook through the web browser.
2. Azure Static Web Apps serves the frontend application.
3. The frontend sends requests to the backend API.
4. Azure Functions processes requests and communicates with Cosmos DB.
5. Cosmos DB returns the requested recipe data.
6. Azure Functions returns the response to the frontend.
7. The application displays the requested recipes.

### 🖼️ Architecture Diagram

![Azure Serverless Recipe Cookbook Architecture](https://uploads.teachablecdn.com/attachments/ec380eb100184ba78e28e3006e741b94.png)

## 🛠️ Azure Services & Technologies

### 1. Azure Static Web Apps
**Purpose:** Frontend hosting.

- Host and deploy the web application.
- Provide distributed content delivery globally.
- Integrate with source control and automated deployments.

### 2. Azure Functions
**Purpose:** Serverless backend processing.

- Handle HTTP-triggered API requests.
- Implement application business logic.
- Communicate with the database.
- Scale automatically based on workload and hosting plan capabilities.

### 3. Azure Cosmos DB
**Purpose:** NoSQL database.

- Store recipe information.
- Retrieve and query recipe records.
- Manage application data using a flexible document-based model.
- Support scalable data access.

## 🚀 Implementation Roadmap

We'll build the application step by step.

- [ ] **Step 1:** Deploy the frontend using Azure Static Web Apps.
- [ ] **Step 2:** Create backend APIs using Azure Functions.
- [ ] **Step 3:** Provision Azure Cosmos DB.
- [ ] **Step 4:** Create the database and populate it with recipe data.
- [ ] **Step 5:** Connect Azure Functions to Cosmos DB.
- [ ] **Step 6:** Integrate the frontend with backend APIs.
- [ ] **Step 7:** Test the complete application.
- [ ] **Step 8:** Validate application functionality and deployment.

## ⏱️ Project Information

| Attribute | Details |
|---|---|
| Cloud Provider | Microsoft Azure |
| Project Type | Serverless Full-Stack Application |
| Difficulty | Beginner |
| Estimated Duration | ~2 hours |
| Estimated Cost | Free or minimal, depending on service tiers and usage |
| Main Services | Static Web Apps, Azure Functions, Cosmos DB |

## 🎓 What You'll Achieve

By the end of this project, you will have hands-on experience with:

- Building and deploying a cloud-hosted frontend.
- Developing serverless REST APIs.
- Working with a managed NoSQL database.
- Integrating multiple Azure services.
- Understanding serverless application architecture.
- Deploying and testing a complete cloud-native solution.

## 🌟 Final Result

A working **Serverless Recipe Cookbook Web Application** hosted on Microsoft Azure!
## Project Demo

[![Recipe Cookbook Demo](https://github.com/user-attachments/assets/30135d7c-1a9c-4a08-8236-6a158d3a8551)

Click the preview to watch the project demonstration.
---

**Happy Cloud Building! ☁️**

*Part of my hands-on Cloud Engineering portfolio — learning by building, experimenting, and documenting real-world projects.*
