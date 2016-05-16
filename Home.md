1. **Install git**

		sudo apt-get install git

1. **Clone repo**
		
		cd /home/pi
		mkdir Dev
		cd Dev
		git clone https://github.com/dariocazzani/Uno.git

1. **Install requirements**

		sudo pip install -r /home/pi/Dev/requirements.txt


2. **Create the bare remote repository:**
		
		cd /home/pi/Dev
		mkdir Uno.git
		cd Uno.git
		git init --bare


3. **From your machine, add the remote repository to our local git repository configuration**

		git remote add pi ssh://pi@raspberrypiDario.rd.cisco.com/home/pi/Dev/Uno.git


4. **Setup post-receive script**

		cd /home/pi/Dev/Uno.git/hooks
		nano post-receive


5. **Copy this inside the script:**

		#!/bin/sh
		unset GIT_DIR

		DEPLOYDIR=/home/pi/Dev/Uno
		REPODIR=/home/pi/Dev/Uno.git

		# move master branch files to app directory
		cd "$REPODIR"
		echo "Deploying..."
		git --work-tree="$DEPLOYDIR" --git-dir="$REPODIR" checkout -f

		# reboot
		sudo reboot


6. **make the post-receive script executable**
		
		sudo chmod +x post-receive


7. **Pipe stderr and stdout to logfile**

		sudo nano /etc/rc.local

    Add these lines before exit 0

		exec 2> /tmp/rc.local.log # send stderr from rc.local to a log file
		exec 1>&2 # send stdout to the same log file


8. **Create .profile_Uno script:**

		# Twitter envs
		export CONSUMER_KEY=
		export CONSUMER_SECRET=
		export ACCESS_TOKEN=
		export ACCESS_TOKEN_SECRET=
		# Reddit envs
		export USER_AGENT=
		# EMAIL envs
		export SMTP_SERVER=smtp.gmail.com
		export SMTP_PORT=587
		export LOGIN_USER=uno.is.odin.eidolon@gmail.com
		export LOGIN_PASSWORD=ZVgn9QPc
		export MY_EMAIL=dariocazzani?@gmail.com

9. **Make sure to run After every reboot:**

		cd .
		source .profile_Uno

