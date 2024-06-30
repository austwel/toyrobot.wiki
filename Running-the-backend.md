# Running the backend

## Install python

Download and install python from https://www.python.org/

## Install required packages

```bash
# Update package manager
py -m pip install --upgrade pip

# Install required packages
py -m pip install -r requirements.txt
```

### Running the command-line interface
```bash
# Run the cli app
py interface.py
```

Inside the interface, type 'help' for a list of valid commands. Type 'quit' to exit the demonstration.

### Running the flask server
You can also run the flask server in a local development environment for external apps to interact with the toy robot core.
```bash
# Run the flask app server
py -m flask run
```