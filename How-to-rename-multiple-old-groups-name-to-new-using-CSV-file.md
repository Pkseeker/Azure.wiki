# Import AD module
Import-Module ActiveDirectory

# Paths
$csvPath = "D:\pritam\GroupRenames1.csv"
$logPath = "D:\pritam\GroupRenames12Log.csv"

# Dry-run mode
$dryRun = $false

# Initialize log file
"Timestamp,OldName,OriginalSam,NewName,NewSam,Description,Status,ErrorMessage" | Set-Content -Path $logPath -Encoding UTF8

# Import CSV
$groups = Import-Csv -Path $csvPath

# Step 1: Rename CN and update sAMAccountName automatically
foreach ($g in $groups) {
    $oldName = if ($g.OldName) { $g.OldName.Trim() } else { "" }
    $newName = if ($g.NewName) { $g.NewName.Trim() } else { "" }
    $description = if ($g.Description) { $g.Description.Trim() } else { "" }

    if (-not $oldName -or -not $newName) { continue }

    # Find group by CN or sAMAccountName
    $adGroup = Get-ADGroup -Filter "Name -eq '$oldName' -or SamAccountName -eq '$oldName'"
    if (-not $adGroup) { continue }

    $originalSam = $adGroup.SamAccountName

    # Prepare new sAMAccountName matching new CN
    $baseSam = if ($newName.Length -gt 20) { $newName.Substring(0,20) } else { $newName }
    $newSam = $baseSam
    $suffix = 1
    while (Get-ADGroup -Filter "sAMAccountName -eq '$newSam'") {
        $newSam = if ($baseSam.Length -gt 18) { $baseSam.Substring(0,18) + "$suffix" } else { $baseSam + "$suffix" }
        $suffix++
    }

    try {
        if ($dryRun) {
            Write-Host "[Dry-Run] Would rename '$oldName' → '$newName' and set sAMAccountName='$newSam'." -ForegroundColor Yellow
            Add-Content -Path $logPath -Value "$([datetime]::Now),$oldName,$originalSam,$newName,$newSam,$description,DryRun,Would rename"
        } else {
            # Rename CN
            Rename-ADObject -Identity $adGroup.DistinguishedName -NewName $newName
            Start-Sleep -Seconds 1

            # Get updated DN
            $updatedGroup = Get-ADGroup -Filter "Name -eq '$newName'"

            # Update sAMAccountName and Description
            Set-ADGroup -Identity $updatedGroup.DistinguishedName `
                        -SamAccountName $newSam `
                        -Description $description

            Write-Host "Renamed '$oldName' → '$newName' and updated sAMAccountName to '$newSam'." -ForegroundColor Green
            Add-Content -Path $logPath -Value "$([datetime]::Now),$oldName,$originalSam,$newName,$newSam,$description,Success,CN and sAMAccountName updated"
        }
    }
    catch {
        $errorMsg = $_.Exception.Message
        Write-Warning "Error renaming '$oldName': $errorMsg"
        Add-Content -Path $logPath -Value "$([datetime]::Now),$oldName,$originalSam,$newName,$newSam,$description,Error,$errorMsg"
    }
}

# Step 2: Verify all CN vs sAMAccountName and ask for manual update if they differ
foreach ($g in $groups) {
    $newName = if ($g.NewName) { $g.NewName.Trim() } else { "" }
    if (-not $newName) { continue }

    $updatedGroup = Get-ADGroup -Filter "Name -eq '$newName'"
    if (-not $updatedGroup) { continue }

    $currentSam = $updatedGroup.SamAccountName
    $expectedSam = if ($newName.Length -gt 20) { $newName.Substring(0,20) } else { $newName }

    if ($currentSam -ne $expectedSam) {
        $response = Read-Host "Group '$newName': sAMAccountName is '$currentSam' but CN is '$newName'. Update sAMAccountName to match CN? (Yes/No)"
        if ($response -match "^(Y|y|Yes|yes)$") {
            # Resolve potential conflicts
            $finalSam = $expectedSam
            $suffix = 1
            while (Get-ADGroup -Filter "sAMAccountName -eq '$finalSam'") {
                $finalSam = if ($expectedSam.Length -gt 18) { $expectedSam.Substring(0,18) + "$suffix" } else { $expectedSam + "$suffix" }
                $suffix++
            }

            if ($dryRun) {
                Write-Host "[Dry-Run] Would update sAMAccountName of '$newName' to '$finalSam'" -ForegroundColor Yellow
                Add-Content -Path $logPath -Value "$([datetime]::Now),$newName,$currentSam,$newName,$finalSam,,DryRun,Would update sAMAccountName"
            } else {
                Set-ADGroup -Identity $updatedGroup.DistinguishedName -SamAccountName $finalSam
                Write-Host "Updated sAMAccountName of '$newName' to '$finalSam'" -ForegroundColor Green
                Add-Content -Path $logPath -Value "$([datetime]::Now),$newName,$currentSam,$newName,$finalSam,,Success,sAMAccountName updated to match CN"
            }
        } else {
            Write-Host "sAMAccountName left unchanged for '$newName'." -ForegroundColor Yellow
            Add-Content -Path $logPath -Value "$([datetime]::Now),$newName,$currentSam,$newName,$currentSam,,Skipped,User chose not to update sAMAccountName"
        }
    }
}

Write-Host "✅ All group rename operations completed. Log saved to $logPath"
