<pre>
Firstly, create a DataLink object, example: DataLink Run = new DataLink();
Database Names: doctors,schedules,patients,appointments
Debug Commands:

First Debug Command is **CreateTables();**
 A debug command to make all tables if not yet made, this should not be accessible by the GUI.
  Example: Run.CreateTables();

Second Debug Command is **DropTables();**
 A debug command to delete all tables in the database, use cautiously, this should not be accessible by the GUI.
  Example: Run.DropTables();

Third Debug Command is **ShowTables();**
 The last debug command to show all tables and their information, this should not be accessible by the GUI.
  Example: Run.ShowTables();

Standard Commands:

First Command is **InsertData(String Database,String Values[]);**
 This command is done to insert one column into a table, it takes the name of a table (the String Database), and an array of strings which are the values                 
 you are inputting. 
  Example: String[] ValuesS = {"171","5-9" ,"5-9" ,"5-9" ,"5-9" ,"5-9" ," Away " ," Away "};
           Run.InsertData("schedules",ValuesS); 

Second Command is **SelectFind(String Database, String Argument);**
 This command is done to Find an argument in a specific table, such as DocName = 'Jeremy', It returns true if found, false if not.
 Example: System.out.println(Run.SelectFind("doctors","DocID = 173")); //prints true or false

Third/Fourth Commands are near identical, GetInfo/GetData, 
 **GetInfo(String Database,String Selection[], String Argument);**
 **GetData(String Database,String Selection[], String Argument);**
  They take the name of the Database, The names of the variables you want, and an argument and return a string when run, GetInfo returns data  
  formatted in a string with variable names, GetData just returns all the raw values with just a space between them. Arguments finding a string must put 
  the string in ' ', such as DocName = " 'Nova Scotia'  ".

   Example: String Results = Run.GetInfo("doctors",Values3,"DocID < 200");
            System.out.println(Results); 
   Output:
          DocID: 171 DocName:  AAAAAAA  
          DocID: 172 DocName:  BBBBBBB  

            Results = Run.GetData("doctors",Values3,"DocID < 200");
            System.out.println(Results);
   Output:
          171  AAAAAAA  172  BBBBBBB 

Fifth Command is **DeleteData(String Database, String Argument);**
 This command finds all entities matching the argument in the specific table, and then deletes it, string finding requires the string enclosed in ''.
  Example: Run.DeleteData("doctors","DocID = 172"); This deletes the Doctor Entity starting with DocID 172, leaving only DocID: 171 DocName:  AAAAAAA 

Final Command is **ModifyData(String Database, String SetArgument,String WhereArgument);**
  SQL format: //String Command = "UPDATE doctors SET DocName = 'Nova Scotia' WHERE DocID = 171"; SQL example,
  This Command takes a table, takes an argument for what the values must become, and then an argument for what values will become that. Arguments finding a 
  string must put the string in ' '.
   Example: Run.ModifyData("doctors","DocName = 'Nova Scotia' ","DocID = 171");
    
   End Result: 
    doctors Table:
    171       Nova Scotia   

</pre>

