# College Event Management System

A comprehensive Django-based web application for managing college events with advanced features including event registration, reviews, comments, favorites, and student profile management.

![Django](https://img.shields.io/badge/Django-5.2.7-green)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![SQLite](https://img.shields.io/badge/Database-SQLite-lightgrey)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Database Models](#database-models)
- [Key Features Deep Dive](#key-features-deep-dive)
- [URL Patterns](#url-patterns)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### Core Functionality
- **Event Management**: Create, view, and manage college events with details like title, description, date, time, venue, and capacity
- **Event Categories**: Technical, Cultural, Sports, and Other categories for better organization
- **Student Registration**: Users can register for events with capacity-based seat management
- **Student Profiles**: Comprehensive student profiles with roll number, college ID, branch, and semester
- **User Authentication**: Secure signup, login, and logout functionality

### Advanced Features
- **Event Reviews & Ratings**: 5-star rating system with review titles and detailed content
- **Event Comments**: Discussion threads on events for community engagement
- **Favorites/Bookmarks**: Save events of interest for quick access
- **Event Images**: Upload and display event images for visual appeal
- **Search & Filter**: Search events by title, description, venue; filter by category and date
- **Pagination**: Efficient event listing with 10 events per page
- **Registration Control**: Automatic registration closure for past events
- **Cancel Registration**: Allow users to cancel registrations for upcoming events
- **Past Event Blocking**: Prevent registration and cancellation for events that have already occurred

### Admin Features
- **Django Admin Panel**: Full administrative control over all models
- **Review Management**: Moderate and manage event reviews
- **Comment Moderation**: oversee and moderate event comments
- **Event Analytics**: View registration counts and ratings
- **User Management**: Manage student profiles and registrations

## 🛠 Tech Stack

- **Backend**: Django 5.2.7
- **Frontend**: HTML5, Tailwind CSS
- **Database**: SQLite3
- **Authentication**: Django's built-in authentication system
- **Image Handling**: Pillow (PIL)
- **Static Files**: Django Tailwind

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Node.js and npm (for Tailwind CSS)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/College-Event-Management-.git
   cd College-Event-Management-/college_events
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On Unix/MacOS
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install django
   pip install django-tailwind
   pip install Pillow
   ```

4. **Run database migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create a superuser for admin access**
   ```bash
   python manage.py createsuperuser
   ```

6. **Collect static files**
   ```bash
   python manage.py collectstatic
   ```

7. **Run the development server**
   ```bash
   python manage.py runserver
   ```

8. **Access the application**
   - Application: http://127.0.0.1:8000/
   - Admin Panel: http://127.0.0.1:8000/admin/

## 📁 Project Structure

```
College-Event-Management-/
├── college_events/
│   ├── college_events/          # Project configuration
│   │   ├── settings.py         # Django settings
│   │   ├── urls.py             # Main URL configuration
│   │   └── wsgi.py             # WSGI configuration
│   ├── events/                 # Main events app
│   │   ├── models.py           # Database models
│   │   ├── views.py            # View functions
│   │   ├── forms.py            # Form definitions
│   │   ├── urls.py             # Event app URLs
│   │   ├── admin.py            # Admin configuration
│   │   ├── templates/          # HTML templates
│   │   │   ├── base.html       # Base template
│   │   │   ├── events/         # Event-specific templates
│   │   │   └── registration/    # Auth templates
│   │   └── static/             # Static files
│   ├── theme/                  # Tailwind CSS theme
│   │   ├── static_src/         # Source CSS files
│   │   └── templates/          # Theme templates
│   ├── media/                  # User-uploaded media
│   ├── staticfiles/            # Collected static files
│   ├── db.sqlite3             # SQLite database
│   └── manage.py              # Django management script
├── README.md                   # This file
└── .git/                      # Git repository
```

## 🗄 Database Models

### StudentProfile
- **user**: One-to-one relationship with Django User
- **roll_no**: Unique student roll number
- **college_id**: Unique college ID/registration number
- **branch**: Engineering branch (CSE, ECE, EEE, ME, CE, IT, AI, DS, Other)
- **semester**: Current semester
- **phone**: Contact number
- **created_at/updated_at**: Timestamps

### Event
- **title**: Event name
- **description**: Detailed event description
- **date**: Event date
- **time**: Event time (optional)
- **venue**: Event location
- **capacity**: Maximum number of participants
- **category**: Event category (Technical, Cultural, Sports, Other)
- **image**: Event image upload
- **available_seats**: Calculated seats remaining
- **created_at**: Creation timestamp

### Registration
- **user**: Foreign key to User
- **event**: Foreign key to Event
- **registered_at**: Registration timestamp
- **Unique constraint**: One registration per user per event

### Review
- **user**: Foreign key to User
- **event**: Foreign key to Event
- **rating**: 1-5 star rating
- **title**: Review title
- **content**: Review content
- **created_at/updated_at**: Timestamps
- **Unique constraint**: One review per user per event

### Comment
- **user**: Foreign key to User
- **event**: Foreign key to Event
- **content**: Comment text (max 1000 characters)
- **created_at/updated_at**: Timestamps

### Favorite
- **user**: Foreign key to User
- **event**: Foreign key to Event
- **created_at**: Timestamp
- **Unique constraint**: One favorite per user per event

## 🔍 Key Features Deep Dive

### Event Reviews & Ratings
- Users can submit reviews with a 1-5 star rating
- Each user can review an event only once (can edit existing review)
- Reviews include title and detailed content
- Average rating and review count displayed on event cards
- Users can edit or delete their own reviews
- Reviews are ordered by most recent first

### Event Comments
- Multiple comments allowed per user per event
- Comments displayed in reverse chronological order
- Simple and intuitive comment interface
- Users can delete their own comments
- Real-time comment posting

### Favorites/Bookmarks
- One-click favorite/unfavorite functionality
- View all favorite events on dedicated page
- Favorite status shown on event detail pages
- Quick access to bookmarked events from navigation

### Event Images
- Image upload support via Django admin
- Images displayed on event detail and list pages
- Images shown on favorites page
- Secure storage in media/event_images/

### Registration Management
- **Capacity-based**: Registration closes when event reaches capacity
- **Time-based**: Registration closes when event starts or passes
- **Past Event Protection**: Cannot register for events that have occurred
- **Cancellation Control**: Cannot cancel registration for past events
- **Real-time Updates**: Available seats updated dynamically

### Search & Filter
- **Search**: By title, description, or venue
- **Category Filter**: Technical, Cultural, Sports, Other
- **Date Filter**: Upcoming events, Past events
- **Sorting**: Events sorted by date (upcoming first)
- **Pagination**: 10 events per page for better performance

### Security Features
- All interactive features require authentication
- CSRF protection on all forms
- Users can only edit/delete their own content
- Registration blocked at view level (not just template)
- Direct URL access protection for sensitive actions

## 🌐 URL Patterns

### Public URLs
- `/` - Event list page with search and filters
- `/event/<id>/` - Event detail page
- `/signup/` - User registration
- `/login/` - User login
- `/logout/` - User logout

### Authenticated URLs
- `/event/<id>/register/` - Register for an event
- `/event/<id>/cancel/` - Cancel registration
- `/event/<id>/favorite/` - Toggle favorite status
- `/event/<id>/review/` - Add/edit review
- `/event/<id>/comment/` - Add comment
- `/review/<id>/delete/` - Delete review
- `/comment/<id>/delete/` - Delete comment
- `/my-events/` - View registered events
- `/my-favorites/` - View favorite events
- `/profile/` - View/edit user profile
- `/past-events/` - View past events

### Admin URLs
- `/admin/` - Django admin panel

## 🚀 Future Enhancements

Planned features based on project roadmap:

### High Priority
- **Email Notifications**: Registration confirmations, event reminders
- **Event Creation by Users**: Allow authenticated users to create events
- **Advanced Analytics**: Track event views, popular events
- **QR Code Generation**: For event check-in
- **Social Sharing**: Share events on social media

### Medium Priority
- **Event Tags**: Better categorization with tags
- **User Dashboard**: Personalized dashboard with statistics
- **Event Recommendations**: Based on user preferences
- **Calendar Integration**: Export events to calendar
- **Mobile App**: React Native or Flutter mobile application

### Technical Improvements
- **Unit Tests**: Comprehensive test coverage
- **API Endpoints**: REST API for mobile integration
- **Caching**: Redis for performance optimization
- **Database Optimization**: Add indexes and query optimization
- **Deployment**: Docker containerization for easy deployment

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines
- Follow PEP 8 Python style guide
- Write descriptive commit messages
- Add tests for new features
- Update documentation as needed

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Your Name**
- GitHub: [@Hetbhalodiya91](https://github.com/Hetbhalodiya91)


## 🙏 Acknowledgments

- Django documentation and community
- Tailwind CSS for the beautiful UI framework
- All contributors who have helped shape this project

## 📞 Support

For support, email hetbhalodiya9126@gmail.com or open an issue in the GitHub repository.

---

**Note**: This project was developed as part of a college event management system to streamline event organization and student participation.