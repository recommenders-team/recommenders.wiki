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

|Tests|Branch|Initiated|type|compute|
|--|--|--|--|--|
|1. gpu_unit_tests|master|PR|unit|gpu|
|2. gpu_unit_tests_staging|staging|PR|unit|gpu| 
|3. nightly|master|nightly|smoke and integration|cpu|
|4. nightly_gpu|master|nightly|smoke and integration|gpu|
|5. nightly_spark|master|nightly|smoke and integration|spark|
|6. nightly_spark_staging|staging|nightly|smoke and integration|spark|
|7. nightly_staging|staging|nightly|smoke and integration|cpu|
|8. notebooks_gpu_unit_tests|master|PR|notebooks|gpu|
|9. notebooks_gpu_unit_tests_staging|staging|PR|notebooks|gpu|
|10. notebooks_spark_unit_tests|master|PR|notebooks|spark|
|11. notebooks_spark_unit_tests_staging|staging|PR|notebooks|spark|
|12. notebooks_unit_tests|master|PR|notebooks|cpu|
|13. notebooks_unit_tests_staging|staging|PR|notebooks|cpu|
|14. spark_unit_tests|master|PR|unit|spark|
|15. spark_unit_test_staging|staging|PR|unit|spark|
|16. unit_tests|master|PR|unit|cpu|
|17. unit_tests_staging|staging|PR|unit|cpu|

