This page renders much more beautifully on STEMN.

\> [CLICK HERE TO VIEW THIS PROJECT ON STEMN](https://stemn.com/projects/thruster-design-tool/) <

### Table of Contents
* [References](#references)
* [Assumptions](#assumptions)
* [Delta V & Isp](#delta-v-isp-and-you)
* [Unknowns](#what-about-those-pesky-unknowns)
* [Nozzle Basics](#nozzles-101)
* [Throat Conditions](#throat-conditions-brace-yourself)
* [Thrust](#thrust-issues)
* [Mass Tradeoff](#massive-headaches)
* [Representing Performance](#no-calculation-without-representation)

### References 
[*Rocket Propulsion Elements, 8th Edition*](https://smile.amazon.com/Rocket-Propulsion-Elements-George-Sutton/dp/0470080248) by George P. Sutton & Oscar Biblarz (2010).

[*Rocket Propulsion*](https://www.youtube.com/playlist?list=PLW-J_ZrFkJXfzW2gSQgcx8nzbd3-7nEum) by Prof. K. Ramamurthi, Department of Mechanical Engineering, IIT Madras.

[*The Beginner's Guide to Aeronautics*](https://www.grc.nasa.gov/www/k-12/airplane/index.html) by NASA Glenn Research Center.

### Assumptions
Throughout this analysis we will assume that the thruster behaves as an ideal rocket, as described by the assumptions listed below (Sutton, Chapter 3.1).

* The working substance (or chemical reaction products) is homogeneous.
* All the species of the working fluid are gaseous. Any condensed phases (liquid or solid) add a negligible amount to the total mass.
* The working substance obeys the perfect gas law.
* There is no heat transfer across the rocket walls; therefore, the flow is adiabatic.
* There is no appreciable friction and all boundary layer effects are neglected.
* There are no shock waves or discontinuities in the nozzle flow.
* The propellant flow is steady and constant. The expansion of the working fluid is uniform and steady, without vibration. * Transient effects (i.e., start-up and shutdown) are of very short duration and may be neglected.
* All exhaust gases leaving the rocket have an axially directed velocity.
* The gas velocity, pressure, temperature, and density are all uniform across any section normal to the nozzle axis.
* Chemical equilibrium is established within the rocket chamber and the gas composition does not change in the nozzle (frozen flow).
* Stored propellants are at room temperature. Cryogenic propellants are at their boiling points.

### Delta-V, Isp, and You
The intent here is to maximize the specific impulse of a propulsion system while maintaining a small enough form-factor and mass to be used in CubeSats and other SmallSat applications. In more practical terms, the goal is to provide sufficient delta-V to the vehicle while being as small as possible. 

Specific Impulse, or Isp, is the ratio of thrust to the flow rate of ejected propellant mass. Isp is commonly represented in terms of thrust and ejected weight, however, resulting in the following relationship (where g0 is standard gravity, or 9.81 m/s:

Isp=Fm˙g0[s]Isp=Fm˙g0[s]

The energy stored in the propulsion system is represented as delta-V. Delta-V is essentially a measure of the potential accelerations of the vehicle based on its efficiency (Isp) and the ratio of propellant to vehicle mass, as described by the Tsiolkovsky rocket equation shown below:

ΔV=Ispg0ln(mwetmdry)[m/s],mwet=mfuel+mdry[kg]ΔV=Ispg0ln(mwetmdry)[m/s],mwet=mfuel+mdry[kg]

The dry mass, mdry, is the mass of all components of the vehicle that are not expelled as propellant. As made evident by this relationship, in order to maximize dry mass (i.e. "useful" parts of the vehicle, like the science-y bits) while maintaining a desired delta-V, it is essential to maximize Isp. Of course one could always bring more fuel, but since the rocket equation is logarithmically related to the mass ratio (mwet/mdry), that only gets us so far. Additionally, if we are to work within the mass constraints of the CalPoly Cubesat Standard, more fuel equals more mass that can't be part of another component in the satellite. Thus it logically follows to maximize Isp as the primary objective, with considerations of mass ratio hanging back as a secondary parameter to dial in.

The amount of delta-V that is considered "useful" depends on the mission. For orbital maneuvers such as station-keeping or de-orbit burns, 125 m/s delta-V is should be sufficient.

### What about those pesky unknowns?
For a 1U CubeSat, we have delta-V defined by the mission (125 m/s) and mwet defined by the CubeSat Standard for max allowable mass at mission start (1.3 kg). According to the rocket equation, there exists some Isp and mass ratio that will meet our requirements. In order to design the system, we may consider the following:

**Propellant.** I won't go into this here beyond acknowledging that propellant selection is an important part of the design process. While this Thruster Design Tool will not choose the best propellant for you, it will make this decision much easier!

**Chamber Pressure.** This is pretty logical so far. Storing your propellant at a higher pressure allows for increased mass flow rates when the throttles are opened. However, larger chamber pressures require stronger storage tanks, increasing mass. "Keep it simple, stupid" applies here. (Chamber temperature also plays a role in performance, but we'll get into that later.)

**Nozzle Geometry.** Here's where things get interesting. A nozzle allows us to eject propellant at a much faster velocity, and hence increases thrust (recall F = m_dot * v). However, we must not forget that while larger nozzles are more effective, they also eat into our dry mass budget. The size of the nozzle is also bounded by the size limits of our vehicle.

> This tool predicts thruster performance based on input values in each of these three categories. Inputs consist of straightforward parameters that are useful to build a system around.

### Nozzles 101
Starting with the basics, this is obviously an open system. Mass flows in from the fuel tanks and out through the bell of the nozzle. Mass shall be conserved and we'll assume that our propellant is an ideal gas, so the following relationships hold:

m˙=pV= AvV RTm˙= AvVpV= RT
Variable	Symbol	Units
mass flow rate	mdot	kg/s
cross-sectional area	A	m^2
avg. gas velocity	v	m/s
specific volume	V	m^3/kg
pressure	p	Pa
temperature
T	K 
gas constant (prop specific) 
R 
kJ/kg 
gas constant (universal) 
R0
kj/kmol

Similarly, let's define the specific heat ratio k from our propellant's specific heats.

k=cp/cvk=cp/cv

The last key assumption we'll make is that the flow is isentropic (root word here is entropy) or in other words, entropy is equal before and after the nozzle. I highly recommend NASA Glenn Research Center's excellent resource on isentropic flow processes for further reading.

[insert diagram of a nozzle here]

### Throat Conditions - Brace yourself...
A convergent/divergent (a.k.a. De Laval) nozzle works by inducing choked flow as the propellant gas exits the chamber, then accelerating the gas through the nozzle at supersonic speeds. Some weird stuff happens here because of the way fluids work at subsonic and supersonic speeds, but thankfully we don't need to understand why to make use of it ;)

For a deeper look at converging-diverging nozzles and choked flow, check out the video below.
 
Theory of choked flow and converging-diverging nozzles. Credit: Randall Manteufel

As we saw from conserving mass, reducing area will increase the velocity and pressure of the gas at subsonic speeds. Choked flow occurs when the nozzle converges to a critical pressure where the Mach number of the propellant fluid is equal to 1 at the of the nozzle throat.

Two very useful things happen here at the throat. Firstly, the mass flow rate reaches a maximum. We can't compress the gas more than the critical pressure. So, given a mass flow rate, chamber pressure, and specific heat ratio, we can solve for the optimal throat area. 

At= m˙kRTc−−−−√pck(2k+1)k+1k−1−−−−−−−√At= m˙kRTcpck(2k+1)k+1k−1
Alternatively. we may use this to calculate a mass flow rate from a throat area that we choose. 
m˙= Atpck(2k+1)k+1k−1−−−−−−−√kRTc−−−−√m˙= Atpck(2k+1)k+1k−1kRTc
We'll stick to using a given mass flow rate for now.

Secondly, since the nozzle area diverges after the throat and flow is supersonic, it actually accelerates the gas out the exit of the nozzle. Exit velocity depends on the pressure drop between the nozzle throat and exit while in atmosphere, but in space exit velocity is only limited to its internal energy. I won't bother writing that equation here because in order to achieve it, we'd need an infinitely long nozzle. Unfortunately for us, we must take the nozzle's mass into account when we design for thrusters that will operate outside the atmosphere. More on that later.

### Thrust Issues
Recall the equation for instantaneous thrust in a vacuum, and apply the equations we discussed above. (I substituted some things and skipped a few steps. Refer to Chapter 3 of the Sutton text for a full breakdown.)

F= m˙ve+ peAeF= Atpc2k2k−12k+1k+1k−1(1−pepck−1k)−−−−−−−−−−−−−−−−−−−⎷+ peAeF= m˙ve+ peAeF= Atpc2k2k−12k+1k+1k−1(1−pepck−1k)+ peAe

To simplify things, we may define a new dimensionless variable called the thrust coefficient:

CF= v2eAepcAtVe+ peAepcAtF= CFAtpcCF= ve2AepcAtVe+ peAepcAtF= CFAtpc

Note that thrust coefficient is defined by variables that may all be easily measured from an experimental system. Alternatively, we may choose to measure thrust as a force and from CF we can solve for the exit velocity.

### Massive Headaches
Don't forget that nozzles have mass! This is critical when optimizing nozzles designed for space application. Since the "optimal" nozzle has infinite area ratio, we run into a trade-off between performance and size. For small satellites, physical size matters along with the mass in order to leave some of both left over within the CubeSat envelope for, you know, the important stuff.

For simplicity, let's assume that our nozzle is a truncated hollow cone with a 15 degree half-angle, constant thickness. (15 deg. half-angle is a pretty standard choice here.) 

[insert diagram here]

We can find the mass and length of the nozzle from a few basic equations:

Lcone=rOD−rIDtanα [m],α=15 [deg][insert mass formula here]Lcone=rOD−rIDtan⁡α [m],α=15 [deg][insert mass formula here]

For more discussion on nozzle geometry, check out this awesome page. 

### No Calculation Without Representation
CF may seem arbitrary right now, but it is super useful to us in this application. For example, if we hold At and pc constant, we can represent thrust F as a function of CF. Or, if we hold At, pc, and mdot constant, we can look at Isp vs CF. 

Now we must consider what is the most useful data to us.