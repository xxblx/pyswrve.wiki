# API

```python 
import pyswrve
s = pyswrve.API()
```

pyswrve.API = pyswrve.api.SwrveSession, it imported as API in __init__.py. 

It's core class for working with Swrve Export API

## Contents
* [About](https://github.com/xxblx/pyswrve/wiki/API#api)
* [Init](https://github.com/xxblx/pyswrve/wiki/API#init)
* [Config file](https://github.com/xxblx/pyswrve/wiki/API#config-file)
* [Set params](https://github.com/xxblx/pyswrve/wiki/API#set-params)
  * [set_param](https://github.com/xxblx/pyswrve/wiki/API#set_param)
  * [set_dates](https://github.com/xxblx/pyswrve/wiki/API#set_dates)
* [KPI](https://github.com/xxblx/pyswrve/wiki/API#kpi)
  * [get_kpi](https://github.com/xxblx/pyswrve/wiki/API#get_kpi)
  * [get_kpi_dau](https://github.com/xxblx/pyswrve/wiki/API#get_kpi_dau)
  * [get_few_kpi](https://github.com/xxblx/pyswrve/wiki/API#get_few_kpi)
* [Events](https://github.com/xxblx/pyswrve/wiki/API#events)
  * [get_evt_lst](https://github.com/xxblx/pyswrve/wiki/API#get_evt_lst)
  * [get_payload_lst](https://github.com/xxblx/pyswrve/wiki/API#get_payload_lst)
  * [get_evt_stat](https://github.com/xxblx/pyswrve/wiki/API#get_evt_stat)
* [Items & Resources](https://github.com/xxblx/pyswrve/wiki/API#items-sales)
  * [get_item_sales](https://github.com/xxblx/pyswrve/wiki/API#get_item_sales)
  * [get_res_lst](https://github.com/xxblx/pyswrve/wiki/API#get_res_lst)
* [Segments](https://github.com/xxblx/pyswrve/wiki/API#segments)
  * [get_segment_lst](https://github.com/xxblx/pyswrve/wiki/API#get_segment_lst)

## Init 

On object creation you can set few params 

```python
s = pyswrve.API(api_key=None, personal_key=None, history=None, 
                start=None, stop=None, segment=None, section=None)
```

* api_key - See in: Swrve Dashboard - Setup - Integration Settings - App Information

* personal_key - See in: Swrve - Setup - Integration Settings - Your personal key is

Thoose two params are required if you didn't save them to conf file

* history - from today back to 'history'. Example: today 2015-05-28, history=2 => since 2015-05-27 up to 2015-05-28 (data for today date will be partial)

* start & stop - dates since 'start' up to 'stop'

* segment - segment from Swrve Dashboard - Manage - Segments. If you set segment all collected data will be for this segment only. Want to 'delete' segment param at grub data for all users? That's easy, set segment=None. 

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

If you need to load config file from not-standart place (for example, you need to load config file from another system user) use 'conf_path' param.  
```python
s = pyswrve.API(conf_path='/home/notme/.pyswrve')
```

## Set params 

### set_param 
This method allow to you set every param manually
```python
s.set_param('param', 'value')
...
# Example
s.set_param('segment', 'Japan Users')
# or
s.set_param('currency', 'USD')
```

### set_dates
This method allow to you quick & easy set dates
```python
s.set_dates(start='2015-01-31', stop='2015-03-31') 
# Data will grub since Jan 31 2015 up to Mar 31 2015
```
Other way - set period ('day', 'week', 'month', 'year') and period_count
```python
# Today is 2015-05-28
s.set_dates(period='week', period_count=2)
# Will set dates for last to weeks: since 2015-05-13 up to 2015-05-27
```
If you set period, today date specially not include, because it contain partial data. But if you need today you can use set_dates. 

All params and dates located in s.defaults. 

## KPI

!!! [Read about KPI in Swrve Docs](http://docs.swrve.com/user-documentation/analytics/37455267/) !!!

### get_kpi

Request KPI data from Swrve. 

Return list. 

```python
s.get_kpi(factor, with_date=True, currency=None, params=None, tax=None)
```
* factor - KPI factor. You can quick check factors with attribute kpi_factors 
```python
>>> s.kpi_factors
('dau', 'mau', 'dau_mau', 'new_users', 'dpu', 'conversion', 'dollar_revenue', 'currency_spent', 'currency_spent_dau', 'currency_purchased', 'currency_purchased_dau', 'currency_given', 'items_purchased', 'items_purchased_dau', 'session_count', 'avg_session_length', 'arpu_daily', 'arppu_daily', 'arpu_monthly', 'arppu_monthly', 'avg_playtime', 'day30_retention', 'day1_reengagement', 'day1_retention', 'day3_reengagement', 'day3_retention', 'day7_reengagement', 'day7_retention')
```
Some of factors are taxable. That mean distributor can get some percent of your revenue, for example [AppStore gives you 70% of revenue and get 30% to itself](https://developer.apple.com/programs/ios/distribute.html). It's normal. What factors are taxable see with kpi_taxable attribute
```python
>>> s.kpi_taxable
('dollar_revenue', 'arpu_daily', 'arppu_daily', 'arpu_monthly', 'arppu_monthly')
```

Swrve Export API returns full revenue without tax subtraction. By default method get_kpi too, but you can set tax=0.3 and method will show 0.7`*`revenue = (1 - revenue`*`0.3). 

* currency - USD, Gold, etc... any currency which you use in yours project. Some KPI needs to set currency.

* with_date - return or not date for value. If you request DAU by 2015-05-21 - 2015-05-28, if with_date == True method returns something like
```
[[D-2015-05-21, 102], [D-2015-05-22, 107], ... [D-2015-05-29, 98]]
```
D - granularity. Links to Swrve Docs posted above. See them to read about standart swrve params. 

Else if with_date == False:
```
[102, 107, 98]
```

* params 

If you don't want to use self.defaults in request for a some reasons you can set params == { 'dict with other params' }. 

### get_kpi_dau 

Same as previous (all args are same too) but every value will be divided into DAU. So you get average value for one user. 

Return list. 

Example: 
```python
s.set_param('currency', 'some_ingame_currency')
s.set_dates('2015-05-27', '2015-05-27')
s.get_kpi('currency_given')
[[u'D-2015-05-27', 2000.0]]
s.get_kpi('dau')
[[u'D-2015-05-27', 100.0]]
s.get_kpi_dau('currency_given')
[[u'D-2015-05-27', 20.0]]
# 2000 - for all users, 100 - users, 2000 / 100 = 20 - average for one user 
```

### get_few_kpi 

Get not one factor, method need list with factors.

Return list.
```python
s.get_few_kpi(factor_lst, with_date=True, per_user=False, 
              currency=None, params=None, tax=None)
```
* per_user - set what method will collect data get_kpi or get_kpi_dau 

```python
s.get_few_kpi(['dau', 'dpu', 'currency_given'])
[[u'D-2015-05-27', 100.0, 12.0, 2000.0]]

# with per_user=True every factor will be divided with DAU
s.get_few_kpi(['dau', 'dpu', 'currency_given'], per_user=True)
[[u'D-2015-05-27', 1.0, 0.12, 20.0]]
```

## Events

### get_evt_lst
This method request list of all events from swrve 
```python
s.get_evt_lst(q=None, nq=None, params=None)
```
* q - str or list with match queries 
* nq - str or list with NOT match queries 

Example:
```python
s.get_evt_lst('Send')
['SendTrain', 'SendAirPlane', 'SendCar']
s.get_evt_lst('seND', 'CAR')  # queries are not case-sensitive
['SendTrain', 'SendAirPlane']
s.get_evt_lst(['Send', 'Car'])
['SendCar']
```

### get_payload_lst
```python
s.get_payload_lst(ename, q=None, nq=None, params=None)
```
* ename - event name 
```python
s.get_payload_lst('SendCar')
['player_level', 'car_model']
```
* q & nq are similar to get_evt_lst 

### get_evt_stat
This method requests events triggering count with (or without) payload key. 

Return dict. If with payload, keys are payload's values, else key is an event name.

```python
s.get_evt_stat(ename=None, payload=None, payload_val=None, payload_sum=None, 
               with_date=True, per_user=False, params=None)
```
* ename - event's name
* payload - payload's name
* payload_val - value for selected payload
* payload_sum - aggregate (sum) values by period
```python
s.get_evt_stat('SendCar')
{'SendCar': [[u'D-2015-05-27', 5]]}
s.get_evt_stat('SendCar', 'player_level')
{'1': [[u'D-2015-05-27', 0]], '2': [[u'D-2015-05-27', 3]], '3': [[u'D-2015-05-27', 2]]}
# Key - level, value list with information about sent by player cars for every date
s.get_evt_stat('SendCar', 'player_level', '3')
{'3': [[u'D-2015-05-27', 2]]}

### ### ###
s.set_dates('2015-05-25', '2015-05-27')
s.get_evt_stat('SendCar')
{'SendCar': [[u'D-2015-05-25', 2], [u'D-2015-05-26', 7], [u'D-2015-05-27', 5]]}
s.get_evt_stat('SendCar', 'player_level', '3')
{'3': [[u'D-2015-05-25', 1], [u'D-2015-05-27', 4], [u'D-2015-05-27', 2]]}
s.get_evt_stat('SendCar', 'player_level', '3', payload_sum=True)
{'3': 7}
```

## Items Sales 

### get_item_sales
Request count of items sales operations or revenue from sales of those items.

Return dict where key is 'item name - currency'.

```python
s.get_item_sales(item=None, tag=None, currency=None, revenue=True, with_date=True, per_user=False, params=None)
```

You can set item name or tag for items group. If revenue == True method returns revenue from sales, else count of sales operations. If currency not set method returns data for all currencies. 

```python
s.get_item_sales('BlackTea')
{'BlackTea - USD': [['D-2015-05-27', 1]], 'BlackTea - RUB': [['D-2015-05-27', 50]]}
s.get_item_sales('GreenTea')
{'GreenTea - USD': [['D-2015-05-27', 2]], 'GreenTea - RUB': [['D-2015-05-27', 100]]}

s.get_item_sales(tag='Tea')
{'BlackTea - USD': [['D-2015-05-27', 1]], 'BlackTea - RUB': [['D-2015-05-27', 50]], 
'GreenTea - USD': [['D-2015-05-27', 2]], 'GreenTea - RUB': [['D-2015-05-27', 100]]}
```

### get_res_lst
Request list with all in-app resources from swrve by some dates period. 
With GET request returns list where all elements are dicts. Every dict in a one resource's details. By default method don't saves full dicts, method saves only resources uids, but you can easy set what you want to save (some key or full dict) with return_key arg. 

Return list. 
```python
s.get_res_lst(q=None, nq=None, in_keys=None, not_in_keys=None, 
              have_key=None, havent_key=None, return_key='uid', params=None)
```

* q & nq are similar to get_evt_lst.
* in_keys & not_in_keys - search (or not search) values in what keys, if not specified - search in all keys.
* have_key & havent_key - save dicts which have (or haven't) some key.
* return_key - set what key's value to save, by default 'uid'. If return_key=None will be saved full dict.

## Segments 

### get_segment_lst

```python
s.get_segment_lst(q=None, nq=None, params=None)
```
This method returns list of segments added into app in Swrve Dashboard - Manage - Segments.

Like in get_evt_lst with q and nq you can set match and not match queries. 
```python
s.get_segment_lst('level')
['Levels01-10', 'Levels11-20']
s.get_segment_lst('level', '20')
['Levels01-10']
```