# Spendy-App

A full-stack expense tracking application built with React Native (Expo) and Node.js. Track your income and expenses with a modern, intuitive mobile interface.

## Features

- **Transaction Management**: Create, view, and track income and expenses
- **Real-time Balance Calculation**: Automatic balance updates based on transactions
- **User Authentication**: Secure authentication using Clerk
- **Cross-platform**: Works on iOS, Android, and Web
- **Clean UI**: Modern interface with blur effects and custom styling
- **PostgreSQL Database**: Robust data storage with Neon serverless PostgreSQL

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Expo Go mobile app
- PostgreSQL database (Neon account recommended)
- Clerk account for authentication

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the backend directory:
   ```env
   PORT=5001
   DATABASE_URL=your_neon_postgresql_connection_string
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

   The API will be available at `http://localhost:5001`

### Mobile App Setup

1. Navigate to the mobile directory:
   ```bash
   cd mobile
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the mobile directory:
   ```env
   EXPO_PUBLIC_API_URL=http://localhost:5001/api
   EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   ```

4. Start the Expo development server:
   ```bash
   npm run dev
   ```

5. Use the Expo Go app on your mobile device or an emulator to run the app

## Technology Stack

### Backend
- **Express.js** - Web framework
- **Neon PostgreSQL** - Serverless PostgreSQL database
- **dotenv** - Environment configuration
- **CORS** - Cross-origin resource sharing

### Mobile
- **React Native** - Mobile framework
- **Expo** - React Native development platform
- **Clerk** - Authentication and user management
- **Expo Router** - File-based routing
- **React Navigation** - Navigation library
- **React Native Reanimated** - Animations
- **Expo Blur** - Blur effects

## Author

Built with ❤️ by Nethal Fernando

## Acknowledgments

- [Expo](https://expo.dev/) for the amazing development platform
- [Clerk](https://clerk.com/) for authentication services
- [Neon](https://neon.tech/) for serverless PostgreSQL
- [Upstash](https://upstash.com/) for Redis services
