### Project name and purpose

**igs-lsgp** stands for _"Ignacio Gallego Sagastume's Latin Square Generation Package"_. It's an Eclipse Java project that contains algorithms to generate random Latin Squares that are approximately uniformly distributed, with applications in cryptography (the LSs can be used as keys for symmetric algorithms or as key generators) and statistics.

Some of these methods are well known (like the Jacobson & Matthews'), others were extracted from comments on mathematical forums (the restarting method and the graph method), and others were developed by me (the random-swapping method). All of these methods were developed in ``Java`` as part of my Master thesis work in 2015. However, I kept contributing to the GitHub project after I got the diploma.

### Free software licence

Remember that this software is free software protected under the terms of GNU General Public Licence (GPL v3) and it is distributed WITHOUT ANY WARRANTY.

### About OpenGL methods

This package contains implementations for generating random Latin Squares. Together with this implementation, different methods for drawing incidence cubes and LSs with OpenGL (JOGL2.1) are provided. JOGL jars for Windows 64-bit platforms are packed into the lib folder of the project; if you want to check out the project using a different platform, you should follow the instructions in the jogl web page:

https://jogamp.org/wiki/index.php/Setting_up_a_JogAmp_project_in_your_favorite_IDE#Eclipse_IDE_project

### Downloading the project

If you download the sources, please see the [API usage](10-API-usage) page for sample modes of usage of the package. Also, you can download the latest release, to use the generator.jar directly in Windows.

To learn more about the implementation, you can see [the jacomatt package](07-The-jacomatt-package) and the [basic sequential implementations](03-Sequential-generation).

### Contribute

Any feedback, help or comments are welcome. Feel free to report issues and contribute to the project.

Also, if you found the project interesting and liked to contribute donating a small amount of money, you can do it pressing the "Donate" button below. Thank you a lot!

<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=ignaciogallego%40gmail%2ecom&lc=AR&item_name=Blue%20Montag%20Software&item_number=github%2dbutton&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted">
<img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif" border="0" alt="PayPal - The safer, easier way to pay online!">
</a>

Best regards.

Ignacio Gallego Sagastume.
