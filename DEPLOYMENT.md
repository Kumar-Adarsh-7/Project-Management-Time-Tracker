# Deployment Guide

## Production Deployment

### System Requirements
- **OS**: Linux, Windows, or macOS
- **Java**: OpenJDK 23 or Oracle JDK 23+
- **Servlet Container**: Apache Tomcat 10+
- **Database**: MySQL 8.0+ or MariaDB 10.5+
- **Memory**: Minimum 512MB, Recommended 2GB+
- **Disk Space**: Minimum 2GB

### Step 1: Prepare Database

#### Option A: MySQL on Same Server
```bash
# Install MySQL
apt-get install mysql-server  # Ubuntu/Debian
brew install mysql           # macOS
# Or download from mysql.com

# Start MySQL Service
sudo service mysql start

# Create Database and Load Schema
mysql -u root -p < database_schema.sql

# Insert Production Data (optional)
mysql -u root -p timetracker_db < demo_data.sql
```

#### Option B: Remote Database
1. Ensure MySQL is accessible from application server
2. Update connection strings in `DBConnection.java`
3. Test connectivity: `mysql -h [host] -u [user] -p`

### Step 2: Configure Application

#### Update Database Credentials
Edit `DBConnection.java`:
```java
private static final String DB_URL = "jdbc:mysql://localhost:3306/timetracker_db...";
private static final String DB_USER = "production_user";
private static final String DB_PASSWORD = "strong_password_here";
```

#### Create Database User with Limited Privileges
```sql
CREATE USER 'timetracker_app'@'localhost' IDENTIFIED BY 'strong_password';
GRANT ALL PRIVILEGES ON timetracker_db.* TO 'timetracker_app'@'localhost';
FLUSH PRIVILEGES;
```

### Step 3: Build Application

```bash
# Clean build
mvn clean package

# Build output
# target/demo1-1.0-SNAPSHOT.war
```

### Step 4: Install Tomcat

#### Linux/macOS
```bash
# Download Tomcat 10
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.x/bin/apache-tomcat-10.1.x.tar.gz

# Extract
tar -xzf apache-tomcat-10.1.x.tar.gz
sudo mv apache-tomcat-10.1.x /opt/tomcat

# Create Tomcat user
sudo useradd -r tomcat
sudo chown -R tomcat:tomcat /opt/tomcat

# Set permissions
sudo chmod -R 755 /opt/tomcat/bin
```

#### Windows
```bash
# Download installer from apache.org
# Run installer and follow wizard
# Default installation: C:\Apache\Tomcat
```

### Step 5: Configure Tomcat

#### Environment Variables
```bash
export CATALINA_HOME=/opt/tomcat
export JAVA_HOME=/usr/lib/jvm/java-23-openjdk
export JAVA_OPTS="-Xms512m -Xmx2048m"
```

#### Tomcat server.xml Configuration
Edit `$CATALINA_HOME/conf/server.xml`:

```xml
<!-- Database Connection Pool for Application -->
<Resource 
    name="jdbc/timetracker" 
    auth="Container"
    type="javax.sql.DataSource"
    username="timetracker_app"
    password="strong_password"
    driverClassName="com.mysql.cj.jdbc.Driver"
    url="jdbc:mysql://localhost:3306/timetracker_db"
    maxActive="100"
    maxIdle="30"
    maxWait="10000"
/>

<!-- HTTP Connector (Change port if needed) -->
<Connector 
    port="8080" 
    protocol="HTTP/1.1"
    connectionTimeout="20000"
    redirectPort="8443"
/>

<!-- HTTPS Connector (for production) -->
<Connector
    port="8443"
    protocol="org.apache.coyote.http11.Http11NioProtocol"
    maxThreads="150"
    SSLEnabled="true"
    scheme="https"
    secure="true"
    clientAuth="false"
    sslProtocol="TLSv1.2,TLSv1.3"
    keystoreFile="/path/to/keystore.jks"
    keystorePass="keystore_password"
/>
```

### Step 6: Deploy Application

