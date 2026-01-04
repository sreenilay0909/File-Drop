ShareDrop 🚀

Live Demo: https://file-drop-87c3a.web.app/

📝 About the Project

ShareDrop is a real-time web application designed to make file sharing between devices and users as fast as possible. It eliminates the need for sending emails or using bulky cloud storage for quick transfers. Users can create virtual "rooms" where they can drag and drop files that are instantly visible and downloadable by anyone else in that room.

🌟 Key Features

Real-Time Online Sharing: Multiple users can join a room via a 6-digit code and see file uploads instantly.

Direct Join Links: One-click shareable URLs that bypass the need to manually enter a room code.

Offline Mode: A dedicated space for personal file management that saves data locally in the browser without requiring internet.

Interactive UI: Features a drag-and-drop zone, file browsing, and instant previews for images and text.

Mobile Responsive: Designed to work perfectly on smartphones, tablets, and desktops.

🛠️ Tech Stack

Frontend: React.js (Hooks, Functional Components)

Real-Time Database: Firebase Firestore (for instant synchronization between users)

Authentication: Firebase Anonymous Authentication (allows users to join without creating accounts)

Storage & Logic: Browser localStorage (for Offline Mode) and FileReader API (for file processing)

Styling: Custom CSS with a modern, dark-themed UI and Glassmorphism effects.

Deployment: Firebase Hosting

🚀 How to Run Locally

Clone the project:

git clone [https://github.com/your-username/share-drop-app.git](https://github.com/your-username/share-drop-app.git)
cd share-drop-app


Install dependencies:

npm install


Start the development server:

npm start


📦 Deployment Instructions

To push updates to the live site:

Run npm run build

Run firebase deploy

Check out the live app here: https://file-drop-87c3a.web.app/
