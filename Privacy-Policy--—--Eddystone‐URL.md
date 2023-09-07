Introduction
------------

The Android application [Eddystone-URL](https://play.google.com/store/apps/details?id=edu.umich.eecs.lab11.eddystone) is developed by [Lab11](https://lab11.eecs.berkeley.edu/), an academic research group at University of California, Berkeley in the EECS Department (formerly at University of Michigan CSE).


Data Handling
-------------

The app does not collect or store personal user data. 
As part of the functionality of the app, the user inputs a desired URL and protocol settings, which is cached locally on the user's phone.
This is deleted and overwritten by any future user input.
When handling large URLS (longer than 17 characters), the app utilizes a third-party URL-shortening REST API, [is.gd](https://is.gd/). 
Refer to the service's [privacy policy](https://is.gd/privacy.php) regarding its practices.


Contact
-------

For inquiries, submit an issue on the [Github project page](https://github.com/lab11/summon/issues) for Summon & Eddystone-URL.