```bash
# Copy WAR file
cp target/demo1-1.0-SNAPSHOT.war $CATALINA_HOME/webapps/

# Or rename for custom context path
cp target/demo1-1.0-SNAPSHOT.war $CATALINA_HOME/webapps/timetracker.war

# Start Tomcat
$CATALINA_HOME/bin/startup.sh  # Linux/macOS
%CATALINA_HOME%\bin\startup.bat # Windows

# Check logs
tail -f $CATALINA_HOME/logs/catalina.out
```

### Step 7: Enable Systemd Service (Linux)

Create `/etc/systemd/system/tomcat.service`:
```ini
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat
Environment="JAVA_HOME=/usr/lib/jvm/java-23-openjdk"
Environment="CATALINA_HOME=/opt/tomcat"
ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl enable tomcat
sudo systemctl start tomcat
sudo systemctl status tomcat
```

### Step 8: SSL/HTTPS Configuration

#### Generate Self-Signed Certificate
```bash
keytool -genkey -alias timetracker -keyalg RSA -keystore keystore.jks -validity 365
```

#### Or Use Let's Encrypt
```bash
sudo certbot certonly --standalone -d yourdomain.com
# Update server.xml with certificate paths
```

### Step 9: Reverse Proxy Setup (Nginx)

Create `/etc/nginx/sites-available/timetracker`:
```nginx
upstream tomcat_app {
    server localhost:8080;
}

server {
    listen 80;
    server_name yourdomain.com;
    
    # Redirect to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    
    location / {
        proxy_pass http://tomcat_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable and restart:
```bash
sudo ln -s /etc/nginx/sites-available/timetracker /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### Step 10: Monitoring and Maintenance

#### Health Check Endpoint
```bash
# Test application
curl http://localhost:8080/demo1/
```

#### Database Backup
```bash
# Daily backup script
mysqldump -u root -p timetracker_db > backup_$(date +%Y%m%d).sql

# Restore if needed
mysql -u root -p timetracker_db < backup_20240101.sql
```

#### Log Rotation
Create `/etc/logrotate.d/tomcat`:
```
/opt/tomcat/logs/*.log {
    daily
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 tomcat tomcat
    sharedscripts
    postrotate
        /opt/tomcat/bin/shutdown.sh
        /opt/tomcat/bin/startup.sh
    endscript
}
```

### Step 11: Performance Tuning

#### JVM Tuning (JAVA_OPTS)
```bash
-Xms1024m          # Initial heap
-Xmx2048m          # Maximum heap
-XX:+UseG1GC       # G1 garbage collector
-XX:MaxGCPauseMillis=200
-XX:+ParallelRefProcEnabled
```

#### Database Connection Pool
Adjust in `DBConnection.java`:
```java
config.setMaximumPoolSize(50);  // Increase for more concurrent users
config.setMinimumIdle(10);
config.setMaxLifetime(1800000); // 30 minutes
```

#### Tomcat Thread Pool
In `server.xml`:
```xml
<Executor 
    name="tomcatThreadPool" 
    namePrefix="catalina-exec-"
    maxThreads="200"
    minSpareThreads="10"
/>
```

### Troubleshooting Deployment

#### Application not starting
```bash
# Check logs
tail -100f $CATALINA_HOME/logs/catalina.out

# Check database connection
mysql -u timetracker_app -p -h localhost timetracker_db -e "SELECT 1;"
```

#### Slow performance
```bash
# Monitor Java processes
jps -l
jstat -gc -h10 [PID] 1000

# Check database
SHOW PROCESSLIST;
```

#### Out of memory errors
```bash
# Increase heap size
export JAVA_OPTS="-Xms2048m -Xmx4096m"

# Restart Tomcat
```

## Security Checklist

- [ ] Database user has limited privileges
- [ ] SSL/HTTPS is enabled
- [ ] Firewall is configured
- [ ] Regular backups are scheduled
- [ ] Logs are monitored
- [ ] Admin passwords are changed from defaults
- [ ] Keep Java and Tomcat updated
- [ ] Restrict SSH access
- [ ] Enable audit logging

## Production URLs

- Application: `https://yourdomain.com/`
- Admin Dashboard: `https://yourdomain.com/admin/dashboard.jsp`
- Manager: `https://yourdomain.com:8080/manager/` (Disable in production)

---

For questions, refer to:
- [Tomcat Documentation](https://tomcat.apache.org/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Nginx Documentation](https://nginx.org/en/docs/)

