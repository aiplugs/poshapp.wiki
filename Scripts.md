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
List type script forces the result display to be in table format.

The required parameters are `Page` and `PageSize`.  
These are mandatory for the paging UI and binding. The other parameters can be added freely.

To enforce the table format, Write-Output has a rule: If the first Write-Output is a number, the value is treated as the total number of items.

```pwsh
param(
  # Can add parameters freely.
  [string]
  $FreeParam1,

  # Page parameter is required for pagination UI
  [int]
  $Page,

  # PageSize parameter is required for pagination UI
  [int]
  $PageSize
)

$items = 1..100

# First, write out total items count(optional)
Write-Output ($items | Measure-Object).Count

# Next, write out items
Write-Output ($items | select -skip ($Page * $PageSize) -first $PageSize | %{
    [ordered]@{
         Index = $_;
         Name = "Item $_"
    }
})
```
![image](https://user-images.githubusercontent.com/1011232/82883912-06fa8b00-9f7e-11ea-9057-fe94f3f37035.png)

### Detail

InputObject

### Singleton

### Action

InputObject