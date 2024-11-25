# Created an appsettings.json file with the following content

```C#
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=3308;Database=kartverket_tables;User=root;Password=passord123;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "Kestrel": {
    "RequestEncoding": "utf-8",
    "ResponseEncoding": "utf-8"
  },
  "ApiSettings": {
    "KommuneInfoApiBaseUrl": "https://api.kartverket.no/kommuneinfo/v1/punkt",
    "StedsnavnApiBaseUrl": "https://api.kartverket.no/stedsnavn/v1"
  },
  "AllowedHosts": "*"
}


# Description:

##ConnectionStrings
•	DefaultConnection: Contains the database connection string used to connect to the MySQL database.

##Logging
•	LogLevel: Determines the logging levels for different parts of the application.
•	Default: Sets the default logging level.
•	Microsoft.AspNetCore: Sets the logging level specifically for ASP.NET Core components.

##Kestrel
•	RequestEncoding: Specifies the encoding for incoming requests.
•	ResponseEncoding: Specifies the encoding for outgoing responses.

##ApiSettings
•	KommuneInfoApiBaseUrl: Base URL for the KommuneInfo API.
•	StedsnavnApiBaseUrl: Base URL for the Stedsnavn API.

##AllowedHosts
•	AllowedHosts: Specifies the allowed hosts for the application. The wildcard * allows all hosts.


