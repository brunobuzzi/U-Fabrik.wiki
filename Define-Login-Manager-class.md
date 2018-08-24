# Define Login Manager class
In order to login to the Web Application a **Login Manager Class** has to be defined. This class will be used by the system to get authentication and authorization.<br><br>
In most cases is class like _User_, _Person_ or other class contained in the **UML Class Diagram**.
This class has to implement a special method named [getLoginMainObjectFor:password:].<br><br>
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/define-login-manager-class-01.png)<br>
1. Define Login Manager Class
2. Define special method [getLoginMainObjectFor:password:]<br>
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/define-login-manager-class-02.png)<br>
This method is called by the Web Server to get an authenticated and authorized object to render as HTML. In this case the search is in the Global Cache for matching objects with [userName] and [password]. From the resulting list get the last element.<br>
3. Create Global Objects to get from step 2) <br>
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/define-login-manager-class-03.png)
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/define-login-manager-class-04.png)


