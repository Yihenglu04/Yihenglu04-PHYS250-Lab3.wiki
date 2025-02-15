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
```pytP = 400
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
![Untitled](https://github.com/user-attachments/assets/40939957-61fe-4794-b1e1-19d4ee0cd401)
