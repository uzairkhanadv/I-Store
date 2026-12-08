\# I Store



I Store ek Apple products ka online store hai jo LAMP stack (Linux, Apache, MySQL, PHP) par bana hai. Isme iPhone, MacBook, Tablets, Earbuds aur Chargers ki shopping, user accounts, favourites, checkout aur admin panel shamil hai.



\## Features



\*\*User side\*\*

\- Signup / Login (password hashing aur secure sessions)

\- Dashboard jahan stock aur categories ke stats nazar aate hain

\- 5 categories: iPhone, MacBook, Tablets, Earbuds, Chargers (search ke sath)

\- Favourites: product ko priority, reason aur notes ke sath save karna

\- Checkout: JazzCash, Easypaisa ya Bank Transfer se payment aur order place karna

\- Profile: naam aur password update karna



\*\*Admin side\*\*

\- Store stats dekhna

\- Products add aur update karna (image upload ya URL)

\- Orders ka status badalna (pending, confirmed, shipped, delivered, cancelled)

\- Users aur unke roles manage karna



\## Tech Stack

HTML, CSS, JavaScript | PHP (mysqli, prepared statements) | MySQL



\## Project Structure



| Path | Description |

|---|---|

| `public/html/` | Saare frontend pages (login, signup, dashboard, categories, checkout, profile, favourites, admin) |

| `public/css/` | Har page ki stylesheet, `base.css` shared styles ke liye |

| `public/js/app.js` | Frontend logic: nav, forms, product lists, checkout, admin tables |

| `includes/` | Backend PHP files: auth, session, signup/login, cart, orders, products, favourites, admin APIs |



\## Setup



1\. XAMPP me Apache aur MySQL start karo aur project `htdocs` me rakho.

2\. MySQL me `istore` database banao (tables: users, products, cart\_items, orders, order\_items, wishlist).

3\. `config` folder banao aur usme `database.php` (MySQL connection) aur `payment.php` (payment accounts) apni details ke sath rakho. Ye files security ki wajah se GitHub par nahi hain.

4\. Browser me kholo: `http://localhost/I-Store/public/html/login.html`



\## Security

\- Saari SQL queries prepared statements se chalti hain.

\- Passwords `password\_hash` se store hote hain.

\- Admin endpoints har request par role check karte hain.

