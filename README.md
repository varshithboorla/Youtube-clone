# YouTube Clone - Full-Stack Video Streaming Platform



Welcome to my **YouTube Clone** project! This dynamic, full-stack video streaming platform mimics key features of YouTube, built using modern web technologies. It includes functionalities such as **video search**, **playback**, **user authentication**, **playlists**, and more, providing a seamless and engaging user experience.

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://your-build-link)
[![License](https://img.shields.io/badge/license-MIT-blue)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/react-18.3.1-61DAFB?style=flat&logo=react&logoColor=white)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6.2-blue)](https://www.typescriptlang.org/)
[![Version](https://img.shields.io/badge/version-0.0.0-blue)](https://github.com/saddamarbaa/Youtube-clone-app-react-vite-typescript/releases)
[![Last Commit](https://img.shields.io/github/last-commit/saddamarbaa/Youtube-clone-app-react-vite-typescript)](https://github.com/saddamarbaa/Youtube-clone-app-react-vite-typescript/commits/main)


## ✨ Features


### Core Features:
- **User Authentication**: Secure user sign-up and login functionality via **OAuth** (Google).
- **Video Streaming**: High-quality video playback with controls like play, pause, seek, and volume adjustments.
- **Live Search with Auto-Suggest & Debouncing**: Instant video search with real-time suggestions and optimized performance using debouncing.
- **Dark/Light Mode**: Toggle between dark and light mode for a more customized viewing experience based on user preference.
- **Category-Based Filters**: Easily filter videos by categories like **AI**, **Coding**, **News**, **Music**, **Sport**, **Development**, and more.
- **Personalized Recommendations**: Personalized video recommendations based on user interactions.
- **Responsive Design**: Fully responsive UI optimized for both desktop and mobile devices, ensuring a seamless experience across platforms.



### Planned Features:

- **Video Uploads**: Authenticated users can upload their own videos and manage them in a personal library.
- **Comments & Likes**: Engage with videos by liking and commenting (available for authenticated users).
- **Playlists**: Create, manage, and organize video playlists for a personalized viewing experience.
- **Real-Time Chat**: Add a chat section for live videos using WebSocket.
- **More Advanced Recommendation System**: Further improve recommendation algorithms based on user preferences and video metadata.



### Bonus Features:
- **Optimized Performance**: Built with performance in mind, ensuring quick load times and smooth media streaming.


## 🛠 Tech Stack

### Front-End:
- **React.js** with **TypeScript** – for building a scalable, maintainable, and type-safe user interface.
- **Vite** – a fast build tool for development, ensuring quick reloads and a smooth developer experience.
- **Styled-Components** – for modular and dynamic styling that enhances the user experience.
- **React Router** – for client-side routing and smooth page transitions.
- **React Query** – for fetching, caching, and syncing data from the YouTube Data API efficiently.
- **YouTube Data API** – to fetch video data (e.g., video search, trending videos, etc.) and handle searches.
- **Debouncing Techniques** – to optimize search performance and ensure smooth user interactions.

### Back-End:
- **Firebase** – for authentication, real-time database, and file storage (e.g., videos, user data).

### Deployment:
- **Vercel/Netlify** – for front-end hosting, providing fast and reliable content delivery.
- **Firebase Hosting** – for hosting both front-end and back-end in a serverless environment.

### Tools & Libraries:
- **Prettier** – for code formatting to maintain consistent code style across the project.
- **ESLint** – for ensuring consistent code quality and identifying potential issues during development.


## Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

- Node.js (v18 or higher) - You can download it from [here](https://nodejs.org/en/).



### Installation




## 📚 API Documentation

The project uses the **YouTube Data API** for fetching video data. You can check the official documentation [here](https://developers.google.com/youtube/v3/docs).

### Key Endpoints:
- **/videos** – Fetch a list of popular videos.
- **/watch?v=videoId** – Fetch video details for a specific video.
- **/search** – Search for videos based on a query.
- **/comments** – Fetch and post comments for a video.
- **/suggestions** – Fetch search suggestions based on the query.

## 📂 Project Structure

```bash
├── public
│   ├── index.html
│   ├── assets/
│   │   └── logo.png
│   └── favicon.ico
├── src
│   ├── assets
│   │   ├── logo.png
│   │   └── thumbnail.jpg
│   ├── components
│   │   ├── VideoCard.tsx
│   │   ├── VideoPlayer.tsx
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   └── SearchBar.tsx
│   ├── config
│   │   └── youtubeApiConfig.ts
│   ├── constants
│   │   └── actionTypes.ts
│   ├── custom-hooks
│   │   └── useAuth.tsx
│   ├── globalStates
│   │   └── AppContext.tsx
│   ├── layout
│   │   ├── Navbar.tsx
│   │   └── Footer.tsx
│   ├── screens
│   │   ├── HomePage.tsx
│   │   ├── WatchPage.tsx
│   │   └── LoginPage.tsx
│   ├── styles
│   │   ├── theme.ts
│   │   └── globalStyles.ts
│   ├── types
│   │   ├── video.ts
│   │   └── user.ts
│   ├── utils
│   │   ├── formatDate.ts
│   │   └── debounce.ts
│   ├── App.tsx
│   └── index.tsx
    └── dbConfig.js


```




## 🌍  Environment Variables

To configure the project, you'll need to add the necessary environment variables. Follow these steps:

1. Copy `.env.example` to `.env`.
2. Add your Firebase, Google API keys to the `.env` file.

Here are the environment variables you need to set:

```env
# Firebase Configuration
VITE_REACT_APP_FIREBASE_API_KEY=""
VITE_REACT_APP_AUTH_DOMAIN=""
VITE_REACT_APP_PROJECT_ID=""
VITE_REACT_APP_STORAGE_BUCKET=""
VITE_REACT_APP_MESSAGING_SENDER_ID=""
VITE_REACT_APP_APP_ID=""

# Yotube API Configuration
VITE_REACT_GOOGLE_API_KEY=""

```



##  📦  **Deployment**

To deploy this application, follow these steps:

### **Deploying to Production**

1. **Prepare Environment Variables**:
   Ensure that the necessary environment variables are set up in your production environment. For this project, you will need:

   - `VITE_REACT_APP_FIREBASE_API_KEY`: Your Firebase API Key.
   - `VITE_REACT_APP_AUTH_DOMAIN`: Firebase Auth Domain.
   - `VITE_REACT_APP_PROJECT_ID`: Firebase Project ID.
   - `VITE_REACT_APP_STORAGE_BUCKET`: Firebase Storage Bucket.
   - `VITE_REACT_APP_MESSAGING_SENDER_ID`: Firebase Messaging Sender ID.
   - `VITE_REACT_APP_APP_ID`: Firebase App ID.
   - `VITE_REACT_GOOGLE_API_KEY`: Google API Key.


   **Important**: Copy the provided `.env.example` file to a new `.env` file, and fill in the necessary values for your production environment.

2. **Push your code to a Git repository**:
   If you are using a service like GitHub, GitLab, or Bitbucket, push your code to a remote repository.

3. **Set up a Hosting Service**:
   You can deploy the app on platforms like:

   ### **Vercel**:
   - Install the Vercel CLI and log in.
     ```bash
     npm i -g vercel
     vercel login
     ```
   - Create a production build of your app.
     ```bash
     npm run build
     ```
   - Deploy the app using the Vercel CLI.
     ```bash
     vercel --prod
     ```
   - Set the necessary environment variables in the Vercel dashboard under the **Environment Variables** section.
   - To enable automatic deployment whenever you push code to the repository, check the [Vercel documentation](https://vercel.com/docs) for instructions on setting up **Automatic Deployment**.

   ### **Netlify**:
   - Install the Netlify CLI and log in.
     ```bash
     npm i -g netlify-cli
     netlify login
     ```
   - Build the project for production.
     ```bash
     npm run build
     ```
   - Deploy the app using the Netlify CLI.
     ```bash
     netlify deploy --prod
     ```
   - Set the environment variables in the Netlify dashboard under the **Site Settings > Build & Deploy > Environment Variables** section.
   - To enable automatic deployment whenever you push code to the repository, check the [Netlify documentation](https://docs.netlify.com/) for instructions on setting up **Auto Deployment**.

4. **Set up Firebase**:
   - Ensure that your Firebase project is properly configured. This includes enabling Firebase Authentication, Firestore, and Storage as needed.
   - Use Firebase Console to manage the environment and production configuration.
   - Ensure the environment variables are correctly set in your deployment platform for Firebase services to function properly.

5. **Additional Considerations**:
   - **Security**: Ensure that sensitive information (like API keys) is stored securely using environment variables on your hosting platform.
   - **Build Process**: Always run `npm run build` before deploying to production to generate optimized production-ready code.

Once deployed, your application will be live, and you can access it through the provided URL from Vercel or Netlify.
