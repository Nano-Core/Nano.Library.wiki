Error handling for json and xml content types, results in a Error response. The object model for the response looks like this.
```csharp
public class Error
{
    public virtual string Summary { get; set; }
    public virtual string[] Errors { get; set; } = new string[0];
}
``` 
When content type is html, the request is redirected to ```home/error/```, which displays the summary and list of errors using the Error view.