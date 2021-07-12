# Technical Documentation

## Modules

### Django apps
There are two django apps in the current project.
#### uploader
This app is responsible for uploading firmwares, running emba commands and saving results and metadata into SQL database
##### models.py
`uploader` app has following models
- FirmwareFile: Stores path of firmware file on disk.
- Firmware: This is an instance of emba run command. It has a linked `FirmwareFile` and corresponding flags for that emba run command. The path of `emba_logs` of this run is also inferred from this model.
- Result: This models stores the results after emba.sh aggregates them into a CSV file.
##### views.py

###### CRUD
   - `save_file`: POST request to upload file.
      ```
      POST with file
      \home/upload/<int:refreshed>/save_file
       
      ```
   - `delete_file`: deletes already uploaded firmware files
      ```
      /home/delete/
      ```
###### Auth
   - `logout_view`: Logout the user
      ```
      ```

###### Rendering HTMLs for Frontend
   - `login`: Renders login page
      ```
      /
      ```
   - `home`: Renders home page
      ```
      home/
      ```
   - `service_dashboard`: Renders the service dashboard on click of service dashboard in Main Menu.
      ```
      /home/serviceDashboard/
      ```
   - `report_dashboard`: Renders the service dashboard on click of reports option in Main Menu.
      ```
      /home/reportDashboard/
      ```
   - `individual_report_dashboard`: Renders individual reports. Click on the `Details` button for any Firmware in `Reports` section
      ```
      /home/individualReportDashboard/<int:analyze_id>
      ```
   - `reports`: Renders 
      ```
      ```
   - `main_dashboard`: Renders the main dashboard when user logs in
      ```
      /home/mainDashboard/
      ```


###### Functional 
   - `download_zipped`: Downloads the logs in zipped firmware for given emba run of a Firmware. 
      ```
      ```
   - `start_analysis`: Starts analysis of a firmware. 
      ```
      ```
   - `get_load`: CPU and Memory Usage. 
      ```
      ```
   - `get_individual_report`: Instance of Result model as dict for given emba run. 
      ```
      ```
   - `get_accumulated_reports`: Report of all firwares analyzed till date.
      ```
      ```

##### boundedExecutor.py
###### BoundedExecutor
The `BoundedExecutor` class is basically an extended wrapper around pythons `ThreadPoolExecutor` to support a selectable finite upper bound for running processes.
####### Methods
Methods are documented properly in `embark/uploader/boundedExecutor.py`


##### archiver.py
###### Archiver
The `Archiver` class is basically an extended wrapper around shutils to support all common archive formats.\
It supports packing, unpacking and validating of different archive types.
####### Methods
Methods are documented properly in `embark/uploader/archiver.py`



###### Unit Tests
Unit tests labeled as `test_archiver`.



#### users
This app manages sign-in and sign-up functionalities.
##### models.py
`users` app has following models
- `User`: Model to store user data login data

##### views.py
###### Auth
   - `signup`: POST /signup
      ```
       {
          "email": "",
          "password": "",
          "confirm_password": ""
        }
      ```
   - `signin`: POST /signin
      ```
       {
          "email": "",
          "password": "",
          "confirm_password": ""
        }
      ```



### file uploading

### Archiver
The Archiver is basically an extended wrapper around shutils to support all common archive formats.\
It supports packing, unpacking and validating of different archive types.\
Unittest labeled as `test_archiver`.

### BoundedExecutor
The BoundedExecutor is basically an extended wrapper around pythons `ThreadPoolExecutor` to support a selectable finite upper bound for running processes.\
Internally it uses additional `BoundedSemaphore` to track the current load, on `submit()` the semaphore ius decremented on finished process incremented.\
On `submit_firmware`, the Archiver is utilized to unpack the selected firmware to an new directory and also starting the `emba.sh` process with the blocking `subprocess.call`.\
Unittest labeled as `test_boundedExecutor`.

## asgi

For live data exchange between server and client, the Django framework provides us with websocket communication via asgi, which is also called Django Channels. For server side handling the framework has the consumers.py class in place, whereas for client side handling you just have to open a websocket connection, opening the IP and Port specified in the backend. As a result, multiple clients can connect to the backend. The url routing is declared in the routing.py file, which is the equivalent to the urls.py file for HTTP communication.

### Frontend - embaServiceDashboard.js

This script running on client side, takes the messages sent via websocket, to show live information about running emba processes in the backend. Currently, it displays the percentage, the current module as well as the current phase, the emba process is currently in. In the future, it shows a container per process with the previous information extended by the firmware name and some other details about the backend procedures.

### Backend - consumers.py

Our current server implementation creates a temporary empty log file and then waits in a blocking loop for new file changes on the emba.log via the inotify wrap. Whenever the log file has changed, the difference between the emba.log file and the temporary log file is calculated via a python difflib script and passed to rxpy method for further processing. After extracting the relevant information a message dictionary is updated and sent to the client. Then the changes are written to the temporary log file so that future diff computations will be correct. 

### inotify_wrap.py
The inotify reader class uses a python wrapper for the linux system call inotify(7). In our implementation, it adds a watch on the emba.log and sends events whenever the file changed. In this way we can trigger the next steps for live reading the emba.log.

## Database

### authentication

### models
There are currently 2 different models:
* FirmwareFile:\
Used to track zipped firmwares. Featuring `FileField` as well as `DateTimeField`.
* Firmware:\
Used to track Analyzed firmwares. Custom fields provide additional attribute for defining expert field: `CharFieldExpertMode`, `BooleanFieldExpertMode`.\
 Fields include reference to FirmwareFile, basic fields (e.g. version, vendor, architecture) and expert fields (e.g. web-report, multi-threading, dependencies). \
For further information on available flags consult the script like this: `emba.sh -h`

### forms
The current forms are generated from above defined models. The forms additionally take care of html attributes like expert mode and class on instancing.\
See https://docs.djangoproject.com/en/3.2/topics/forms/modelforms/ for further information.

## Guidelines

### testing
The project uses the django testing environment.
To write your own unittest you need a python file labeled `test_`. Within there need to be class extending `TestCase`.
On test execution all methodes in test classes are invoked an run.\
For an example on unittests consult `test_archiver` and `test_boundedExecutor`.

There is Pipeline checking regression by running the django test environment: `python manage.py test`.\
You are encouraged to run the tests locally beforehand.

### logging
For logging use djangos logging environment.  
Configuration can be found in `embark/settings.py` as dict `LOGGING`.
Logs can be inspected at `embark/logs/*.log`

Usage (this will create the logfile 'web'):
```console
logger = logging.getLogger('web')

[...]

logger.info("my very own log message")
```

For further reading see [how to logging](https://docs.python.org/3/howto/logging.html).

### codestyle
Every contributor is obliged to the PEP8 coding style on python code.
To check your conformity with pep8 locally: `pycodestyle . `  
To get further information about the violation run: `pycodestyle --show-source . `  
For further setting see [pycodestyle documentation](https://pycodestyle.pycqa.org/en/latest/intro.html)


