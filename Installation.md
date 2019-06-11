## Prerequisites
Install .NET Core SDK, MongoDB and Redis if it is not already installed:
- [.NET Core SDK](https://dotnet.microsoft.com/download) - Version 2.1 or above is needed.
- [MongoDB](https://www.mongodb.com/download-center/community) - Any version, preferably the latest.
- [Redis](https://redis.io/download) - Any version, preferably the latest.
  - For Windows: either use the [Docker Version](https://hub.docker.com/_/redis) or [this](https://github.com/microsoftarchive/redis/releases).

## Installation
1. Clone the repository or download as zip.
```console
git clone https://github.com/IanEscober/WasteMan.git
```
2. Edit the appsettings.json in `src\WasteMan.Web.Api\appsettings.json` with your values based on the prerequisites installations. A sample configuration can be found below:
```javascript
{
  "Redis": {
    "AllowAdmin": false,
    "ConnectTimeout": 5000,
    "ConnectRetry": 3,
    "Database": 0,
    "Ssl": false,
    "Hosts": [
      {
        "Host": "127.0.0.1",
        "Port": "1234"
      }
    ]
  },

  "MongoDB": {
    "ConnectionString": "mongodb://127.0.0.1:1234",
    "Database": "my_database"
  },

  "MQTTnet": {
    "CleanSession": false,
    "Credentials": {
      "Username": "my_username", //Remove this if it is not needed
      "Password": "my_password"  //Remove this if it is not needed
    },
    "Servers": {
      "Server": "my_broker_server",
      "Port": "1234"
    }
  }
}
```
3. After setting the configuration correctly, within `src\WasteMan.Web.Api` run the following command:
```console
dotnet run
```
4. The app should be running on the localhost and on a specific port e.g. `https://localhost:5000`.
