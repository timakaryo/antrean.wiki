
# Step 1 - Setup OS

## Mac OS X (Yosemite, El Captain)

```
brew install postgresql # provides libpg, needed for python psycopg2
brew install memcached libmemcached
brew install python

sudo pip install virtualenv

```

## Ubuntu (14.04.2 LTS)

```
sudo apt-get update && sudo apt-get install -y git python libpq-dev python-pip python-dev libjpeg-dev libmemcached-dev libffi-dev

sudo pip install virtualenv

```

If the `pg_config` executable is not found even after the installation of the `libpq-dev` package, a reboot of the system might be needed


# Step 2: Setup a local Database (Postgres)

## 1) Install postgres


### On all OS using Docker

```
docker run -d -v /var/lib/postgresql/data -p 5432:5432 -e POSTGRES_USER=antrean -e POSTGRES_PASSWORD=antrean --rm=false --name antrean-pg postgres:latest
```
> SAMPLE OUTPUT
```
ce69dc4f9440536d968e518b02922571f3e087c158499b2512d51e4c1ea6762c
```

to start and stop container:

```
docker stop antrean-pg
docker start antrean-pg
```

Note: You can get the IP of the docker HOST using:
```
docker-machine ip default
```
> OUTPUT
```
10.0.0.100
```

If you don't have docker-machine available, you can use this command:
```
docker inspect --format '{{ .NetworkSettings.IPAddress }}' antrean-pg
```



## 2) Install Postgres client utils (optional)


### Ubuntu

```
sudo apt-get update && sudo apt-get install -y postgresql-client-9.3

```


*Optional* Mac OS X GUI https://eggerapps.at/postico/




# Step 3 - Setup sources / WebApp

## 1) Get the source and the dependencies

```
virtualenv venv

source venv/bin/activate

pip install -U -r requirements.txt
```

## 2) Local django settings
Create `local_settings.py` under `antrean/antrean/`. Add local configuration for database.
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'antrean',
        'USER': 'antrean',
        'PASSWORD': 'antrean',
        'HOST': '10.0.0.100',
        'PORT': 5432,
    }
}
```

## (optional) Create a Super User

```
 ./manage.py createsuperuser

```



# Step 4 - Run project



## 1) (Only the first time and whenever you modify the Django models) Update DB schema

```
./manage.py migrate --noinput
```

## 2) Start the Dev. Webserver on port 8000

```
python manage.py runserver 8000

```
