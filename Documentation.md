“Classborn jQuery Cryptocurrency Dashboard” Documentation by Classborn - v1.0

“Classborn jQuery Cryptocurrency Dashboard”
Created: 2019-01-20
By:© Classborn
Email: mvinas90@hotmail.com 
Thank you for downloading our software. If you have any questions that are beyond the scope of this help file, please feel free to email via our email. Thanks so much!

Table of Contents

A).-Introduction.

B).-Requirements.

C).-Data Source (Vendor JSON api).

D).-Installing Classborn Cryptocurrency Dashboard.

Sources and Credits

A) Introduction.
This Cryptocurrency Dashboard was written with simplicity in mind, so before trying to install this sofware in your web server/web hosting make sure you read the entire documentation and familiarize with its use.

B) Requirements.
Web server with PHP 7 and libcurl package. 
jQuery (Included in this package). 
jQuery UI (Included in this package). 
jqPlot jQuery plugin (Included in this package, visit www.jqplot.com). 
Classborn VideoTile jQuery plugin (bundled in this package, demo www.classborntile.tk). 

A quick note on Classborn VideoTile jQuery plugin, it is a lightweight version of Classborn Treemap jQuery plugin and is bundled inside the folder bundle of this package. 

C) Data Source (Vendor JSON api).
The data source to feed on to the Dashboard must be in JSON format:
The Cryptocurrency Dashboard was built upon 3 vendor json api, Coincap, Blockchain Luxembourg and Chasing Coins:

CoinCap Ver (1.0) visit: github.com/CoinCapDev/CoinCap.io (API shutdown on March 1 2019) 
CoinCap Ver (2.0) visit: docs.coincap.io 
Blockchain Luxembourg visit: www.blockchain.com/api 
Chasing Coins visit: chasing-coins.com/api

In order to access the vendor api, you must copy the PHP files getraw.php and geturl.php in a folder called php of your web server.

![](http://classborn.byethost7.com/images/dsh_files.jpg)

getraw.php: Is used to validate the api call to the vendor.

your call should be http://localhost/php/getraw.php?urlpage=[vendor api url]

Example:

![](http://classborn.byethost7.com/images/dsh_inst.jpg)

geturl.php: Is used by the Cryptocurrency Dashboard as the datasource.

you can test it with http://localhost/php/geturl.php?urlpage=[vendor api url]

Example:

![](http://classborn.byethost7.com/images/dsh_inst2.jpg)

The result should be a blank page, you can see the data by right clicking the "View page source" option.

![](http://classborn.byethost7.com/images/dsh_inst3.jpg)

NOTE: The default data source connection for this software is Coincap Ver 2.0 and Blockchain Luxembourg.
If you intend to use the other vendors api read the section below, they are included for demonstration purposes only. 
To configure the data information for the Cryptocurrency Dashboard, below each dashboard section is explained.

Bitcoin Price:

![](http://classborn.byethost7.com/images/dsh_s8_1.jpg)

Files: s8_1.html, s8_1.css, jquery-3.1.1.min.js, tools.js, s8_1.js

Datasource: s8_1.js (Coincap Ver 2.0)

To change datasource, replace s8_1.js with s8_1_other.js inside the s8_1.html file

Market Cap:

![](http://classborn.byethost7.com/images/dsh_s8_2.jpg)

Files: s8_2.html, jquery.jqplot.min.css, s8_2.css, jquery-3.1.1.min.js, jquery.jqplot.min.js, jqplot.highlighter.js, jqplot.pieRenderer.js, jqplot.donutRenderer.js, tools.js, s8_2.js

Datasource: s8_2.js (Coincap Ver 2.0)

To change datasource, replace s8_2.js with s8_2_other.js inside the s8_2.html file

Top 100 coins:

![](http://classborn.byethost7.com/images/dsh_s8_3.jpg)

Files: s8_3.html, s8_3.css, jquery-3.1.1.min.js, tools.js, s8_3.js

Datasource: s8_3.js (Coincap Ver 2.0)

To change datasource, replace s8_3.js with s8_3_other.js inside the s8_3.html file

Bitcoin 60 day:

![](http://classborn.byethost7.com/images/dsh_s8_4.jpg)

Files: s8_4.html, jquery.jqplot.min.css, s8_4.css, jquery-3.1.1.min.js, jquery.jqplot.min.js, jqplot.highlighter.js, jqplot.canvasAxisTickRenderer.js, jqplot.canvasTextRenderer.js, jqplot.canvasAxisLabelRenderer.js, jqplot.dateAxisRenderer.js, s8_4.js

Datasource: s8_4.js (Blockchain Luxembourg)

This section was only created with Blockchain Luxembourg api

Market Cap Top 100:

![](http://classborn.byethost7.com/images/dsh_s8_5.jpg)

Files: s8_5.html, classborngradientcolors.css, s8_5.css, jquery-3.1.1.min.js, tools.js, videotile.js, s8_5.js
Datasource: s8_5.js (Coincap Ver 2.0)

To change datasource, replace s8_5.js with s8_5_other.js inside the s8_5.html file

Top 100 24hr Change:

![](http://classborn.byethost7.com/images/dsh_s8_6.jpg)

Files: s8_6.html, jquery.jqplot.min.css, s8_2.css, jquery-3.1.1.min.js, jquery.jqplot.min.js, jqplot.canvasAxisTickRenderer.js, jqplot.canvasTextRenderer.js, jqplot.canvasAxisLabelRenderer.js, jqplot.barRenderer.min.js, jqplot.categoryAxisRenderer.min.js, jqplot.pointLabels.min.js, tools.js, s8_6.js

Datasource: s8_6.js (Coincap Ver 2.0)

To change datasource, replace s8_6.js with s8_6_other.js inside the s8_6.html file

D) Installing Classborn Cryptocurrency Dashboard.
Copy/upload the files included in this package to your web server.

![](http://classborn.byethost7.com/images/dsh_pkgfiles.jpg)

Change the data source api call to your local implementation.

For example, in the file s8_1.js change 

var url = 'http://classborn.byethost7.com/php/geturl.php?urlpage=https://api.coincap.io/v2/assets/bitcoin'; 

with 

var url = 'http://localhost/php/geturl.php?urlpage=https://api.coincap.io/v2/assets/bitcoin'; 

or 

var url = 'http://[your server]/php/geturl.php?urlpage=https://api.coincap.io/v2/assets/bitcoin'; 

This applies to all s8_x.js files 

The service call from http://classborn.byethost7.com/php/geturl.php is only for our demo and we encourage not to use it, it is not guaranteed to work. 

E) Credits.

This software was made by Classborn user, for more information and support contact us at mvinas90@hotmail.com

Once again, thank you so much for downloading this software. 

I'd be glad to help you if you have any questions relating to this theme. No guarantees, but I'll do my best to assist.

Classborn


