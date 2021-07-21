Adding support for new devices can be cumbersome and tidious, depending on the device if done remotely by a developer. Also, adding new features or resolution of certain rare bugs should ideally be tested upfront before finding its way into the mater branch and becomming available for all. In such cases, a developer might ask to compile a specific version of the REST plugin containing only the changes relevant for the given purpose. The following should give guidance on how to compile and test an amended REST plugin. Prerequisite (as of writing this) is availability of a bare Linux OS (e.g. RasbianOS or Ubuntu) and a Conbee 1/2. Additionally, the developer shall provide the URL to his repository and the corresponding branch to use.



1. Switch to deCONZ beta APT-Repository (see also https://phoscon.de/de/conbee2/install#raspbian)<br>
`sudo sh -c "echo 'deb http://phoscon.de/apt/deconz $(lsb_release -cs)-beta main' > /etc/apt/sources.list.d/deconz.list"`

2. Update APT sources<br>
`sudo apt-get update`

3. Install deCONZ latest beta and dev package<br>
`sudo apt-get install deconz deconz-dev`

4. Make a backup of the untouched plugin in its corresponding folder<br>
`sudo cp /usr/share/deCONZ/plugins/libde_rest_plugin.so /usr/share/deCONZ/plugins/bak_libde_rest_plugin.so`

5. Clone the code from the developer's repository with the given branch. The basic command for this purpose is:<br>
`git clone --branch=<BRANCHNAME> <REPOSITORY_URL> <FOLDER_NAME>`<br>
For simplicity, we always use the name of the branch as folder name. Assuming branch `test` and repository URL `https://github.com/swoopx/deconz-rest-plugin.git` are provided, use the following command:<br>
`git clone --branch=test https://github.com/swoopx/deconz-rest-plugin.git test`

6. Change to the newly created folder and compile, you can remove the -j2 flag on weak machine (can freeze Pi3 for exemple)<br>
`cd ./test`<br>
`qmake && make -j2`

7. Recall how deCONZ is running (with or without GUI) and use the corresponding command to stop deCONZ service (in doubt, execute both commands)<br>
GUI mode: `sudo systemctl stop deconz-gui`<br>
Headless mode: `sudo systemctl stop deconz`<br>

8. Copy the compiled plugin to the required folder<br>
`sudo cp ../libde_rest_plugin.so /usr/share/deCONZ/plugins/`

9. Restart deCONZ according to your preferred running mode<br>
GUI mode: `sudo systemctl start deconz-gui`<br>
Headless mode: `sudo systemctl start deconz`<br>
_In case the developer has asked for some debug output, the following is recommended_<br>
GUI mode: `/usr/bin/deCONZ --dbg-info=2 --dbg-error=2 > test_debug`<br>
Headless mode: `/usr/bin/deCONZ --platform minimal --dbg-info=2 --dbg-error=2 > test_debug`<br>
Please note this creates a file named `test_debug` in the folder where you executed the above command. It should be shared with the developer to progress further.

10. (Optional) Once done with testing and you prefer to not use the test plugin any longer or in case any error occur, restore the plugin backup<br>
Kill the running process with `CTRL+C` if taking debug logs or stop the service as described in step 7 and restore the plugin.<br>
`sudo cp /usr/share/deCONZ/plugins/bak_libde_rest_plugin.so /usr/share/deCONZ/plugins/libde_rest_plugin.so`

**Note**   
If you are using docker, you can take a look here https://github.com/franciscogouveia/docker-deconz-rest-plugin-test   
For exemple   

`git clone https://github.com/franciscogouveia/docker-deconz-rest-plugin-test.git`   
`cd docker-deconz-rest-plugin-test`   
`docker pull marthoc/deconz`   
`docker build -t my-deconz-image --build-arg PLUGIN_REPOSITORY=https://github.com/XXXX/deconz-rest-plugin.git --build-arg    PLUGIN_GIT_COMMIT=special_branch`   