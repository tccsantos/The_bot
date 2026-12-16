# The_bot — Theme Manager and Tournament

A local web app to manage the monthly themes my friends and I pick for our Discord server — and to choose the next one through an interactive tournament instead of a boring random draw.

It may look silly (it is), but it is genuinely useful: themes pile up fast, and this keeps them organized, filterable and fair to pick from. It runs on my home server, for my own use — it was never meant to be a public website.

> **Status:** in use and evolving. This is the project where I learned Django, and I still add to it when the group needs something new.

<!-- TODO: add screenshots or a GIF of the tournament here -->

## Features

- Create, edit and delete themes, with filters for seasons and special events
- Manage the participants and their preferences
- Run an interactive tournament to elect the month's theme
- Keep a history of every theme chosen, month by month
- Simple, intuitive interface built with Django templates and JavaScript

## How it started

This used to be a Python script plus a few CSV files. As the number of themes grew, that became hard to manage — and I wanted to learn Django. So the script became this app, with a real database, forms, and separate modules for themes, users and the game itself.

## Technologies

- Python and Django
- SQLite (via Django ORM)
- JavaScript, HTML and CSS

## Project structure

| App | Responsibility |
|---|---|
| `theme_manager/` | Themes: create, list, filter, edit, delete |
| `user_manager/` | Participants and their data |
| `game_manager/` | The tournament flow and the history of chosen themes |

## Running it locally

```bash
git clone https://github.com/tccsantos/The_bot.git
cd The_bot
python -m venv .venv
source .venv/bin/activate
pip install django
python manage.py migrate
python manage.py runserver
```

Then open <http://127.0.0.1:8000/> or the address to your personal server as I do (remember to properly set it).

> **Note:** this is a personal, local-only tool. The default settings are for development (`DEBUG = True`) — do not expose it to the internet as-is.

## Roadmap

- [ ] Add screenshots/demo to this README
- [ ] Pin dependencies in a `requirements.txt`
- [ ] Add automated tests for the tournament flow
- [ ] Statistics page: most chosen themes, participation over time
- [ ] Few QoL improvements in the Theme and User management
- [ ] Adaptable and expandable classes to the themes

## Author

Thiago Cortez — [GitHub](https://github.com/tccsantos) · [LinkedIn](https://www.linkedin.com/in/thiago-cortez-cursino/)

<!-- TODO before publishing: confirm the Django version used and add a license. -->
