Welcome to the jinja2docker wiki!

# Features
- 1 inbuilt jinja2 render. Supported formats of the variables file are: json/yml (see examples in readme.md and in .travis.yml)  
- 2 jinja2-cli integration (see examples in readme.md and in .travis.yml)  
- 3 flask restful server integration  

## 3. Flask server backend definitions:
```
URI: /env  
HTTP: GET
Result: Relevant variable definitions plus the contents of the mounted template/variable folders
Result type: Json

URI: /rend/<template>/<variables>
HTTP: GET
Result: The rendered template with the variables glued inside
Result type: Template type format

URI: /rendwith/<template>/<variables>
HTTP: POST
BODY: Json containing needed env vars. E.g:
{
"DATABASE":"mysql56",
"IMAGE":"latest"
}
Result: The rendered template with the variables and env vars glued inside
Result type: Template type format
```


# Possible future features (with the help of the community)
- shrink image size by moving away the unit/integration tests outside docker. For example modules **requests,parameterized** can be removed. 
- complete swagger definitions in flask server
- create front end page for rendering (i prefer: angular/vue)
- giving multiple j2templates/ variable files through mapping file (yml/json)