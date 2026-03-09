# 📝 Dojo Blog
A modern, fast, and responsive Single Page Application (SPA) blog built using **React** and **Vite**. This project demonstrates core React concepts including functional components, custom hooks, client-side routing, and interaction with a REST API.
## ✨ Features
- **Fast Development & Build** powered by Vite.
- **Client-Side Routing** utilizing `react-router-dom` for seamless transitions without page reloads.
- **Custom Data Fetching**: Includes a reusable `useFetch` hook for handling API calls, loading states, and error catching.
- **CRUD Functionality**:
  - Browse a list of all blogs.
  - Read individual blog details using dynamic routing.
  - Create new blog posts via a controlled form.
  - Delete existing blog posts.
- **404 Handling**: Custom "Not Found" page for invalid URLs.
## 🚀 Tech Stack
- **Frontend**: React 19
- **Build Tool**: Vite
- **Routing**: React Router DOM (v5)
- **Backend/API (Mock)**: JSON Server (runs locally on port 8000)
## 🛠️ Installation & Setup
To get a local copy up and running, follow these simple steps:
### Prerequisites
Make sure you have Node.js and npm installed on your machine.
### 1. Clone the repository
```bash
git clone https://github.com/yourusername/dojo-blog.git
cd dojo-blog
2. Install dependencies
bash
npm install
3. Start the Mock Backend Server
Note: The application expects a JSON server running on port 8000 to serve the blog data. Open a terminal and run the following command (assuming you have your data/db.json setup):

bash
npx json-server --watch data/db.json --port 8000
4. Start the Frontend Development Server
Open a new terminal window/tab and start the Vite dev server:

bash
npm run dev
The application will now be running on http://localhost:5173.

📁 Project Structure highlights

/src/useFetch.jsx
 - Reusable custom hook for generic GET requests.

/src/Create.jsx
 - Component capturing user input to POST new blogs.

/src/App.jsx
 - Main router setup tying all views together.
🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

📝 License
This project is MIT licensed.