---
external help file: Microsoft.Online.SharePoint.PowerShell.dll-Help.xml
Module Name: Microsoft.Online.SharePoint.PowerShell
online version: https://learn.microsoft.com/powershell/module/microsoft.online.sharepoint.powershell/get-sporestrictedaccessforsitesinsights
applicable: SharePoint Online
title: Get-SPORestrictedAccessForSitesInsights
schema: 2.0.0
author: abisuresh
ms.author: abisuresh
ms.reviewer:
manager:
---

# Get-SPORestrictedAccessForSitesInsights

## SYNOPSIS

This cmdlet enables the administrator to check the status of reports, view report results, and download access denied reports for supported SharePoint and OneDrive policies, including restricted access control (RAC). It also provides separate reports about sites protected by RAC.

> [!NOTE]
> Access denied reporting across supported SharePoint and OneDrive policies is currently in public preview. Availability depends on the feature rollout.

## SYNTAX

Specify `-ActionsBlockedByPolicy` or `-RACProtectedSites` to select the report type. The report-type selector is required and appears without square brackets in the following usage forms. Parameters in square brackets are optional; additional arguments depend on the operation, as described below.

These forms show documented usage by report type, not separate PowerShell parameter-set definitions. The published parameter metadata is retained in the Parameters section.

### Access denied reports

```Syntax
Get-SPORestrictedAccessForSitesInsights
    -ActionsBlockedByPolicy
    [-ReportId <Guid>]
    [-Action <ActionType>]
    [-Content <SPOActionsBlockedByRACPolicyInsightType>]
    [<CommonParameters>]
```

### Sites protected by Restricted Access Control (RAC) policy

```Syntax
Get-SPORestrictedAccessForSitesInsights
    -RACProtectedSites
    [-ReportId <Guid>]
    [-Action <ActionType>]
    [-InsightsSummary]
    [-FullDetails]
    [<CommonParameters>]
```

## DESCRIPTION

### Access denied reports

Use `-ActionsBlockedByPolicy` for access denied reports across supported SharePoint and OneDrive policies. The access denied report supports the following policies:

- Restricted access control.
- Unmanaged device.
- Information barrier.
- Restricted domain.
- Restricted access for OneDrive sites.
- IP.
- Authentication context.
- Sensitive by default.
- Block download for Microsoft 365 groups.
- Data loss prevention with device restrictions.
- Block download file type.
- Block access from everyone.
- Data loss prevention.

If this cmdlet is executed with `-ActionsBlockedByPolicy`, it displays the status of all active and completed access denied reports.

If this cmdlet is executed with `-ActionsBlockedByPolicy -ReportId <Guid>`, the supplied report ID selects a single generated access denied report instead of listing all reports. Use `-Content` to choose which information to view from that report, as described below.

If this cmdlet is executed with `-ActionsBlockedByPolicy -ReportId -Content TopSites`, the top 100 sites with the highest access denials in the selected report will be displayed.

If this cmdlet is executed with `-ActionsBlockedByPolicy -ReportId -Content TopUsers`, the top 10 users with the highest access denials in the selected report will be displayed.

If this cmdlet is executed with `-ActionsBlockedByPolicy -ReportId -Content AllDenials`, the most recent 100 access denials in the selected report will be displayed.

If this cmdlet is executed with `-ActionsBlockedByPolicy -ReportId -Content SiteDistribution`, the distribution of access denials across different site types in the selected report will be displayed.

If this cmdlet is executed with `-ActionsBlockedByPolicy -ReportId -Content AllDenials -Action Download`, a detailed CSV report of access denials will be downloaded. The CSV includes a Policy column that identifies the policy responsible for each blocked action.

Access denied reports cover the last 28 days at the time the report is generated. Custom reporting periods aren't supported.

Use `Start-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy` to generate a report for all supported policies. To generate a report for a single policy, specify `-PolicyName` on `Start-SPORestrictedAccessForSitesInsights`. `PolicyName` isn't a parameter of `Get-SPORestrictedAccessForSitesInsights`. This cmdlet retrieves the generated report by its ID; the selected report determines which policies are included. You can also use the ID of an earlier completed report to view or download that report.

### Sites protected by restricted access control

Use `-RACProtectedSites` for reports about sites protected by RAC. This report type lists protected sites; it doesn't filter access denied reports to RAC denials.

If this cmdlet is executed with `-RACProtectedSites`, it displays the status of all active and completed reports about sites protected by restricted access control.

If this cmdlet is executed with `-RACProtectedSites -ReportId`, the top 100 sites with the highest page views that are protected by restricted access control will be displayed.

If this cmdlet is executed with `-RACProtectedSites -ReportId -FullDetails -Action Download`, a CSV file containing a list of up to 1 million sites protected by restricted access control will be downloaded.

If this cmdlet is executed with `-RACProtectedSites -ReportId -InsightsSummary`, the count of sites protected by restricted access control compared to the total number of sites will be displayed.

### Parameters by operation

Specify `-ActionsBlockedByPolicy` or `-RACProtectedSites` to select the report type. Neither parameter is individually mandatory because the other can be used instead. Both are marked as optional in the published parameter metadata, but a report-type selector is needed for the documented operations. Use the following combinations for each operation:

