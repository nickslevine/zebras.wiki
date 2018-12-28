# Zebras - Project Roadmap

## Objectives of zebras
- Create an enjoyable-to-use alternative to pandas in JS so that we can accomplish more of the steps of our data projects - in particular, data manipulation/cleaning and analysis - without leaving the JS ecosystem. 
- Accomplish this in a functional style
  - No dedicated dataframe class with special methods - just native JS data structures.
  - All functions accept data as an input and return an altered copy - no 'in place' mutations. 
  - All functions are curried to enable piping.
  - Leverage the existing, excellent [Ramda](https://github.com/Ramda/ramda) as much as possible.

## Roadmap

### Build out core functionality
The first priority is to build out core pandas functionality not yet present in zebras such as:
- Merge ([pandas doc](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.merge.html)) ([zebras issue](https://github.com/nickslevine/zebras/issues/5))
- GroupBy/Agg/etc. ([pandas doc](http://pandas.pydata.org/pandas-docs/stable/api.html#id39)) ([zebras issue](https://github.com/nickslevine/zebras/issues/7))
- Resampling ([pandas doc](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.asfreq.html#pandas.DataFrame.asfreq); see also [here](http://pandas.pydata.org/pandas-docs/stable/api.html#resampling)) ([zebras issue](https://github.com/nickslevine/zebras/issues/8))

### Fill in nice-to-have missing functions
The next priority is to fill in the bells and whistles, such as:
- The [full set](http://pandas.pydata.org/pandas-docs/stable/api.html#computations-descriptive-stats) of descriptive statistics functions
- I/O support for [non-csv data types](http://pandas.pydata.org/pandas-docs/stable/api.html#input-output)

### New ideas? 
Finally, what features are not present in pandas that the JS ecosystem would be particularly suited for? Ideas welcome! 


