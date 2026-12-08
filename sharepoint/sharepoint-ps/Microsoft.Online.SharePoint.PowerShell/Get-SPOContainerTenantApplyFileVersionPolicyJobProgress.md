---
external help file: Microsoft.Online.SharePoint.PowerShell.dll-Help.xml
Module Name: Microsoft.Online.SharePoint.PowerShell
online version: https://learn.microsoft.com/powershell/module/microsoft.online.sharepoint.powershell/get-spocontainertenantapplyfileversionpolicyjobprogress
applicable: SharePoint Online
title: Get-SPOContainerTenantApplyFileVersionPolicyJobProgress
schema: 2.0.0
author: guptapriyan2001
ms.author: guptapriyan
ms.reviewer:
manager: srikrg
---

# Get-SPOContainerTenantApplyFileVersionPolicyJobProgress

## SYNOPSIS

Gets the status for an apply file version policy job for a SharePoint Embedded (SPE) container type.

> [!NOTE]
> This feature is currently in preview and may not be available in your tenant.

## SYNTAX

```
Get-SPOContainerTenantApplyFileVersionPolicyJobProgress -ContainerTypeId <Guid> [<CommonParameters>]
```

## DESCRIPTION

Gets the status for an apply file version policy job that was queued for the specified SharePoint Embedded (SPE) container type.

This cmdlet applies only to supported first-party SharePoint Embedded container types. Third-party container types aren't supported.

A SharePoint Advanced Management or Microsoft 365 Copilot license isn't required to run this SPE cmdlet.

## EXAMPLES

### Example 1
```powershell
Get-SPOContainerTenantApplyFileVersionPolicyJobProgress -ContainerTypeId <ContainerTypeId>
```

Example 1 gets the status for the apply file version policy job of the specified container type.

## PARAMETERS

### -ContainerTypeId
The ID of the SharePoint Embedded container type whose job status is retrieved.

```yaml
Type: Guid
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: `-Debug`, `-ErrorAction`, `-ErrorVariable`, `-InformationAction`, `-InformationVariable`, `-OutVariable`, `-OutBuffer`, `-PipelineVariable`, `-ProgressAction`, `-Verbose`, `-WarningAction`, and `-WarningVariable`. For more information, see [about_CommonParameters](/powershell/module/microsoft.powershell.core/about/about_commonparameters).

## INPUTS

### None

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS

[New-SPOContainerTenantApplyFileVersionPolicyJob](New-SPOContainerTenantApplyFileVersionPolicyJob.md)

[Remove-SPOContainerTenantApplyFileVersionPolicyJob](Remove-SPOContainerTenantApplyFileVersionPolicyJob.md)
