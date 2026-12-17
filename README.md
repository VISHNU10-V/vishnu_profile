# Django Portfolio (with Admin Panel)

Stack: Django + SQLite + HTML/CSS/JavaScript. Everything is editable at `/admin/`.

## 1. Run on your computer (localhost)
```
python -m venv venv
venv\Scripts\activate          # Windows   (Mac/Linux: source venv/bin/activate)
pip install -r requirements.txt
python manage.py migrate
python manage.py seed          # loads sample data
python manage.py createsuperuser
python manage.py runserver
```
Open http://127.0.0.1:8000/ and http://127.0.0.1:8000/admin/

## 2. Deploy on PythonAnywhere (free account)
1. Push this folder to GitHub (or upload the zip in the **Files** tab and unzip in a Bash console: `unzip portfolio.zip`).
2. **Bash console** (replace USERNAME and the repo name):
```
git clone https://github.com/USERNAME/portfolio.git
cd portfolio
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed
python manage.py createsuperuser
python manage.py collectstatic --noinput
```
3. **Web tab** > *Add a new web app* > **Manual configuration** > pick the same Python version (3.12). Do NOT choose the "Django" wizard.
4. On the Web tab set:
   - **Source code**: `/home/USERNAME/portfolio`
   - **Virtualenv**: `/home/USERNAME/portfolio/venv`
   - **Static files**:  URL `/static/`  ->  `/home/USERNAME/portfolio/staticfiles`
   - **Static files**:  URL `/media/`   ->  `/home/USERNAME/portfolio/media`
5. Click the **WSGI configuration file** link, delete everything and paste:
```
import os, sys
path = '/home/USERNAME/portfolio'
if path not in sys.path:
    sys.path.insert(0, path)
os.environ['DJANGO_SETTINGS_MODULE'] = 'config.settings'
os.environ['DJANGO_DEBUG'] = 'False'
os.environ['DJANGO_SECRET_KEY'] = 'put-a-long-random-string-here'
from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```
6. Click the green **Reload** button. Visit `https://USERNAME.pythonanywhere.com`.

## Common errors
- **ModuleNotFoundError: config** -> Source code path or `path` in the WSGI file is wrong.
- **ModuleNotFoundError: django** -> Virtualenv path is wrong, or you forgot `pip install -r requirements.txt` inside the activated venv.
- **DisallowedHost** -> Your domain is not in ALLOWED_HOSTS (`.pythonanywhere.com` is already included; for a custom domain set env `EXTRA_HOSTS`).
- **No CSS / admin looks plain** -> Run `collectstatic` and check the static mapping, then Reload.
- **Images not showing** -> Add the `/media/` mapping.
- Always click **Reload** after any change. Check the **error log** link on the Web tab.

## Updating later
`git pull`, then `python manage.py migrate && python manage.py collectstatic --noinput`, then Reload.
