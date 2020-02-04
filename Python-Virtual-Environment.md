# Installation & Usage
Run the following command
```sh
$ pip3 install virtualenv
```

The virtual environment is setup in the `dependencies\python-env`.

Run the following command 
```sh
$ virtualenv dependencies/python-env
```

This will set up the virtual environment.

Afterwards, you simply activate the environment using the following command

```sh
$ source dependencies/python-env/bin/activate
```
Now, running `python`, `python3` etc. will all be `python3.7.5`.

To exit the virtual environment, simply type `deactivate` in your terminal.
