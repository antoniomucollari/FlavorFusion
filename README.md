# FlavorFusion 🍔

FlavorFusion is a distributed, multi-client on-demand food delivery platform built as an academic thesis project. The ecosystem consists of a stateless backend microservice, a web frontend dashboard, and a native Android application.

## 🗺️ System Architecture & Components

The platform is split into specialized repositories to maintain strict separation of concerns:

* **[Core Backend API](https://github.com/antoniomucollari/FlavorFusionBackend)** Built with Spring Boot, Java, and Kotlin. Handles security filters, stateless JWT authentication, payment processing simulation, and database persistence.
* **[Web Frontend Client](https://github.com/YOUR_GITHUB_USERNAME/FlavorFusion-Frontend)** Built with Next.js, React, TypeScript, and Tailwind CSS. Features dynamic responsive dashboards and client-side application state handling.
* **[Native Mobile App](https://github.com/YOUR_GITHUB_USERNAME/FlavorFusion-Android)** Built with Kotlin for native Android devices, allowing real-time tracking and clean mobile UI interactions.
* **[System Documentation](https://github.com/YOUR_GITHUB_USERNAME/FlavorFusion-Docs)** Contains comprehensive class diagrams, database schemas, and architectural analysis files.

## 🚀 Key Architectural Features
* **Stateless Operations:** Fully stateless API endpoints driven by Pre-Shared Key (PSK) verification headers for automated cron maintenance routines.
* **High Performance:** Optimized data fetching patterns to reduce API rendering overhead.
