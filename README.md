# reachy-mini-playground
Experiment how to use reachy-mini SDK

# Where to start (simulated environment usin MuJoCo)

## Run the main.py using uv to create the Python virtual env
uv run main.py

## In a shell, activate the environment and run the server
. .venv/bin/activate
mjpython -m reachy_mini.daemon.app.main --sim --scene=minimal

## In another shell, activate the environment and use the Python SDK
. .venv/bin/activate
