The directory that contains the script files is called the `repository` in the POSH App.

The real thing is simply a folder on the disk. When you create a new repository, you need to specify the directory path.

There are two types of repositories: `Local` and `Remote`. 

The local is just a folder, but the remote repository is a clone of the Git repository.
So when you create it, you need to specify the URL of the Git repository of origin.

## Local repository (not git initialized)
![image](https://user-images.githubusercontent.com/1011232/82455349-d0d88980-9aed-11ea-91d6-9edab0f8b037.png)

## Local repository (git initialized)
![image](https://user-images.githubusercontent.com/1011232/82455867-6f64ea80-9aee-11ea-9802-1a3c14900e04.png)

## Remote repository (= local repository (git initialized & has remote origin))
![image](https://user-images.githubusercontent.com/1011232/82455518-fa91b080-9aed-11ea-8ddf-5280011a96f6.png)
Remote repository equals local repository which is initialized as git and has remote origin config.

## Delivery scripts via Remote repository
IT Pros can delivery scripts to ops users via remote git repository.
This means that scripts can be delivered across each organizations.

POSH App has PULL features but it's not implemented PUSH feature. Please use console or a Git client of your choice. 

```
    PUSH       Git Repository        PULL
   +----> (GitHub, Bitbucket, ...) +------+
   |                                      |
   |                                      |
   |                                      v
   |
   |                          +--+       +--+       +--+
   |                          |  |       |  |       |  |
   +                        +------+   +------+   +------+
                            | Ops  |   | Ops  |   | Ops  |
  +--+                      | User |   | User |   | User |
  |  |                      +------+   +------+   +------+
+------+
|IT Pro|                          +--+          +--+
|      |                          |  |          |  |
+------+                        +------+      +------+
                                | Ops  |      | Ops  |
                                | User |      | User |
                                +------+      +------+

```

## How to change Local repository to Remote repository

Run `git init` and `git remote add origin {url}` in repository directory. 

## How to change Remote repository to Local repository

Remove `.git` folder in repository directory.