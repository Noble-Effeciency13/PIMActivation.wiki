Power user features and automation scenarios for PIMActivation.

## 🔧 PowerShell Automation

### Scripted Activation

While the module is GUI-based, you can integrate it into scripts:

```powershell
# Example: Launch PIM activation at start of maintenance window
$maintenanceScript = {
    # Launch PIM activation
    Start-PIMActivation -IncludeEntraRoles
    
    # Wait for user to complete activation
    Read-Host "Press Enter after activating required roles"
    
    # Continue with maintenance tasks
    # ...
}
```

### Profile Integration

Add to your PowerShell profile for quick access:

```powershell
# Add to $PROFILE
function pim {
    Import-Module PIMActivation
    Start-PIMActivation
}

# Now just type 'pim' to launch
```

### Scheduled Activation Reminders

```powershell
# Create a scheduled task to remind about PIM activation
$action = New-ScheduledTaskAction -Execute "powershell.exe" `
    -Argument "-WindowStyle Hidden -Command `"Import-Module PIMActivation; Start-PIMActivation`""

$trigger = New-ScheduledTaskTrigger -Daily -At "8:00AM"

Register-ScheduledTask -TaskName "PIM Activation Reminder" `
    -Action $action -Trigger $trigger `
    -Description "Daily reminder to activate PIM roles"
```

## 🔄 Integration Scenarios

### With Azure Automation

```powershell
# Pre-activation check before running automation
function Start-AutomationWithPIM {
    param(
        [string[]]$RequiredRoles
    )
    
    Write-Host "This automation requires the following PIM roles:" -ForegroundColor Yellow
    $RequiredRoles | ForEach-Object { Write-Host "  - $_" }
    
    $response = Read-Host "Have you activated these roles? (Y/N)"
    if ($response -ne 'Y') {
        Write-Host "Launching PIM activation tool..." -ForegroundColor Cyan
        Start-PIMActivation
        Read-Host "Press Enter when roles are activated"
    }
    
    # Continue with automation
}
```

### With DevOps Pipelines

```yaml
# Azure DevOps pipeline example
steps:
- task: PowerShell@2
  displayName: 'Verify PIM Roles'
  inputs:
    targetType: 'inline'
    script: |
      Write-Host "##vso[task.logissue type=warning]Ensure PIM roles are activated before proceeding"
      Write-Host "Required roles: Global Administrator, Application Administrator"
      Write-Host "Use PIMActivation module: Install-Module -Name PIMActivation"
```

## 🛠️ Custom Configurations

### Module Import Options

```powershell
# Import with forced reload (useful for development)
Import-Module PIMActivation -Force

# Import specific version
Import-Module PIMActivation -RequiredVersion 1.0.0

# Import with verbose output
Import-Module PIMActivation -Verbose
```

### Environment-Specific Settings

```powershell
# Create environment-specific launcher
function Start-PIMProd {
    $env:PIM_ENVIRONMENT = "Production"
    Start-PIMActivation -IncludeEntraRoles -IncludeGroups
}

function Start-PIMDev {
    $env:PIM_ENVIRONMENT = "Development"
    Start-PIMActivation -IncludeEntraRoles
}
```

## 📊 Monitoring and Reporting

### Track Activation Patterns

```powershell
# Log activation times for compliance
$logFile = "C:\Logs\PIMActivations.log"

function Start-PIMWithLogging {
    $startTime = Get-Date
    Add-Content -Path $logFile -Value "[$startTime] PIM Activation started by $env:USERNAME"
    
    Start-PIMActivation
    
    $endTime = Get-Date
    Add-Content -Path $logFile -Value "[$endTime] PIM Activation completed"
}
```

### Export Active Roles

```powershell
# Get current Graph context and active roles via API
function Export-ActivePIMRoles {
    # Ensure connected to Graph
    if (-not (Get-MgContext)) {
        Connect-MgGraph -Scopes "RoleAssignmentSchedule.ReadWrite.Directory"
    }
    
    # Get active assignments
    $activeRoles = Get-MgRoleManagementDirectoryRoleAssignmentSchedule -Filter "principalId eq '$(Get-MgContext).Account'"
    
    # Export to CSV
    $activeRoles | Select-Object RoleDefinitionId, StartDateTime, EndDateTime | 
        Export-Csv -Path "ActivePIMRoles_$(Get-Date -Format 'yyyyMMdd').csv" -NoTypeInformation
}
```

## 🔐 Security Best Practices

### Secure Justification Templates

```powershell
# Create secure justification templates
$justificationTemplates = @{
    Maintenance = "Scheduled maintenance window - Ticket: {0}"
    Emergency = "Emergency access required - Incident: {0}"
    Deployment = "Production deployment - Change: {0}"
}

# Use in automation
$ticket = Read-Host "Enter ticket number"
$justification = $justificationTemplates.Maintenance -f $ticket
```

### Audit Trail Enhancement

```powershell
# Enhanced logging function
function Start-PIMAudited {
    param(
        [string]$Purpose,
        [string]$TicketNumber
    )
    
    # Log to Windows Event Log
    $logParams = @{
        LogName = 'Application'
        Source = 'PIMActivation'
        EventId = 1000
        EntryType = 'Information'
        Message = "PIM Activation started. Purpose: $Purpose, Ticket: $TicketNumber, User: $env:USERNAME"
    }
    
    # Create source if it doesn't exist
    if (-not [System.Diagnostics.EventLog]::SourceExists('PIMActivation')) {
        New-EventLog -LogName Application -Source 'PIMActivation'
    }
    
    Write-EventLog @logParams
    
    # Launch PIM activation
    Start-PIMActivation
}
```

---

[← Troubleshooting](Troubleshooting) | [Technical Reference →](Technical-Reference)