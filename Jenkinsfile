pipeline {
    agent any

    triggers { pollSCM('H/2 * * * *') }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 90, unit: 'MINUTES')
    }

    environment {
        UNITY_EXE = 'E:\\Unity Editor\\6000.0.79f1\\Editor\\Unity.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                script { env.RUN_STAGE = 'Checkout' }
                script {
                    if (!isUnix()) {
                        def revision = checkout scm
                        env.GIT_COMMIT = revision.GIT_COMMIT
                        env.CI_BUILD_OUTPUT = "${env.WORKSPACE}\\Builds\\CI-${env.BUILD_NUMBER}\\Windows64"
                    } else {
                        error('This pipeline requires a Windows agent with Unity 6000.0.79f1.')
                    }
                }
            }
        }

        stage('Preflight') {
            steps {
                script { env.RUN_STAGE = 'Preflight' }
                powershell '''
$ErrorActionPreference = 'Stop'
foreach ($dir in 'Assets','Packages','ProjectSettings') {
    if (!(Test-Path -LiteralPath $dir -PathType Container)) { throw "Missing directory: $dir" }
}
foreach ($file in 'Packages/manifest.json','Packages/packages-lock.json',
    'ProjectSettings/ProjectVersion.txt','ProjectSettings/EditorBuildSettings.asset',
    'ProjectSettings/ProjectSettings.asset','Assets/Editor/BuildScript.cs',
    'Assets/Tests/PlayMode/Fyp.PlayModeTests.asmdef') {
    if (!(Test-Path -LiteralPath $file -PathType Leaf)) { throw "Missing file: $file" }
}
$assembly = Get-Content Assets/Tests/PlayMode/Fyp.PlayModeTests.asmdef -Raw | ConvertFrom-Json
if ($assembly.name -ne 'Fyp.PlayModeTests') { throw 'Unexpected PlayMode assembly name.' }
$head = git rev-parse HEAD
if ($LASTEXITCODE -ne 0 -or $head -ne $env:GIT_COMMIT -or $head -notmatch '^[0-9a-f]{40}$') {
    throw 'Checkout revision does not match Git HEAD.'
}
Write-Output "Preflight revision verified: $head"
if (!(Test-Path -LiteralPath $env:UNITY_EXE -PathType Leaf)) {
    throw 'Unity.exe not found.'
}
$version = Get-Content -LiteralPath 'ProjectSettings/ProjectVersion.txt'
if ($version -notcontains 'm_EditorVersion: 6000.0.79f1') {
    throw 'Project must use Unity 6000.0.79f1.'
}
if (Test-Path -LiteralPath $env:CI_BUILD_OUTPUT) {
    throw 'Build output already exists. Start a new build instead of reusing output.'
}
Write-Output "Commit: $env:GIT_COMMIT"
Write-Output "Output: $env:CI_BUILD_OUTPUT"
'''
            }
        }

        stage('PlayMode Tests') {
            steps {
                script { env.RUN_STAGE = 'PlayMode Tests' }
                bat '''
@echo off
if exist "TestResults\\CI-%BUILD_NUMBER%" (
    echo ERROR: Test output already exists. Start a new build.
    exit /b 1
)
mkdir "TestResults\\CI-%BUILD_NUMBER%"
"%UNITY_EXE%" -batchmode -projectPath "%WORKSPACE%" -runTests -testPlatform PlayMode -assemblyNames Fyp.PlayModeTests -testResults "%WORKSPACE%\\TestResults\\CI-%BUILD_NUMBER%\\playmode.xml" -logFile "%WORKSPACE%\\unity-tests-%BUILD_NUMBER%.log"
set "UNITY_EXIT_CODE=%ERRORLEVEL%"
echo Unity test exit code: %UNITY_EXIT_CODE%
exit /b %UNITY_EXIT_CODE%
'''
            }
        }

        stage('Verify Test Results') {
            steps {
                script { env.RUN_STAGE = 'Verify Test Results' }
                powershell '''
$ErrorActionPreference = 'Stop'
$reportPath = Join-Path $env:WORKSPACE "TestResults/CI-$env:BUILD_NUMBER/playmode.xml"
if (!(Test-Path -LiteralPath $reportPath)) { throw 'Unity test report is missing.' }
[xml]$report = Get-Content -LiteralPath $reportPath -Raw
$root = $report.DocumentElement
$cases = @($report.SelectNodes('//test-case'))
$expected = @(
    'InitialSaveDoesNotShowNotification',
    'ActivationShowsNotification',
    'NotificationHidesAfterTwoSeconds',
    'NewCheckpointRestartsDisplayTimer',
    'StayingInsideDoesNotRepeatNotification'
)
foreach ($name in $expected) {
    $match = @($cases | Where-Object { $_.GetAttribute('name') -eq $name })
    if ($match.Count -ne 1 -or $match[0].GetAttribute('result') -ne 'Passed') {
        throw "Required test missing or not passed: $name"
    }
}
if ($root.Name -ne 'test-run' -or $root.GetAttribute('result') -ne 'Passed' -or $cases.Count -eq 0) {
    throw 'Unity test run did not pass.'
}
$notPassed = @($cases | Where-Object { $_.GetAttribute('result') -ne 'Passed' })
if ($notPassed.Count -gt 0) { throw 'Test run contains failed, skipped or inconclusive tests.' }
Write-Output "PlayMode quality gate passed: $($cases.Count) tests passed."
'''
            }
        }

        stage('Build Windows64') {
            steps {
                script { env.RUN_STAGE = 'Build Windows64' }
                bat '''
@echo off
"%UNITY_EXE%" -batchmode -quit -buildTarget Win64 -projectPath "%WORKSPACE%" -executeMethod Fyp.CI.BuildScript.BuildWindows64 -logFile "%WORKSPACE%\\unity-build-%BUILD_NUMBER%.log"
set "UNITY_EXIT_CODE=%ERRORLEVEL%"
echo Unity exit code: %UNITY_EXIT_CODE%
exit /b %UNITY_EXIT_CODE%
'''
            }
        }

        stage('Package Player') {
            steps {
                script { env.RUN_STAGE = 'Package Player' }
                powershell '''
$ErrorActionPreference = 'Stop'
foreach ($required in @('SuperFinalFuse.exe', 'SuperFinalFuse_Data', 'UnityPlayer.dll', 'build-info.json')) {
    if (!(Test-Path -LiteralPath (Join-Path $env:CI_BUILD_OUTPUT $required))) {
        throw "Missing build output: $required"
    }
}
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = Join-Path $env:WORKSPACE "Builds/CI-$env:BUILD_NUMBER/SuperFinalFuse-Windows64-$env:BUILD_NUMBER.zip"
[System.IO.Compression.ZipFile]::CreateFromDirectory($env:CI_BUILD_OUTPUT, $zip)
Write-Output "Packaged complete Player directory: $zip"
'''
                archiveArtifacts artifacts: "Builds/CI-${env.BUILD_NUMBER}/*.zip", fingerprint: true
            }
        }
    }

    post {
        always {
            script { env.RUN_STAGE = currentBuild.currentResult == 'SUCCESS' ? 'Archive logs' : env.RUN_STAGE }
            archiveArtifacts artifacts: "unity-build-${env.BUILD_NUMBER}.log", allowEmptyArchive: true
            archiveArtifacts artifacts: "unity-tests-${env.BUILD_NUMBER}.log,TestResults/CI-${env.BUILD_NUMBER}/*.xml", allowEmptyArchive: true
        }
        cleanup {
            script {
                env.RUN_RESULT = currentBuild.currentResult
                env.RUN_CAUSES = currentBuild.getBuildCauses().collect { it._class }.join(',')
                env.ELAPSED_MS = currentBuild.duration.toString()
            }
            powershell '''
$ErrorActionPreference = 'Stop'
$n = $env:BUILD_NUMBER
$summary = [ordered]@{
    buildNumber = $n
    commit = $env:GIT_COMMIT
    triggerClasses = $env:RUN_CAUSES
    resultBeforeSummaryArchive = $env:RUN_RESULT
    elapsedBeforeSummaryMs = [long]$env:ELAPSED_MS
    failedStage = $null
    failureDetail = $null
    console = "$($env:BUILD_URL)console"
    tests = $null
    unityBuildSeconds = $null
    zipBytes = $null
}
if ($env:RUN_RESULT -ne 'SUCCESS') {
    $summary.failedStage = $env:RUN_STAGE
    $summary.failureDetail = 'See the first error in the linked Jenkins console.'
}
$xml = "TestResults/CI-$n/playmode.xml"
if (Test-Path -LiteralPath $xml) {
    try {
        [xml]$report = Get-Content -LiteralPath $xml -Raw -Encoding UTF8
        $root = $report.DocumentElement
        $bad = @($report.SelectNodes('//test-case') | Where-Object { $_.result -ne 'Passed' } | ForEach-Object { $_.name })
        $summary.tests = [ordered]@{total=[int]$root.total; passed=[int]$root.passed;
            failed=[int]$root.failed; skipped=[int]$root.skipped; nonPassing=$bad;
            seconds=[double]$root.duration; result=$root.result}
        if ($bad.Count -and $env:RUN_RESULT -ne 'SUCCESS') {
            $summary.failureDetail = 'Non-passing tests: ' + ($bad -join ', ')
        }
    } catch { $summary.failureDetail = "Unreadable test report: $_" }
}
$log = "unity-build-$n.log"
if (Test-Path -LiteralPath $log) {
    $line = Select-String -LiteralPath $log -Pattern 'CI build result: .*duration: ([0-9:.]+)' | Select-Object -Last 1
    if ($line) { $summary.unityBuildSeconds = [TimeSpan]::Parse($line.Matches[0].Groups[1].Value,[cultureinfo]::InvariantCulture).TotalSeconds }
}
$zip = "Builds/CI-$n/SuperFinalFuse-Windows64-$n.zip"
if (Test-Path -LiteralPath $zip -PathType Leaf) { $summary.zipBytes = (Get-Item -LiteralPath $zip).Length }
$summary | ConvertTo-Json -Depth 5 | Set-Content -Encoding UTF8 "build-summary-$n.json"
'''
            archiveArtifacts artifacts: "build-summary-${env.BUILD_NUMBER}.json"
        }
    }
}
