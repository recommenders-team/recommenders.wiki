# Recommenders Test Strategy

There are 3 types of tests:
- unit tests are triggered by PR
- smoke - nightly
- integration - nightly 

There are 3 environments:
- CPU
- GPU
- Spark
> 
A script, generate_conda_file.py is used to create conda environments for test use. It will create a base cpu environment or gpu along with other combinations. reco_base is the basic, cpu environment. For example:
> 
```
  conda_env = "reco_base"
  if args.gpu and args.pyspark:
        conda_env = "reco_full"
    elif args.gpu:
        conda_env = "reco_gpu"
    elif args.pyspark:
        conda_env = "reco_pyspark"
```
> 
The environment is dynamically generated during the test run.
> 


## Existing Test List

|Num|Tests|Branch|Initiated|Type|Compute|
|--|--|--|--|--|--|
|1.|unit_tests<br/>unit_tests_win|master|PR|unit|cpu|
|2.|unit_tests_staging<br/>unit_tests_staging_win|staging|PR|unit|cpu|
|3.|gpu_unit_tests<br/>gpu_unit_tests_win|master|PR|unit|gpu|
|4.|gpu_unit_tests_staging<br/>gpu_unit_tests_staging_win|staging|PR|unit|gpu| 
|5.|nightly_cpu<br/>nightly_win|master|nightly|smoke and integration|cpu|
|6.|nightly_staging<br/>nightly_staging_win|staging|nightly|smoke and integration|cpu|
|7.|nightly_gpu<br/>nightly_gpu_win|master|nightly|smoke and integration|gpu|
|8.|nightly_gpu_staging<br/>nightly_gpu_staging_win|staging|nightly|smoke and integration|gpu|
|9.|nightly_spark<br/>nightly_spark_win|master|nightly|smoke and integration|spark|
|10.|nightly_spark_staging<br/>nightly_spark_staging_win|staging|nightly|smoke and integration|spark|
|11.|spark_unit_tests<br/>spark_unit_tests_win|master|PR|unit|spark|
|12.|spark_unit_test_staging<br/>spark_unit_test_staging_win|staging|PR|unit|spark|
|13.|notebooks_unit_tests<br/>notebooks_unit_tests_win|master|PR|notebooks|cpu|
|14.|notebooks_unit_tests_staging<br/>notebooks_unit_tests_staging_win|staging|PR|notebooks|cpu|
|15.|notebooks_gpu_unit_tests<br/>notebooks_gpu_unit_tests_win|master|PR|notebooks|gpu|
|16.|notebooks_gpu_unit_tests_staging<br/>notebooks_gpu_unit_tests_staging_win|staging|PR|notebooks|gpu|
|17.|notebooks_spark_unit_tests<br/>notebooks_spark_unit_tests_win|master|PR|notebooks|spark|
|18.|notebooks_spark_unit_tests_staging<br/>notebooks_spark_unit_tests_staging_win|staging|PR|notebooks|spark|
|19.|Recommenders<br/>repo stats<br/>|||||

Updates:
As of May 2019, the DevOps pipelines for Recommenders is private.  There were 19 original pipelines for linux tests and now 19 additional pipelines were added to execute tests on Windows. That's a total of 83 pipelines. There are two pipelines for each test, one triggered by master PRs and one triggered by staging PRs.

Plans:
1. In the new test strategy, the master and staging pipelines are combined into one pipeline that can be triggered by either master or staging.
2. DevOps templates are being created to abstract common info in the pipelines and to simplify maintenance.

## AzureML Test Info

|Existing<br/>Tests|New<br/>Pipeline|Initiated|Test<br/>Type|Compute|AMLCompute<br/>clustername|Experiment|VM|Nodes|
|--|--|--|--|--|--|--|--|--|
|unit_tests<br/>unit_tests_win|unit_tests |PR|unit|cpu|reco-cpu-test|cpu_unit_tests|standard_nc6_v3|0..4|
|unit_tests_staging<br/>unit_tests_staging_win|unit_tests |PR|unit|cpu|reco-cpu-test|cpu_unit_tests|standard_d3_v2|0..4|
|gpu_unit_tests<br/>gpu_unit_tests_win|gpu_unit_tests |PR|unit|gpu|reco-gpu-test|gpu_unit_tests|standard_nc6_v2|0..4|
|gpu_unit_tests_staging<br/>gpu_unit_tests_staging_win|gpu_unit_tests|PR|unit|gpu|reco-gpu-test|gpu_unit_tests|standard_nc6_v2 |0..4|
|nightly<br/>nightly_win|nightly_cpu_tests |nightly|smoke and integration|cpu|reco-nightly-cpu|nightly_smoke_cpu<br/>nightly_integration_cpu|standard_d3_v2|0..4|
|nightly_gpu<br/>nightly_gpu_win|nightly_gpu_tests |nightly|smoke and integration|gpu|reco-nightly-gpu|nightly_smoke_gpu<br/>nightly_integration_gpu|standard_nc6_v2|0..4|
|nightly_spark|nightly_spark_tests |nightly|smoke and spark|cpu|reco-nightly-cpu|nightly_spark_cpu|standard_d3_v2|0..4|
|notebooks_unit_tests|notebook_unit_tests|PR|notebooks|cpu|reco-nightly-cpu|notebooks_smoke_cpu<br/>notebooks_integration_cpu|standard_d3_v2|0..4|
|notebooks_gpu_unit_tests|notebook_gpu_unit_tests|PR|notebooks|gpu|reco-nightly-gpu|notebooks_smoke_gpu<br/>notebooks_integration_gpu|standard_nc6_v2|0..4|
|notebooks_spark_unit_tests|notebook_spark_unit_tests|PR|notebooks|cpu|reco-nightly-cpu|notebooks_spark_cpu|standard_d3_v2|0..4|
|spark_unit_tests|spark_unit_tests|PR|spark|cpu|reco-cpu-test|pyspark_unit_tests|standard_d3_v2|0..4|


*NOTE:* AMLCompute does NOT allow underscores in the name so dashes were used instead.
Notebook testing is using the reco-nightly-cpu and -gpu compute as it may not be necessary to create more computes. General usage will show if that is accurate.

## Github Badges

|Badge|Test|
|--|--|
|Linux CPU|Nightly|
|Linux GPU|Nightly GPU|
|Linux Spark|Nightly Spark|

## Status

<table>
    <tr>
        <td>New pipeline</td>
        <td>Prior pipelines</td>
         <td>which tests</td>
        <td>test markers</td>
        <td>generate_conda_file</td>
        <td>experiment</td>
        <td>AML Compute Clustername</td>
    </tr>
    <tr>
        <td rowspan=2>unit_tests</td>
        <td> unit_tests - 86 tests</td>
        <td rowspan=2>tests/unit</td>
        <td rowspan=2>not notebook and not spark and not gpu</td>
        <td rowspan=4>base</td>
        <td rowspan=2>cpu_unit_tests</td>
        <td rowspan=2>reco_cpu_test</td>
    </tr>
    <tr>
        <td> unit_tests_staging - 86 tests</td>
    </tr>
    <tr>
        <td rowspan=2>gpu_unit_tests</td>
        <td> gpu_unit_tests - 34 tests</td>
        <td rowspan=2>tests/unit</td>
        <td rowspan=2>not notebook and not spark and gpu</td>
    </tr>
    <tr>
        <td> gpu_unit_tests_staging - 34 tests</td>
    </tr>   
    