Welcome to the jinja2docker wiki!

# Features
- inbuilt jinja2 render. Supported formats of the variables file are: json/yml. See examples in README.md and in .travis.yml.  
- jinja2-cli integration. See examples in README.md and in .travis.yml **as default render**.  
- flask restful server integration  

## Flask server backend definitions:
Described in swagger definitions: **main_flask.py**  
Access the swagger by url: http://localhost:8080/api/docs  

## Check the versions
```
> docker run --rm dinutac/jinja2docker:2.1.5 --version
jinja2-cli v0.7.0.dev0
 - Jinja2 v2.11.2
```
