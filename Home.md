#System.Text.Formatting
System.Text.Formatting APIs are similar to the existing StringBuilder and TextWriter APIs. They are designed to format values into text streams and to build complex strings. But these APIs are optimized for creating text for the Web. They do formatting with minimum GC heap allocations (1/6 of allocations in some scenarios) and can format directly to UTF8 streams. This can result in significant performance wins for software that does a lot of text 

#Hello World!
```CSharp
var formatter = new StringFormatter();
formatter.Append(100); // String.ToString() is not called here, or ever
string text = formatter.ToString();
```
#Hello Web!
```CSharp
Stream stream = new MemoryStream(256);
var writer = new StreamFormatter(stream, FormattingData.InvariantUtf8);
writer.Append(100); // this writes UTF8 to the stream without creating UTF16 first
```
#This allocates 2MB
```CSharp
int numbersToWrite = 100000;

var sb = new StringBuilder(numbersToWrite);
for (int i = 0; i < numbersToWrite; i++) {
    sb.Append(i % 10);
}
var text = sb.ToString();
```

#This allocates 400KB
```CSharp
int numbersToWrite = 100000;

var sb = new StringFormatter(numbersToWrite);
for (int i = 0; i < numbersToWrite; i++) {
    sb.Append(i % 10);
}
var text = sb.ToString();
```