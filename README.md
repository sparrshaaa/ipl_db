# IPL Cricket DBMS Mini-Project

A web-based Database Management System (DBMS) mini-project for managing Indian Premier League (IPL) cricket data. This application allows administrators to manage players, schedules, stadiums, and rankings, while users can view and search data.

## Features

- **Admin Panel**: Add, update, delete players, schedules, and stadiums.
- **User Panel**: View schedules, rankings, player details, and search functionality.
- **Authentication**: Secure login for admins and users.
- **Database Integration**: MySQL-based data storage for IPL entities.
- **Responsive Design**: Basic HTML/CSS interface for easy navigation.

## Technologies Used

- **Frontend**: HTML, CSS, JavaScript
- **Backend**: PHP
- **Database**: MySQL
- **Server**: Apache (via XAMPP)

## Prerequisites

- Windows OS (or compatible with XAMPP)
- [XAMPP](https://www.apachefriends.org/download.html) installed (includes Apache, MySQL, PHP)
- Web browser (e.g., Chrome, Firefox)

## Installation and Setup

1. **Install XAMPP**:
   - Download and install XAMPP from the official website.
   - Start the XAMPP Control Panel.

2. **Start Services**:
   - In XAMPP Control Panel, start **Apache** and **MySQL**.

3. **Place Project Files**:
   - Copy the project folder to `C:\xampp\htdocs`.
   - Rename the folder to `thecricket` for easy access.

4. **Database Setup**:
   - Open phpMyAdmin by clicking "Admin" next to MySQL in XAMPP, or visit `http://localhost/phpmyadmin`.
   - Create a new database named `cricket`.
   - Select the `cricket` database.
   - Go to the "Import" tab.
   - Upload and import the `cricket.sql` file from the project folder.

## Usage

1. **Access the Application**:
   - Open your browser and go to: `http://localhost/thecricket/index.html`

2. **Login Credentials**:
   - **Admin**: Username: `admin`, Password: `123`
   - **User**: Username: `user`, Password: `123`

3. **Navigation**:
   - Admins can manage data via the admin panel.
   - Users can view and search IPL data.

## Project Structure

- `index.html`: Main landing page
- `admin.php` / `admin.html`: Admin dashboard
- `login.php`: Authentication
- `addplayer.php`, `addschedule.php`, etc.: CRUD operations
- `cricket.sql`: Database schema and sample data
- Other files: Supporting HTML/PHP pages for users and admins

## Contributing

1. Fork the repository.
2. Create a new branch for your feature.
3. Commit your changes.
4. Push to the branch.
5. Open a Pull Request.

## License

This project is for educational purposes. Feel free to modify and use as needed.

## Credits

Developed as a mini-project for DBMS learning.
