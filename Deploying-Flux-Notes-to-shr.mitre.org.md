This page describes how to deploy the Flux Notes Prototype to shr.mitre.org. 

1. First, get an account on shr-dev.mitre.org. To do this, contact Denis Labore at dlabore@mitre.org
2. Make sure the code is in a good, stable state and has been code reviewed
3. Open a terminal and navigate to the root directory of the project (/flux)
4. Type the following command to build the project for production: `npm run build`. This will create a build folder in the project (/flux/build)
5. Copy the contents of the /flux/build on your local machine to your root on sshr-dev.mitre.org. Navigate to one level above the build folder (/flux/) and enter the following command:`scp -r build/ <your_username>@shr-dev:`
6. In a terminal, ssh into shr-dev.mitre.org: `ssh <your_usrname>@shr-dev.mitre.org`
7. Enter your password
8. Once logged in, navigate to /var/www/shr.mitre.org/public_html
9. Back up the files in here in another folder and delete the contents of /public_html. These files will be replaced
10. Navigate back to the root: `cd ~`
11. Copy the contents of /build to /public_html by entering the following command: `sudo cp -r build/* /var/wwww/shr.mitre.org/public_html`
12. View the app by opening a browser and navigating to shr-dev.mitre.org



