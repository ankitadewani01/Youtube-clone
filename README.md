📺 YouTube Clone (React)

A React-based YouTube UI clone that mimics the core features of YouTube like browsing videos, watching videos, and searching. This is a frontend-only project — no backend, data is fetched from mock API or YouTube API.

✅ Features

Home Page – Displays a list of videos (mock data or YouTube API).

Video Player – Play a selected video using the <video> tag or embedded iframe.

Search Bar – Search videos by title or keyword.

Sidebar Navigation – Categories like Home, Trending, Music, Sports, etc.

Responsive Design – Works on desktop and mobile.

🛠 Tech Stack

React (with functional components + hooks)

React Router (for navigation)

CSS / Tailwind CSS (for styling)

Axios (for fetching API data)

Mock API or YouTube Data API v3 (for video data)

📂 Project Structure
youtube-clone-react/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Sidebar.jsx
│   │   ├── VideoCard.jsx
│   │   ├── VideoPlayer.jsx
│   │   └── SearchBar.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── VideoDetail.jsx
│   ├── App.js
│   ├── index.js
│   └── styles.css
├── package.json
└── README.md

🚀 Getting Started
1️⃣ Clone the repository
git clone https://github.com/your-username/youtube-clone.git
cd youtube-clone

2️⃣ Install dependencies
npm install

3️⃣ Run the project
npm start


The app will run on http://localhost:3000.

🔑 API Setup (Optional)

To use YouTube API:

Go to Google Cloud Console
.

Create a project and enable YouTube Data API v3.

Generate an API Key.

Create a .env file in the root directory:

REACT_APP_YOUTUBE_API_KEY=your_api_key


Use process.env.REACT_APP_YOUTUBE_API_KEY in your API calls.
