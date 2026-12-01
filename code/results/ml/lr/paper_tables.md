### table_1_dataset_summary

|   n_tickets |   n_classes |   train_size |   calibration_size |   test_size |   median_ticket_length | class_imbalance              |
|------------:|------------:|-------------:|-------------------:|------------:|-----------------------:|:-----------------------------|
|       47837 |           8 |        33486 |               4784 |        9567 |                    175 | max/min = 13617/1760 (7.74x) |


### table_2_classification

| model        | setting   |   accuracy |   macro_f1 |   weighted_f1 |   parse_error_rate |   invalid_label_rate |
|:-------------|:----------|-----------:|-----------:|--------------:|-------------------:|---------------------:|
| tfidf_logreg | classical |     0.8476 |     0.8430 |        0.8476 |             0.0000 |               0.0000 |


### table_3_calibration

| model        | setting   | confidence_method   |    ece |   mean_confidence |   accuracy |
|:-------------|:----------|:--------------------|-------:|------------------:|-----------:|
| tfidf_logreg | classical | model_reported      | 0.1058 |            0.7418 |     0.8476 |


### table_4_abstention

| model        | setting   | confidence_method   | policy         |   threshold |   coverage |   deferred_rate |   accuracy_on_auto_routed |   wrong_auto_route_rate |
|:-------------|:----------|:--------------------|:---------------|------------:|-----------:|----------------:|--------------------------:|------------------------:|
| tfidf_logreg | classical | model_reported      | always_route   |    nan      |     1.0000 |          0.0000 |                    0.8476 |                  0.1524 |
| tfidf_logreg | classical | model_reported      | threshold@0.50 |      0.5000 |     0.8117 |          0.1883 |                    0.9211 |                  0.0641 |
| tfidf_logreg | classical | model_reported      | threshold@0.60 |      0.6000 |     0.7046 |          0.2954 |                    0.9491 |                  0.0359 |
| tfidf_logreg | classical | model_reported      | threshold@0.70 |      0.7000 |     0.6029 |          0.3971 |                    0.9691 |                  0.0186 |
| tfidf_logreg | classical | model_reported      | threshold@0.80 |      0.8000 |     0.4880 |          0.5120 |                    0.9835 |                  0.0080 |
| tfidf_logreg | classical | model_reported      | threshold@0.90 |      0.9000 |     0.3388 |          0.6612 |                    0.9938 |                  0.0021 |


### table_5_cost

| model        | setting   | confidence_method   | policy         |   wrong_route_cost |   expected_cost_per_ticket |   total_cost |   cost_reduction_vs_always_route |   cost_reduction_vs_always_defer |   cost_delta_vs_always_route_ci_low |   cost_delta_vs_always_route_ci_high |   relative_cost_reduction_ci_low |   relative_cost_reduction_ci_high | threshold_selection_split   |
|:-------------|:----------|:--------------------|:---------------|-------------------:|---------------------------:|-------------:|---------------------------------:|---------------------------------:|------------------------------------:|-------------------------------------:|---------------------------------:|----------------------------------:|:----------------------------|
| tfidf_logreg | classical | model_reported      | always_route   |             2.0000 |                     0.3048 |    2916.0000 |                           0.0000 |                           0.6952 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | always_route   |             5.0000 |                     0.7620 |    7290.0000 |                           0.0000 |                           0.2380 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | always_route   |            10.0000 |                     1.5240 |   14580.0000 |                           0.0000 |                          -0.5240 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.50 |             2.0000 |                     0.3164 |    3027.0000 |                          -0.0381 |                           0.6836 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.50 |             5.0000 |                     0.5086 |    4866.0000 |                           0.3325 |                           0.4914 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.50 |            10.0000 |                     0.8290 |    7931.0000 |                           0.4560 |                           0.1710 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.60 |             2.0000 |                     0.3671 |    3512.0000 |                          -0.2044 |                           0.6329 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.60 |             5.0000 |                     0.4747 |    4541.0000 |                           0.3771 |                           0.5253 |                             -0.3148 |                              -0.2602 |                           0.3533 |                            0.4003 | calibration                 |
| tfidf_logreg | classical | model_reported      | threshold@0.60 |            10.0000 |                     0.6539 |    6256.0000 |                           0.5709 |                           0.3461 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.70 |             2.0000 |                     0.4343 |    4155.0000 |                          -0.4249 |                           0.5657 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.70 |             5.0000 |                     0.4901 |    4689.0000 |                           0.3568 |                           0.5099 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.70 |            10.0000 |                     0.5832 |    5579.0000 |                           0.6174 |                           0.4168 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.80 |             2.0000 |                     0.5281 |    5052.0000 |                          -0.7325 |                           0.4719 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.80 |             5.0000 |                     0.5522 |    5283.0000 |                           0.2753 |                           0.4478 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.80 |            10.0000 |                     0.5925 |    5668.0000 |                           0.6112 |                           0.4075 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.90 |             2.0000 |                     0.6654 |    6366.0000 |                          -1.1831 |                           0.3346 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.90 |             5.0000 |                     0.6717 |    6426.0000 |                           0.1185 |                           0.3283 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |
| tfidf_logreg | classical | model_reported      | threshold@0.90 |            10.0000 |                     0.6821 |    6526.0000 |                           0.5524 |                           0.3179 |                            nan      |                             nan      |                         nan      |                          nan      | nan                         |


### table_6_error_analysis

| model        | setting   | true_label            | predicted_label   |   count | example_ticket                                                                                                                                                                                           |
|:-------------|:----------|:----------------------|:------------------|--------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| tfidf_logreg | classical | HR Support            | Hardware          |     190 | jobs error project jobs error hi helped fix below issue deploy test si deploy exiting with error find any executable please log ticket for thank you engineer                                            |
| tfidf_logreg | classical | Miscellaneous         | Hardware          |     155 | changes tuesday re streamline hi also double cannot found best regards officer registered st floor registration vat social tuesday streamline hi please changes keep active deactivated kept under thank |
| tfidf_logreg | classical | Access                | Hardware          |     130 | applications down message site can be reached when trying access either confluence or                                                                                                                    |
| tfidf_logreg | classical | Hardware              | HR Support        |     106 | oracle request reverse batch wednesday march pm re reverse batch hi please investigated thanks march reverse batch hello please help identify did batch important find out person context made find reas |
| tfidf_logreg | classical | Administrative rights | Hardware          |     104 | restart sent monday restart server does work please restart application engineer en                                                                                                                      |

