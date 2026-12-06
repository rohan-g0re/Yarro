# Yarro

<p align="center">
  <img src="docs/img/cover.jpg" alt="Yarro cover" width="560">
</p>

Yarro is a small social networking site built with Flask. Members post text or images to one shared timeline, react to posts, search for users and chat one-to-one. Live demo: [yarro.onrender.com](https://yarro.onrender.com)

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="Yarro architecture" width="820">
</p>

The browser loads Jinja pages, calls the JWT-protected REST API and talks to the Socket.IO chat. All three read and write through `app/db`, on sqlite or mysql.

## Run locally

Requires Python 3.6+ (a MySQL server is optional).

```
git clone https://github.com/asyncdoggo/Yarro.git
python -m pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
DB_ENGINE = sqlite
SECRET_KEY=super-secret-key
EMAIL=email@example.com
EMAIL_PASSWORD=password
# database settings: leave blank for sqlite
HOST=localhost
USERNAME=example
PASSWORD=password
DATABASE=yarrodb
```

Run `python run.py` and open http://localhost:3000 (host and port are set in `run.py`).
