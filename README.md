# Hotel Booking

A PHP-based hotel booking website with an admin panel for managing bookings and a customer-facing interface.

## Project Structure

```
hotel-booking/
├── admin/              # Admin panel pages
├── components/         # Reusable PHP components (header, footer, etc.)
├── css/                # Stylesheet files
├── images/             # Image assets
├── js/                 # JavaScript files
├── bookings.php        # Booking management page
└── index.php           # Main landing/booking page
```

## Tech Stack

- **Backend:** PHP
- **Frontend:** HTML, CSS, JavaScript

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Shaim2373/hotel-booking.git
   cd hotel-booking
   ```

2. Set up a local PHP environment (e.g., XAMPP, WAMP, or MAMP).

3. Copy the project to your web server's document root.

4. Configure database settings (TODO: inspect source files for database connection details and schema).

5. Access the application via your local web server (e.g., `http://localhost/hotel-booking/`).

## Configuration Notes

- Inspect source files for database connection configuration.
- Inspect `admin/` directory for admin panel configuration and authentication.
- Inspect `bookings.php` for booking logic and data handling.
- Do not commit real database credentials to version control.

## Limitations / Next Steps

- No test suite is configured.
- No dependency management (e.g., Composer) — inspect PHP files for required extensions.
- Database schema is not documented in-repo — mark as TODO.
- Inspect source files for complete feature documentation.
- Security review of admin panel and booking form handling is recommended.
- No deployment configuration is documented in-repo.
