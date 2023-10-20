This method using Docker image is for EZ installation of the SLA printer interface, which does not require the installation of Node-RED or any local configurations.

**A little intro of Docker**: Docker is a software-distribution platform using OS-level virtualization to create environments with necessary dependencies. In short, software on Docker is distributed in the form of a virtual environment (called “Images”). Users can create instances of an Image on their local environment (called “Containers”) for plug-and-play software executions, and the file systems created by Containers are fully independent of the user’s local file system. 

Prerequisite for Docker image
- PC/Mac that can install Docker
- Capability to set up a personal hotspot (with internal WiFi or USB WiFi dongle)
- 2GB free space

**First-time configuration**
1. Install Docker: https://www.docker.com/products/personal/
2. Run Docker Desktop
    ‼️ For Windows users: If meeting the error of “Docker Desktop requires a newer WSL kernel version”, type
    ```
    wsl –update
    ```
    in Windows PowerShell first to update the environment
3. Open Windows PowerShell (Windows) or Terminal (mac)
  Both shell environments are case sensitive for the inputs. Mind the case in the following prompts
4.	Create a Docker network to allow communications among multiple Containers by typing
docker network create iot
  This is necessary for the crosstalk between MQTT server and the interface
  If meeting “error during connect: This error may indicate that the docker daemon is not running, …”: You need to wait until the Docker Desktop fully opens and initializes
5.	Create a mosquito Container to support MQTT communications by typing
docker run -itd --network iot -p 1883:1883 --name mybroker eclipse-mosquitto mosquitto -c /mosquitto-no-auth.conf
6.	Check if mosquitto is successfully setup and running by typing
docker logs -f mybroker
If you see “mosquitto version x.x.xx running”, the MQTT channel is successfully set up
7.	Press “Ctrl/Control+C” to return the command line interface
8.	Copy the VIEWRUserData folder to the target data folder (you choose)
9.	cd into the new VIEWRUserData by typing 
cd [path-to-data-folder]/VIEWRUserData
  Make sure to use the correct “/” or “\” on different OS
•	Backslash on Windows: C:\Users\xxx\VIEWR\ 
•	Slash on Mac: /Users/xxx/VIEWR/
10.	Create Container of the VIEWR interface by typing
docker run -itd -p 1880:1880 --env-file env.list --network iot -v [path-to-data-folder]/VIEWRUserData:/UserData --name dockerviewr dujianyivapor/node-red-docker-viewr:latest
  Please make sure you are in the VIEWRUserData folder for the creation of Container, because the env.list file is necessary to set the environment for the interface
  Only absolute path is legal input when specifying the folder location to avoid ambiguity. If you don’t know the absolute path of the current folder, you can use pwd
  If the file path contains spaces, you should replace with “_” (Windows) or prefix with “\” (Mac) to legalize the input. For example (xxx\User Files)
Windows: xxx\User_Files
Mac: xxx/User\ Files
10.	At this moment the software should have been loaded. Check the status by 
docker logs -f dockerviewr
You should see “Connected to broker: mqtt://mybroker:1883”
11.	Open the VIEWR interface from any web browser (Safari/Chrome/Edge) at
localhost:1880/ui
You should see this interface as below
 

Reaccess after installation
1.	Once the Docker Image is set up, you can simply open the software again by clicking the “Run” button (see below), followed by Step 11 above
  You will need to run mybroker first and then dockerviewr
 

In case of software update
1.	Go to Docker Desktop
2.	Stop dockerviewr and delete it (it won’t affect your local files)
3.	Go to “Image” tab: Delete the “dujianyivapor/node-red-docker-viewr” image
4.	Repeat Step 9-11 in First-time configuration
