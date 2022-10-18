## Password Changes for MySQL in XAMPP

1. Open XAMPP and Run MySQL

![2022-10-19_021927](https://user-images.githubusercontent.com/40072417/196512505-4e8b792e-5f52-4acd-8437-fc0bf84daa75.png)

2. Open XAMPP shell

![2022-10-19_021450](https://user-images.githubusercontent.com/40072417/196511713-2405fd38-d765-42b7-be8b-d7c3ea735b80.png)

3. In the XAMPP shell type in `mysqladmin.exe -u root password` and hit ENTER

![2022-10-19_022100](https://user-images.githubusercontent.com/40072417/196512775-365a38f9-87d5-4cb1-b0aa-744b5e9a3589.png)

4. Fill in your new password and confirm password

![image](https://user-images.githubusercontent.com/40072417/196513115-fb016854-2ef9-43e0-bf97-e2b66ec204b7.png)


## Configuration password to login phpMyAdmin

1. Go to XAMPP file location find phpMyAdmin file

![image](https://user-images.githubusercontent.com/40072417/196514230-81f51e06-ea8f-42b4-b24a-b67cc0ddc221.png)

2. In the phpMyAdmin file look for `config.inc.php` file

![image](https://user-images.githubusercontent.com/40072417/196514533-20a9d4a3-fac9-4181-8a35-6acd853268d5.png)

3. Right-click and open with any code editor then look for `/* Authentication type and info */` and edit the password you changed in

`$cfg['Servers'][$i]['password'] = `

![2022-10-19_023241](https://user-images.githubusercontent.com/40072417/196515161-241de186-99e1-4590-bb7b-ef61ff643776.png)

4. Save the file and Run phpMyAdmin page in browser