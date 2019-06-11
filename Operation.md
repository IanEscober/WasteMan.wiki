## MQTT 
### Topics
The app only subscribes to the following topics specified in `src\WasteMan.Web.Api\appsettings.Development.json`. Data from the client/broker publishing to these topics are immediately processed and sent to the client. Correct payload formats must be published in order to properly process the data.
```json
"Topics": [
      "GarbageBin/1/UltraGyro",
      "GarbageBin/1/GPS",
      "GarbageBin/2/UltraGyro",
      "GarbageBin/2/GPS",
      "GarbageBin/3/UltraGyro",
      "GarbageBin/3/GPS",
      "GarbageBin/4/UltraGyro",
      "GarbageBin/4/GPS",
      "GarbageBin/5/UltraGyro",
      "GarbageBin/5/GPS",
      "GarbageBin/6/UltraGyro",
      "GarbageBin/6/GPS",
      "GarbageBin/7/UltraGyro",
      "GarbageBin/7/GPS",
      "GarbageBin/8/UltraGyro",
      "GarbageBin/8/GPS"
]
```
### Payload Format
- `GarbageBin/n/UltraGyro` - {0 - 100.1},{LidState} e.g. Closed, Open, Overflow, and Partial
  - `34,Closed`
  - `0,Open`
  - `100.1,Overflow`
  - `43,Partial`
- `GarbageBin/n/GPS` - {Latitude},{Longitude}
  - `14.2645435,12.615645`
  - `14.2242346,12.548145`
  - `14.2141241,12.745245`

## Endpoints
### Garbage Bin 
- `https://{host}:{port}/api/garbagebin` - Get latest garbage bins from cache.
  - `https://localhost:5000/api/garbagebin`
- `https://{host}:{port}/api/garbagebin/{yyyy-mm-dd}` - Get stored garbage bins on a specified date from db. 
  - `https://localhost:5000/api/garbagebin/2019-04-02`
### Result
- `https://{host}:{port}/api/result/{a-y}` - Execute algorithm on a specified starting point.
  - `https://localhost:5000/api/result/a`
- `https://{host}:{port}/api/result/{yyyy-mm-dd}` - Get stored result of a specified date from db.
  - `https://localhost:5000/api/result/2019-04-02`