This will likely be updated as we have more experience getting new members onboarded. If you have any questions with any of the steps, feel free to reach out to the Project Lead Farhan or anyone on the team during this process.                                                                  

# Table of Contents            

Follow in any order as long as WSL is set up first.

1. Windows Subsystem for Linux (WSL)
2. Getting the Source Code
3. Frontend Setup
4. Database Setup
5. Backend Setup
6. Testing your Environment

## Windows Subsystem for Linux (WSL)

This step is not necessarily mandatory and you can do development on your local machine, however WSL is preferred as it keeps the OS the same between everyone and all the commands you need to run will be kept constant.

To download WSL, go to this link and follow the instructions on [this page](https://learn.microsoft.com/en-us/windows/wsl/setup/environment) up until the "Add additional distributions section."

Now that you have WSL set up, open WSL in Visual Studio Code. If you do not have VS Code already installed, you can do so [here](https://code.visualstudio.com/download).

Follow the instructions on [this link](https://code.visualstudio.com/docs/remote/wsl) in order to set up WSL for VS Code. When asked for the preferred Linux Distribution, select Ubuntu.

## Getting the Source Code

Once you have WSL open on VS Code, you need to get your project onto VS Code. First step is getting an ssh key and connecting it to your GitHub account.

Type the following command in your WSL terminal: `ssh-keygen`. This will create two ssh keys, you'll need the public one. To view the file names you can type `ls ~/.ssh`.

To view the actual ssh key, type the following command into your terminal: `cat ~/.ssh/id_ed25519.pub`.

Copy the contents then go into your GitHub account -> Settings -> SSH and GPG keys -> New SSH key and paste the ssh key here.

Now you can clone the repo into WSL by entering this into the terminal: `git clone https://github.com/bitsatvt/musiq.git`.

You will also have to be a collaborator on the GitHub repo, so please send your email associated with your GitHub account so I can add you as a collaborator.

## Frontend Setup

This is the easiest part of the setup. First you have to get node.js installed, follow these steps to getting it installed:

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash`

`source ~/.bashrc`

`nvm install --lts`

You can verify it installed correctly by running: `node -v` `npm -v`.

Once you have node.js installed, set up the frontend dependencies by changing directories into your frontend: `cd path/to/frontend`.
Then running: `npm install`. This command reads all the dependencies in the package.json file and installs them for you.

Now all you need to do to run the frontend is run: `npm run dev`.

## Database Setup

Although we are currently using MySQL for our database, we plan to migrate to PostgreSQL in the future. For the time being, here is how to set up our MySQL database schema.

First step is downloading MySQL. In your WSL terminal, run the following command: `sudo apt install mysql-server`.

Once MySQL is installed, you have to create your user and grant yourself permissions. Log into mysql as the root user by running `sudo mysql -u root`.

Then copy these commands and paste them into the MySQL terminal. Make sure to put your own username and password instead of new_user and new_password:
```
CREATE USER 'new_user'@'localhost' IDENTIFIED BY 'new_password';
GRANT ALL PRIVILEGES ON music_app_db.* TO 'new_user'@'localhost';
FLUSH PRIVILEGES;
```

Keep note of the username and password, as you will need to put this into your .env file for when setting up the backend.

Now that you have your permissions set up, you need to run the SQL file with all our table schemas so that when you run the backend, it has access to these tables to populate data. 

Log into MySQL and get our database schema by running the following command: `mysql -u new_user -p < ~/music-app/backend/schema.sql`.

Then enter the password you put in the previous steps to run the SQL file. To ensure it worked, log into mysql with your user: `mysql -u new_user -p`

Then run the following commands:
```
USE music_app_db;
SHOW TABLES;
DESCRIBE users;
```

You should now have your database setup! It should be empty as the database is just on your machine locally, it is not deployed anywhere yet.

## Backend Setup

First step to getting the backend to work is getting the python virtual environment created. We use virtual environments when working with python because there are so many different dependencies used with it, and downloading them all onto your machine is not wise, as it may not match the versions used on the project. Whenever working on any python environment you want to use a virtual environment to keep your projects and the python dependencies they use separate from others.

First, get python, pip and python3-venv installed by running the following commands:

```
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

You can verify by running the following: `python3 --version` `pip3 --version`

Now to get the virtual environment up, navigate into the project directory and run the command: `python3 -m venv .venv`.

This will now create a virtual environment named "venv" in your project. Activate it by running: `source .venv/bin/activate`.

You can verify this worked if your terminal prompt looks like this: `(.venv) user@machine:~/musiq$`.

Now that you have your virtual environment running, you are ready to download all the backend dependencies. Navigate to the backend directory by running: `cd backend` and then running `pip install -r requirements.txt`.

The requirements.txt is a file that contains all the python dependencies we use and the specific version if specified. We can use this and pip to install them all at the same time.

Once they are installed, there is one last step to getting everything working. In the base directory of the project, create a ".env" file. In this file will go all the secret keys and passwords necessary for running this application. If you want to learn more, we have a wiki page explaining it [here](https://github.com/bitsatvt/musiq/wiki/.env-Files).

Copy and paste this into the .env file, and remember to swap the database user and password with the ones you created when following the database setup instructions:
```
DB_USER=new_user
DB_PASSWORD=new_pass
DB_HOST=localhost
DB_DATABASE=music_app_db

JWT_SECRET_KEY=super-secret-key-for-musiq

PASSWORD_HASH_METHOD=pbkdf2:sha256
```

That's the last step! Now to run the Flask server, run the following command: `server app.py`.

## Testing your Environment

Now that you have your front and backend set up, you can test the whole app. In two terminals, have `npm run dev` and `server app.py` running in the frontend and backend directories respectfully, and then go to localhost:3000 and mess with the app! In it's current state, you should be able to log in and sign up, view your dashboard, add/remove friends, and play the Tone Recognition Quiz! Please contact the project lead Farhan or anyone else on the team if there is any issue with setting up any part of the project, or if it is not working as intended once you get to this step.