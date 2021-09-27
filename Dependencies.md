MVP uses the following external libraries and services:
* [logging](https://docs.python.org/3/howto/logging.html): is used for logging
* [uuid](https://docs.python.org/3/library/uuid.html): is used for unique identification of items
* [invoke](http://www.pyinvoke.org/): is used as task runner
* [forex-python](https://pypi.org/project/forex-python/): a library to retrieve real-time and historical exchange rates for currencies and Bitcoin
* [pyinquirer](https://pypi.org/project/PyInquirer/): to build a minimal text-based user interface
* [tkinter](https://docs.python.org/3/library/tkinter.html): for minimal graphical UI file dialogs

Other dependencies under consideration:
* [etcd](https://etcd.io/) or [remoteconfig](https://pypi.org/project/remoteconfig/): for remote configuration
* [flask](https://flask.palletsprojects.com/en/2.0.x/): to prototype quickly a webapp. 
Includes basic SQL management and could replace uuid for unique identifiers. 

Automation:
* [selenium](https://selenium-python.readthedocs.io/): for automated web scrapping (e.g. to update real state price estimates)
* Banks APIs e.g. [this](https://developer.ing.com/openbanking/home) or [this](https://developer.revolut.com/): to sync user accounts and obtain balances automatically
* [yfinance](https://pypi.org/project/yfinance/): for real time and historical stock information

-----
 [Home](https://github.com/team-mhered/dummy-project/wiki)
