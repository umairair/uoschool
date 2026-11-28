# uoschool

An unfinished course scheduler for University of Ottawa students, with a Django REST API and a React frontend.

What works:

- `GET /api/search-course/?query=...` searches a PostgreSQL table of course codes and names, by code or by name ([`api/views.py`](api/views.py)).
- `GET /api/scrape-course/?courseCode=...` fetches the current sections, components, times and instructors for a course from uOttawa's public class search, by carrying the PeopleSoft session token through the search form and parsing the result with BeautifulSoup ([`api/utils/coursescraper.py`](api/utils/coursescraper.py)).
- The frontend has a search box, a popup to choose a section, and an empty weekly timetable grid ([`frontend/src/scheduler`](frontend/src/scheduler)).

Not done: placing chosen sections on the timetable, and the home page. The term is hardcoded to the one current when this was written.

The course table was filled with data like that produced by [alluocourses](https://github.com/umairair/alluocourses). [uoCourseFetchTS](https://github.com/umairair/uoCourseFetchTS) is an unfinished TypeScript port of the section scraper.

## Run locally

Requires Python 3, PostgreSQL and Node.js. There is no `requirements.txt`; the backend uses Django, Django REST framework, django-cors-headers, a PostgreSQL driver such as psycopg2, requests, BeautifulSoup and lxml.

1. Create a local PostgreSQL database named `uoschool` and adjust the `DATABASES` settings in [`backend/settings.py`](backend/settings.py) to match your local database.
2. `python manage.py migrate`, then `python manage.py runserver` (the frontend expects the API at `http://127.0.0.1:8000`).
3. In `frontend/`: `npm install`, then `npm run dev`.

The settings are development defaults (`DEBUG = True` and a placeholder secret key). Don't deploy them as they are.
