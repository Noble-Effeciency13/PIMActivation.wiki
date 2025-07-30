Comprehensive overview of all PIMActivation features and capabilities.

## 🎯 Core Features

### Multi-Role Activation
Activate multiple roles simultaneously with a single justification.

**How it works:**
1. Select multiple roles using checkboxes
2. Enter a single justification
3. Click "Activate Selected Roles"
4. Module handles each activation with proper policy compliance

**Benefits:**
- Saves time for users with multiple role assignments
- Consistent justification across related roles
- Progress tracking for bulk operations

### Authentication Context Support
Seamlessly handles Conditional Access policies requiring authentication contexts using Windows Web Account Manager (WAM).

**Key capabilities:**
- **WAM Integration**: Uses Windows Web Account Manager for reliable authentication
- Automatic detection of authentication context requirements
- Token caching to minimize re-authentication
- Immediate activation after context validation
- Support for multiple context levels (c1, c3, etc.)
- Enhanced security through direct MSAL.NET integration

**Example scenario:**
```powershell
# Roles requiring authentication context are handled automatically
# User is prompted once per context, then token is cached
Start-PIMActivation
```

### Policy Compliance
Automatic detection and handling of all PIM policy requirements.

**Supported policies:**
- ✅ Multi-Factor Authentication (MFA)
- ✅ Justification requirements
- ✅ Ticket information
- ✅ Approval workflows
- ✅ Maximum duration limits
- ✅ Authentication context

## 🛠️ User Interface Features

### Real-time Updates
- **Active role monitoring** - Shows current active roles and expiration times
- **Automatic refresh** - Updates role lists when changes occur
- **Pending request tracking** - Shows roles awaiting approval

### Smart Duration Control
- **Policy-aware duration** - Respects maximum duration policies
- **Custom duration** - Set activation time from 1-24 hours
- **Duration persistence** - Remembers your last selected duration

### Account Management
- **Quick account switching** - Change accounts without restarting
- **Credential caching** - Reduces authentication prompts
- **Last account memory** - Remembers previously used account

## 🔧 Advanced Features

### PowerShell Integration

```powershell
# Launch with specific role types
Start-PIMActivation -IncludeEntraRoles -IncludeGroups

# Entra roles only
Start-PIMActivation -IncludeEntraRoles

# Groups only
Start-PIMActivation -IncludeGroups
```

### Verbose Logging

```powershell
# Enable verbose output for troubleshooting
$VerbosePreference = 'Continue'
Start-PIMActivation -Verbose
```

### Error Recovery
- **Automatic retry** for transient failures
- **Detailed error messages** for troubleshooting
- **Partial success handling** in bulk operations

## 📊 Role Type Support

### Entra ID Directory Roles
- All built-in administrator roles
- Custom directory roles
- Administrative units scoped roles

### PIM-Enabled Security Groups
- Security groups configured for PIM
- Automatic group member activation
- Group-based access management

### Azure Resource Roles (Planned)
- Subscription-level roles
- Resource group roles
- Individual resource roles

## 🔒 Security Features

### Token Management
- **WAM Integration**: Windows Web Account Manager for secure token handling
- **Secure token storage** in memory only
- **Automatic token cleanup** on exit
- **Token expiration handling** with automatic refresh
- **Assembly loading** from Az.Accounts module for MSAL.NET support

### Audit Trail
- **Justification tracking** for all activations
- **Ticket number recording** when required
- **Activity logging** for troubleshooting

---

[← Getting Started](Getting-Started) | [Troubleshooting →](Troubleshooting)