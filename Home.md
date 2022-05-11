```
$$\frac{\partial^2 u}{\partial t^2} = c^2 \nabla^2 u$$
where $u$ is the displacement of the wave, $t$ is time, $c$ is the speed of the wave, and $\nabla^2$ is 
the Laplacian operator. The wave equation is a linear equation, so it can be solved by the method of 
separation of variables.

$$u(x,t) = Ae^{\sqrt{-\frac{\lambda}{c^2}}x} + Be^{-\sqrt{-\frac{\lambda}{c^2}}x} + Ct + D$$
where $A$, $B$, $C$, and $D$ are constants.
```
### explain
 
This is the most general solution to the wave equation. It is a sum of two travelling waves moving in 
opposite directions, plus a constant term (which represents a standing wave) plus a linear term 
(which represents a wave with constant velocity). 

### write FORTRAN 95 code
```
program wave_equation
implicit none
!declare variables
real :: c, lambda, u
integer :: x, t
!set values of variables
c = 3.0
lambda = -1.0
!calculate solution
u = exp(sqrt(lambda/c^2)*x)*(A*cos(sqrt(lambda/c^2)*t)+B*sin(sqrt(lambda/c^2)*t)) + exp(-sqrt(lambda/c^2)*x)*(C*cos(sqrt(lambda/c^2)*t)+D*sin(sqrt(lambda/c^2)*t)) + E*t + F
end program wave_equation
```

### convert to forth 83 code
```
: wave-equation ( c lambda -- u )
2dup exp swap over over
/ swap exch * sin cos * +
  swap exch exp swap over over
/
  swap exch * sin cos * + +
;
```
### maths
![1](https://user-images.githubusercontent.com/58069246/167780552-561ce4c2-adc3-45e3-b11b-dadf26489d89.gif)

- what is lambda?
$\lambda$ is a constant of proportionality. It has units of 1/length and determines the wave's wavelength.

![2](https://user-images.githubusercontent.com/58069246/167781039-f25aa0a4-8b31-4a49-a189-c2be1372c38f.gif)

![3](https://user-images.githubusercontent.com/58069246/167781242-71097ad6-ad82-4025-8adb-71bfe2374741.gif)

### 2d wave equation explain

The 2d wave equation is a partial differential equation that describes the propagation of waves in two dimensions. 
The wave equation in two dimensions is given by:
```
∂^2u/∂t^2 = c^2∂^2u/∂x^2 + c^2∂^2u/∂y^2
```
This equation describes how a wave travels through a medium in two dimensions. The variable u represents the wave function, t is time, and x and y are the spatial coordinates. c is the speed of the wave.

The wave equation in three dimensions is given by:
```
∂^2u/∂t^2 = c^2∂^2u/∂x^2 + c^2∂^2u/∂y^2 + c^2∂^2u/∂z^2
```

This equation describes how a wave travels through a medium in three dimensions. The variable u represents the wave function, t is time, and x, y, and z are the spatial coordinates. c is the speed of the wave.

