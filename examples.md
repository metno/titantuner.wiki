# Examples of how to use the Titantuner
In this section we illustrate how to use Titantuner. The parameters provided are intended as examples to inspire, but they may differ from those that best suit your specific needs. The choice of tests depends on the objectives of the quality control, as well as the type of network and the geographical context.
All the examples are done using the test files [obs_ta_demo.txt](https://github.com/metno/titantuner/blob/master/extras/obs_ta_demo.txt) and [obs_rr1_demo.txt](https://github.com/metno/titantuner/blob/master/extras/obs_rr1_demo.txt).

## Combine tests
Titantuner offers the possibility of combining tests:
![](extras/pictures/demo_combine1/combined_new_menu.png)


### Example of combinations
One might wish to refine conditions for a station to be excluded/kept. For instance it is possible to run two tests after each other and combine the results using "pass if pass this test or previous, reject others", "pass if pass this test and previous, reject others"  , "reject if flagged by this test or previous, keep others",  "reject if flagged both by this test and previous, keep others".
Here is an example of using "pass if pass this test or previous, reject others":
![](extras/pictures/demo_combine/combined_test_isolation1_2.png)


### [Example of tests for temperature](examples_temperature)

### [Example of tests for precipitation](examples_precipitation)

It might feel difficult to quality control observation, especially if they have non Gaussian characteristics, like precipitation. But we hope that these guidelines on how to [assess the benefits of quality control](https://github.com/metno/titanlib/wiki/Recommended-parameters-settings) and the [open discussion about settings](https://github.com/metno/titanlib/discussions/categories/titanlib-settings) will help.