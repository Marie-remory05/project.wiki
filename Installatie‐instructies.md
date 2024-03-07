#  Installatie-instructies:
> ## Windows
1.  Make sure your Windows version is supported by Docker. Docker requires 64-bit Windows 10 Pro or Windows 11 Pro.
2.  Download the Docker Desktop installer from the official Docker website.
3.  Run the installer executable (e.g., Docker Desktop Installer.exe) as an administrator.
4.  During the installation process, you will be prompted to authorize the installer. Follow the instructions to proceed.
5.  Once the installation is complete, click "Close" to complete the installation process.
6.  If your admin account is different from your user account, add the user to the "docker-users" group by running the following command in a terminal:

`net localgroup docker-users <username> /add`

7.  Start Docker Desktop from the Start menu.
8.  Enable Hyper-V and Windows Subsystem for Linux (WSL) features in Windows.
9.  Integrate Docker Desktop with WSL 2 by enabling WSL 2 integration in the Docker Desktop settings and restarting Docker Desktop.
10. Test the Docker installation by running the following command in a WSL 2 terminal:µ

`docker pull ubuntu`

***

> ### Bronnen
*	Docker Desktop documentation: https://docs.docker.com/desktop/
* 	Docker for Windows installation guide: https://docs.docker.com/docker-for-windows/install/
*	Docker community forums: https://forums.docker.com/
*	Microsoft WSL 2 documentation: https://docs.microsoft.com/en-us/windows/wsl/

***


> ##  MacOS
1.  Download the Docker Desktop installer for Mac from the official Docker website.
2.  Open the downloaded package file (e.g., Docker.dmg) and drag the Docker application to the Applications folder.
3.  Open the Applications folder and double-click on the Docker application to launch it.
4.  Enter your Mac password when prompted to allow Docker to install the necessary components.
5.  Once the installation is complete, you can start using Docker on your Mac.
6.  To verify the installation, open a terminal and run the following command:

`docker --version`

7.  To verify the compose version of your installation, run the following command:

`docker-compose --version`

***
As for the docker-machine and docker-compose tools, they are not required for Docker installation on macOS, but they can be useful for managing containers and dependencies. You can install them using Homebrew with the following command:

` brew install docker-machine docker-compose`

You can use the following commands to manage your docker machine:

`docker-machine start default `
`docker-machine stop default `
`docker-machine restart default`

If you want to access your container using a web browser with a domain, you can use the following command to get the IP address of your docker machine:

`docker-machine ip default`

Then, you can add the IP address to your /etc/hosts file with the desired domain name.

***

### Bronnen
*   If you encounter any issues or have any questions, you can refer to the Docker documentation or the Docker community forums.
*   Docker for Mac installation guide: https://docs.docker.com/docker-for-mac/install/

***
##  Linux
1. Update the package manager:

`sudo apt-get update`

2. Install the required packages:

`sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-
properties-common`

3. Add the Docker repository to the system:

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o 
/usr/share/keyrings/docker-archive-keyring.gpg`

`echo \`

`"deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \`

`$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`

`sudo apt-get update`

4. Install Docker:

`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

5. Start the Docker service:

`sudo systemctl start docker`

6. Check that Docker has been installed correctly using the following command:

`sudo docker run hello-world`

7. To be able to carry out Docker commands without using sudo, add your user to the docker group:

`sudo usermod -aG docker $USER`

***

> ### Bronnen
If you encounter any issues or have any questions, you can refer to the Docker documentation or the Docker community forums.