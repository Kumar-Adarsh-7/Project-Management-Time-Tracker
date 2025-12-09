# Time Tracker - Quick Start Guide

## 🚀 Getting Started in 5 Minutes

### Prerequisites
- Java 23+
- Maven 3.6+
- MySQL 8.0+
- Tomcat 10+

### Step 1: Clone/Extract Project
```bash
cd D:\weDEV\demo1
```

### Step 2: Create Database
```bash
mysql -u root -p < src/main/resources/database_schema.sql
```

### Step 3: Update Database Configuration
Edit `src/main/java/org/timetracker/demo1/util/DBConnection.java`:
```java
private static final String DB_URL = "jdbc:mysql://localhost:3306/timetracker_db...";
private static final String DB_USER = "root";
private static final String DB_PASSWORD = "root";  // Change to your password
```

### Step 4: Insert Demo Data
```bash
mysql -u root -p timetracker_db < src/main/resources/demo_data.sql
```

### Step 5: Build Project
```bash
mvn clean package
```

### Step 6: Deploy to Tomcat
```bash
# Copy WAR to Tomcat
cp target/demo1-1.0-SNAPSHOT.war $CATALINA_HOME/webapps/

# Start Tomcat
$CATALINA_HOME/bin/catalina.sh start

# Or on Windows
%CATALINA_HOME%\bin\catalina.bat start
```

### Step 7: Access Application
Open browser and go to:
```
http://localhost:8080/demo1/
```

## 📝 Default Demo Credentials

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | admin123 |
| Project Manager | pm_user | pm123 |
| Team Member | team_user | team123 |

## 🎯 What You Can Do

### As Admin
1. Go to Users → Manage users, assign roles
2. Go to Projects → Create and manage projects
3. Go to Reports → View time allocation reports

### As Project Manager
1. Go to Tasks → Create and assign tasks to team members
2. Go to Log Time → Record time spent
3. Go to Reports → View project progress

### As Team Member
1. Go to Log Time → Record hours spent on assigned tasks
2. Go to My Logs → View your time log history
3. View dashboard → See assigned tasks

## 🔧 Troubleshooting

### Port 8080 Already in Use
```bash
# Change Tomcat port in conf/server.xml
# Or use different port
```

### Database Connection Failed
```bash
# Check MySQL is running
mysql -u root -p -e "SELECT 1;"

# Verify credentials in DBConnection.java
```

### Module not found errors
```bash
# Run Maven clean
mvn clean

# Rebuild
mvn package
```

### JSP pages not showing
```bash
# Clear Tomcat cache
rm -rf $CATALINA_HOME/work/*

# Restart Tomcat
```

## 📊 Project Structure Quick Reference

```
├── Models          → src/main/java/org/timetracker/demo1/models/
├── Database Layer  → src/main/java/org/timetracker/demo1/dao/
├── Controllers     → src/main/java/org/timetracker/demo1/servlets/
├── Views           → src/main/webapp/*.jsp
├── Database SQL    → src/main/resources/*.sql
└── Configuration   → pom.xml, web.xml
```

## 🔐 Security Notes

- Passwords are hashed using SHA-256 with salt
- Sessions are stored in HTTP sessions
- Protected endpoints use AuthFilter
- Input validation on all forms

## 📈 Next Steps

1. **Customize** - Add your company logo and colors
2. **Extend** - Add more features like email notifications
3. **Deploy** - Deploy to production server
4. **Monitor** - Check logs in `logs/timetracker.log`

## 📞 Common Issues

**Q: Login not working?**
A: Ensure demo data was inserted. Check database credentials.

**Q: Forms submitting but nothing happens?**
A: Check browser console for errors. Check server logs at `logs/timetracker.log`

**Q: Styling looks broken?**
A: Clear browser cache (Ctrl+Shift+Delete) and reload

## 🎓 Learning Resources

- [Servlet Documentation](https://jakarta.ee/specifications/servlet/)
- [JDBC Tutorial](https://docs.oracle.com/javase/tutorial/jdbc/)
- [JSP Guide](https://jakarta.ee/specifications/pages/)
- [Maven Getting Started](https://maven.apache.org/guides/getting-started/)

## 📞 Support

For issues, check:
1. Application logs: `logs/timetracker.log`
2. Tomcat logs: `$CATALINA_HOME/logs/`
3. Database logs: MySQL error log
4. Browser console: F12 → Console tab

---

**Happy Time Tracking! ⏱️**

