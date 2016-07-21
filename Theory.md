### Table of Contents
* [References](#references)
* [Assumptions for ideal rocket](#assumptions-for-ideal-rocket)

### References 
Sutton, George P., Biblarz, Oscar. *Rocket Propulsion Elements (8th Edition).* 2010.

> This project follows the symbol and formulation conventions used in Rocket Propulsion Elements (Sutton).

### Assumptions for ideal rocket
1.    The working substance (or chemical reaction products) is homogeneous.
2.    All the species of the working fluid are gaseous. Any condensed phases (liquid or solid) add a negligible amount to the total mass.
3.    The working substance obeys the perfect gas law.
4.    There is no heat transfer across the rocket walls; therefore, the flow is adiabatic.
5.    There is no appreciable friction and all boundary layer effects are neglected.
6.    There are no shock waves or discontinuities in the nozzle flow.
7.    The propellant flow is steady and constant. The expansion of the working fluid is uniform and steady, without vibration. Transient effects (i.e., start-up and shutdown) are of very short duration and may be neglected.
8.    All exhaust gases leaving the rocket have an axially directed velocity.
9.    The gas velocity, pressure, temperature, and density are all uniform across any section normal to the nozzle axis.
10.   Chemical equilibrium is established within the rocket chamber and the gas composition does not change in the nozzle (frozen flow).
11.   Stored propellants are at room temperature. Cryogenic propellants are at their boiling points.

### Delta-V, Isp, and You
The intent here is to maximize the specific impulse of a propulsion system while maintaining a small enough form-factor and mass to be used in CubeSats and other SmallSat applications. In more practical terms, the goal is to provide sufficient delta-V to the vehicle while being as small as possible. 

Specific Impulse, or Isp, is the ratio of thrust to the flow rate of ejected propellant mass. Isp is commonly represented in terms of thrust and ejected weight, however, resulting in the following relationship (where g0 is standard gravity, or 9.81 m/s:

I_{sp} = F/\dot{m}g_0 [s]

The energy stored in the propulsion system is represented as delta-V. Delta-V is essentially a measure of the potential accelerations of the vehicle based on its efficiency (Isp) and the ratio of propellant to vehicle mass, as described by the Tsiolkovsky rocket equation shown below:

\Delta V= I_{sp}g_{0}ln((m_{wet})/m_{dry}) [m/s], m_{wet}= m_{fuel}+m_{dry} [kg]

The dry mass, mdry, is the mass of all components of the vehicle that are not expelled as propellant. As made evident by this relationship, in order to maximize dry mass (i.e. "useful" parts of the vehicle, like the science-y bits) while maintaining a desired delta-V, it is essential to maximize Isp. Of course one could always bring more fuel, but since the rocket equation is logarithmically related to the mass ratio (mwet/mdry), that only gets us so far. Additionally, if we are to work within the mass constraints of the CalPoly Cubesat Standard, more fuel equals more mass that can't be part of another component in the satellite. Thus it logically follows to maximize Isp as the primary objective, with considerations of mass ratio hanging back as a secondary parameter to dial in.

The amount of delta-V that is considered "useful" depends on the mission. For orbital maneuvers such as station-keeping or de-orbit burns, 125 m/s delta-V is should be sufficient.

### What about those pesky unknowns?
For a 1U CubeSat, we have delta-V defined by the mission (125 m/s) and mwet defined by the CubeSat Standard for max allowable mass at mission start (1.3 kg). According to the rocket equation, there exists some Isp and mass ratio that will meet our requirements. In order to design the system, we may consider the following:

* **Propellant.** I won't go into this here beyond acknowledging that propellant selection is an important part of the design process. While this Thruster Design Tool will not choose the best propellant for you, it will make this decision much easier!
* **Chamber Pressure.** This is pretty logical so far. Storing your propellant at a higher pressure allows for increased mass flow rates when the throttles are opened. However, larger chamber pressures require stronger storage tanks, increasing mass. "Keep it simple, stupid" applies here. (Chamber temperature also plays a role in performance, but we'll get into that later.)
* **Nozzle Geometry.** Here's where things get interesting. A nozzle allows us to eject propellant at a much faster velocity, and hence increases thrust (recall F = m_dot * v). However, we must not forget that while larger nozzles are more effective, they also eat into our dry mass budget. The size of the nozzle is also bounded by the size limits of our vehicle.

> This tool predicts thruster performance based on input values in each of these three categories. Inputs consist of parameters that are useful to build a system around.

### Nozzles 101
asdf

### Throat Conditions - Brace yourself...
A convergent/divergent (a.k.a. De Laval) nozzle works by inducing choked flow as the propellant gas exits the chamber, then expanding the gas as it exits the nozzle. Choked flow occurs when the nozzle converges in diameter to a critical pressure where the Mach number of the propellant fluid is equal to 1 at the "throat" of the nozzle. The critical pressure ratio between the chamber pressure and throat pressure is unique to each type of propellant, and is only a function of specific heat ratio, k. 