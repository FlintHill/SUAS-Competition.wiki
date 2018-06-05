[According to a blog article](https://vsupalov.com/flask-web-server-in-production/) and the [0.12.4 Flask Documentation, itself,](http://flask.pocoo.org/docs/0.12/deploying/)

> Flask’s built-in server is not suitable for production as it doesn’t scale well and by default serves only one request at a time. 

This has created the problem, where, despite the best logic of our code in `flask_gcs.py` and the capabilities of the local network that we create for the users of the GCS:WebUI, it does not work to the speed of efficiency that is desired.

Loading the GCS:WebUI is not a problem, as it is often only a one-time load of the HTML and the JavaScript dependencies. The problem stems from the fact that the Manual Target Submission system in GCS:WebUI relies on high-resolution images that are between 5 to 15 megabytes, each. This makes it slow for one person to load the images, let alone two.

## The Fix

The solution is fairly simple and rudimentary, and has been tested to work, successfully. While not scientifically tested, in heuristic observations, the images load much faster for several users.

What will be needed:

 - Some web server that is excellent at serving static files, such as Apache or NGINX. 
   - An application that includes Apache and other components in an easy-to-use interface (such as [MAMP](https://www.mamp.info/en/) for Mac or XAMPP for Windows) could also be used. It makes it simpler to start up.
 - Text editor, such as Atom or Sublime Text 3.

The steps:

 1. Download and install some web server. If using MAMP, simply [go to the downloads page](https://www.mamp.info/en/downloads/) and select `MAMP & MAMP PRO`. Launch the installer, and click through the prompts.

 2. Create a symbolic link between `/SUAS-Competition/scripts/gcs/static/imgs` and the root of the `htdocs` folder of the web server. For MAMP, `htdocs` is in `/Applications/MAMP/htdocs`. Creating a symbolic link on Mac involves the use of the command `ln -s [source_file] [destination_file]`, with the `source_file` being from the SUAS-Competition folder, and `destination_file` being inside `htdocs`. It's important to note that you should simply drag the `SUAS-Competition` folder into the terminal after typing `ln -s `, as you may have downloaded this repository to alternate location on your computer.

 3. Change `/SUAS-Competition/scripts/gcs/static/rsc/js/main.js` line 298 from `$("#image-previewer").attr("src", "get/imgs/" + imgs[index]);` to `$("#image-previewer").attr("src", "http://X_IP_ADDRESS_X:8888/imgs/" + imgs[index]);`, with `X_IP_ADDRESS_X` being the local IP address of your computer. Since this is a temporary fix, you will need to manually update this with the IP address of your computer at the moment. A more permanent fix should be implemented at sometime.

 4. Launch the required scripts (whatever need be, such as MAVProxy) and start `flask_gcs.py` and the web server. For starting MAMP, simply open the application, and click the "Start Servers" button.

 5. Open the webpage and start loading in and identifying images.

Hopefully, after this process, you should notice the images loading in much faster, resulting in less time required for the Manual Target Submission process. If not, then you may have done something wrong in step 3, such as forgetting to save.