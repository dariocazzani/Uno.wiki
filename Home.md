### Creating the bare remote repository:

    cd /home/pi/Dev
    mkdir Uno.git
    cd Uno.git
    git init --bare

### Adding the remote repository to our local git repository configuration

    git remote add pi ssh://pi@raspberrypiDario.rd.cisco.com/home/pi/Dev/Uno.git