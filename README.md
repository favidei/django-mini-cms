# django-mini-cms

A lightweight Django mini-CMS for publishing posts with images and tags via the admin panel, complete with keyword search and an RSS feed.

**Live demo:** https://django-mini-cms.onrender.com/

![MiniCMS Preview](docs/preview.png)

## Features

- **Admin Publishing:** Create, edit, and manage posts directly through the built-in Django admin interface.
- **Media & Tags:** Attach images and thumbnails to posts and organize content with tags.
- **Keyword Search:** Search across all published posts using keywords.
- **RSS Feed:** Built-in RSS syndication for post updates.
- **Sitemap:** Automatic XML sitemap generation.

## Project Structure

```text
django-mini-cms/
├── src/
│   ├── blog/           # Main blog application (models, views, feeds, sitemaps)
│   ├── core/           # Project settings and root URL configuration
│   ├── media/          # Uploaded images and default assets
│   └── manage.py       # Django management script
├── LICENSE
├── README.md
└── requirements.txt
```

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/favidei/django-mini-cms
cd django-mini-cms
```

### 2. Create and activate a virtual environment

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

Run migrations from the `src` directory to initialize the SQLite database:

```bash
cd src
python manage.py migrate
```

### 5. Create an admin user

Create a superuser so you can log in and publish posts:

```bash
python manage.py createsuperuser
```

### 6. Run the development server

```bash
python manage.py runserver
```

Then open your browser:

| Page         | URL                            |
|--------------|--------------------------------|
| Public blog  | http://127.0.0.1:8000/         |
| Admin panel  | http://127.0.0.1:8000/admin/   |

## Usage

1. Log in to the admin panel with the superuser account you created.
2. Add a post, attach an image and tags, and publish it.
3. The post appears on the public blog and becomes searchable by keyword.
4. Subscribers receive updates through the RSS feed, and search engines can discover pages through the generated sitemap.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.