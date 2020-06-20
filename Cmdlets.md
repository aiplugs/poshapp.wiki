## Write-Output

Write to result view (List, Detail, Singleton)

## Write-Host

Write to log panel by white color.

```pwsh
param (

[string]
$Message = "World"

)

Write-Host "Hello, $($Message)!"
```

![image](https://user-images.githubusercontent.com/1011232/85203514-43d15c00-b349-11ea-97f3-ce00a8a45f61.png)

## Write-Error

Open as modal.

```pwsh
param (

[string]
$Message = "World"

)

Write-Error "Hello, $($Message)!"
```

![image](https://user-images.githubusercontent.com/1011232/85203586-c3f7c180-b349-11ea-8a8f-7d9e5ac3189d.png)

## Write-Warning

Write to log panel by orange color.

```pwsh
param (

[string]
$Message = "World"

)

Write-Warning "Hello, $($Message)!"
```

![image](https://user-images.githubusercontent.com/1011232/85203661-34064780-b34a-11ea-9227-5f2c0c886dde.png)

## Write-Progress

```pwsh
$activity = "Progress bar sample"
 
$status = "Status"
 
for($cnt = 0; $cnt -le 100; $cnt++)
{
    Write-Progress $activity $status -PercentComplete $cnt -CurrentOperation "$cnt %"
 
    Start-Sleep -Milliseconds 50
}
```

![progress](https://user-images.githubusercontent.com/1011232/85203872-70867300-b34b-11ea-8300-769487132884.gif)
