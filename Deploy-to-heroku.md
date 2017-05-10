## Requirements
- git
- heroku CLI
- pwgen (to generate 64 alphanumeric characters random keys)

## Steps

1. Clone
- Run the following commands
```
git clone git@github.com:ryo33/Yayaka19.git
cd Yayaka19
git fetch origin heroku
git checkout -b heroku origin/heroku
```

2. Get client_id and client_secret from ID providers
- You need one at least of Google, GitHub, Facebook, and Twitter.
- Authentication callback URL is like 'https://$YOUR_APPNAME.herokuapp.com/auth/github/callback'

3. Edit `config/config.exs`
- Configure your site's information and available ID providers
```elixir
# ~~~~
config :share,
  # Available ID providers. Example: [:github]
  providers: [:google, :github, :facebook, :twitter],
  # Your site's title
  title: "Yayaka19",
  description: "What's in your head?",
  # Your site's url like. Example: 'https://$YOUR_APPNAME.herokuapp.com'
  url: "https://yayaka.net",
  # Hashtag to tweet
  hashtag: "Yayaka19",
  # Your infomation
  admin: [name: "Ryo33",
           url: "https://twitter.com/ryo33music"],
  source: [url: "https://github.com/ryo33/Yayaka19",
           title: "https://github.com/ryo33/Yayaka19"],
  api: [url: "https://gist.github.com/ryo33/145e5ef24bad6f11abbb902edc6979d6",
        title: "https://gist.github.com/ryo33/145e5ef24bad6f11abbb902edc6979d6"]

# ~~~~
```

4. Edit `config/prod.exs`
- Set your host.
```elixir
# ~~~~
config :share, Share.Endpoint,
  http: [port: {:system, "PORT"}],
  url: [scheme: "https", host: "https://$YOUR_APPNAME.herokuapp.com", port: 80],
  force_ssl: [rewrite_on: [:x_forwarded_proto]],
  cache_static_manifest: "priv/static/manifest.json"

# ~~~~
```

5. Create Heroku App
- Run the following commands
```
heroku create -a $YOUR_APPNAME
heroku buildpacks:add "https://github.com/HashNuke/heroku-buildpack-elixir.git" -a $YOUR_APPNAME
heroku buildpacks:add "https://github.com/gjaldon/heroku-buildpack-phoenix-static.git" -a $YOUR_APPNAME
heroku addons:create heroku-postgresql:hobby-dev
heroku config:set SECRET_KEY_BASE=$(pwgen 64 1 | tr -d '\n')
heroku config:set GUARDIAN_SECRET=$(pwgen 64 1 | tr -d '\n')
```

6. Set CLIENT_ID and CLIENT_SECRET
- Run the following commands for each ID providers
```
heroku config:set GITHUB_ID=$YOUR_GITHUB_CLIENT_ID
heroku config:set GITHUB_SECRET=$YOUR_GITHUB_CLIENT_SECRET
```

7. Push
- Run the following commands
```
git add -u
git commit -m "Update config"
git push heroku heroku:master
```

8. Migrate
- Run the following command
```
heroku run "POOL_SIZE=1 mix ecto.migrate"
```
