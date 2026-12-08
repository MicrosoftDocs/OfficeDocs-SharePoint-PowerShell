---
external help file: Microsoft.Online.SharePoint.PowerShell.dll-Help.xml
Module Name: Microsoft.Online.SharePoint.PowerShell
online version: https://learn.microsoft.com/powershell/module/microsoft.online.sharepoint.powershell/new-spocontainertenantapplyfileversionpolicyjob
applicable: SharePoint Online
title: New-SPOContainerTenantApplyFileVersionPolicyJob
schema: 2.0.0
author: guptapriyan2001
ms.author: guptapriyan
ms.reviewer:
manager: srikrg
---

# New-SPOContainerTenantApplyFileVersionPolicyJob

## SYNOPSIS

Queues a job to apply a file version policy across all containers of a SharePoint Embedded (SPE) container type.

> [!NOTE]
> This feature is currently in preview and may not be available in your tenant.

## SYNTAX

### WithExistingVersionPolicy (Default)
```
New-SPOContainerTenantApplyFileVersionPolicyJob -ContainerTypeId <Guid> [-TrimVersions] [-SetVersionPolicy]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### WithVersionPolicy
```
New-SPOContainerTenantApplyFileVersionPolicyJob -ContainerTypeId <Guid> [-TrimVersions]
 -VersionPolicy <SPOFileVersionPolicySettings> [-WhatIf] [-Confirm] [<CommonParameters>]
```

### CollectData
```
New-SPOContainerTenantApplyFileVersionPolicyJob -ContainerTypeId <Guid> -CollectVersionData
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION

Queues a job to apply a file version policy across all containers that belong to the specified SharePoint Embedded (SPE) container type. The job trims existing file versions and/or sets version policy for existing containers based on the version policy supplied for the container type.

This cmdlet applies only to supported first-party SharePoint Embedded container types. Third-party container types aren't supported.

A SharePoint Advanced Management or Microsoft 365 Copilot license isn't required to run this SPE cmdlet.

> [!NOTE]
> - Versions deleted using this cmdlet will be permanently deleted and cannot be recovered from the recycle bin.
> - Only one SPE container-type version-policy job can be active per tenant at a time, even when requests target different container types.
> - Use `-CollectVersionData` first and wait for the job to complete before running `Get-SPOContainerTenantApplyFileVersionPolicyJobImpact` to estimate the impact of a policy without deleting any versions.

## EXAMPLES

### Example 1
```powershell
New-SPOContainerTenantApplyFileVersionPolicyJob -ContainerTypeId <ContainerTypeId> -TrimVersions -SetVersionPolicy
```

Example 1 starts a job to trim existing versions and set version policy for existing containers of the specified container type.

### Example 2
```powershell
New-SPOContainerTenantApplyFileVersionPolicyJob -ContainerTypeId <ContainerTypeId> -TrimVersions
```

Example 2 starts a job to trim existing versions for files in containers of the specified container type.

### Example 3
```powershell
New-SPOContainerTenantApplyFileVersionPolicyJob -ContainerTypeId <ContainerTypeId> -SetVersionPolicy
```

Example 3 starts a job to set version policy for existing containers of the specified container type.

### Example 4
```powershell
New-SPOContainerTenantApplyFileVersionPolicyJob -ContainerTypeId <ContainerTypeId> -CollectVersionData
```

Example 4 starts a job to collect version data across all containers of the specified container type. Once the job completes, use `Get-SPOContainerTenantApplyFileVersionPolicyJobImpact` to estimate the impact of a version policy without deleting any versions.

### Example 5
```powershell
$app = Get-SPOApplication -OwningApplicationId a187e399-0c36-4b98-8f04-1edc167a0996
$policy = Get-SPOVersionPolicyWithChanges -VersionPolicy $app.VersionPolicy -EnableAutoExpirationVersionTrim $false -MajorVersionLimit 100
New-SPOContainerTenantApplyFileVersionPolicyJob -ContainerTypeId <ContainerTypeId> -TrimVersions -VersionPolicy $policy
```

Example 5 reads the Microsoft Loop application's version policy and builds a manual candidate with a limit of 100 major versions, retaining the application's expiration period. Replace `<ContainerTypeId>` with the registered Loop container-type GUID in the connected tenant. The final command saves and applies the candidate policy and requests trimming.

## PARAMETERS

### -ContainerTypeId
The ID of the SharePoint Embedded container type to which the job applies.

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

### -Confirm
Prompts for confirmation when the request includes `-TrimVersions`. Collection and apply-only requests don't prompt, even when `-Confirm` is specified.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SetVersionPolicy
Sets version policy for existing containers of the container type based on the container-type file version policy. The version policy applies to new versions created in these existing containers. Cannot be combined with `-VersionPolicy` or `-CollectVersionData`.

```yaml
Type: SwitchParameter
Parameter Sets: WithExistingVersionPolicy
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CollectVersionData
Collects version data across all containers of the container type for use with `Get-SPOContainerTenantApplyFileVersionPolicyJobImpact`. Use this switch to run a data-collection pass before deciding whether and how to trim versions. The job does not delete any versions. Cannot be combined with `-VersionPolicy` or `-SetVersionPolicy`.

```yaml
Type: SwitchParameter
Parameter Sets: CollectData
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TrimVersions
Trims existing versions for files in containers of the container type based on the container-type file version policy.

```yaml
Type: SwitchParameter
Parameter Sets: WithExistingVersionPolicy, WithVersionPolicy
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -VersionPolicy
The version policy to apply to the container type before starting the job. When specified, the container-type version policy is updated and propagated to its containers. Optionally combine with `-TrimVersions` to also trim existing versions.

Read the target application's `VersionPolicy` property with `Get-SPOApplication -OwningApplicationId`. This property is an `SPOFileVersionPolicySettings` object and can be passed directly, or used with `Get-SPOVersionPolicyWithChanges` to construct a modified candidate. Don't supply a policy containing file-type override entries; these aren't supported for SPE.

```yaml
Type: SPOFileVersionPolicySettings
Parameter Sets: WithVersionPolicy
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
When the request includes `-TrimVersions`, shows the proposed action without submitting the request.

Collection and apply-only requests can execute even when `-WhatIf` is specified. Don't use `-WhatIf` as a dry run for `-CollectVersionData`, `-SetVersionPolicy`, or `-VersionPolicy` requests that omit `-TrimVersions`.

To estimate version deletions without trimming, complete a `-CollectVersionData` job, then use `Get-SPOContainerTenantApplyFileVersionPolicyJobImpact`.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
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

[Get-SPOContainerTenantApplyFileVersionPolicyJobProgress](Get-SPOContainerTenantApplyFileVersionPolicyJobProgress.md)

[Get-SPOContainerTenantApplyFileVersionPolicyJobImpact](Get-SPOContainerTenantApplyFileVersionPolicyJobImpact.md)

[Remove-SPOContainerTenantApplyFileVersionPolicyJob](Remove-SPOContainerTenantApplyFileVersionPolicyJob.md)

[Get-SPOApplication](Get-SPOApplication.md)

[Get-SPOVersionPolicyWithChanges](Get-SPOVersionPolicyWithChanges.md)
