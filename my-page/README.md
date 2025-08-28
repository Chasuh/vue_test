# VueJS Simple App with Login and Route Protection

This project is a simple **Vue 3 + Vite** application that demonstrates:
- Basic routing using **Vue Router**
- A simple **login system** (mocked, no backend required)
- **Route protection** to restrict access to certain pages until the user is logged in
- Example pages: **Home**, **About**, and **Products**

---

# 🚀 Getting Started

### Installation(Fresh install)
- npm create vue@latest
- cd (project-name) //EXAMPLE: cd my-folder
- npm i
- Choose your options
- npm run dev //runs the frontend


### IF USING PROJECT-FILES PROVIDED
- npm i
- npm run dev
- Access through localhost

📖 Pages Overview

## Login Page (/login)
### First page that loads. Users must log in to access the other routes.
### Demo credentials:
Username: admin
Password: password

### Pages involved
- Home Page (/home)
    Accessible only after login. Simple welcome message.

- About Page (/about)
    Shows a small description of the project.

- Products Page (/products)
    Displays a sample list of products.

# 🔑 Route Protection

### The app uses Vue Router navigation guards to ensure:

### If the user is not logged in, they are redirected to /login.

### If the user is logged in, they can access /home, /about, and /products.

# 🛠️ Technologies Used

- Vue 3
- Vite
- Vue Router