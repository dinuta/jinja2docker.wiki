Welcome to the jinja2docker wiki!

# Features
- 1 inbuilt jinja2 render. Supported formats of the variables file are: json/yml (see examples in readme.md and in .travis.yml)  
- 2 jinja2-cli integration (see examples in readme.md and in .travis.yml)  
- 3 flask restful server integration  

## 3. Flask server backend definitions:
Described in swagger definitions (rest/static/swagger.yml)  
Access the swagger by url: http://localhost:5000/api/docs  


# Possible future features (with the help of the community)
- shrink image size by moving away the unit/integration tests outside docker. For example modules **requests,parameterized** can be removed.  **DONE**
- complete swagger definitions in flask server **DONE**
- create front end page for rendering (i prefer: angular/vue)
- giving multiple j2templates/ variable files through mapping file (yml/json)