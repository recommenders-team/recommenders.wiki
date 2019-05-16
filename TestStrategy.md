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
|1. gpu_unit tests|master|PR|unit|gpu|
|2. gpu_unit tests_staging|staging|PR|unit|gpu| 
|3. Nightly|master|nightly|smoke and integration||
|4. Nightly gpu|master|nightly|smoke and integration|gpu|
|5. Nightly spark|master|nightly|smoke and integration|spark|
|6. nightly_spark_staging|staging|nightly|smoke and integration|spark|
|7. nightly_staging|staging|nightly|smoke and integration||
|8. notebooks_gpu_unit_tests|master|PR|notebooks|gpu|
|9. notebooks_gpu_unit_tests staging|staging|PR|notebooks|gpu|
|10. notebooks_spark unit tests|master|PR|notebooks|spark|
|11. notebooks_spark_unit_tests_staging|staging|PR|notebooks|spark|
|12. notebooks unit tests|master|PR|notebooks||
|13. notebooks_unit_tests_staging|staging|PR|notebooks||
|14. spark_unit_tests|master|PR|unit|spark|
|15. spark_unit test staging|staging|PR|unit|spark|
|16. unit tests|master|PR|unit||
|17. Unit tests staging|staging|PR|unit||

