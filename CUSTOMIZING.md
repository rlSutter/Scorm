# SCORM Learning Support Services - Customization Guide

## Implementation Overview

This guide provides step-by-step instructions for implementing the SCORM Learning Support Services in your environment. The system is designed to be flexible and customizable to meet various organizational needs.

## Prerequisites

### System Requirements

- **Operating System**: Windows Server 2008 R2 or later
- **Web Server**: IIS 7.0 or later
- **Database**: SQL Server 2008 or later
- **Framework**: .NET Framework 4.0 or later
- **Memory**: Minimum 4GB RAM (8GB recommended)
- **Storage**: Minimum 50GB available space

### Software Dependencies

- Microsoft .NET Framework 4.0
- SQL Server Management Studio
- IIS with ASP.NET support
- log4net logging framework
- Visual Studio 2010 or later (for development)

## Installation Steps

### 1. Database Setup

#### Step 1.1: Create Databases
Execute the provided `SCORM_Services_DDL.sql` script to create all required databases and tables:

```sql
-- Run the DDL script as a SQL Server administrator
sqlcmd -S SERVER\INSTANCE -i SCORM_Services_DDL.sql
```

#### Step 1.2: Configure Database Permissions
Create a dedicated database user for the application:

```sql
-- Create application user
CREATE LOGIN [scorm_user] WITH PASSWORD = 'YourSecurePassword123!';
USE siebeldb;
CREATE USER [scorm_user] FOR LOGIN [scorm_user];
USE elearning;
CREATE USER [scorm_user] FOR LOGIN [scorm_user];
USE DMS;
CREATE USER [scorm_user] FOR LOGIN [scorm_user];
USE scormmedia;
CREATE USER [scorm_user] FOR LOGIN [scorm_user];
USE reports;
CREATE USER [scorm_user] FOR LOGIN [scorm_user];

-- Grant necessary permissions
GRANT SELECT, INSERT, UPDATE, DELETE ON SCHEMA::dbo TO [scorm_user];
GRANT EXECUTE ON SCHEMA::dbo TO [scorm_user];
```

#### Step 1.3: Initialize Sample Data
Insert initial configuration data:

```sql
-- Insert default domain configuration
USE siebeldb;
INSERT INTO CX_SUB_DOMAIN (ROW_ID, DOMAIN, HOME_URL, DEF_SUB_ID, UNSUB_URL, LOGOUT_URL, ETIPS_FLG, SRC_URL, CS_EMAIL)
VALUES ('1-1', 'DEFAULT', 'https://yourdomain.com', '1-1', 'https://yourdomain.com/unsubscribe', 'https://yourdomain.com/logout', 'Y', 'yourdomain.com', 'support@yourdomain.com');

INSERT INTO CX_SUBSCRIPTION (ROW_ID, DOMAIN, SVC_TYPE, SVC_TERM_DT)
VALUES ('1-1', 'DEFAULT', 'PUBLIC ACCESS', DATEADD(YEAR, 1, GETDATE()));
```

### 2. Web Server Configuration

#### Step 2.1: Install IIS Features
Enable required IIS features:

```powershell
# Run as Administrator
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerRole
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServer
Enable-WindowsOptionalFeature -Online -FeatureName IIS-CommonHttpFeatures
Enable-WindowsOptionalFeature -Online -FeatureName IIS-HttpErrors
Enable-WindowsOptionalFeature -Online -FeatureName IIS-HttpLogging
Enable-WindowsOptionalFeature -Online -FeatureName IIS-RequestFiltering
Enable-WindowsOptionalFeature -Online -FeatureName IIS-StaticContent
Enable-WindowsOptionalFeature -Online -FeatureName IIS-ASPNET45
```

#### Step 2.2: Create Application Pool
Create a dedicated application pool for the SCORM services:

1. Open IIS Manager
2. Right-click "Application Pools" → "Add Application Pool"
3. Name: "SCORMServices"
4. .NET Framework Version: v4.0
5. Managed Pipeline Mode: Integrated
6. Set Identity to a dedicated service account

#### Step 2.3: Deploy Application
1. Copy the application files to `C:\Inetpub\Scorm\`
2. Create a new website in IIS Manager
3. Set physical path to `C:\Inetpub\Scorm\`
4. Assign the SCORMServices application pool
5. Configure bindings for your domain

### 3. Configuration Customization

#### Step 3.1: Update web.config
Modify the web.config file with your environment settings:

```xml
<appSettings>
    <!-- Update these values for your environment -->
    <add key="basepath" value="C:\Inetpub\Scorm\"/>
    <add key="dbuser" value="scorm_user"/>
    <add key="dbpass" value="YourSecurePassword123!"/>
    <add key="cloudsvc_farm" value="192.168.1.100"/>
    <add key="attachments" value="\\yourfileserver\attachments\"/>
    <add key="AcceptRollup_Debug" value="N"/>
    <add key="GetRedirect_Debug" value="N"/>
    <add key="DeleteScormCARegistration_Debug" value=""/>
    <add key="StoreExamData_Debug" value="N"/>
</appSettings>

