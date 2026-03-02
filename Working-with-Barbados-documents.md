```c#
// Create a document via the builder
var doc = new BarbadosDocument.Builder()
  .Add("age", 7)
  .Add("nickname", "velociraptor")
  .Add("favouriteFood", "spambar")
  .Build()
```