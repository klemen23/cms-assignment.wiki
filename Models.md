# Document Models


### Article

```javascript
{
   title       : String;
   body        : String;
   image URL   : String;
   author      : String;
   dateCreated : {type:Date, default: Date.now },
   tags        : [String]  
}
``` 
### Project

```javascript
{
   title       : String;
   body        : String;
   image URL   : String;
   status      : { type:Bollean, default:false }
   author      : String;
   dateCreated : {type:Date, default: Date.now },
   tags        : [String]  
}
```