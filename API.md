# API

```python 
import pyswrve
s = pyswrve.API()
```

pyswrve.API = pyswrve.api.SwrveSession, it imported as API in __init_.py. 

It's core class for working with Swrve Export API

## Init 

On object creation you can set few params 

```
s = pyswrve.API(api_key=None, personal_key=None, history=None, 
                start=None, stop=None, segment=None, section=None)
```

* api_key - See in: Swrve Dashboard - Setup - Integration Settings - App Information

* personal_key - See in: Swrve - Setup - Integration Settings - Your personal key is

Thoose two params are required if you didn't save them to conf file

* history - from today back to 'history'. Example: today 2015-05-28, history=2 => since 2015-05-27 up to 2015-05-28 (data for today date will be partial)

* start & stop - dates since 'start' up to 'stop'

* segment - segment from Swrve Dashboard - Setup - Segments. If you set segment all collected data will be for this segment only. Want to 'delete' segment param at grub data for all users? That's easy, set segment=None. 

Read more about history, start/stop & segment in [Swrve Export API docs](http://docs.swrve.com/developer-documentation/api-guides/non-client-apis/38838468/#KPI_Export).

## Config file