In this lecture, we will create the model with air resistance and without air resistance.
To begin with, we will write the code to calculate the relationship between time and velocity.
```python
def acceleration(P, m, v):
  return P/(m*v)
def initialize(v0, tmax, dt):
  nsteps = int(tmax / dt)
  t = np.zeros(nsteps)
  v = np.zeros(nsteps)
  v[0] = v0
  return t, v
def calculate_no (t, v, dt, P, m):
  for i in range(1, len(t)):
    v[i] = v[i-1] + acceleration(P, m, v[i-1]) * dt
    t[i] = t[i-1] + dt
  return t, v
```
Then we can bring in the value in the function and plot the graph.
```python
P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200

# call initialize and save output as t,v
t, v = initialize(v0, tmax, dt)

# call calculate, and save output as tnoair,vnoair
tnoair, vnoair = calculate_no(t, v, dt, P, m)

# plot velocity vs time with a line
# be sure to label the x and y axes
# include a legend and figure title
plt.plot(tnoair, vnoair)
plt.xlabel("Time (s)")
plt.ylabel("Velocity (m/s)")
plt.title("Cyclist Velocity vs Time (No Air Resistance)")
```
![Untitled](https://github.com/user-attachments/assets/40939957-61fe-4794-b1e1-19d4ee0cd401)

Now, we can create the function with air resistance.
```python
def accel_resist(P, m, v, B2):
  return P/(m*v)-(B2/m)*v**2
def calculate (t, v, dt, P, m, B2):
  for i in range(1, len(t)):
    v[i] = v[i-1] + accel_resist(P,m,v[i-1],B2) * dt
    t[i] = t[i-1] + dt
  return t, v
```
Then we can plot two lines together, one with air resistance and another without resistance.
```python
P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200
rho = 1.225
C = 0.5
A = 0.33

# calculate B2
B2 = C*rho*A

# call intialize from Part 1, save output as tnoair,vnoair
tnoair, vnoair = initialize(v0, tmax, dt)
# calculate the Euler method with no air resistance
# save output as tnoair, vnoair
tnoair, vnoair = calculate_no (tnoair, vnoair, dt, P, m)
# call intialize, save output as tair,vair
tair,vair = initialize(v0, tmax, dt)
# calculate the Euler method WITH air resistance
# save output as tair, vair
tair, vair = calculate (tair, vair, dt, P, m, B2)

###############################################################
# PLOT YOUR RESULTS
###############################################################

# open a figure, and make your figure size (6,6)
plt.figure(figsize=(6,6))
# plot velocity with no air resistance vs time with a solid line
plt.plot(tnoair, vnoair, label="No Air Resistance", linestyle="-")
# plot velocity with air resistance vs time with a dashed line
plt.plot(tair, vair, label="With Air Resistance", linestyle="--")
# be sure to label the x and y axes
plt.xlabel("Time (s)")
plt.ylabel("Velocity (m/s)")
# include a legend and figure title
plt.title("Cyclist Velocity vs Time")
plt.legend()
```
![Untitled](https://github.com/user-attachments/assets/df2808f3-1378-40fe-be6d-e586b70a0f66)
