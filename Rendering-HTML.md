Detail script and Singleton script can render HTML.

```pwsh
@"
<!-- poshapp:100%x86 -->
<h1>Hello, HTML</h1>
"@
```
![image](https://user-images.githubusercontent.com/1011232/100517455-f5fd3180-31cd-11eb-898a-20d2c606270b.png)

Prefix `<!-- poshapp:widthxheight -->` comment is needed for redendering HTML.

`width` and `height` allow digit for pixel or `%`.

---

When HTML has no prefix comment, poshapp render text as normal string.

```pwsh
@"
<h1>Hello, HTML</h1>
"@
```
 
![image](https://user-images.githubusercontent.com/1011232/100517544-8471b300-31ce-11eb-9000-b3cf2e14e436.png)


