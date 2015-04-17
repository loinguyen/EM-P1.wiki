Welcome to the EM-P1 wiki!

Structure of EM project:
This project contain 4 sub projects:

*EMCometServer:
    This is comet project. This application used to handle websocket and realtime update of EM.

*EventMapWepApp: 
    This contain WebUI of project. Will call to Service to handle business logic.

*EventMapAPI:
    This is application service of EM. Provide interface API to other Presentation Layer. Connect to Database and handle business logic.

*StormServer:
    Apache storm application. Use to real-time data processing. Provide analysist in real time manner for EM. Will call to database to update information.

