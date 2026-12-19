# Rummy

National Recording Rummy is an implementation of the game of gin rummy (specifically the rules known to the family of its creator) running on the (unrelated) National Recording Registry website.

## Setting it up

To set up:
* install node/npm (ideally via nvm)
* install python
* clone the repository
* in the main directory, run `npm install` to get the node modules
* in the backend folder, run `python -m venv .`, `source bin/activate` (or Windows equivalent), and `pip install -r requirements.txt`

## Running it

Frontend is a Svelte app, run with `npm run dev` (and bundled with `npm run build` to run on the static site, nationalrecordingregistry.net); backend is a Flask app which can be run locally with `flask run` when in the backend folder (or `flask --app backend/app run` when not, or `source bin/activate python -m flask run` on the new machine); a `wsgi.py` exists to run it on the distant server.

