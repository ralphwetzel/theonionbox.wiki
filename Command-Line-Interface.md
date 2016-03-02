The Box supports some commandline parameters. The full range of supported arguments can always be checked via

    python theonionbox.py --help

With Version 2 of The Box you will get the following result:

    The Onion Box v2.0: WebInterface for Tor Relays

    Command line parameters:
     -c <path> | --config=<path>: Provide path & name of configuration file.
                                  Note: This is only necessary when NOT using './theonionbox.cfg'
                                        or './config/theonionbox.cfg'.
     -d | --debug: Switch on 'Debug Mode'. This parameter overrules the setting in the config file.
     -h | --help: Prints this information.

This page is dedicated to the explanation of those command line parameters:

    -c <path> | --config=<path>

By default The Box is searching for a configuration file using the following logic:

The search starts in the root path (where theonionbox.py is located), looking for a file named 'theonionbox.cfg' (./theonionbox.cfg). If the config file is not found there, it will be searched in a directory named 'config' within the root path, filename 'theonionbox.cfg' (./config/theonionbox.cfg)

If both locations are not appropriate for you to store your configuration file, you may use the commandline argument `-c <path>| --config=<path>` to specify the path to the config file either as absolute or relative path including an customized filename.

The filename provided via the command line has the precedence. The algorith explained above yet kicks in again in case The Box is unable to detect a file at the given path.

    -d | --debug

Use the `-d | --debug` command line switch to enable The Box' Debug Mode. When enabled, The Box will output additional information in the console. Additionally it provides the option to transfer this information to the web interface. Clients may display these messages in the 'Message' section of the web interface.

    -h | --help

This command explaines the propper use of the commandline parameters by printing the information shown in the first section of this article.