<connectionStrings>
    <!-- Update connection strings for your SQL Server -->
    <add name="siebeldb" connectionString="server=YOUR_SERVER\INSTANCE;uid=scorm_user;pwd=YourSecurePassword123!;database=siebeldb;Min Pool Size=3;Max Pool Size=5" providerName="System.Data.SqlClient"/>
    <add name="email" connectionString="server=YOUR_SERVER\INSTANCE;uid=scorm_user;pwd=YourSecurePassword123!;database=scanner;Min Pool Size=3;Max Pool Size=5" providerName="System.Data.SqlClient"/>
    <add name="hcidb" connectionString="server=YOUR_SERVER\INSTANCE;uid=scorm_user;pwd=YourSecurePassword123!;Min Pool Size=3;Max Pool Size=5;Connect Timeout=30;database=" providerName="System.Data.SqlClient"/>
</connectionStrings>
```

#### Step 3.2: Configure Logging
Set up log4net configuration for your environment:

```xml
<log4net>
    <appender name="RemoteSyslogAppender" type="log4net.Appender.RemoteSyslogAppender">
        <identity value="" />
        <layout type="log4net.Layout.PatternLayout" value="%message"/>
        <remoteAddress value="192.168.1.50" />
        <filter type="log4net.Filter.LevelRangeFilter">
            <levelMin value="DEBUG" />
        </filter>
    </appender>
    
    <appender name="LogFileAppender" type="log4net.Appender.RollingFileAppender">
        <file type="log4net.Util.PatternString" value="C:\Logs\SCORM\%property{LogFileName}"/>
        <lockingModel type="log4net.Appender.RollingFileAppender+MinimalLock" />
        <appendToFile value="true"/>
        <rollingStyle value="Size"/>
        <maxSizeRollBackups value="5"/>
        <maximumFileSize value="10000KB"/>
        <staticLogFileName value="true"/>
        <layout type="log4net.Layout.PatternLayout">
            <conversionPattern value="%message%newline"/>
        </layout>
    </appender>
    
    <logger name="EventLog">
        <level value="ALL"/>
        <appender-ref ref="RemoteSyslogAppender"/>
        <appender-ref ref="LogFileAppender"/>
    </logger>
</log4net>
```

### 4. Security Configuration

#### Step 4.1: SSL/TLS Setup
Configure SSL certificates for secure communication:

1. Obtain an SSL certificate for your domain
2. Install the certificate in IIS
3. Configure HTTPS bindings
4. Redirect HTTP traffic to HTTPS

#### Step 4.2: Firewall Configuration
Configure Windows Firewall to allow necessary traffic:

```powershell
# Allow HTTP traffic
New-NetFirewallRule -DisplayName "SCORM HTTP" -Direction Inbound -Protocol TCP -LocalPort 80 -Action Allow

# Allow HTTPS traffic
New-NetFirewallRule -DisplayName "SCORM HTTPS" -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow

# Allow SQL Server traffic (if on different server)
New-NetFirewallRule -DisplayName "SQL Server" -Direction Inbound -Protocol TCP -LocalPort 1433 -Action Allow
```

#### Step 4.3: Service Account Configuration
Create a dedicated service account:

1. Create a domain user account (e.g., `SCORM_SERVICE`)
2. Grant "Log on as a service" right
3. Grant read/write permissions to application directories
4. Grant database permissions as configured above

### 5. Content Management Setup

#### Step 5.1: File System Structure
Create the required directory structure:

```
C:\Inetpub\Scorm\
├── content\
│   ├── courses\
│   ├── assessments\
│   └── media\
├── logs\
├── temp\
└── uploads\
```

#### Step 5.2: Permissions Configuration
Set appropriate permissions for the service account:

```powershell
# Grant full control to application directories
icacls "C:\Inetpub\Scorm" /grant "SCORM_SERVICE:(OI)(CI)F" /T
icacls "C:\Logs" /grant "SCORM_SERVICE:(OI)(CI)F" /T
```

### 6. Integration Configuration

#### Step 6.1: SCORM Player Integration
Configure your SCORM player to communicate with the services:

```javascript
// Example SCORM player configuration
var scormConfig = {
    serviceUrl: 'https://yourdomain.com/Service.asmx',
    debugMode: false,
    timeout: 30000
};
```

#### Step 6.2: LMS Integration
Configure your Learning Management System:

1. Update LMS settings to point to the SCORM services
2. Configure authentication parameters
3. Set up course and user synchronization
4. Test SCORM package delivery

### 7. Testing and Validation

#### Step 7.1: Service Health Checks
Test all web services:

```bash
# Test GetCourseExam service
curl -X POST "https://yourdomain.com/Service.asmx/GetCourseExam" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "CourseId=TEST001&JurisId=&LangId=ENU&Debug=Y"

# Test GetRedirect service
curl -X POST "https://yourdomain.com/Service.asmx/GetRedirect" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "REG_ID=TEST_REG&CRSE_TYPE=C&Debug=Y"
```

#### Step 7.2: Database Connectivity Test
Verify database connections:

```sql
-- Test connection to each database
USE siebeldb;
SELECT COUNT(*) FROM S_CONTACT;

