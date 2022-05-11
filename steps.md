The wave equation is a differential equation that describes the propagation of waves. It is a second order partial differential equation.
The wave equation is:
```
$$\frac{\partial^2 u}{\partial t^2} = c^2 \nabla^2 u$$
where $u$ is the displacement of the wave, $t$ is time, 
$c$ is the speed of the wave, and $\nabla^2$ is the Laplacian operator.
```
 
The wave equation is a linear equation, so it can be solved by the method of separation of variables.

```
$$\frac{\partial^2 u}{\partial t^2} = c^2 \nabla^2 u$$
where $u$ is the displacement of the wave, $t$ is time, $c$ is the speed of the wave, 
and $\nabla^2$ is the Laplacian operator.

The method of separation of variables assumes that the solution can be written 
as a product of two functions, one of which depends only on $x$ and the other only on $t$.

$$u(x,t) = X(x)T(t)$$
Substituting this into the wave equation gives:
$$\frac{X(x)}{T(t)}\frac{d^2 T(t)}{dt^2} = c^2 \frac{T(t)}{X(x)}\frac{d^2 X(x)}{dx^2}$$
Dividing both sides by $X(x)T(t)$ gives:
$$\frac{1}{T(t)}\frac{d^2 T(t)}{dt^2} = c^2 \frac{1}{X(x)}\frac{d^2 X(x)}{dx^2}$$
The left hand side depends only on $t$ and the right hand side depends only on $x$, so both sides must be equal to a constant.
$$\frac{1}{T(t)}\frac{d^2 T(t)}{dt^2} = \lambda = c^2 \frac{1}{X(x)}\frac{d^2 X(x)}{dx^2}$$
where $\lambda$ is a constant.

The left hand side is a second order ordinary differential equation, 
so it can be solved by the method of undetermined coefficients.

The left hand side is:
$$\frac{1}{T(t)}\frac{d^2 T(t)}{dt^2}$$

The characteristic equation is:
$$r^2 = 0$$
The roots are $r = 0$.

The general solution is:
$$T(t) = A + Bt$$
where $A$ and $B$ are constants.

The right hand side is:
$$c^2 \frac{1}{X(x)}\frac{d^2 X(x)}{dx^2}$$

The characteristic equation is:
$$r^2 = -\frac{\lambda}{c^2}$$
The roots are $r = \pm \sqrt{-\frac{\lambda}{c^2}}$.

The general solution is:
$$X(x) = Ae^{\sqrt{-\frac{\lambda}{c^2}}x} + Be^{-\sqrt{-\frac{\lambda}{c^2}}x}$$
where $A$ and $B$ are constants.

The general solution is:
$$u(x,t) = Ae^{\sqrt{-\frac{\lambda}{c^2}}x} + Be^{-\sqrt{-\frac{\lambda}{c^2}}x} + Ct + D$$
where $A$, $B$, $C$, and $D$ are constants.
```

### explain 
```
$$u(x,t) = Ae^{\sqrt{-\frac{\lambda}{c^2}}x} + Be^{-\sqrt{-\frac{\lambda}{c^2}}x} + Ct + D$$
where $A$, $B$, $C$, and $D$ are constants.
```
This is the most general solution to the wave equation. It is a sum of two traveling waves moving in opposite directions, plus a constant term (which represents a standing wave) plus a linear term (which represents a wave with constant velocity). 

### write FORTRAN 95 code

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

### convert to forth 83 code
: wave-equation ( c lambda -- u )
2dup exp swap over over / swap exch * sin cos * + swap exch exp swap over over / swap exch * sin cos * + + 
;