| Operation | Parameters to supply |
| --- | --- |
| List access denied reports and check their status | `-ActionsBlockedByPolicy`. Omit `-ReportId` to list reports. |
| View access denials from a completed report | `-ActionsBlockedByPolicy -ReportId <Guid> -Content <value>`. Select `AllDenials`, `TopSites`, `TopUsers`, or `SiteDistribution`. |
| Download the detailed access denied report | `-ActionsBlockedByPolicy -ReportId <Guid> -Content AllDenials -Action Download`. |
| List reports about sites protected by restricted access control | `-RACProtectedSites`. Omit `-ReportId` to list reports. |
| View the top sites protected by restricted access control | `-RACProtectedSites -ReportId <Guid>`. |
| Download the full list of sites protected by restricted access control | `-RACProtectedSites -ReportId <Guid> -FullDetails -Action Download`. |
| View the summary of sites protected by restricted access control | `-RACProtectedSites -ReportId <Guid> -InsightsSummary`. |

`ReportId` is used when selecting a specific report rather than listing reports. `Content` selects the access denied report view, and `-Action Download` requests a download instead of displaying the report. These operation-specific combinations don't change the parameter metadata below.

> [!NOTE]
> All reports adhere to any retention timeline as per [Data Access Governance](/sharepoint/data-access-governance-reports).

## EXAMPLES

### EXAMPLE 1

```powershell
Get-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy | Format-Table Id,CreatedDateTimeInUtc,Status
```

Example 1 lists access denied reports with their IDs, creation times in UTC, and statuses. Use the ID of a completed report to view or download its results, including results from an earlier completed report.

### EXAMPLE 2

```powershell
Get-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -ReportId 9d946216-afe7-49f5-8267-7b662435c70b -Content TopSites
```

Example 2 enables the administrator to view the top sites with access denials in the report with ReportId: `9d946216-afe7-49f5-8267-7b662435c70b`. The results reflect all supported policies, including RAC, or the single policy selected when the report was generated.

### EXAMPLE 3

```powershell
$reportId = "9d946216-afe7-49f5-8267-7b662435c70b"
Get-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -ReportId $reportId -Content AllDenials
```

Example 3 displays the most recent 100 access denials in the selected report. Replace the sample ID with the ID of a completed report returned by the listing command in Example 1.

### EXAMPLE 4

```powershell
$reportId = "9d946216-afe7-49f5-8267-7b662435c70b"
Get-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -ReportId $reportId -Content AllDenials -Action Download
```

Example 4 downloads the detailed access denied report as a CSV file. Replace the sample ID with the ID of a completed report. The CSV includes a Policy column identifying the policy responsible for each blocked action.

### EXAMPLE 5

```powershell
Get-SPORestrictedAccessForSitesInsights -RACProtectedSites
```

Example 5 enables the administrator to view the status of all active and completed reports about sites protected by restricted access control.

### EXAMPLE 6

```powershell
Get-SPORestrictedAccessForSitesInsights -RACProtectedSites -ReportId 9d946216-afe7-49f5-8267-7b662435c70b
```

Example 6 enables the administrator to view the report containing the list of sites protected by restricted access control with ReportId: `9d946216-afe7-49f5-8267-7b662435c70b`.

## PARAMETERS

### -Action

It is an optional parameter, and it specifies whether to view or download a specific report. Use `-Action Download` to download a report.

```yaml
Type: Microsoft.Online.SharePoint.PowerShell.GetSPORestrictedAccessForSitesInsightsReport+ActionType
Parameter Sets: (All)
Aliases:
Accepted values: View, Download

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ActionsBlockedByPolicy

Selects access denied reports for supported SharePoint and OneDrive policies. Specify this parameter or `RACProtectedSites` to select the report type; neither is individually mandatory. Without `ReportId`, it lists reports and their statuses. Use it with `ReportId` and `Content` to view a generated report, or also specify `-Action Download` to download it. The selected report contains all supported policies or the single policy specified when it was generated.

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

### -Content

It is an optional parameter, and it specifies the subtype of the access denied report to be viewed or downloaded. Use it with `ActionsBlockedByPolicy` and `ReportId`.

- `AllDenials`: Displays the most recent 100 access denials in the selected report. Use with `-Action Download` to download the detailed CSV report, including the Policy column.
- `TopSites`: Displays the top 100 sites with the highest access denials in the selected report.
- `TopUsers`: Displays the top 10 users with the highest access denials in the selected report.
- `SiteDistribution`: Displays the distribution of access denials across different site types in the selected report.

```yaml
Type: Microsoft.Online.SharePoint.PowerShell.SPOActionsBlockedByRACPolicyInsightType
Parameter Sets: (All)
Aliases:
Accepted values: AllDenials, TopSites, TopUsers, SiteDistribution

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -FullDetails

It is an optional parameter and allows downloading a CSV file containing up to 1 million records of sites protected by restricted access control. Use with `RACProtectedSites`, `ReportId`, and `-Action Download`.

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

### -InsightsSummary

It is an optional parameter, and it selects the summary showing the count of sites protected by restricted access control compared to the total number of sites. Use with `RACProtectedSites` and `ReportId`.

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

Selects reports about sites protected by restricted access control to be viewed or downloaded. Specify this parameter or `ActionsBlockedByPolicy` to select the report type; neither is individually mandatory. Without `ReportId`, it lists reports and their statuses.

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

### -ReportId

It is an optional parameter, and it specifies the unique ID of the report to be viewed or downloaded. Omit it when listing reports and checking their statuses. To view or download results, supply the ID of a completed report returned by this cmdlet, including an earlier completed report.

```yaml
Type: System.Guid
Parameter Sets: (All)
Aliases:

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

[Access denied report for SharePoint policies (preview) - SharePoint in Microsoft 365 | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/access-denied-report-for-sharepoint-policies)

[Getting started with SharePoint Online Management Shell](/powershell/sharepoint/sharepoint-online/connect-sharepoint-online)

[Start-SPORestrictedAccessForSitesInsights](./Start-SPORestrictedAccessForSitesInsights.md)
