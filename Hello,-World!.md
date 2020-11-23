## 1. Create new repository
![Create New Repository](https://user-images.githubusercontent.com/1011232/82137636-d9626300-9854-11ea-8d24-8a6b3280ee60.png)
1. Move to repository view
2. Add new repository
3. Input repository info
    - Select `Local` repository
    - Input repository name
    - Select repository directory path
4. Create

## 2. Create new script
![Create New Script](https://user-images.githubusercontent.com/1011232/82137989-bdac8c00-9857-11ea-9319-d2588a091fdb.png)
1. Move to editor view
2. Add new script
3. Input script info
    - Select `{Repository name(created at 1.)}` 
    - Input script name.
    - Select `Singleton` script type
    - Input display name.
4. Create

![Edit Script](https://user-images.githubusercontent.com/1011232/82138364-cc487280-985a-11ea-8443-52a2f846338f.png)
1. Select `{Created script}` on sub panel
2. Write PowerShell script
    ```pwsh
    param (
    
    [string]
    $Message = "World"
    
    )
    
    "Hello, $($Message)!"
    ```
3. Save script(Ctrl-S)

## 3. Execute the script
![Execute the script](https://user-images.githubusercontent.com/1011232/82138445-850eb180-985b-11ea-88ac-64303e67c4b0.png)
1. Move to application view
2. Select `{display name(created script at 2.)}` on sub panel.
3. Input `Message` parameter
4. Run
5. Congratulations. The result is on main panel.

---
Next [Run Samples](./Run-Samples)