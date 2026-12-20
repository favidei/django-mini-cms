# django-mini-cms

A lightweight Django mini-CMS for publishing posts with images and tags via the admin panel, complete with keyword search and an RSS feed.

**Live demo:** https://django-mini-cms.onrender.com/

**Demo admin:** https://django-mini-cms.onrender.com/admin

> The demo starts without articles. To see posts on the demo site, log in to the demo admin and add them yourself (see [Publishing a Post](#publishing-a-post)), then set their status to **Published**.
>
> **Demo login:** `admin` / `admin`
>
> These credentials are for the public demo only. Never use a default password like this on a real deployment.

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

Bind the server to all interfaces so it is reachable by your server's IP or DNS name:

```bash
python manage.py runserver 0.0.0.0:8000
```

Then open your browser (replace `your-server-ip-or-dns` with your server's IP address or domain name):

| Page         | URL                                        |
|--------------|--------------------------------------------|
| Public blog  | http://your-server-ip-or-dns:8000/         |
| Admin panel  | http://your-server-ip-or-dns:8000/admin/   |

> If you see a `DisallowedHost` error, add your IP address or domain to `ALLOWED_HOSTS` in `src/core/settings.py`.

## Admin Panel

Open the admin at `/admin/` (on your server: http://your-server-ip-or-dns:8000/admin/, on the demo: https://django-mini-cms.onrender.com/admin/) and log in with the superuser account you created.

![Admin: Add post](docs/admin-add-post.png)

The sidebar groups everything you can manage:

| Section | Models | Purpose |
|---------|--------|---------|
| **Blog** | Posts, Comments, Header, Footer | Publish content, moderate comments, edit the site header and footer |
| **Authentication and Authorization** | Users, Groups | Manage accounts and permissions |
| **Python Social Auth** | Associations, Nonces, User social auths | Social login data |
| **Taggit** | Tags | Manage tags used by posts |

## Publishing a Post

1. In the admin sidebar, go to **Blog → Posts** and click **+ Add**.
2. Fill in the form:

   | Field | Description |
   |-------|-------------|
   | **Tags** | Comma-separated list of tags, for example `django, python, cms` |
   | **Title** | The post title |
   | **Preview** | Short teaser text shown in post lists |
   | **Body** | The full article text |
   | **Slug** | URL-friendly identifier used in the post address, for example `my-first-post` |
   | **Author** | The user who wrote the post (pick via the lookup icon) |
   | **Published** | Publication date and time |
   | **Image** | Main image for the post |
   | **Thumbnail** | Smaller image used in post lists |
   | **Status** | `Draft` (hidden from the public) or `Published` (visible on the site) |

3. Click **Save**. Posts with the **Published** status appear on the public blog and are included in keyword search.
4. Subscribers receive new posts through the RSS feed, and search engines can discover pages through the generated sitemap.

> Keep a post as **Draft** while you are still writing it, then switch it to **Published** when it is ready.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.