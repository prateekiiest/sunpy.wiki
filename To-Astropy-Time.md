### Abstract

#### Mentors: @Cadair, @Nabobalis, @Punyaslok


As a research organisation, SunPy involves working with scientific data and hence precision is really fundamental for analysis of those data.

Majority of SunPy uses the `datetime.datetime` object as its representation of time.
However using only `datetime.datetime` has merits including less precision as opposed to `astropy.time` which supports much higher precision representations of time such as leap seconds. `astropy.time` also supports time formats e.g. TAI time which can not be done using `datetime.datetime`. Hence switching to `astropy.time` is required in order to support such additional features.


The SunPy net module involves a lot of work using the `sunpy.time.parse_time` function. Hence transition to `astropy.time` will not only involve redesign to `astropy.time.Time` but also update to the modules under sunpy.net using `sunpy.time.parse_time`.

### Milestones

The project thus can be divided into two parts.

* Redesigning of the `sunpy.time.parse_time` to `astropy.time.Time` and working on increasing the test coverage.
* Updating sunpy.net modules and writing a clear documentation about the newly designed function.

------------------------------------------


### Detailed Description

Currently most of the time related operations under SunPy is based on `sunpy.time.parse_time` function. Most modules under
`sunpy.net` like `vso` , `jsoc` and `helio` use `sunpy.time.parse_time`. For example using helio it may be required to collect important scientific data from their data base at different time instances. Since the function does not support additional time formats like TAI , TCB and also lacks in precision unlike `astropy.time.Time`, hence if we require really precise data within a frame of leap seconds, we can not do so.
It is therefore highly needed to develop the `sunpy.time.parse_time` function and redesign to suit into additional features of `astropy.time.Time`.

#### A quick comparison between **sunpy.time.parse_time** and **astropy.time.Time**

| Features |`sunpy.time.parse_time` |  `astropy.time.Time` |
| ------------- |:-------------:|:-----------------:|
| Time formats              |   It includes time formats provided by `datetime.datetime`. [Time format links](https://github.com/sunpy/sunpy/blob/24ac587c8754ee2fd86c1164c16dc45e7affb02d/sunpy/time/time.py#L27). It does not support time formats like Barycentric Dynamical Time(TDB), International Atomic Time(TAI) among others.| `astropy.time.Time` includes different types of time formats like TAI,TDB,TCB and TCB among others. [Time format links](https://github.com/astropy/astropy/blob/ad1b26915adbb1c360ae88eb4c2a7b0c17e577bd/astropy/time/core.py#L36)  [Issue #2155](https://github.com/sunpy/sunpy/issues/2155)|
| Level of Precision              |  It ignores leap seconds since datetime can not handle leap seconds.             | It can handle leap seconds.    [Issue Link 993](https://github.com/sunpy/sunpy/issues/993). A good thing about `astropy.time` is that it supports setting the precision from the user side, thus it has a better API as opposed to `sunpy.time.parse_time`  |
| Support for Location                |     The current module doesn't support for passing any location frame (an EarthLocation instance)`astropy.coordinates.EarthLocation` | Supports location as user input to the `astropy.Time` class. [Code Link](https://github.com/astropy/astropy/blob/ad1b26915adbb1c360ae88eb4c2a7b0c17e577bd/astropy/time/core.py#L216)

Unlike `sunpy.time.parse_time`, `astropy.Time` provides a more robust API with much more additional features like more time formats, precision to name a few.

Hence redesigning `sunpy.time.parse_time` function according to the `astropy.Time` methodology, will help the current function to evolve itself into a good API with more features.


### Proposed Solution

There are many shortcomings in `parse_time` function as discussed above which we shall overcome as part of this GSOC project. The following shows a point wise demerit of `parse_time` and its possible solution using `astropy.time.Time`

*  **Working on time strings and setting the format**
   - `parse_time` does not support any provision for different time formats like `iso`, `isot` and `fits` to name a few.
      The following code throws an error while parsing time string of `utc` format in `parse_time`.

      `from sunpy.time import parse_time
       parse_time('2011-01-01T00:10:00.000(UTC)')`

       while we can easily do so in case of `astropy.time.Time`
       > import astropy.time as r

       > x = r.Time('2011-01-01T00:10:00.000(UTC)')

       So one possible solution is to check if the given time string is of the above type. If the time string is of the
       above format '2011-01-01T00:10:00.000(UTC)' then we can define a new function , say `diff_format()`to take such
       string as input and return `astropy.time.Time` instance. Later we can make a check if the input string is of the
       above format, then we can just call the `diff_format()` function within the `parse_time`.

      >  def parse_time(time_string):

      >  if(time_string_format is not valid):
      >    call diff_format

      >  def diff_format(time_string) :
      >  return r.Time(time_string)

  -  **Setting format**

        `astropy.time.Time` has provision for setting the format from the user side. Like if the given time string is in `fits`, the user can also set the time string to own's format choice like `iso`

        > import astropy.time as r

        > x = r.Time('2011-01-01T00:10:00.000(UTC)')
        >  //  Its in `fits` format

        > x.format = 'iso' // Converting to time format `iso`

        One solution can be done as follows.
        Within the `parse_time` function we can make provision for allowing the user to set the format by calling the corresponding `Time.format` function on the input string and setting it to the user input format.

- **Setting the Scale**
If the input time string is in `utc` format,    `astropy.time.Time` can set it to other formats like `tai`,    `tdb` and other.

  > x = r.Time('2011-01-01T00:10:00.000(UTC)')
   // its in `utc` format.

  > x._set_scale('tai')  // setting it to TAI formats

  For providing such functionality in `parse_time` we can take user input for the scale and accordingly call the `set_scale` under `astropy.time` from within the `parse_time` to set the scale.



  > #### More to be ADDED -prateekiiest




### Timeline

| Time Period |  My Work Plan  |
|:-------------:|:-------------:|
|May 14 - Jun 11| Dedicate this time to knowing more about the project, work with mentors and discuss with them the desired changes to parse_time. Start working on refactoring the `parse_time` function on adding features like Time formats for TAI, TDB and others. Work on precision implementation in the current function with guidance to `astropy.time.Time.precision`. Remaining part of the time period will be dedicated to working on additional features as described by mentors.|
|Jun 11 -Jun15|  **Phase 1 Evaluation** -  Start working on the tests for the newly designed function. Apart from this, I will try to complete as much as documentation possible |
|Jun 15 - Jul 9| Once the function is set up, I will use the modified function and replace all usage of previous `parse_time` function with the newly designed one. This will require changes to most of the `sunpy.net` modules like `helio`, `vso`. Much of the code in each of these modules will need to be modified a bit in order to tune in to the newly designed function.|
|Jul 9 - Jul 13|**Phase 2 Evaluation** Will complete transition of `sunpy.net` to use `astropy.time.Time`. Cover up any remaining related issues during this time|
|Jul 13 - August 6 |Work on increasing test coverage wherever its required. Provide a more detailed documentation along with support examples for the user to correlate to.|
|August 6 - 14|**Final Week** - See to if there exist any bugs that was not addressable before. Any pending work or issues will be addressed to during this time|
