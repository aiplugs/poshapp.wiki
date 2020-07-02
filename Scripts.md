POSH App has four script types.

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

### Singleton
Singleton type script can display any type data, string, number, object, and object array.

It has no required parameters. The other parameters can be added freely.

To display object array as table format, Use `-NoEnumerate` Parameter.

```pwsh
"Write String"
"String"

"Write Number"
100

"Write DateTime"
Get-Date

"Write Object"
[ordered]@{
    ORG = "aiplugs"
    APP = "poshapp"
}

"Write Array as Object"
1..3 | %{
    [ordered]@{
        Index = $_;
        Name = "Item $_";
    }
}

"Write Array as Table"
Write-Output -NoEnumerate (1..3 | %{
    [ordered]@{
        Index = $_;
        Name = "Item $_";
    }
})
```

![image](https://user-images.githubusercontent.com/1011232/84594150-36b8f680-ae8b-11ea-8813-b04891ef81c3.png)


### Detail
Detail type script has same result format of Singleton type script.

Detail type script need to declare `ValueFromPipeline` parameter.
These are mandatory for the selected object on List. The other parameters can **not** be added freely.

```pwsh
param(
	# ValueFromPipeline=$true param is required.
	[Parameter(ValueFromPipeline=$true,Mandatory=$true)]
	[PSObject]
	$InputObject
)

$InputObject
```

The differences is that Detail type script can link to List type script.

You can link the detail script to a list script on properties of the list script.

![image](https://user-images.githubusercontent.com/1011232/84596505-2c9df480-ae99-11ea-9698-6ef3898b602d.png)

![image](https://user-images.githubusercontent.com/1011232/84596547-5e16c000-ae99-11ea-961b-1ede3c29f1d2.png)

After settings link, detail button are appear on table.

![image](https://user-images.githubusercontent.com/1011232/84596612-b8178580-ae99-11ea-86cc-c0ad38a7f11d.png)


### Action

Action type script has no result view.

Action type script need to declare `ValueFromPipeline` parameter.   
And the parameter has to be a type of array.

```pwsh
param(
	# ValueFromPipeline=$true param is required.
	[Parameter(ValueFromPipeline=$true)]
	[PSObject[]]
	$InputObject
)

$file = "~/out.txt"

$InputObject | Out-File $file

if ($IsWindows) {
	# Open the file in Notepad.
	start $file
}
```

You can link the action script to a other type script on properties.

![image](https://user-images.githubusercontent.com/1011232/85202911-e2a78980-b344-11ea-991a-6364ae2f4ba3.png)

![image](https://user-images.githubusercontent.com/1011232/85203068-fc959c00-b345-11ea-80c3-f16c738edbba.png)
