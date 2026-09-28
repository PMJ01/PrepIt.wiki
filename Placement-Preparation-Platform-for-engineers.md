Welcome to the PrepIt wiki!
1. Tech Stack:

Frontend: React.js, Vite, Tailwind CSS

Backend: PHP / MySQL

Hosting: Namecheap/hiox  (cPanel, LiteSpeed)

2. How you can clone: 

# 1. Clone repo
git clone https://github.com/PMJ01/PrepIt.git

# 2. Install dependencies
npm install

# 3. Run development server
npm run dev

3. Database Schema

users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  full_name VARCHAR(255),
  email VARCHAR(255) UNIQUE,
  password_hash VARCHAR(255),
  created_at TIMESTAMP
)

4. Deployment & cPanel Guide (Deployment-Guide)
Steps for running npm run build.

Uploading dist/ contents (index.html and assets/) to public_html/.

Setting up MySQL credentials in db_connect.php.


