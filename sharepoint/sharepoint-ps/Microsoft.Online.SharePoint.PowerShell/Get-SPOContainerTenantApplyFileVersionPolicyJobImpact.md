---
external help file: Microsoft.Online.SharePoint.PowerShell.dll-Help.xml
Module Name: Microsoft.Online.SharePoint.PowerShell
online version: https://learn.microsoft.com/powershell/module/microsoft.online.sharepoint.powershell/get-spocontainertenantapplyfileversionpolicyjobimpact
applicable: SharePoint Online
title: Get-SPOContainerTenantApplyFileVersionPolicyJobImpact
schema: 2.0.0
author: guptapriyan2001
ms.author: guptapriyan
ms.reviewer:
manager: srikrg
---

# Get-SPOContainerTenantApplyFileVersionPolicyJobImpact

## SYNOPSIS

Estimates how many versions would be trimmed and how much storage would be freed if a trimming job were run with the given version policy for a SharePoint Embedded (SPE) container type.

> [!NOTE]
> This feature is currently in preview and may not be available in your tenant.

## SYNTAX

```
Get-SPOContainerTenantApplyFileVersionPolicyJobImpact -ContainerTypeId <Guid>
 -VersionPolicy <SPOFileVersionPolicySettings> [<CommonParameters>]
```

## DESCRIPTION

Queries the version dataset collected by a previously completed `New-SPOContainerTenantApplyFileVersionPolicyJob -CollectVersionData` job for the specified SharePoint Embedded (SPE) container type, and returns an estimated impact object showing how many versions would be trimmed and how much storage would be freed if a trimming job were run with the given version policy.

This cmdlet applies only to supported first-party SharePoint Embedded container types. Third-party container types aren't supported.

A SharePoint Advanced Management or Microsoft 365 Copilot license isn't required to run this SPE cmdlet.

> [!NOTE]
> - A completed job that was started with `-CollectVersionData` for the same container type is required before running this cmdlet. Use `Get-SPOContainerTenantApplyFileVersionPolicyJobProgress` to confirm the job has completed.
> - The estimate is based on a snapshot collected during the job and may not reflect changes made to the container type after the job ran.
> - The estimate does not account for versions protected by retention policies, retention labels, or eDiscovery holds. Actual versions deleted may be fewer than estimated.

## EXAMPLES

### Example 1
```powershell
$app = Get-SPOApplication -OwningApplicationId a187e399-0c36-4b98-8f04-1edc167a0996
$policy = Get-SPOVersionPolicyWithChanges -VersionPolicy $app.VersionPolicy -EnableAutoExpirationVersionTrim $false -MajorVersionLimit 50
Get-SPOContainerTenantApplyFileVersionPolicyJobImpact -ContainerTypeId <ContainerTypeId> -VersionPolicy $policy
```

Estimates the impact of a manual Microsoft Loop policy with a limit of 50 major versions, retaining the application's expiration period. Replace `<ContainerTypeId>` with the registered Loop container-type GUID in the connected tenant. Constructing and estimating this candidate doesn't save or apply it.

## PARAMETERS

### -ContainerTypeId
The ID of the SharePoint Embedded container type to evaluate.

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

### -VersionPolicy
The version policy to evaluate. Read the target application's `VersionPolicy` property with `Get-SPOApplication -OwningApplicationId`. This property is an `SPOFileVersionPolicySettings` object and can be passed directly, or used with `Get-SPOVersionPolicyWithChanges` to construct a modified candidate. Don't supply a policy containing file-type override entries; these aren't supported for SPE.

```yaml
Type: SPOFileVersionPolicySettings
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

### Microsoft.Online.SharePoint.TenantAdministration.SPOTenantVersionPolicyImpact

## NOTES

## RELATED LINKS

[New-SPOContainerTenantApplyFileVersionPolicyJob](New-SPOContainerTenantApplyFileVersionPolicyJob.md)

[Get-SPOContainerTenantApplyFileVersionPolicyJobProgress](Get-SPOContainerTenantApplyFileVersionPolicyJobProgress.md)

[Get-SPOApplication](Get-SPOApplication.md)

[Get-SPOVersionPolicyWithChanges](Get-SPOVersionPolicyWithChanges.md)
