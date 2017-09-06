1. What is Mflow?
Mflow is a graphical netflow visulization application based front end with the nfdump, nfsen tools.
Mflow support this:
* Display your netflow data: Flows, Packets and Bytes using NFsen.
* Easily navigate netflow data through the google maps.
* Process the netflow data within the specified time span.
* Update C&C IP through the OTX(alienvalut.inc, Opensource) and Display netflow with C&C.

2. Screenshots

3. Prerequisites:
* PHP and Perl:
NfSen is written in PHP and Perl and should run on any *NIX system.
At least Perl 5.6.0 and PHP > 7.0 is required including the Socket and Perl regex extension.

* Perl Modules:
Mflow requires the following Perl Modules:
php-curl, php-mbstring, php-sqlite3, php-xml, php7.0-cli >= 1:7.0.

* RRD tools
All netflow graphs in NfSen require RRD. At least the RRDs Perl Module is required. 
You will find all about RRD here.

* Nfdump tools
The nfdump tools are the backend tools for NfSen and will collect and process the netflow data.
Make sure, that you have version 1.5.8 installed. Don't try any version < 1.5.5, or the profiles will not work.
You can download nfdump from sourceforge nfdump.sourceforge.net.

4. Installing Mflow
* Install options
-h : help
-a : Install application only
-p : Install plugin only
-n : Install nfsen
-f : Install nfdump

* ex) Install all
./install.sh -apnf

* ex) Install application only 
./install.sh -a

5. Installation Layout

6. Working with Mflow
!https://github.com/suwonchon/Mflow/blob/master/application/mflow/img/small_cnc.png!