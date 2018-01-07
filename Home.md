Welcome to the CoreNetLib wiki!

# Samples
There are some samples for Core Net Lib

## Chat
Solution will contain three projects: **server**, **client** and **shared library** for type to transfer. You can see this sample in source code.
### Server
1. Create project for server-side.
2. Add CoreNetLib package. [NuGet](https://www.nuget.org/packages/CoreNetLib/)
3. Define **TcpHub** in **Program** class
 ```csharp
static TcpHub hub;
```
4. Create new TcpHub, subscribe to data received event and start the hub. 
 ```csharp
hub = new TcpHub();
hub.OnDataReceived += Hub_OnDataReceived;
hub.Start();

//delay
Console.ReadKey();
```
5. In data received handler cast arg to Message type and send it back to all.
 ```csharp
var message = e.Data as Message;
hub.SendToAll(message);
```
### Client
1. Create project for client-side and add CoreNetLib package.
2. Define **NetClient** in **Program** class
 ```csharp
static NetClient client;
```
3. Create new NetClient, subscribe to data received event and connect to hub. Default port is 11000. 
 ```csharp
client = new NetClient();
client.OnDataReceived += Client_OnDataReceived;
client.Connect("127.0.0.1", 11000);
```
4. Ask user to enter the name.
 ```csharp
Console.Write("Enter username: ");
var author = Console.ReadLine();
```
5. Read the input from console and send to hub.
 ```csharp
while (true)
{
    string input = Console.ReadLine();
    client.SendAsync(new Message { Author = author, Text = input});
}
```
6. In data received handler cast arg to Message type and write to console.
```csharp
var message = e.Data as Message;
Console.WriteLine($"{message.Author} say: {message.Text}");
```
### Share lib
It is a simple class that the client and server know about.
```csharp
[Serializable]
public class Message
{
    public string Author { get; set; }
    public string Text { get; set; }
} 
```
Serializable atribute is requre cos [binnary formatter](https://msdn.microsoft.com/en-us/library/system.runtime.serialization.formatters.binary.binaryformatter(v=vs.110).aspx) is used by default.

