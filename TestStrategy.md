# Recommenders Test Strategy

There are 3 types of tests:
- unit tests are triggered by PR
- smoke - nightly
- integration - nightly 

There are 3 environments:
- CPU
- GPU
- Spark

## Existing Test List

|Tests|Branch|Initiated|Type|Compute|
|--|--|--|--|--|
|unit_tests<br/>unit_tests_win|master|PR|unit|cpu|
|unit_tests_staging<br/>unit_tests_staging_win|staging|PR|unit|cpu|
|gpu_unit_tests<br/>gpu_unit_tests_win|master|PR|unit|gpu|
|gpu_unit_tests_staging<br/>gpu_unit_tests_staging_win|staging|PR|unit|gpu| 
|nightly<br/>nightly_win|master|nightly|smoke and integration|cpu|
|nightly_gpu<br/>nightly_gpu_win|master|nightly|smoke and integration|gpu|
|nightly_spark<br/>nightly_spark_win|master|nightly|smoke and integration|spark|
|nightly_spark_staging<br/>nightly_spark_staging_win|staging|nightly|smoke and integration|spark|
|nightly_staging<br/>nightly_staging_win|staging|nightly|smoke and integration|cpu|
|nightly_master<br/>nightly_staging_win|master|nightly|smoke and integration|cpu|
|nightly_gpu_staging<br/>nightly_gpu_staging_win|staging|nightly|smoke and integration|gpu|
|notebooks_gpu_unit_tests<br/>notebooks_gpu_unit_tests_win|master|PR|notebooks|gpu|
|notebooks_gpu_unit_tests_staging<br/>notebooks_gpu_unit_tests_staging_win|staging|PR|notebooks|gpu|
|notebooks_spark_unit_tests<br/>notebooks_spark_unit_tests_win|master|PR|notebooks|spark|
|notebooks_spark_unit_tests_staging<br/>notebooks_spark_unit_tests_staging_win|staging|PR|notebooks|spark|
|notebooks_unit_tests<br/>notebooks_unit_tests_win|master|PR|notebooks|cpu|
|notebooks_unit_tests_staging<br/>notebooks_unit_tests_staging_win|staging|PR|notebooks|cpu|
|spark_unit_tests<br/>spark_unit_tests_win|master|PR|unit|spark|
|spark_unit_test_staging<br/>spark_unit_test_staging_win|staging|PR|unit|spark|


