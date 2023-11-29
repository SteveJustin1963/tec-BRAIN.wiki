## Reservoir Computing: Harnessing Dynamical Systems for Information Processing

Reservoir computing is an innovative computational paradigm that leverages the power of dynamical systems known as "reservoirs." At its core, reservoir computing employs a fixed, often high-dimensional, and nonlinear dynamical system as a foundational computational framework. This system's dynamics are stimulated by input data, and its current state is harnessed to execute various tasks, including but not limited to pattern recognition, classification, and prediction.

The term "reservoir computing" was originally introduced in 2001 by Jürgen Schmidhuber and Sepp Hochreiter, and it found early application in a specialized type of recurrent neural network called an "echo state network." This approach has since evolved and expanded, opening up exciting avenues for harnessing complex dynamical systems to perform sophisticated information processing tasks.



## Echo State Network: Harnessing Recurrent Dynamics for Efficient Learning

An echo state network (ESN) is a specialized type of recurrent neural network (RNN) characterized by a reservoir of interconnected neurons. At each time step, the state of this reservoir is read and utilized to produce the network's output. Typically, the reservoir starts in an "initialized" state, where neuron states are set to small random values. The recurrent connections within the reservoir are then "trained" by adjusting their connection weights, enabling the ESN to perform specific tasks, such as pattern recognition and prediction.

ESNs have demonstrated their effectiveness and often outperform traditional RNNs in various applications. Remarkably, they offer a simpler training process since the focus is primarily on adapting the recurrent connection weights. The states of the reservoir neurons are typically initialized with small random values and remain unaltered during training.

The term "echo state network" was introduced by Jaeger in 2001, marking a pivotal development in the field of recurrent neural networks. ESNs continue to find practical use and offer a promising approach to leverage recurrent dynamics for efficient and effective learning.

## Liquid State Machine: Unleashing Spiking Neurons for Advanced Computation

A liquid state machine (LSM) represents an intriguing form of recurrent neural network enriched with a dynamic "reservoir" composed of spiking neurons. At every time step, the reservoir's state is harnessed to craft the network's output. Typically, the journey commences with an "initialization" step, where the membrane potentials of neurons are gently nudged to small random values. Subsequently, the recurrent connections within the reservoir undergo a "training" phase, where connection weights are fine-tuned to empower the LSM to excel in specific tasks like pattern recognition and prediction.

Remarkably, LSMs have demonstrated their mettle and frequently outshine conventional recurrent neural networks across diverse applications. Furthermore, they simplify the training process significantly. The focus primarily rests on adjusting the recurrent connection weights, while the membrane potentials of reservoir neurons often remain static, initiated with small random values and left unaltered during training.

The term "liquid state machine" was coined by Maass et al. in 2002, marking a pivotal moment in the realm of spiking neural networks. LSMs continue to be a potent tool, offering a pathway to harness the capabilities of spiking neurons for advanced computational tasks.

## Gated Recurrent Unit (GRU): Streamlined Power for Sequential Data

A gated recurrent unit (GRU) stands as a formidable presence within the realm of recurrent neural networks, renowned for its exceptional aptitude in modeling sequential data. Whether dealing with text, speech, or time series information, the GRU exhibits remarkable efficacy. While sharing conceptual similarities with Long Short-Term Memory (LSTM) networks, GRUs differentiate themselves through their elegance and parsimony, boasting fewer parameters.

GRUs have consistently delivered outstanding results across a spectrum of applications, spanning from machine translation to speech recognition and time series prediction. Their ability to capture temporal dependencies makes them a valuable asset in the toolkit of deep learning practitioners.

The term "gated recurrent unit" was introduced by Cho et al. in 2014, ushering in a new era of recurrent neural networks that strike a balance between effectiveness and simplicity.

## The mathematical equations behind reservoir computing 
The mathematical equations behind reservoir computing can be complex, but I will provide a general overview with some corrections and clarifications:

Reservoir computing typically employs a recurrent neural network (RNN), and its behavior is governed by the following equations:

