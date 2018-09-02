# How to make 'm0' sample

## Requirement

- Windows 10
- SYN-G-GEN
- xampp (installed to c:\xampp)
> start "Appache".
  

## Step explanation

1. Copy "psgg-php-sample/reference/*.*" to  "c:\hoge" folder.
2. Run "SYN-G-GEN".
3. Select "Create a new state machine".
>　(1) Select "PHP Starter kit"<br>
>　(2) Input "Test" as state machine prefix.<br>
>　(3) Set the document folder to "C:\hoge".<br>
>　(4) Set the source folder to "C:\hoge".<br>
>　(5) Set YES to copy the manager file.<br>
>　(6) Select "Create" button.<br>
4. Check the initial Environment.
>  Double click "copy2xampp.bat"
>> the web browser shows Today's date with no error.
5. Create a new state and input 'echo "Hello!"; ' in the "init" cell.
> Convert the chart to the source file then double click "copy2xampp.bat"
>> the web browser shows "Hello!" with no error.
6. Create a new state and input the below in the "init" cell.
<pre>
$this->m_bYesNo = time() % 2 == 0;
</pre>
> Add "br_YES" and "br_NO" then create states respectively as below chart.
![chart](https://github.com/NNNIC/psgg-php-sample/raw/master/wiki/yesno-c.PNG)
7. Convert and execute.<br>
![](https://github.com/NNNIC/psgg-php-sample/raw/master/wiki/yesno-y.png) <br>
or <br>
![](https://github.com/NNNIC/psgg-php-sample/raw/master/wiki/yesno-n.png) <br>