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

On object creation you can mannually set keys
```python
s = pyswrve.API(api_key=key1, personal_key=key2)
```
If you don't want to do it every time as you use pyswrve just save them to config file.
```python
s = pyswrve.API(api_key=key1, personal_key=key2)
s.save_defaults()
```
After this in your $HOME will be created .pyswrve (like /home/user/.pyswrve) ini config file and you are able don't manually set keys on object creation 
```python
s = pyswrve.API()
# ready to work out of box! 
```

By default api and personal keys saves to [defaults] section. But if you need to work with few projects uses Swrve, you can switches between section with 'section' param. 

```python
s = pyswrve.API(api_key=key1, personal_key=key2, section='OtherVersion')
s.save_defaults()
...
s = pyswrve.API()  # will load params from [defaults] if they exists
...
s = pyswrve.API(section='OtherVersion')  # will load params from [OtherVersion] section 
```

## Set params 

### set_param 
This method allow to you set every param manually
```
s.set_param('param', 'value')
...
# Example
s.set_param('segment', 'Japan Users')
# or
s.set_param('currency', 'USD')
```

### set_dates
This method allow to you quick & easy set dates
```
s.set_dates(start='2015-01-31', stop='2015-03-31') 
# Data will grub since Jan 31 2015 up to Mar 31 2015
```
Other way - set period ('day', 'week', 'month', 'year') and period_count
```
# Today is 2015-05-28
s.set_dates(period='week', period_count=2)
# Will set dates for last to weeks: since 2015-05-13 up to 2015-05-27
'''
If you set period, today date specially not include, because it contain partial data. But if you need today you can use set_dates. 

## KPI

TODO