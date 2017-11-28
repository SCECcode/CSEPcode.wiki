These scripts process CSEP result files.

The top level script is:
$./forecast_group.py

Input File:
forecast_group_report.cfg

This configuration file defines the report start and stop,
the models to report on, the test results to report on,
the report formats to produce.

The configuration file contains path to CSEP result directories,
so the scripts must be run on a system that has a filesystem containing CSEP results.

Comment lines are indicated pound (#) signs are commented out.

<pre>
#
# Configuration file for forecast_group.py script, used to
# processes CSEP forecast test results
#
[CSEP_FG_REPORT]
forecast_group_names = "one_day_models"
model_names = "STEP,ETAS"
test_names = "N"

#
# Define report period of interest
# start_year,month,day
# end_year,month,day
#
forecast_start_year = 2009
forecast_start_month = 11
forecast_start_day = 28
forecast_end_year = 2009
forecast_end_month = 11
forecast_end_day = 30

#
# Define Report Types
# Valid Report Types: "All,Success,Errors,Summary"
#
report_names = "Success,Summary"


[STEP]
step_ntest_result_file_path = "/Users/maechlin/PycharmProjects/CSEPcode/results"
#step_ntest_result_file_path = "/home/csep/operations/SCEC-natural-laboratory/one-day-models/results"
step_ntest_format_1_starttime = "2000-01-01"
step_ntest_format_1_endtime = "2010-03-02"
step_ntest_format_2_starttime = "2010-03-02"
step_ntest_format_2_endtime = "2020-01-01"


[ETAS]
etas_ntest_result_file_path = "/Users/maechlin/PycharmProjects/CSEPcode/results"
#etas_ntest_result_file_path = "/home/csep/operations/SCEC-natural-laboratory/one-day-models/results"
etas_ntest_format_1_starttime = "2000-01-01"
etas_ntest_format_1_endtime = "2010-03-02"
etas_ntest_format_2_starttime = "2010-03-02"
etas_ntest_format_2_endtime = "2020-01-01"
</pre>


The main program is called forecast_group.py. When it runs, it reads the cfg input file, and it produces output reports. Two example output reports are:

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
