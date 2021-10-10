# Welcome to help!
## Commands List:
#### help - Help command / Commands List
***
#### github - Opens GitHub Repo
***
#### helloworld - Sample program (Shows Hello, World)
***
#### clear - Clears console
***
#### theme <white/black> - Changes theme // Custom themes coming soon
***
#### exit - Quit UnnamedCMD
***

## Help command code:
#### In commands.cs
```csharp
public static void cmdhelp()
        {
            Console.WriteLine("");
            Console.WriteLine("help - your number 1 helper");
            Console.WriteLine("---------------------------");
            Console.WriteLine("github - Open's UnnamedCMD GitHub");
            Console.WriteLine("helloworld - Showing: Hello, World!");
            Console.WriteLine("exit - Exits UnnamedCMD");
            Console.WriteLine("help - shows this msg");
            Console.WriteLine("clear - clear console");
            Console.WriteLine("theme light/black - applying console theme");
            Console.WriteLine("custom themes coming into v0.1.0-v1.0.0");
            Console.WriteLine("");
        }
```
#### In Program.cs (I added here command insert for full picture of this)
```csharp
 Console.WriteLine("Insert command (help - for help):");
            #pragma warning disable CS8600 // Converting null literal or possible null value to non-nullable type.
            string Answer = Console.ReadLine();
            #pragma warning restore CS8600 // Converting null literal or possible null value to non-nullable type.
            if (Answer == "help")
            {
                commands.cmdhelp();
                Program.cmd();
            }
```