How to deploy the MissionForest
===
## Build the app
```bash
git clone https://github.com/srmtlab/MissionForest.git
cd MissionForest

# this app uses mysql, so you may have to install database development files.
# For Ubuntu
sudo apt install libmysqlclient-dev

bundle install --path vendor/bundle --without test development
gem install foreman
```

rename `.env.template` to `.env` , and generate a Rails Secret Key  
```bash
mv .env.template .env

# generate a Rails Secret Key
foreman run bundle exec rake secret
```

Open `.env` and modify below variable
- SECRET_KEY_BASE : Rails Secret Key which generate

below variable is about mail setting
- G_MAIL_USERNAME : Gmail Account
- G_MAIL_PASSWORD : Gmail Account password
- SITE_URL : web site URL where MissionForest can serve
- SITE_PORT : web site PORT where MissionForest can serve

below variable is about DB, Redis
- REDIS_HOST : Redis's host (default localhost)
- REDIS_PORT : Redis's port (default 6379)
- DB_HOST : Database Host (default 127.0.0.1)
- DB_USER : Database User
- DB_PASS : Database User's password

- If you publish data in MissionForest as Linked Open Data, you should set below variable
    - LOD : true
    - MF_RESOURCE : MissionForest concept namespace to append app's element ID (Mission, Task, ...). This variable needs trailing slash at the end.
    - TAG_RESOURCE : Tag system's concept namespace. This variable needs trailing slash at the end.

    - MF_GRAPH_URI : URI to identify RDF graph in MissionForest
    - TAG_GRAPH_URI : URI to identify RDF graph in Tag system

    - VIRTUOSO_ENDPOINT : endpoint to get LOD data in MissionForest and Tag system

    - VIRTUOSO_USER : user which has the permission to edit Virtuoso RDF store
    - VIRTUOSO_PASSWORD : password for VIRTUOSO_USER
    - VIRTUOSO_UPDATE_ENDPOINT : endpoint to renew RDF store


### migrate database
```bash
foreman run bundle exec rake db:create RAILS_ENV=production
foreman run bundle exec rake db:migrate RAILS_ENV=production
```

### set up the proxy server
You have to set up the proxy server to be told to proxy traffic to the running Unicorn instances. 
In this section I write the proxy server setting about Nginx.  
```bash
sudo -i 
cd /etc/nginx/sites-available
touch MissionForest
```
Open `MissionForest` and modify below setting, 
```
# this setting is about MissionForest

upstream MissionForest {
    server localhost:8000;
}

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

server {
        listen 80;
        listen [::]:80;

        server_name mf.com;

        location / {
	         proxy_set_header Host $host;
                 proxy_set_header X-Real-IP $remote_addr;
		 proxy_set_header X-Forwarded-Proto $scheme;
		 proxy_set_header X-Forwarded-Port $server_port;
                 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                 proxy_pass http://MissionForest;
		 proxy_http_version 1.1;
		 proxy_set_header Upgrade $http_upgrade;
        	 proxy_set_header Connection $connection_upgrade;
        	 proxy_read_timeout 900s;
        }

	location /assets/ {
		 alias /path/to/your/MissionForest/ASSETS_ROOT/; # MissionForest's Asset files - amend as required
	}
}
```
Symlink to this file from /etc/nginx/sites-enabled so nginx can see it, and Restart nginx:
```bash
ln -s /etc/nginx/sites-available/MissionForest /etc/nginx/sites-enabled/MissionForest
nginx -s reload
exit
```

## run the app
```bash
foreman start -f ./Procfile.production
```

If you run the app in background
```bash
nohup foreman start -f ./Procfile.production &
```