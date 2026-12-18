To support a .skip marker file that ignores a folder and all of its nested subfolders, embed .skip files into the assembly and filter out any .sql scripts whose namespace shares a prefix with a .skip marker.



1\. Project Folder Example



Drop an empty .skip file (or skip.txt) into any folder you want DbUp to ignore:

Show Code

Download diagram SVG



2\. Update .csproj



Include .skip files as embedded resources alongside your .sql scripts:

xml

<ItemGroup>

&#x20; <EmbeddedResource Include="Scripts\\\*\*\\\*.sql" />

&#x20; <EmbeddedResource Include="Scripts\\\*\*\\.skip" />

</ItemGroup>

Use code with caution.

(Note: When MSBuild embeds Scripts\\Migrations\\Sprint02\\.skip, its resource name becomes YourApp.DatabaseMigrator.Scripts.Migrations.Sprint02..skip. Stripping ..skip gives the exact namespace prefix YourApp.DatabaseMigrator.Scripts.Migrations.Sprint02. shared by that folder and all its children.)



3\. Updated Program.cs (C# 14)



Discover all .skip markers in the assembly at startup, extract their folder namespace prefixes, and exclude matching scripts from both upgraders:

csharp

using System.Reflection;

using DbUp;

using DbUp.Helpers;



var connectionString = args.FirstOrDefault() 

&#x20;   ?? Environment.GetEnvironmentVariable("DB\_CONNECTION\_STRING");



if (string.IsNullOrWhiteSpace(connectionString))

{

&#x20;   Console.Error.WriteLine("Error: Connection string must be provided.");

&#x20;   return -1;

}



EnsureDatabase.For.SqlDatabase(connectionString);



var assembly = Assembly.GetExecutingAssembly();



// Find all embedded .skip markers and extract their folder namespace prefixes

// e.g. "YourApp.DatabaseMigrator.Scripts.Migrations.Sprint02..skip" -> "YourApp.DatabaseMigrator.Scripts.Migrations.Sprint02."

var skippedPrefixes = assembly.GetManifestResourceNames()

&#x20;   .Where(name => name.EndsWith("..skip", StringComparison.OrdinalIgnoreCase))

&#x20;   .Select(name => name\[..^5]) // Removes ".skip", leaving the trailing dot of the folder namespace

&#x20;   .ToArray();



if (skippedPrefixes.Length > 0)

{

&#x20;   Console.ForegroundColor = ConsoleColor.Yellow;

&#x20;   Console.WriteLine("Skipping folders:");

&#x20;   foreach (var prefix in skippedPrefixes)

&#x20;   {

&#x20;       Console.WriteLine($"  - {prefix}\*");

&#x20;   }

&#x20;   Console.ResetColor();

}



bool ShouldRunScript(string scriptName, string requiredSegment) =>

&#x20;   scriptName.Contains(requiredSegment, StringComparison.OrdinalIgnoreCase) \&\&

&#x20;   !skippedPrefixes.Any(prefix => scriptName.StartsWith(prefix, StringComparison.OrdinalIgnoreCase));



// 1. Run one-time migrations (logged in dbo.SchemaVersions)

var migrationUpgrader = DeployChanges.To

&#x20;   .SqlDatabase(connectionString)

&#x20;   .WithScriptsEmbeddedInAssembly(

&#x20;       assembly,

&#x20;       scriptName => ShouldRunScript(scriptName, ".Scripts.Migrations."))

&#x20;   .WithTransactionPerScript()

&#x20;   .LogToConsole()

&#x20;   .Build();



var migrationResult = migrationUpgrader.PerformUpgrade();



if (!migrationResult.Successful)

{

&#x20;   Console.ForegroundColor = ConsoleColor.Red;

&#x20;   Console.Error.WriteLine($"Migration failed: {migrationResult.Error}");

&#x20;   Console.ResetColor();

&#x20;   return -1;

}



// 2. Run repeatable scripts every release

var repeatableUpgrader = DeployChanges.To

&#x20;   .SqlDatabase(connectionString)

&#x20;   .WithScriptsEmbeddedInAssembly(

&#x20;       assembly,

&#x20;       scriptName => ShouldRunScript(scriptName, ".Scripts.Repeatable."))

&#x20;   .JournalTo(new NullJournal())

&#x20;   .WithTransactionPerScript()

&#x20;   .LogToConsole()

&#x20;   .Build();



var repeatableResult = repeatableUpgrader.PerformUpgrade();



if (!repeatableResult.Successful)

{

&#x20;   Console.ForegroundColor = ConsoleColor.Red;

&#x20;   Console.Error.WriteLine($"Repeatable script failed: {repeatableResult.Error}");

&#x20;   Console.ResetColor();

&#x20;   return -1;

}



Console.ForegroundColor = ConsoleColor.Green;

Console.WriteLine("All migrations and repeatable scripts completed successfully.");

Console.ResetColor();

return 0;

Use code with caution.



How It Works



• Prefix Matching: Because .NET embedded resource names turn directory slashes into dots (Sprint02/SubFolder/002.sql → ...Sprint02.SubFolder.002.sql), checking scriptName.StartsWith("...Sprint02.") automatically matches every script directly inside Sprint02 as well as any deeply nested child folder inside it.

• Visibility in Logs: The release log prints any skipped folder prefixes in yellow before running, giving you an audit trail in Azure DevOps showing why those scripts were bypassed.

Would you like to see how to:

Support environment-specific skip files (e.g., .skip.prod so seed test data runs in Dev/UAT but is skipped in Production)?Baseline an existing database so historical scripts are marked as applied without running?



