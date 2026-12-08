---
external help file: Microsoft.Online.SharePoint.PowerShell.dll-Help.xml
Module Name: Microsoft.Online.SharePoint.PowerShell
online version: https://learn.microsoft.com/powershell/module/microsoft.online.sharepoint.powershell/start-sporestrictedaccessforsitesinsights
applicable: SharePoint Online
title: Start-SPORestrictedAccessForSitesInsights
schema: 2.0.0
author: abisuresh
ms.author: abisuresh
ms.reviewer:
manager:
---

# Start-SPORestrictedAccessForSitesInsights

## SYNOPSIS

This cmdlet starts the generation of access denied reports for supported SharePoint and OneDrive policies, including restricted access control (RAC). It also supports generating separate reports about sites protected by RAC.

## SYNTAX

```
Start-SPORestrictedAccessForSitesInsights [-RACProtectedSites] [-ActionsBlockedByPolicy] [-Force]
 [-PolicyName <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION

### RAC-protected sites

 This cmdlet enables administrator to trigger the build of a new restricted access control insights report for the data from last 28 days.

### Access denied reports

Use `-ActionsBlockedByPolicy` to generate an access denied report covering all supported SharePoint and OneDrive policies. To generate a report for a single policy, use `-PolicyName` together with `-ActionsBlockedByPolicy`. If `-PolicyName` is omitted, the report includes all supported policies.

Policy name matching is case-insensitive. Avoid leading or trailing spaces in the value passed to `-PolicyName`.

Access denied reports cover the previous 28 days. Custom reporting periods aren't supported.

> [!NOTE]
> Access denied reporting across supported SharePoint and OneDrive policies is in public preview.

## EXAMPLES

### EXAMPLE 1

```powershell
Start-SPORestrictedAccessForSitesInsights -RACProtectedSites
```

Example 1 generates the restricted access control report which contains insights about the list of sites protected with the policy.

### EXAMPLE 2

```powershell
Start-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy
```

Generates an access denied report across all supported SharePoint and OneDrive policies.

### EXAMPLE 3

```powershell
Start-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -PolicyName "Restricted access control"
```

Generates an access denied report scoped to restricted access control.

### EXAMPLE 4

```powershell
Start-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -PolicyName "Restricted access for OneDrive sites"
```

Generates an access denied report scoped to restricted access for OneDrive sites.

## PARAMETERS

### -ActionsBlockedByPolicy

> Applicable: SharePoint Online

Generates an access denied report for supported SharePoint and OneDrive policies. By default, the report includes all supported policies. Use `-PolicyName` to generate a report for a single policy.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force

> Applicable: SharePoint Online

It is an optional parameter which is used to bypass confirmation prompts and execute the command without interruptions.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RACProtectedSites

> Applicable: SharePoint Online

It is an optional parameter, and it specifies the type of report generation to be triggered.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PolicyName

> Applicable: SharePoint Online

Optional. Use with `-ActionsBlockedByPolicy` to generate an access denied report for a single supported policy. Matching is case-insensitive; avoid leading or trailing spaces. If omitted, the report includes all supported policies.

Supported policy display names:

- Restricted access control
- Unmanaged device
- Information barrier
- Restricted domain
- Restricted access for OneDrive sites
- IP
- Authentication context
- Sensitive by default
- Block download for Microsoft 365 groups
- Data loss prevention with device restrictions
- Block download file type
- Block access from everyone
- Data loss prevention

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](https://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None

## OUTPUTS

### System.Object

## NOTES

## RELATED LINKS

[Access denied report for SharePoint policies](https://github.com/abiramisuresh/OfficeDocs-SharePoint-PowerShell/blob/7a0b6436ddb3aa28a9f29b64ce3242fd84d9095b/sharepoint/access-denied-report-for-sharepoint-policies)

[Getting started with SharePoint Online Management Shell](/powershell/sharepoint/sharepoint-online/connect-sharepoint-online)

[Get-SPORestrictedAccessForSitesInsights](./Get-SPORestrictedAccessForSitesInsights.md)
