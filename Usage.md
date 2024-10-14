# Usage

## Parameters
| Parameter       | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| `-ConfigFile`   | Specifies the path to the configuration file.                               |
| `-EnableSmtp`   | Sends the results via email using SMTP.                                     |
| `-ExclusionRules`| Excludes certain checks from the weather report. Options: `'None', 'APIHttpStatus', 'EvtViewerStatus', 'IISW3WPStatus', 'HealthStatus', 'WSPStatus', 'FailedTimerJob'`.|

### Basic Usage Example
```powershell
.\SPSWeather.ps1 -ConfigFile 'contoso-PROD.json'

### Enable Email Notifications Example
```powershell
.\SPSWeather.ps1 -ConfigFile 'contoso-PROD.json' -EnableSmtp
