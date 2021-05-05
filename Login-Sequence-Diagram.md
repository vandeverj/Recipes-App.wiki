# Login Sequence Diagram

|Login Use-Case: Function Sequence|
|---|
|login(Username, Password)|
|SQLSelect=formatSQLSelect(Username, Password)|
|Record=Database.runQuery(SQLSelect)|
|Global.UserID=Record.UserID
|UserInterface.displayPage("ThankYou.html")|


![](https://raw.githubusercontent.com/vandeverj/Recipes-App/main/pics/Vandever-Jacquelyn-Exercise-4.png)