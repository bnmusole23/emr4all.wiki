Here's a rewritten version of the installation guide for OpenMRS on a Raspberry Pi tailored to the EMR4All project. This revision aims to improve clarity and readability:

---

**OpenMRS Installation Guide for Raspberry Pi (EMR4All Project)**

This guide provides step-by-step instructions for installing OpenMRS on a Raspberry Pi, intended for the EMR4All project. Ensure your Raspberry Pi is connected to the internet and consider using RealVNC for remote access. For assistance with RealVNC, visit their official website.

### Step 1: System Update and Preparation

1. **Update the system's package list:**
   ```
   sudo apt-get update
   ```

2. **Check the current system time settings:**
   ```
   timedatectl
   ```

3. **Modify the APT sources list:**
   ```
   sudo nano /etc/apt/sources.list
   ```
   Add these lines to the file:
   ```
   /bookworm-security main contrib non-free non-free-firmware
   /sid main
   ```
   Update the package list:
   ```
   sudo apt update
   ```

### Step 2: Install Java 8

OpenMRS requires Java 8. Install it using:
```
sudo apt-get install openjdk-8-jdk
```
Verify the installation:
```
java -version
```

### Step 3: Install Tomcat

1. **Set up a user and group for Tomcat:**
   ```
   sudo groupadd tomcat
   sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
   ```

2. **Download and install Tomcat:**
   ```
   wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.86/bin/apache-tomcat-9.0.86.tar.gz
   sudo mkdir /opt/tomcat
   sudo tar -xzf apache-tomcat-9.0.86.tar.gz -C /opt/tomcat --strip-components=1
   sudo chown -R tomcat:tomcat /opt/tomcat
   ```

3. **Configure Tomcat to start as a service:**
   Create a new service file:
   ```
   sudo nano /etc/systemd/system/tomcat.service
   ```
   Insert the following configuration:
   ```
   [Unit]
   Description=Apache Tomcat Web Application Container
   After=network.target

   [Service]
   Type=forking
   User=tomcat
   Group=tomcat
   UMask=0007
   Environment=JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64
   Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid
   Environment=CATALINA_HOME=/opt/tomcat
   Environment=CATALINA_BASE=/opt/tomcat
   Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'
   ExecStart=/opt/tomcat/bin/startup.sh
   ExecStop=/opt/tomcat/bin/shutdown.sh
   RestartSec=10
   Restart=always

   [Install]
   WantedBy=multi-user.target
   ```
   Reload the systemd daemon:
   ```
   sudo systemctl daemon-reload
   sudo systemctl start tomcat
   sudo systemctl enable tomcat.service
   ```

### Step 4: Configure Tomcat

1. **Set a root password:**
   ```
   sudo passwd root
   su root
   ```

2. **Configure Tomcat's user roles and access:**
   Edit the Tomcat users configuration:
   ```
   nano /opt/tomcat/conf/tomcat-users.xml
   ```
   Add these lines before the closing tag:
   ```
   <role rolename="tomcat"/>
   <role rolename="admin"/>
   <role rolename="manager"/>
   <role rolename="manager-gui"/>
   <user username="admin" password="admin" roles="tomcat,admin,manager,manager-gui"/>
   ```
   Update context settings for security:
   ```
   nano /opt/tomcat/webapps/docs/META-INF/context.xml
   ```
   Replace the content with:
   ```
   <Context antiResourceLocking="false" privileged="true">
   <!-- Custom security filters can be added here -->
   </Context>
   ```

### Step 5: Install MySQL

1. **Set up MySQL:**
   ```
   sudo groupadd mysql
   sudo useradd -g mysql mysql
   sudo apt install mysql-server
   sudo apt-get install libaio1 libncurses5 libnuma-dev
   ```

2. **Configure MySQL user and permissions:**
   ```
   sudo mysql
   ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root1234';
   exit;
   sudo mysql_secure_installation
   ```

### Step 6: Install and Configure OpenMRS

1. **Prepare the environment:**
   ```
   mkdir /var/lib/OpenMRS
   sudo chown -R tomcat:tomcat /var/lib/OpenMRS
   ```

2. **Download and deploy OpenMRS:**
   ```
   cd /home/ruralhospital/downloads
   sudo cp openmrs.war /opt/tomcat/webapps/
   ```

3. **Launch the setup wizard:**
   Open your web browser and go to:
   ```
   http://localhost:8080/openmrs
   ```
   Follow the on-screen instructions to complete the setup, using the provided MySQL credentials.

Congratulations! OpenMRS is now installed on your Raspberry Pi. For additional configurations and module installations, follow the on-screen prompts or refer to the OpenMRS user guide.