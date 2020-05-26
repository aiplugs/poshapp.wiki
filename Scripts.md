[wip]

| Type      | Listed | Description                   |
|:----------|:------:|:------------------------------|
| List      |   *    | Paging list style result page |
| Detail    |        | Detail result for a list page |
| Singleton |   *    | Standalone result page        |
| Action    |        | No page, just for action      |

## Listed Scripts
List type and Singleton type scripts are listed in sub panel on app view.

![image](https://user-images.githubusercontent.com/1011232/82873156-0ad2e100-9f6f-11ea-9dfe-56c408808eb4.png)

And, there script types has two properties for listing; `Display Name`, `Group`. When `Display Name` is empty, `Script Name` is displayed for listing. 

![image](https://user-images.githubusercontent.com/1011232/82872083-816edf00-9f6d-11ea-8995-2dfd0e6e4966.png)

## Types
### List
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

### Detail

InputObject

### Singleton

### Action

InputObject