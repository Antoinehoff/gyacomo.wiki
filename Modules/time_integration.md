The module `time_integration` contains information about how the moments and the fields are evolved through time. It reads one input parameter `numerical_scheme` that sets the numerical scheme which will be used.

According to the string provided, it sets up the coefficients array in the manner of a Butcher's table that will be used in the [`advance_field`](Modules/advance_field module) module.