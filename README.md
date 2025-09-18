# SCORM Learning Support Services

## Overview

The SCORM Learning Support Services is a comprehensive web service platform built on ASP.NET and SQL Server that provides essential backend infrastructure for SCORM-compliant Learning Management Systems (LMS). This enterprise-grade solution offers 12 core web services including course management, assessment processing, user authentication, progress tracking, and content delivery, supporting both traditional SCORM 1.2 and 2004 standards as well as modern HTML5 course players. The system features a multi-database architecture with dedicated databases for user management (siebeldb), e-learning data (elearning), document management (DMS), media assets (scormmedia), and reporting (reports), ensuring scalable and organized data storage. Key capabilities include Knowledge-Based Assessment (KBA) support with multiple question types, jurisdiction-based access control for multi-tenant environments, comprehensive logging and monitoring using log4net, secure content delivery with authentication controls, and seamless integration with external cloud processing services for assessment scoring. The platform is designed for high availability and performance with connection pooling, caching strategies, and optimized database queries, making it suitable for educational institutions, corporate training departments, and certification organizations that require robust SCORM compliance and detailed learning analytics.

## Architecture

### System Components

The platform consists of several interconnected components:

1. **Web Service Layer** - ASP.NET Web Services providing RESTful APIs
2. **Database Layer** - SQL Server databases for data persistence
3. **Content Management** - Document and media asset management
4. **Authentication & Authorization** - User session and access control
5. **Logging & Monitoring** - Comprehensive logging using log4net

### Database Architecture

The system uses multiple SQL Server databases:

- **siebeldb** - Main application database for user management, courses, and registrations
- **elearning** - E-learning specific data including SCORM player data and assessments
- **DMS** - Document Management System for course materials and resources
- **scormmedia** - Media assets and content delivery
- **reports** - Logging and reporting data

## Web Services API

### Core Services

#### 1. GetCourseExam
**Purpose**: Retrieves certification exam information for a specified course, jurisdiction, and language.

**Parameters**:
- `CourseId` (String) - The course identifier (S_CRSE.ROW_ID)
- `JurisId` (String) - Jurisdiction identifier (optional)
- `LangId` (String) - Language code (optional, defaults to 'ENU')
- `Debug` (String) - Debug mode flag ('Y', 'N', or 'T')

**Returns**: Exam identifier (S_CRSE_TST.ROW_ID)

#### 2. GetCourseName
**Purpose**: Retrieves the name of a course by its identifier.

**Parameters**:
- `CourseId` (String) - The course identifier
- `Debug` (String) - Debug mode flag

**Returns**: Course name

#### 3. CreateCourseId
**Purpose**: Creates a new course identifier in the system.

**Parameters**:
- `CourseName` (String) - Name of the course to create
- `Debug` (String) - Debug mode flag

**Returns**: New course identifier

#### 4. GetRedirect
**Purpose**: Provides redirection URLs for course and assessment completion.

**Parameters**:
- `REG_ID` (String) - Registration identifier
- `CRSE_TYPE` (String) - Course type ('C' for course, 'A' for assessment)
- `Debug` (String) - Debug mode flag

**Returns**: Redirect URL for completion page

#### 5. AcceptRollup
**Purpose**: Processes SCORM rollup data from course players.

**Parameters**:
- `REG_ID` (String) - Registration identifier
- `CRSE_TYPE` (String) - Course type
- `Debug` (String) - Debug mode flag

**Returns**: Processing status

#### 6. ExtractAssessment
**Purpose**: Extracts assessment data from SCORM for processing and scoring.

**Parameters**:
- `CRSE_TSTRUN_ID` (String) - Test run identifier
- `Debug` (String) - Debug mode flag

**Returns**: Assessment data in XML format

#### 7. GetAssessment
**Purpose**: Retrieves assessment configuration and questions.

**Parameters**:
- `CRSE_TST_ID` (String) - Test identifier
- `Debug` (String) - Debug mode flag

**Returns**: Assessment XML configuration

#### 8. GetStudentInfo
**Purpose**: Retrieves student information for a registration.

**Parameters**:
- `REG_ID` (String) - Registration identifier
- `Debug` (String) - Debug mode flag

**Returns**: Student information

#### 9. DeleteScormCARegistration
**Purpose**: Removes a registration from the SCORM database.

**Parameters**:
- `REG_ID` (String) - Registration identifier
- `Debug` (String) - Debug mode flag

**Returns**: Deletion status

#### 10. DeleteScormRegistration
**Purpose**: Removes a specific course or assessment registration.

**Parameters**:
- `REG_ID` (String) - Registration identifier
- `CRSE_TYPE` (String) - Course type
- `Debug` (String) - Debug mode flag

**Returns**: Deletion status

#### 11. ForwardRegistration
**Purpose**: Forwards registration data to external systems.

**Parameters**:
- `REG_ID` (String) - Registration identifier
- `Debug` (String) - Debug mode flag

**Returns**: Forwarding status

#### 12. ForwardProgress
**Purpose**: Updates course progress for HTML5 courses.

**Parameters**:
- `REG_ID` (String) - Registration identifier
- `PERCENT` (String) - Progress percentage
- `Debug` (String) - Debug mode flag