1. **Reservoir Dynamics:**
   
   The state of the reservoir at time `t`, denoted as `x(t)`, is given by the following equation:
   
   ```
   x(t) = f(W_in * u(t) + W_rec * x(t-1) + b)
   ```

   - `x(t)`: State of the reservoir at time `t`.
   - `u(t)`: Input signal at time `t`.
   - `f(x)`: A nonlinear activation function, such as sigmoid or hyperbolic tangent.
   - `W_in`: Input weight matrix.
   - `W_rec`: Recurrent weight matrix.
   - `b`: Bias vector.

2. **Output Calculation:**
   
   The output of the reservoir at time `t`, denoted as `y(t)`, is computed as follows:

   ```
   y(t) = W_out * x(t)
   ```

   - `y(t)`: Output of the reservoir at time `t`.
   - `W_out`: Output weight matrix.

   The input weight matrix `W_in`, recurrent weight matrix `W_rec`, and bias vector `b` are typically initialized randomly and remain fixed during training.

3. **Training the Readout Layer:**

   The readout layer is trained to produce desired output patterns. This is typically achieved using linear regression or Ridge regression, which optimize the output weight matrix `W_out`:

   - **Linear Regression:** The output is calculated as `y = W_out * x(t)`.
   
   - **Ridge Regression:** Ridge regression includes a regularization term to prevent overfitting:

     ```
     y = W_out * x(t) + b + Regularization term (lambda * ||W_out||^2)
     ```

   - `lambda`: A regularization hyperparameter.

This overview provides a simplified understanding of the mathematical concepts behind reservoir computing. For a more comprehensive grasp, a solid foundation in machine learning and dynamical systems is necessary. The equations outlined here describe the core principles of how reservoir computing systems evolve over time and how the readout layer is trained to produce desired output patterns.

## simple example reservoir computing algorithm in C. 
`rc.c`

The reservoir function takes the inputs, reservoir state, and weights as arguments, and updates the reservoir state and computes the output using the equations I mentioned earlier.

It's important to note that this is an example and not a full implementation of reservoir computing, and it has been simplified for demonstration purposes. Also, you would need to add some functionalities to your program like training the readout layer, and regularizing the weights of the readout layer.





## Applications

Reservoir computing has been applied to a variety of tasks, including:
- classification
- clustering
- prediction
- control
- forecasting
- modeling
- feature extraction
- pattern recognition
- signal processing
- time series analysis

Reservoir computing has also been used to build successful models for a variety of tasks, including:
- machine translation
- speech recognition
- handwriting recognition
- time series prediction
- image classification
- object recognition
- facial recognition

## Pros and cons

Reservoir computing has a number of advantages over traditional neural networks, including:
- simpler training – only the connection weights need to be trained, not the neuron states
- fewer parameters – since the neuron states are not updated during training, there are fewer parameters to optimize
- more robust – since the neuron states are not updated during training, the network is less likely to over-fit the training data
- better generalization – since the network is not “memorizing” the training data, it is more likely to generalize to new data

However, reservoir computing also has a number of disadvantages, including:
- more complex hardware – since the network states are not updated during training, the hardware needs to be able to store and update the states of the neurons
- more data required – since the network states are not updated during training, more data is required to train the network
- longer training time – since the network states are not updated during training, the training process can take longer


Reservoir computing is a powerful computational paradigm that has been shown to be competitive with, or even superior to, traditional neural networks for a variety of tasks. Reservoir computing is also much simpler to train, since the only “training” required is to adjust the recurrent connection weights; the states of the reservoir neurons are usually set to small random values and are not updated during training.



## Mathematics for echoes in a sphere filled with water 
is the same as for echoes in a sphere filled with any other material. The echo is created when the sound waves reflect off of a surface. The size of the sphere will determine how long the echo will last; what is the wave equation for waves travel through a medium and how they reflect off of surfaces. 
```
The wave equation is:
wave equation: ΔP/Δt = -Bv∇^2P - g∇h 
where:
ΔP/Δt is the change in pressure over time
Bv is the Bulk modulus times the velocity
∇^2P is the Laplacian of pressure
g∇h and P is the gravitational potential times the gradient of pressure
P is the pressure 
```
The wave equation is a differential equation that describes the propagation of waves. It is a second order partial differential equation.
The wave equation is:
```
$$\frac{\partial^2 u}{\partial t^2} = c^2 \nabla^2 u$$
where $u$ is the displacement of the wave, $t$ is time, $c$ is the speed of the wave, and $\nabla^2$ is the Laplacian operator.
The wave equation is a linear equation, so it can be solved by the method of separation of variables.
```
code we.f95





