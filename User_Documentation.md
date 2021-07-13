# User Documentation

### Authentication
At first your user together with a password needs to be registered as follows: \
`curl -XPOST 'http://0.0.0.0:8000/signup' -d '{"email": "test@gmail.com", "password": "test", "confirm_password": "test"}'`
Then you can enter your credentials on the start page.

### Navigation
The navigation is done via left sidebar, featuring logout at the bottom.
The following sites are accessable:
* **main dashboard** aggregating the collected data by fancy means.
* **upload/analyze page** to start the analyzer
* **service dashboard** showing the current progress
* **report dashboard** listing detailed information about processed firmware for further use

### Main Dashboard
This includes:
* Common Vulnerabilities and Exposures - CVEs
* Binary Protections - CVEs
* Architecture and OS Distribution
* Top strcpy binaries
* Server Load Graph

### Uploading Dashboard
After navigating to the upload page, there is either the possibility to upload via drag and drop or via explicitly selecting the file from system. After uploading a firmware the user can either decide to upload more firmware files or just head over to analyse. For future work with the uploaded images, there is a database in place, from which the user can choose previous uploaded firmware images. There the User has to select his Firmware file to analyze and specify the flags. You may add expert flags after activating them by slider.

### Service Dashboard
The analyze step is completely independent from the User. Nevertheless can be observed in the service dashboard displaying the current progress, executing stage and currently processed module.

### Embark Report Dashboard
TODO

### Embark Individual Report
TODO

### Emba HTML Report
TODO