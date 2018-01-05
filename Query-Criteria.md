Default query critiera: 

The default Criteria class adds query options for IsActive, and datetime between CreatedAt. 

Based on DefaultEntity. 

 

Custom query criteria: 

Implement a class Inheriting from Criteria and override the GetExpression() method. Use the FilterBuilder to add expressions to the linq tree. 