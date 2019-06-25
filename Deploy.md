How to deploy the MissionForest
===
## Build the app
```bash
git clone https://github.com/srmtlab/MissionForest.git
cd MissionForest
bundle install --path vendor/bundle --without test development
```

rename .env.template to .env ,and open `.env`, modify below variable

```bash
bundle exec rake secret
mv .env.template .env
```


Open `local_settings.json` and modify below variable
- ALLOWED_HOSTS : the host/domain names that IBIS CREATOR can serve
```json
"ALLOWED_HOSTS": ["ibiscreator.com"],
```
- STATIC_ROOT : The absolute path to the directory where will locate static files for deployment.
- If you publish data in IBIS CREATOR as Linked Open Data, you should set below variable
    - LOD : true
    - LOD_RESOURCE : IBIS CREATOR concept namespace to append app's element ID (Theme, node, ...). This variable needs trailing slash at the end.
    - LOD_GRAPH_URI : URI to identify RDF graph
    - VIRTUOSO_USER : user which has the permission to edit Virtuoso RDF store
    - VIRTUOSO_PASSWORD : password for VIRTUOSO_USER
    - VIRTUOSO_UPDATE_ENDPOINT : endpoint to renew RDF store

Collects the static files into STATIC_ROOT.
```bash
python3 manage.py collectstatic --settings config.settings.production
```

### migrate database
```bash
python3 manage.py migrate --settings config.settings.production
python3 manage.py makemigrations IBIS_creator --settings config.settings.production
python3 manage.py migrate --settings config.settings.production
```
### set up the proxy server
You have to set up the proxy server to be told to proxy traffic to the running Daphne instances. 
In this section I write the proxy server setting about Nginx.  
```bash
sudo -i 
cd /etc/nginx/sites-available
touch ibiscreator
```
Open `ibiscreator` and modify below setting, 
```
# this setting is about IBIS CREATOR

upstream ibiscreator {
    server localhost:8000;
}

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

server {
        listen 80;
        listen [::]:80;

        server_name ibiscreator.com;

        location / {
	         proxy_set_header Host $host;
                 proxy_set_header X-Real-IP $remote_addr;
		 proxy_set_header X-Forwarded-Proto $scheme;
		 proxy_set_header X-Forwarded-Port $server_port;
                 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                 proxy_pass http://ibiscreator;
		 proxy_http_version 1.1;
		 proxy_set_header Upgrade $http_upgrade;
        	 proxy_set_header Connection $connection_upgrade;
        	 proxy_read_timeout 900s;
        }

	location /static/ {
		 alias /path/to/your/ibiscreator/STATIC_ROOT/; # IBIS CREATOR's static files - amend as required
	}
}
```
Symlink to this file from /etc/nginx/sites-enabled so nginx can see it, and Restart nginx:
```bash
ln -s /etc/nginx/sites-available/ibiscreator /etc/nginx/sites-enabled/ibiscreator
nginx -s reload
exit
```

## run the app
```bash
daphne -p 8000 config.asgi:application
```
If you run the app in background
```bash
nohup daphne -p 8000 config.asgi:application &
```