# Password Hash Generator for Time Tracker Demo Data

## Instructions

To generate hashed passwords for the demo data, follow these steps:

### Option 1: Using Java PasswordUtil Class (Recommended)

1. Compile the PasswordUtil class:
```bash
javac -cp "src/main/java" src/main/java/org/timetracker/demo1/security/PasswordUtil.java
```

2. Create a simple Java test program (HashGenerator.java):
```java
import org.timetracker.demo1.security.PasswordUtil;

public class HashGenerator {
    public static void main(String[] args) {
        System.out.println("Demo Password Hashes for Time Tracker:");
        System.out.println("========================================");
        
        String[] usernames = {"admin", "pm_user", "team_user", "john_dev", "jane_dev"};
        String[] passwords = {"admin123", "pm123", "team123", "john123", "jane123"};
        
        for (int i = 0; i < usernames.length; i++) {
            String hash = PasswordUtil.hashPassword(passwords[i]);
            System.out.println("Username: " + usernames[i]);
            System.out.println("Password: " + passwords[i]);
            System.out.println("Hash: " + hash);
            System.out.println();
        }
    }
}
```

3. Compile and run:
```bash
javac -cp "target/classes:lib/*" HashGenerator.java
java -cp "target/classes:lib/*" HashGenerator
```

### Option 2: Update demo_data.sql Manually

After running the hash generator above, update demo_data.sql:

```sql
-- Replace these lines in demo_data.sql:
INSERT INTO users (username, email, password_hash, first_name, last_name, is_active) VALUES
('admin', 'admin@timetracker.com', '[PASTE_HASH_1_HERE]', 'Admin', 'User', TRUE),
('pm_user', 'pm@timetracker.com', '[PASTE_HASH_2_HERE]', 'Project', 'Manager', TRUE),
('team_user', 'team@timetracker.com', '[PASTE_HASH_3_HERE]', 'Team', 'Member', TRUE),
('john_dev', 'john@timetracker.com', '[PASTE_HASH_4_HERE]', 'John', 'Developer', TRUE),
('jane_dev', 'jane@timetracker.com', '[PASTE_HASH_5_HERE]', 'Jane', 'Developer', TRUE);
```

### Option 3: Quick Fix - Use UPDATE Statements

If the users table already has the placeholder hashes, you can update them:

1. Create a temporary users with valid passwords:
```bash
java -cp "target/classes:lib/*" HashGenerator > hashes.txt
```

2. Update the database:
```sql
UPDATE users SET password_hash='[HASH_1]' WHERE username='admin';
UPDATE users SET password_hash='[HASH_2]' WHERE username='pm_user';
UPDATE users SET password_hash='[HASH_3]' WHERE username='team_user';
UPDATE users SET password_hash='[HASH_4]' WHERE username='john_dev';
UPDATE users SET password_hash='[HASH_5]' WHERE username='jane_dev';
```

---

## Expected Output

When you run the hash generator, you should see output similar to:

```
Demo Password Hashes for Time Tracker:
========================================
Username: admin
Password: admin123
Hash: [Very long Base64 string]

Username: pm_user
Password: pm123
Hash: [Very long Base64 string]

... and so on
```

---

## Demo Credentials After Setup

Once you've updated the hashes, you can login with:

| Username | Password | Role |
|----------|----------|------|
| admin | admin123 | Admin |
| pm_user | pm123 | Project Manager |
| team_user | team123 | Team Member |
| john_dev | john123 | Team Member |
| jane_dev | jane123 | Team Member |

---

## Troubleshooting

**Issue:** "PasswordUtil not found" error
- Ensure you've built the project: `mvn clean package`
- Check the classpath includes all necessary JARs

**Issue:** "Cannot find class" error
- Make sure you're running from the project root directory
- Verify maven has downloaded all dependencies: `mvn install`

**Issue:** Getting null pointer exceptions
- Ensure the PasswordUtil class is properly compiled
- Check all imports are correct

---

**Note:** For production deployment, consider:
1. Using environment-specific configuration files
2. Storing passwords in a secrets management system
3. Never hardcoding credentials in source code
4. Using random initial passwords that users must change on first login