## Iterate
- try other RC tanks
- try DOL matrix
- chaos ccts
- follow from 2D cellular automata GOL idea
- optical loop
- neural / synthetic / organic
- put into https://github.com/SteveJustin1963/tec-BOT






## The wave equation ∂²u/∂t² = c² ∇²u 
describes the behavior of waves in a medium.

The left-hand side of the equation, ∂²u/∂t², represents the acceleration of the wave over time. The second derivative of the function u with respect to time (t) is a measure of how quickly the wave is changing its velocity.

The right-hand side of the equation, c² ∇²u, represents the spatial variations of the wave. The Laplacian operator (∇²) acts on the function u, and is a measure of the "sharpness" or "smoothness" of the field at a given point. The constant c² is a proportionality constant that relates the spatial and temporal variations of the wave.

In this equation, u is the displacement of the wave from its equilibrium position. This equation can be used to describe different types of waves, such as sound waves, electromagnetic waves, and water waves, as long as the medium in which the waves are traveling can be modeled as isotropic and homogeneous.

$$\frac{\partial^2 u}{\partial t^2} = c^2 \nabla^2 u$$
where $u$ is the displacement of the wave, $t$ is time, $c$ is the speed of the wave, and $\nabla^2$ is 
the Laplacian operator. The wave equation is a linear equation, so it can be solved by the method of 
separation of variables.

$$u(x,t) = Ae^{\sqrt{-\frac{\lambda}{c^2}}x} + Be^{-\sqrt{-\frac{\lambda}{c^2}}x} + Ct + D$$
where $A$, $B$, $C$, and $D$ are constants.

This is the most general solution to the wave equation. It is a sum of two travelling waves moving in 
opposite directions, plus a constant term (which represents a standing wave) plus a linear term 
(which represents a wave with constant velocity). 

## sudo
```
#include<stdio.h>
#include<math.h>

int main()
{
    //declare variables
    float c, lambda, u;
    int x, t;
    
    //set values of variables
    c = 3.0;
    lambda = -1.0;
    
    //calculate solution
    u = exp(sqrt(lambda/pow(c, 2)) * x) * (A * cos(sqrt(lambda/pow(c, 2)) * t) + B * sin(sqrt(lambda/pow(c, 2)) * t)) + exp(-sqrt(lambda/pow(c, 2)) * x) * (C * cos(sqrt(lambda/pow(c, 2)) * t) + D * sin(sqrt(lambda/pow(c, 2)) * t)) + E * t + F;
    
    return 0;
}
```
## code into FORTRAN 95 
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

## convert to forth 83 code
```
: wave_equation
3.0 f! c
-1.0 f! lambda
x @ exp f* lambda c* 2 f/ sqrt f* t @ cos A f* * t 
@ sin B f* + + exp -lambda c* 2 f/ sqrt f* t @ cos C f* * t @ sin D f* + + t @ E f* + F f+ ;
```
unroll with forth 83 primities
```
3.0 f! c
-1.0 f! lambda
x f@
exp f* lambda c* 2 f/
sqrt f* t @
cos A f* t @
sin B f* + +
exp -lambda c* 2 f/
sqrt f* t @
cos C f* t @
sin D f* + +
t @
E f* F f+ + ;

unroll more

0 f! c
-1 f! lambda
x f@ exp f* lambda c* 2 f/ sqrt f* t @ cos A f* t @ sin B f* + + exp -lambda c* 2 f/ sqrt f* t @ cos C f* t @ sin D f* + + t @ E f* F f+ +;

dup f* dup f* + f/ dup f* cos A f* sin B f* + + dup f* dup f* - f/ dup f* cos C f* sin D f* + + t @ E f* F f+ + + exp ;

show a primitive routine for cos

: cos ( x -- cosx )
   1e f!
   x f@ 1e f* x f* x f* * - 0.5 f* exp 1e f/ * ;

show a primitive routine for sin

: sin ( x -- sinx )
   1e f!
   x f@ 1e f* x f* x f* * - 0.5 f* exp 1e f/ dup f* x f@ x f@ - f* + ;

show primitives for lambda

: lambda ( -- lambda )
   -1 f! ;

show primitives for c

: c ( -- c )
   0 f! ;

for sqrt 

: sqrt ( x -- sqrtx )
   x f@ 0.5 f* exp ;

for exp 

: exp ( x -- expx )
   1e f!
   x f@ 1e f* x f* x f* * - 0.5 f* exp 1e f/ ;

this is recursive, i am trying to avoide that

: exp ( x -- expx )
   1e f!
   x f@ 1e f* x f* x f* * - 0.5 f* 1
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   dup f* x f@ x f@ - f* + 
   1e f/ * ;
```

