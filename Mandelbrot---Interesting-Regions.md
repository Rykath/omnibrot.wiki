# Mandelbrot
* Base Formula `Z_(n+1) = (Z_n)^2 + C`.
* True start values are `D = Z_0 = 0+0j`, usually defaults to `D = Z_1 = C`.
* Values of `C` are derived from the sample position.
* Value of sample corresponds to escape-time for the derived `C`.

# Interesting Regions
* Big Mandelbrot
  * full Mandelbrot encompassing the escape-1 circle.
  * `center: 0+0j`
  * `range: 4+4j`
* Default Mandelbrot
  * full Mandelbrot encompassing the escape-2 ellipse.
  * `center: -0.5+0j`
  * `range: 3+3j`
* Zoom on imaginary axis at `-1.5+0j`:
  * `center: -1.5+0j`
  * `range: 1e-09 * 1+1j`
  * `iterations: 256` (maximum is less ~156)
  * farther zooms might also be interesting, adjusting the center is not necessary
* Zoom at ~`-0.74+0.13j`
  * `center: '- 0.BE5F721E.B1E00000' '+ 0.21BF57AB.53D00000'`
  * `range: 5.13e-11 * 1+1j`
  * `iterations:` between ~1107 and ~12812