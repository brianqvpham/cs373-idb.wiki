1. Run `make ssh` to SSH into the AWS instance
2. `cd` into the `cs373-idb` folder or whatever it's called
3. `git pull` to get the latest version
4. `ps aux | grep python` and find the process ID of the running python app. run `kill <id>` to kill it.
5. `pip3 install -r requirements.txt` to install any new requirements
6. `export IDB_DB_URI=<DBSTRING>`
7. `nohup python3 app/app.py &` to run the app again. CTRL+C to exit (app will keep running)
8. `ps aux | grep python` to confirm that the app is still running. If it's not, try running the app without `nohup`, there might be an error with the app.