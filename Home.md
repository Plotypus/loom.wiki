# Welcome to the Loom wiki!

This wiki primarily serves as a reference for the Loom API for WebSockets. The LAW explains the various mechanisms for interacting with the backend of InkWeaver.

# Requirements

* [Python 3.6+](https://www.python.org/downloads/)
* [MongoDB 3.2+](https://www.mongodb.com/download-center?jmp=nav)
* Various Python libraries (see [`requirements.txt`](../blob/development/requirements.txt))

# Running the Server

* Clone the code
  * `git clone https://github.com/Plotypus/loom.git`
* Move into the new directory
  * `cd loom`
* (Optional) Change branch to the desired branch
* Pull recent changes
  * `git pull`
* Start the server
  * `./server.py` or `python3.6 server.py`

If you want to enable the demo endpoint, you'll need to specify a data file to use to populate the demo databases. We've included some sample projects for testing. So, for example:

`./server.py --demo-db-data=scripts/christmas_carol.json`

This will enable an endpoint at `/ws/demo` with the given information, and which bypasses authentication entirely.