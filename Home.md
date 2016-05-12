1. ** Clone repo
		
		cd /home/pi
		mkdir Dev
		cd Dev
		git clone 

1. **Install requirements**

		sudo pip install -r /home/pi/Dev/requirements.txt


2. **Create the bare remote repository:**
		
		cd /home/pi/Dev
		mkdir Uno.git
		cd Uno.git
		git init --bare


3. **From your machine, add the remote repository to our local git repository configuration**

		git remote add pi ssh://pi@raspberrypiDario.rd.cisco.com/home/pi/Dev/Uno.git


4. Add