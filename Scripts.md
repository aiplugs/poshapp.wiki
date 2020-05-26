[wip]

| Type      | Show on Nav | Description                   |
|:----------|:-----------:|:------------------------------|
| List      |      *      | Paging list style result page |
| Detail    |             | Detail result for a list page |
| Singleton |      *      | Standalone result page        |
| Action    |             | No page, just for action      |

## List
Rule1:  
Page, PageSize parameters are required

Rule2:  
If you need total size, write out it first.
```pwsh
# First, write out total items count(optional)
Write-Output 100

# Next, write out items
Write-Output ( 1..10 | %{
    [ordered]@{
         Index = $_;
         Name = "Item $_"
    }
)   
```

## Detail

InputObject

## Singleton

## Action

InputObject