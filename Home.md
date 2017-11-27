These scripts process CSEP result files.

The top level script is:
$./forecast_group.py

Input File:
forecast_group_report.cfg

This configuration file defines the report start and stop,
the models to report on, the test results to report on,
the report formats to produce.

The configuration file contains path to CSEP result directories,
so the scripts must be run on a system with CSEP result

When run, it produces output reports. Two example output reports are:

<pre>

maechlin printCSEP$ ./forecast_group.py
#------------- ReportType: Success -------------------
#forecastGroupName: one_day_models
#reportStartDate: 2007-08-01
#reportEndDate: 2017-03-04
#softwareVersion: v17.11.25
#currentDate: 2017-11-26
#number_of_expected_results: 7006
#number_of_found_results: 8
#resultDate,modelName,eventCount,delta1,delta2,eventCountForecast
2007-08-01,STEP_8_1_2007-fromXML,0.00000000,1.00000000,0.93010366,0.07245923
2007-08-01,ETAS_8_1_2007-fromXML,0.00000000,1.00000000,0.87827372,0.12979698
2010-03-01,STEP_3_1_2010-fromXML,0.00000000,1.00000000,0.88288809,0.12455682
2010-03-01,ETAS_3_1_2010-fromXML,0.00000000,1.00000000,0.84393600,0.16967861
2016-01-30,ETAS-fromXML,0.00000000,1.00000000,0.89310000,0.11305643
2016-01-30,ETAS-fromXML,0.00000000,1.00000000,0.89310000,0.11305643
2017-03-03,ETAS-fromXML,0.00000000,1.00000000,0.87832000,0.12974370
2017-03-03,ETAS-fromXML,0.00000000,1.00000000,0.87832000,0.12974370
#------------- ReportType: Summary -------------------
#forecastGroupName: one_day_models
#reportStartDate: 2007-08-01
#reportEndDate: 2017-03-04
#softwareVersion: v17.11.25
#currentDate: 2017-11-26
#number_of_expected_results: 7006
#Summary of Expected Results: 7006
#Initial: 0
#Parser Not Found: 0
#Dir Not Found: 6994
#File Not Found: 4
#Data Not Found: 0
#Success: 8
#Total Expected Results: 7006 Sum Of Results: 7006
</pre>
