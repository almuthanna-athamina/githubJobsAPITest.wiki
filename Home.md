# GitHub Jobs API Test
## Description
I have used the Cucumber framework with Ruby because it is the easiest to install and run. The tests all exist in one feature file.

## Running The Tests
1. To run the tests please follow the below instructions:
1. Clone the project
1. Run `bundle install`
1. Run `cucumber -f html -o Results.html -f progress` (you can change this command depending on what format you want the output to be in)
1. An HTML report will be generated in the root folder which contains all the test results

**Note:** you need to have Ruby and Bundler on your machine

## Issues Found
While writing the tests I have noticed the following issues:
1. Lat and Long filters are not effective: when I entered New York as the location it returns several available jobs, but when I entered the lat and long of New York it did not return any jobs, which was inconsistent behavior
1. Filtering using the "full_time" filter is not effective: entering "false" in the "full_time" filter returns full time jobs
1. Markdown parameter: the markdown parameter does return the correct results if set to "false" (it returns the response as markdown)