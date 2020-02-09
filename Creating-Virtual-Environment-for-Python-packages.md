# Using venv for Python

When starting out on this project, I noticed I faced several problems with the the python version I was using. First, the python-telegram-bot package I was using was tied to a different python than I was using. This caused me to have an outdated version of python and have several missing functions.  

In order to solve this, I looked into using **venv**. This is a function that provide a virtual environment to install packages outside of the main system, specific for this project itself.  

Instructions were taken from this [video](https://www.youtube.com/watch?v=Kg1Yvry_Ydk).

```
python3 -m venv tele_env
source tele_env/bin/activate
pip list
pip install python-telegram-bot
deactivate
```

There will now also be a file called ```tele_env``` inside the folder. These installed packages can also be stored in a ```requirements.txt``` file using ```pip freeze > requirements.txt```. 
