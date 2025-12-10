## Starting the django project in docker
- In the terminal run: `docker compose run web django-admin startproject {project} .`

## Running django commands
- In terminal run: `docker compose run web ...` ... representing whatever command for example `docker compose run web python manage.py makemigrations`

## Other useful docker commands

1. See container logs `docker logs web`
2. See continuous container logs `docker logs -f web`