**Returns**: Update status

## Key Features

### SCORM Compliance
- Full SCORM 1.2 and 2004 support
- Automatic data model mapping
- Progress tracking and completion status
- Bookmark and suspend data management

### Assessment Management
- Knowledge-Based Assessment (KBA) support
- Multiple question types (multiple choice, text, matching, etc.)
- Automated scoring and grading
- Survey and test modes

### User Management
- Multi-tenant architecture with domain support
- User authentication and session management
- Jurisdiction-based access control
- Subscription and licensing management

### Content Delivery
- Media asset management
- Document association and categorization
- Secure content access
- Public and private content support

### Reporting and Analytics
- Comprehensive activity logging
- User progress tracking
- Assessment results and analytics
- System performance monitoring

## Configuration

### Web.config Settings

```xml
<appSettings>
    <add key="basepath" value="C:\Inetpub\Scorm\"/>
    <add key="dbuser" value="DB_USER"/>
    <add key="dbpass" value="DB_PASSWORD"/>
    <add key="cloudsvc_farm" value="192.168.1.100"/>
    <add key="attachments" value="\\server\attachments\"/>
    <add key="AcceptRollup_Debug" value="Y"/>
    <add key="GetRedirect_Debug" value="Y"/>
    <add key="DeleteScormCARegistration_Debug" value=""/>
    <add key="StoreExamData_Debug" value="Y"/>
</appSettings>
```

### Connection Strings

```xml
<connectionStrings>
    <add name="siebeldb" connectionString="server=SERVER\INSTANCE;uid=DB_USER;pwd=DB_PASSWORD;database=siebeldb;Min Pool Size=3;Max Pool Size=5" providerName="System.Data.SqlClient"/>
    <add name="email" connectionString="server=SERVER\INSTANCE;uid=DB_USER;pwd=DB_PASSWORD;database=scanner;Min Pool Size=3;Max Pool Size=5" providerName="System.Data.SqlClient"/>
    <add name="hcidb" connectionString="server=SERVER\INSTANCE;uid=DB_USER;pwd=DB_PASSWORD;Min Pool Size=3;Max Pool Size=5;Connect Timeout=30;database=" providerName="System.Data.SqlClient"/>
</connectionStrings>
```

## Logging

The system uses log4net for comprehensive logging:

- **Event Logging** - System events and errors
- **Debug Logging** - Detailed operation traces
- **Remote Syslog** - Centralized log collection
- **File-based Logging** - Local log files with rotation

### Log Categories

- `EventLog` - General system events
- `DebugLog` - Detailed debugging information
- `EXADebugLog` - Assessment-specific logging
- `SEDDebugLog` - Student data logging

## Security Features

### Authentication
- Session-based authentication
- Token-based access control
- User session tracking
- IP address logging

### Authorization
- Role-based access control
- Domain-based restrictions
- Jurisdiction-specific permissions
- Content access controls

### Data Protection
- SQL injection prevention
- Parameter validation
- Secure connection strings
- Error message sanitization

## Integration Points

### External Services
- Cloud processing services for assessment scoring
- Document management systems
- Media content delivery networks
- Reporting and analytics platforms

### SCORM Players
- HTML5 course players
- Traditional SCORM players
- Mobile learning applications
- Third-party LMS integrations

## Performance Considerations

### Database Optimization
- Indexed queries for fast lookups
- Connection pooling for scalability
- Stored procedures for complex operations
- Query optimization and caching

### Caching Strategy
- In-memory caching for frequently accessed data
- Session-based caching
- Database query result caching
- Static content caching

## Monitoring and Maintenance

### Health Checks
- Database connectivity monitoring
- Service availability checks
- Performance metrics collection
- Error rate monitoring

### Maintenance Tasks
- Log file rotation and cleanup
- Database maintenance and optimization
- Session cleanup and management
- Content synchronization

## Troubleshooting

### Common Issues

1. **Database Connection Failures**
   - Verify connection strings
   - Check database server availability
   - Validate user permissions

2. **SCORM Data Issues**
   - Check SCORM compliance
   - Verify data model mapping
   - Review player integration

3. **Authentication Problems**
   - Validate session management
   - Check user permissions
   - Review domain configuration

4. **Performance Issues**
   - Monitor database performance
   - Check connection pool settings
   - Review query optimization

### Debug Mode

Enable debug mode by setting the `Debug` parameter to 'Y' in service calls. This provides detailed logging and tracing information for troubleshooting.

## Support and Documentation

For additional support and documentation:

- Review the CUSTOMIZING.md file for implementation guidance
- Check the database schema in SCORM_Services_DDL.sql
- Examine the web service WSDL files for API details
- Monitor log files for system behavior analysis

## Version Information

- **Framework**: .NET Framework 4.0
- **Database**: SQL Server 2008 and later
- **Web Services**: ASP.NET Web Services
- **Logging**: log4net
- **SCORM Support**: 1.2 and 2004

---

*This documentation provides a comprehensive overview of the SCORM Learning Support Services. For specific implementation details, refer to the CUSTOMIZING.md file and the provided database schema.*
