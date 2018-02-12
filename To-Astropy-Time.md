### Abstract

Majority of SunPy uses the `datetime.datetime` object as its representation of time.
However using only `datetime.datetime` has merits including less precision as opposed to `astropy.time` which supports much higher precision representations of time such as leap seconds. `astropy.time` also supports time formats e.g. TAI time which can not be done using `datetime.datetime`. Hence switching to `astropy.time` is required in order to support such additional features.


The SunPy net module involves a lot of work using the `sunpy.time.parse_time` function. Hence transition to `astropy.time` will not only involve redesign to `astropy.time.Time` but also update to the modules under sunpy.net using `sunpy.time.parse_time`.

### Milestones

The project thus can be divided into two parts.

* Redesigning of the `sunpy.time.parse_time` to `astropy.time.Time` and working on increasing the test coverage.
* Updating sunpy.net modules and writing a clear documentation about the newly designed function.


### Detailed Description



### Timeline





