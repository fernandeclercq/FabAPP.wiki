# Compile this app on your own
I will show you how you can compile this desktop application for your own OS.

You will need the following python version to be installed on your machine:<br>
<a href="https://www.python.org/downloads/release/python-399/">Python 3.9.9 release</a>
<br>

1. Clone this repository:<br>
`git clone https://github.com/fernandeclercq/FabAPP.git`

2. Navigate to the root folder of this application:<br>
`cd some-path/FabApp`

3. Install "virtual environment" with pip:<br>
`pip3 install virtualenv`

4. Create a new virtual environment to install all required modules for compilation:<br>
`python3 -m venv ./venv`

5. Activate the newly created virtual environment:<br>
`source ./venv/Scrips/activate` for Windows<br>
`source ./venv/bin/activate` for Mac

6. Install all required modules with pip:<br>
`pip3 install -r requirements.txt`

7. Run the module "pyinstaller" to compile the executable:<br>
`pyintaller ./App/FabApp.py --name FabApp --onefile -w`

Pyinstaller will generate a executable file. You can find this file on the following folder:<br>
`./dist/`

You will need to copy the "img" and the "config" folder and its contents from "App/" to use the application:<br>
`cp -r ./App/img ./dist`<br>
`cp -r ./App/config ./dist`