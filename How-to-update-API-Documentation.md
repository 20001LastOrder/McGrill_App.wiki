# How to update API Documentation

**_API Documentation is hosted on the backend-url (localhost:5000)/api-docs_**

## Prerequisites
1. Clone the repository!
2. Open the swagger.json file in ./backend folder
3. In your browser, go to http://editor.swagger.io/
4. Copy paste the entire swagger.json file into the editor on this page ^ 
5. The online editor will ask you if you want to convert the JSON file to YAML, click OK. 

## In the editor

The swagger.json file should look something like this: 

![](https://i.imgur.com/bzxldMU.png)

### Adding a new route
- Under the paths header, are all the API routes defined. 
- Each path has either "get", "post", "put", etc to define what type of HTTP request it is. 
- To create a new path, simply follow the configuration and enter the parameters the request takes with all other details. 
- Make sure to indent it the same way as the template already given. 

### Adding a new model
- Models are defined under "definitions"
- As shown in the image above, a "User" entity is already defined. 
- To append a new model, simply follow the template of the User entity and your changes will appear. 

## Saving and committing your changes

- Once you are satisfied with your changes in the Swagger Editor online, click File -> Convert and Save as JSON 
- This will produce a new swagger.json file
- Replace the old swagger.json file in the ./backend folder with this one and commit your changes
