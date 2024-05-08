Zentrox can be installed by running the file `install.sh` using `bash` in a Linux terminal.
The installer will download various dependencies using `pip3` and `npm`.
Pip has to install the packages globally. This requires elevated permissions.

The shell script will now run the file index.js (stored in `$HOME/zentrox`) which will server Zentrox on port 3000 on your localhost. When opening the page for the first time, your browser may warn you because of an insecure connection. This is due to Zentrox using self signed certificates to ensure TLS protection without having to get a trusted certificate. You can ignore this warning for now.

You can now start the installer which will guide you through the process of setting up an admin account.
After you finished the installation, please quit the program by pressing CTRL+C in your terminal. Now you can restart the process by using the command `node index.js` in the Zentrox folder.