USE elearning;
SELECT COUNT(*) FROM Elearning_Player_Data;

USE DMS;
SELECT COUNT(*) FROM Documents;
```

#### Step 7.3: SCORM Package Testing
Test with sample SCORM packages:

1. Upload a test SCORM package
2. Create a test user and registration
3. Launch the course
4. Verify data tracking and completion

### 8. Performance Optimization

#### Step 8.1: Database Optimization
Optimize database performance:

```sql
-- Update statistics
EXEC sp_updatestats;

-- Rebuild indexes
ALTER INDEX ALL ON siebeldb.dbo.S_CONTACT REBUILD;
ALTER INDEX ALL ON elearning.dbo.Elearning_Player_Data REBUILD;
```

#### Step 8.2: IIS Optimization
Configure IIS for optimal performance:

1. Enable output caching
2. Configure compression
3. Set appropriate connection limits
4. Configure request filtering

#### Step 8.3: Application Pool Tuning
Optimize application pool settings:

- **Process Model**:
  - Idle Time-out: 20 minutes
  - Maximum Worker Processes: 1
  - Start Mode: AlwaysRunning

- **Recycling**:
  - Regular Time Interval: 1740 minutes
  - Memory-based recycling: 1GB

### 9. Monitoring and Maintenance

#### Step 9.1: Log Monitoring
Set up log monitoring:

```powershell
# Create log monitoring script
$logPath = "C:\Logs\SCORM"
$errorPattern = "ERROR|FATAL|Exception"

Get-ChildItem -Path $logPath -Filter "*.log" | 
ForEach-Object {
    Select-String -Path $_.FullName -Pattern $errorPattern | 
    Select-Object -Last 10
}
```

#### Step 9.2: Database Maintenance
Schedule regular maintenance tasks:

```sql
-- Create maintenance plan
USE [msdb]
GO
EXEC dbo.sp_add_maintenance_plan
    @plan_name = N'SCORM Maintenance Plan',
    @description = N'Maintenance plan for SCORM databases'
GO
```

#### Step 9.3: Backup Strategy
Implement backup procedures:

1. **Database Backups**: Daily full backups, hourly transaction log backups
2. **File Backups**: Daily backup of application files and content
3. **Configuration Backups**: Weekly backup of configuration files
4. **Test Restores**: Monthly test of backup restoration procedures

### 10. Troubleshooting Common Issues

#### Issue 1: Service Not Responding
**Symptoms**: Web services return timeouts or errors
**Solutions**:
- Check IIS application pool status
- Verify database connectivity
- Review application logs
- Check firewall settings

#### Issue 2: Database Connection Failures
**Symptoms**: "Login failed" or connection timeout errors
**Solutions**:
- Verify connection strings in web.config
- Check SQL Server service status
- Validate user permissions
- Test network connectivity

#### Issue 3: SCORM Data Not Tracking
**Symptoms**: Course progress not being saved
**Solutions**:
- Enable debug logging
- Check SCORM player configuration
- Verify service endpoints
- Review database table permissions

#### Issue 4: Performance Issues
**Symptoms**: Slow response times or timeouts
**Solutions**:
- Monitor database performance
- Check application pool settings
- Review query execution plans
- Consider scaling options

### 11. Customization Options

#### Custom Domain Configuration
Add support for multiple domains:

```sql
-- Add new domain
INSERT INTO CX_SUB_DOMAIN (ROW_ID, DOMAIN, HOME_URL, DEF_SUB_ID, UNSUB_URL, LOGOUT_URL, ETIPS_FLG, SRC_URL, CS_EMAIL)
VALUES ('2-1', 'CUSTOM_DOMAIN', 'https://custom.example.com', '2-1', 'https://custom.example.com/unsubscribe', 'https://custom.example.com/logout', 'Y', 'custom.example.com', 'support@custom.example.com');
```

#### Custom Assessment Types
Add support for new question types:

```sql
-- Add custom question type
INSERT INTO S_CRSE_TST_QUES (ROW_ID, CRSE_TST_ID, QUES_TYPE_CD, QUES_SEQ_NUM)
VALUES ('CUSTOM001', 'TEST001', 'Custom Type', 1);
```

#### Custom Logging Configuration
Implement custom logging destinations:

```xml
<appender name="CustomAppender" type="log4net.Appender.CustomAppender">
    <customProperty value="your-custom-configuration"/>
</appender>
```

## Support and Maintenance

### Regular Maintenance Tasks

1. **Weekly**:
   - Review error logs
   - Check disk space usage
   - Verify backup completion

2. **Monthly**:
   - Update statistics and rebuild indexes
   - Review performance metrics
   - Test disaster recovery procedures

3. **Quarterly**:
   - Security audit and updates
   - Performance optimization review
   - Capacity planning assessment

### Getting Help

For technical support and troubleshooting:

1. Check the application logs first
2. Review this customization guide
3. Consult the README.md for system overview
4. Contact your system administrator
5. Refer to Microsoft documentation for IIS and SQL Server issues

---

*This customization guide provides comprehensive instructions for implementing the SCORM Learning Support Services. Follow these steps carefully and adapt them to your specific environment requirements.*
