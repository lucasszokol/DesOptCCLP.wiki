# Abstract

Let this document serve as a running (live) thread on what we're doing and why. The goal is to track and hopefully point out logical inconsistencies as we iterate on model.

# Project Requirements

### (1) Problem Identification & Motivation
- (1.i.) The project shall be constrained to a feasible real-world decision-making problem
- (1.ii.)The project shall explain subjects that may face this problem, what decisions they may make, and what makes it nontrivial/important/too big to ignore

### (2) Decision Variables
- (2.i.) The project shall explicitly state all decision variables clearly
- (2.ii.)The project shall specify, per decision variable, its accompanying: units, dimensions, and constraint relationships (e.g. inequalities/bounds)
- (2.iii.)The project shall specify, per decision variable,  its data type: continuous, integer, or binary

### (3) Objective Functional
- (3.i.) The project shall formulate and notate explicitly an expression that represents the objective function
- (3.ii.) The project shall explicitly state whether the optimization techniques makes use of min() or max()

### (4) Constraints
- (4.i.) The project shall explicitly document all applicable constraints as an expression 
- (4.ii.) The project shall distinguish, per denoted constraint, whether it utilizes an equality or inequality constraint
- (4.iii.) The project shall explain, per denoted constraint, what it means as applied to the real-world

### (5) Problem Classification
- (5.i.) The project shall explicitly classify the optimization problem in question to one of the (8) classifications from lecture
- (5.ii.) The project shall explain why this classification applies, referencing convexity, differentiability, nonlinearity, and more

### (6) Assumptions & Simplifications

- (6.i.) The project shall explicitly state all governing assumptions required to constrain the real-world problem to a model
- (6.ii.) The project shall explicitly state the residuals between reality and the model itself (i.e. what does the model not consider due to simplicity/mathematical constraints/etc.)

- - - - 

# Model Design

### Problem Statement:
A student at ASU-Tempe is attempting to find the fastest path from point A (unknown) to point B (unknown), with various paths existing between these points. Given the environmental conditions (peak-summer in Phoenix), the student wishes to minimize both (i) their exposure to the grueling heat and (ii) the distance traveled on that path.

### Assumptions:



### State Variables: 
_// this is me brainstorming potential parameters to consider in the real world... which partially serves as an independent check for current work but also may inform the (6.ii.) requirement_

Agent/Student:
- Height [ft/in] _// apparently more of a function of surface area to mass ratio, but Bergmann's rule states Height & Volume increase in colder environments, so students of varying sizes perceive heat differently_
- Weight [lbs] _// may need to account for additional mass like_
- Stride length [in]
- Walking Speed [ft/s]
- Surface Reflectivity [dimless] _// darker clothing reflects less heat_

Weather:
- Ambient Temperature [degrees F]
- Ambient Humidity [%]
- Solar Elevation Angle [degrees] _// position of sun in sky_
- Sky View Factor [dimless] _// quantifies open sky_
- Wind Speed [ft/s]
- Wind Direction [ft]
- Elevation [ft]

Environmental:
- Local Traffic/Congestion [dimless]
- Intersections [?] _// not sure how to account for this, but me going from Novus parking place to Noble requires waiting at an intersection, which does not advance distance, but does advance/accelerate heat perception due to me standing there ad infinitum and absorbing heat rather than continuously making progress_
- Shade Area/Density [?] _// ideally there'd be a way to quantify the shaded areas of paths, like Palm Walk for example, because that influences your perception of the heat and decelerates your core temperature rising_
- Pathway Closures _// in reality sometimes certain paths get closed for construction or protests or whatever. while likely N/A to model, something to consider as a real world constraint_
- Surface Reflectivity [dimless] _// for surrounding surfaces, walking on cement-grey sidewalks versus black asphalt makes a difference in heat absorption upon the student_


