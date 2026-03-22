# 🚑 LifeLine Hub — Emergency Resource Tracking System

A complete Django web application for community-driven emergency resource tracking with admin verification, interactive maps, ratings, bookmarks, dark mode, and more.

---

## ✅ Features

| Feature | Status |
|---|---|
| Resource submission with proof upload | ✅ |
| Admin verification dashboard | ✅ |
| Verified badge system | ✅ |
| Interactive Leaflet.js map | ✅ |
| Search & filter (category, city, blood group, availability) | ✅ |
| Star rating & feedback system | ✅ |
| Resource bookmarking | ✅ |
| WhatsApp share link | ✅ |
| Emergency help request form | ✅ |
| My Submissions status tracker (Pending / Approved / Rejected) | ✅ |
| In-app notification system | ✅ |
| Dark mode toggle | ✅ |
| Volunteer signup via user profile | ✅ |
| Distance calculation (via coordinates) | ✅ |
| REST API endpoint for resources | ✅ |
| Responsive Bootstrap 5 UI | ✅ |
| Pagination | ✅ |

---

## 🚀 Quick Start

### 1. Prerequisites
- Python 3.10 or higher
- pip

### 2. One-command setup (Linux / macOS)

```bash
cd lifeline_hub
bash setup.sh
```

Then start the server:
```bash
source venv/bin/activate
python manage.py runserver
```

### 3. Manual setup (Windows or step-by-step)

```bash
# Create and activate virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Linux/macOS

# Install dependencies
pip install -r requirements.txt

# Run database migrations
python manage.py migrate

# Create admin superuser
python manage.py createsuperuser

# Load sample data (optional but recommended)
python manage.py create_sample_data

# Start the development server
python manage.py runserver
```

---

## 🌐 URLs

| URL | Description |
|---|---|
| `http://127.0.0.1:8000/` | Homepage |
| `http://127.0.0.1:8000/resources/` | Resource list with search & filter |
| `http://127.0.0.1:8000/resources/add/` | Add new resource |
| `http://127.0.0.1:8000/resources/<id>/` | Resource detail page |
| `http://127.0.0.1:8000/requests/` | Help request list |
| `http://127.0.0.1:8000/requests/submit/` | Submit a help request |
| `http://127.0.0.1:8000/users/register/` | Register |
| `http://127.0.0.1:8000/users/login/` | Login |
| `http://127.0.0.1:8000/users/profile/` | User profile |
| `http://127.0.0.1:8000/users/my-submissions/` | Submission status tracker |
| `http://127.0.0.1:8000/admin-panel/` | Custom Admin Dashboard |
| `http://127.0.0.1:8000/admin-panel/pending/` | Pending resources for review |
| `http://127.0.0.1:8000/admin/` | Django built-in admin |
| `http://127.0.0.1:8000/resources/api/resources/` | JSON API |

---

## 👤 User Roles

### Guest
- View verified resources, map, help requests

### Registered User
- All guest features
- Submit resources (with proof document)
- Track submission status
- Rate & review resources
- Bookmark resources
- Submit help requests
- Receive in-app notifications

### Admin (Staff)
- All user features
- Access custom Admin Dashboard
- Review proof documents
- Approve / Reject resources (with reason)
- Manage help requests
- Manage users
- Delete resources

---

## 📁 Project Structure

```
lifeline_hub/
├── manage.py
├── requirements.txt
├── setup.sh
├── README.md
│
├── lifelinehub/           # Project config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── users/                 # Auth & profiles
│   ├── models.py          # UserProfile
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── migrations/
│
├── resources/             # Core resource app
│   ├── models.py          # Resource, Rating, Bookmark, Notification
│   ├── views.py           # Public views
│   ├── admin_views.py     # Admin panel views
│   ├── forms.py
│   ├── urls.py
│   ├── admin_urls.py
│   ├── context_processors.py
│   ├── admin.py
│   ├── management/
│   │   └── commands/
│   │       └── create_sample_data.py
│   └── migrations/
│
├── requests_app/          # Help requests
│   ├── models.py          # HelpRequest
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── migrations/
│
├── templates/
│   ├── base.html          # Navbar, footer, dark mode
│   ├── resources/
│   │   ├── home.html
│   │   ├── resource_list.html
│   │   ├── resource_detail.html
│   │   ├── add_resource.html
│   │   ├── about.html
│   │   ├── contact.html
│   │   ├── notifications.html
│   │   └── my_bookmarks.html
│   ├── users/
│   │   ├── register.html
│   │   ├── login.html
│   │   ├── profile.html
│   │   └── my_submissions.html
│   ├── admin_panel/
│   │   ├── dashboard.html
│   │   ├── pending_resources.html
│   │   ├── review_resource.html
│   │   ├── all_resources.html
│   │   ├── manage_users.html
│   │   └── help_requests.html
│   └── requests_app/
│       ├── submit_request.html
│       └── request_list.html
│
├── static/
│   ├── css/main.css       # Full stylesheet with dark mode
│   └── js/main.js         # Map, ratings, bookmarks, upload
│
└── media/                 # Uploaded files (auto-created)
    ├── proofs/
    └── resource_images/
```

---

## 🗃️ Database Models

### Resource
- `resource_name`, `category`, `description`, `address`, `city`, `state`
- `latitude`, `longitude` (for map)
- `contact_person`, `phone`, `email`, `website`
- `image` (ImageField), `proof_document` (FileField — required)
- `availability_status` (available / unavailable / limited)
- `blood_group`, `capacity`
- `is_verified` (Boolean), `verification_status` (pending / approved / rejected)
- `rejection_reason`, `submitted_by`, `verified_by`, `verified_at`

### UserProfile
- `user` (FK), `phone`, `location`, `city`, `role`, `bio`
- `is_volunteer`, `volunteer_skills`, `dark_mode`

### ResourceRating
- `resource`, `user`, `rating` (1–5), `feedback`

### ResourceBookmark
- `resource`, `user`

### Notification
- `user`, `title`, `message`, `is_read`, `link`

### HelpRequest
- `name`, `phone`, `email`, `help_type`, `description`
- `location`, `city`, `urgency_level`, `blood_group_needed`
- `status` (open / in_progress / resolved)

---

## 🔑 Making a User Admin

In the Django shell:
```python
python manage.py shell
from django.contrib.auth.models import User
u = User.objects.get(username='your_username')
u.is_staff = True
u.is_superuser = True
u.save()
```

Or via Django admin at `/admin/`.

---

## 🗺️ Adding Map Coordinates

When adding a resource, enter latitude/longitude to place a pin on the map.

**Tip:** Right-click any location on [Google Maps](https://maps.google.com) → copy the coordinates.

Kerala approximate bounds:
- Latitude: 8.2 – 12.8
- Longitude: 74.9 – 77.4

---

## 🔒 Security Notes

- CSRF protection on all forms
- File upload validation (type + size)
- Admin panel protected by `@user_passes_test(is_staff)`
- All proof documents stored outside static (in `media/proofs/`)
- Change `SECRET_KEY` in `settings.py` before production
- Set `DEBUG = False` in production

---

## 📦 Dependencies

```
Django >= 4.2
Pillow >= 10.0      # Image upload handling
```

Frontend (via CDN, no install needed):
- Bootstrap 5.3
- Bootstrap Icons 1.11
- Leaflet.js 1.9 (OpenStreetMap)
- Google Fonts (Syne + DM Sans)
"# lifeline_hub" 
