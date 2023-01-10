The module `time_integration` contains information about how the moments and the fields are evolved through time. It reads one input parameter `numerical_scheme` that sets the numerical scheme which will be used.

According to the string provided, it sets up the coefficients array in the manner of a Butcher's table that will be used in the [`advance_field`](https://gitlab.epfl.ch/ahoffman/gyacomo/-/wikis/Modules/advance_field-module) module.

The following schemes are available

* Runge-Kutta (RK) 2
* SSPx RK 2
* RK 3
* SSPx_RK 3
* RK 4
* DOPRIS 5

It has been observed through tests in CBC that the most stable and cost efficient scheme is the RK 4 method. This is why it is advised to use it per default.