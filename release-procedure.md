## before release
 - make the branch of version name. e.g. `v1.1.1`
 - modify changelog
     - add version number and date
     - [in footer] add an annotation of version number
 - bump to version (`version.rb`, `Gemfile.lock`)
 - make a PR (e.g. `Bump to v1.1.1`) & merge it 🚀 

e.g. https://github.com/kibitan/masking/pull/93
   

## release(publish to RubyGems)
`bundle exec rake release` in the main branch

### (optional) GitHub package



```
gem push --key github --host https://rubygems.pkg.github.com/kibitan pkg/masking-(version).gem
```

if there is auth error, look the token `vim ~/.gem/credentials`
```
:github: Bearer (token) # https://github.com/settings/tokens/1169883765 it needs only `write:packages` permission
```

it appears here: https://github.com/kibitan?ecosystem=rubygems&tab=packages

### (optional) GitHub releases
https://github.com/kibitan/masking/releases
https://cli.github.com/manual/gh_release_create

### (optional) Dockerhub - docker container

```sh
docker login -u kibitan # use/create access token here: https://hub.docker.com/settings/security
docker build -t masking .

# check works properly
docker run masking -v
mysqldump --all-databases --complete-insert | docker run -i -v $(pwd)/acceptance/masking.yml:/app/masking.yml masking

# publish
docker tag masking masking:(version)
docker tag masking:(version) kibitan/masking
docker push kibitan/masking
```

it appears here: https://hub.docker.com/repository/docker/kibitan/masking/general

it can be used like this
```sh
docker run -v ./masking.yml:/app/masking.yml kibitan/masking
```


### (optional) GitHub package - docker container
https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
https://github.com/skills/publish-packages

```sh
docker login ghcr.io -u kibitan # https://github.com/settings/tokens/1169883765 it needs only `write:packages` permission
docker build -f Dockerfile.ghcr --build-arg MASKING_VERSION=(version) -t ghcr.io/kibitan/masking:(version) .

# check works properly
docker run ghcr.io/kibitan/masking:(version) -v
mysqldump --all-databases --complete-insert | docker run -i -v $(pwd)/acceptance/masking.yml:/app/masking.yml ghcr.io/kibitan/masking:(version)

# publish
docker push ghcr.io/kibitan/masking:(version)

# publish as latest
docker tag ghcr.io/kibitan/masking:(version) ghcr.io/kibitan/masking
docker push ghcr.io/kibitan/masking
```

TODO: apply image spec https://github.com/users/kibitan/packages/container/masking/settings

it can be used like this
```sh
docker run -v ./masking.yml:/app/masking.yml ghcr.io/kibitan/masking
```

it appears here: https://github.com/kibitan?ecosystem=container&tab=packages

## after release
 - make the branch of version name. e.g. `increment_version_112`
 - version increment(version.rb, Gemfile.lock) to alpha version
 - modify changelog
     - add [Unreleased] section

e.g. https://github.com/kibitan/masking/pull/94

 - make a PR (e.g. `Bump to pre release 1.1.2-alpha`) & merge it 🚀 
