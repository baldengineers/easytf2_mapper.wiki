Running the mapper on Linux is very simple, but requires a few extra steps past extracting the zip to a location of your choosing.

The first thing you need to do is install wine. You can do this by either typing 

    sudo apt-get install wine

in terminal, or by running the "wine_install_linux.sh" file. To run this, navigate to the folder where the mapper is located by typing

    cd /proper/directory/of/mapper

in the terminal. Then run the wine install file by typing

    sh wine_install_linux.sh

This will essentially do the same thing as installing wine through apt-get. To run the mapper is a bit more complicated. The first thing you need to do is navigate to the proper directory if you aren't there already. You then need to make the "linux_run.sh" file executable. This is easy, type:

    chmod +x linux_run.sh

This file is now an executable, and you can execute the file by just typing "linux_run.sh" (when in that directory) or by double-clicking the file in a graphical view of your files, which is much easier. Alternatively, you can just run "linux_run.sh" every time by typing 

    sh linux_run.sh

but you will not be able to double-click the file to run it.

----running a source map editor in linux coming soon----