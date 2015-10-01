Lesson learned - the code in the folder under server/apps has dependencies on the local instance of node.js. 

Following the steps in the "deployment" documentation here:
https://developers.arcgis.com/web-appbuilder/guide/xt-deploy-app.htm
turns the code into a standalone package that will run under any webserver.  We'll want to take this approach when integrating future releases. This may also apply to widgets we obtain from the developer community.