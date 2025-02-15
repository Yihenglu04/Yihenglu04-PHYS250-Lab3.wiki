In this week's lab, we learned how to use Python to build the Euler Method for Integrating Ordinary Differential Equations.

To begin with, we will build the Euler Method (N(t+Δt)≈N(t)−(N/τ)Δt) with Python.
```python
def initialize(N0, tau, tmax, dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t, n_nuclei
def calculate(t, n_nuclei, dt, tau):
  for i in range(1, len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t, n_nuclei
```
Then, we can run the code using our data.

In order to see if the Euler Method can provide accurate data, we will define the analytic solution.
```python
def analytic(t):
  return N0 * np.exp(-t/tau)
```
Then we can plot a graph to have a visual compare
```python
plt.plot(t, n_nuclei, 's', color='black', markersize = 4, label = 'Euler')
plt.xlabel('Time (s)')
plt.ylabel('Number of Nuclei')
plt.title('Number of Nuclei vs. Time')
t = np.linspace(0, tmax, 1000)
plt.plot(t, analytic(t), color='Yellow', label = 'Analytic')
plt.legend()
```
![Untitled](https://github.com/user-attachments/assets/f8f5db5e-6d5f-4739-ac05-291609282633)

In order to see how accurate the Euler Method can be, we will change the value of dt to see.
```python
N0 = 100
tau = 1
tmax = 5
dt = 0.05
# initialize the arrays
t, n_nuclei = initialize(N0, tau, tmax, dt)
# call calculate, and save results to tp05, np05 (time for dt=.05s, number for dt=.05s)
calculate(t, n_nuclei, dt, tau)
tp05 = t
np05 = n_nuclei
##########################################################
## code to get number of nuclei and time for dt = 0.2 s
##########################################################
N0 = 100
tau = 1
tmax = 5
dt = 0.2

# initialize the arrays
t, n_nuclei = initialize(N0, tau, tmax, dt)
# call calculate, and save results to tp2, np2 (time for dt=.2s, number for dt=.2s)
calculate(t, n_nuclei, dt, tau)
tp2 = t
np2 = n_nuclei

##########################################################
## code to get number of nuclei and time for dt = 0.5 s
##########################################################
N0 = 100
tau = 1
tmax = 5
dt = 0.5

# initialize the arrays
t, n_nuclei = initialize(N0, tau, tmax, dt)
# call calculate, and save results to tp5, np5 (time for dt=.5s, number for dt=.5s)
calculate(t, n_nuclei, dt, tau)
tp5 = t
np5 = n_nuclei
```
Then we can plot the graph to see
```python
plt.plot(tp05, np05, 'ks', color='black', label='dt = 0.05 s')
plt.plot(tp2, np2, 'rs', color='red', label='dt = 0.2 s')
plt.plot(tp5, np5, 'bs', color='blue', label='dt = 0.5 s')
# code to plot the analytic solution
t = np.linspace(0, tmax, 1000)
plt.plot(t, analytic(t), color='yellow', label='Analytic')
# include a legend
plt.legend()
# label your axes
plt.xlabel('Time (s)')
plt.ylabel('Number of Nuclei')
# add a title
plt.title('Number of Nuclei vs. Time')
```
![Untitled](https://github.com/user-attachments/assets/e71cc025-be17-41e7-8cc5-af54c669d3ed)