what does 1e mean ?

1e is a constant that is equal to 10^1 or 10. It is used in this context to calculate the value of the exponential function.




## maths
![1](https://user-images.githubusercontent.com/58069246/167780552-561ce4c2-adc3-45e3-b11b-dadf26489d89.gif)

## what is lambda?
$\lambda$ is a constant of proportionality. It has units of 1/length and determines the wave's wavelength.

![2](https://user-images.githubusercontent.com/58069246/167781039-f25aa0a4-8b31-4a49-a189-c2be1372c38f.gif)

![3](https://user-images.githubusercontent.com/58069246/167781242-71097ad6-ad82-4025-8adb-71bfe2374741.gif)

## 2d wave equation 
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


## equations related to echo and vibrations in a block of jelly

1. Wave Equation: ΔP/Δt = -Bv∇^2P - g∇h 
2. Speed of Sound: v = √(Y/ρ)
3. Reflection Coefficient: R = (Z2-Z1)/(Z2+Z1)
4. Refraction Coefficient: n = c1/c2
5. Snell's Law: sinθ1/sinθ2 = v1/v2
6. Young's Modulus: Y = σ/ε
7. Frequency: f = 1/T
8. Intensity: I = P/A
9. Pressure Drop: ΔP = -ρgZ
10. Damping Coefficient: D = 2πfη

The 10 equations listed can be combined to study vibrations and echoes in a block of jelly. The wave equation describes the behavior of sound waves travelling through a medium and how they reflect off of surfaces. The speed of sound equation describes the speed of sound in a given medium, while the reflection and refraction coefficients describe how sound waves interact with boundaries. Snell's law describes how sound waves refract at an interface between two different media. Young's modulus is used to describe the elastic properties of a material, while the frequency equation is used to calculate the frequency of a wave. The intensity equation is used to calculate the intensity of sound waves, while the pressure drop equation is used to calculate the pressure drop over a given distance. Finally, the damping coefficient can be used to calculate the damping of a wave.

All of these equations can be used to study vibrations and echoes in a block of jelly, as the equations describe the behavior of sound waves travelling through a material and how they interact with boundaries.
show worked example for all 10

Let's consider a block of jelly with a bulk modulus of 1.5MPa, a density of 1000kg/m3, a gravitational potential of 9.8m/s2, a Young's modulus of 0.002MPa, a frequency of 1kHz, an intensity of 1Pa, a pressure drop of 0.2MPa, and a damping coefficient of 0.2. 
```
The wave equation for this jelly block is: ΔP/Δt = -1.5MPa*v∇^2P - 9.8m/s2*∇h 

The speed of sound in the jelly is given by the equation: v = √(1.5MPa/1000kg/m3) = 0.472m/s

The reflection coefficient is given by the equation: R = (Z2-Z1)/(Z2+Z1)

The refraction coefficient is given by the equation: n = c1/c2

Snell's law can be used to calculate the angles of sound wave refraction at an interface between two media: sinθ1/sinθ2 = v1/v2

The Young's modulus of the jelly is given by the equation: Y = σ/ε = 1.5MPa/0.002MPa = 750MPa

The frequency of the wave is given by the equation: f = 1/T = 1/1kHz = 1kHz

The intensity of the wave is given by the equation: I = P/A = 1Pa

The pressure drop is given by the equation: ΔP = -ρgZ = -1000kg/m3*9.8m/s2*0.2m = -19.6Pa

The damping coefficient is given by the equation: D = 2πfη = 2*π*1kHz*0.2 = 1.25
```
## The Laplacian operator 
is a differential operator that acts on a scalar or vector field, and is defined as the divergence of the gradient of the field. In other words, it is a measure of the "sharpness" or "smoothness" of a field at a given point. The Laplacian is often denoted by the symbol ∇², and in Cartesian coordinates it is given by the sum of the second partial derivatives with respect to each variable. In two dimensions it is given by ∇² = ∂²/∂x² + ∂²/∂y² and in three dimensions is given by ∇² = ∂²/∂x² + ∂²/∂y² + ∂²/∂z² . Laplacian is used in many fields such as image processing, heat transfer, and quantum mechanics.

https://en.wikipedia.org/wiki/Laplace_operator

## how is it used with waves?
The Laplacian operator is commonly used in the study of wave phenomena, particularly in the context of the wave equation. The wave equation is a partial differential equation that describes the behavior of waves in a given medium, and it can be derived from the principles of physics and mechanics. The wave equation is often written in the form ∇²Φ = 1/c² ∂²Φ/∂t² , where Φ is the amplitude of the wave, c is the speed of the wave in the medium, and t is time. The Laplacian operator (∇²) on the left-hand side of the equation represents the spatial variations of the wave, while the second derivative with respect to time ( ∂²Φ/∂t²) on the right-hand side represents the temporal variations of the wave.

The Laplacian operator can also be used to describe the propagation of waves in the context of the Helmholtz equation, which is a simplified form of the wave equation that applies to waves that are not affected by any sources or sinks. The Helmholtz equation is written as ∇²Φ + k²Φ = 0 , where k is the wave number and Φ is the amplitude of the wave. This equation describes waves in an infinite, homogeneous medium, and the solutions to this equation are the so-called "plane waves" which have constant amplitude, phase and direction of propagation.

Additionally, Laplacian operator is used in solving the Schrodinger equation in Quantum mechanics which describes the time-evolution of a quantum mechanical system.

## The Helmholtz equation 
is a simplified form of the wave equation that applies to waves that are not affected by any sources or sinks. The equation is written as `∇²Φ + k²Φ = 0`, where Φ is the amplitude of the wave, and k is the wave number.

The Laplacian operator (∇²) on the left-hand side of the equation represents the spatial variations of the wave, and it is a measure of the "sharpness" or "smoothness" of the field at a given point. The term k²Φ on the right-hand side represents the temporal variations of the wave. The wave number k is a scalar quantity that is related to the wavelength and frequency of the wave, and it is given by k = 2π/λ, where λ is the wavelength.

The Helmholtz equation is a homogeneous equation, which means that the right-hand side of the equation is equal to zero, and it describes waves in an infinite, homogeneous medium. The solutions to the Helmholtz equation are the so-called "plane waves" which have constant amplitude, phase and direction of propagation. These solutions take the form of e^(i(kx-wt))

The Helmholtz equation is used in many fields such as physics, engineering, and mathematics. It is used to study waves in a wide range of physical systems, such as acoustics, electromagnetism, and fluid dynamics, and it is also used to solve problems in fields such as optics and quantum mechanics.

https://en.wikipedia.org/wiki/Helmholtz_equation


## References
- http://sprott.physics.wisc.edu/pubs/paper352.pdf
- https://www.electroschematics.com/simple-surface-microphone/
- https://www.edn.com/increase-piezoelectric-transducer-acoustic-output-with-a-simple-circuit/
- http://www.datasheetdir.com/Adc0808-adc0809-8-bit-Compatible-Converters-With-8-channel-Analog-Multiplexer+Application-Notes
- https://en.wikipedia.org/wiki/Gated_recurrent_unit
- https://en.wikipedia.org/wiki/Recurrent_neural_network
- https://en.wikipedia.org/wiki/Artificial_neural_network
- https://github.com/alirezag/matlab-esn#matlab-esn-a-flexible-and-extensible-echo-state-network-esn-framework-for-matlab

